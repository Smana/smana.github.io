+++
author = "Smaine Kahlouch"
title = "`Agent Factory` : Maku, le chef d'orchestre"
date = "2026-11-21"
summary = "Un prompt, et la factory s'occupe de tout jusqu'à la PR. Une démo sert de fil conducteur pour découvrir `Maku` : ses composants, la room, les workflows et les merge policies."
featured = false
codeMaxLines = 30
usePageBundles = true
toc = true
series = ["Agentic AI"]
tags = ["ai", "kubernetes", "security", "platform-engineering"]
thumbnail = "thumbnail.jpg"
+++

{{% notice info "Série Agent Factory 🏭" %}}
1. [Vue d'ensemble : agents et humains, même équipage](/fr/post/series/agentic_ai/agent-factory-1-vue-ensemble/)
2. **Maku, le chef d'orchestre** (vous êtes ici)
3. Workflows et merge policies (à venir)
4. Le harnais : une sandbox pour chaque agent (à venir)
5. Observer et maîtriser une flotte d'agents (à venir)
6. D'agent à agent : RunLore confie ses correctifs à la factory (à venir)
{{% /notice %}}

Faire tourner un agent dans un pod est devenu assez courant, en témoignent les sujets abordés lors des dernières conférences (notamment la KubeCon NA). Faire tourner une **software factory pour une équipe**, c'est une autre histoire : il faut coordonner plusieurs agents, tenir les budgets, isoler chaque exécution, décider de ce qui part en production… et surtout faire en sorte que tout cela reste **agréable à utiliser**. Si déléguer une tâche demande de quitter ses outils habituels, personne ne le fera.

C'est le rôle de **[Maku](https://maku.build/)**, le cœur de l'Agent Factory. On ne l'avait abordé que succinctement dans le [premier article](/fr/post/series/agentic_ai/agent-factory-1-vue-ensemble/) ; il est temps d'ouvrir la boîte.

Cette fois, je ne vais pas commencer par l'architecture. Avant de plonger dans le détail, voici un **aperçu de Maku en 90 secondes** :

<center>
<video width="1200" controls playsinline preload="metadata" poster="https://maku.build/media/maku-overview-poster.jpg" style="max-width: 100%; height: auto; aspect-ratio: 16 / 9; border-radius: 6px; background: #070b22;">
  <source src="https://maku.build/media/maku-overview.mp4" type="video/mp4">
  Votre navigateur ne supporte pas la lecture vidéo.
</video>
</center>
<center><i>Maku <code>v0.68.0</code> en 90 secondes : d'une issue ou d'un projet multi-dépôts à des PR relues et contrôlées (avec son et sous-titres anglais intégrés).</i></center>
<br>

Ensuite, partons d'un cas hyper simple : **j'ai un changement à faire, et je le confie à la factory depuis mon coding agent**. On va regarder ce que ça donne pour ensuite décrire les composants qui entrent en jeu. 🚀

## 🎯 Objectifs de cet article

* 🎬 Suivre une **vraie tâche**, du prompt jusqu'au merge
* 🏗️ Comprendre ce qui se passe sous le capot : les **composants de Maku**, la **room** et les **projets multi-dépôts**
* 🚪 Découvrir les autres portes d'entrée : **Slack** et **GitHub**
* 🔄 Avoir un premier aperçu des **workflows**, des **routines** et des **merge policies** (le prochain article leur est consacré)

## 🎬 Une tâche déléguée sans quitter son terminal

<center>
<video width="1200" controls autoplay loop muted playsinline>
  <source src="maku-demo.mp4" type="video/mp4">
  Votre navigateur ne supporte pas la lecture vidéo.
</video>
</center>
<center><i>Un run plus récent, vu depuis sa room, et la room interactive sont sur <a href="https://maku.build/demo/">maku.build/demo</a>.</i></center>
<br>

Le contexte : je travaille sur [airef.ogenki.io](https://airef.ogenki.io/) et, en passant, je remarque une erreur dans la référence de configuration : le budget de l'app Slack n'affiche pas les bonnes valeurs.

Le correctif est minime, bien délimité et facile à vérifier : typiquement le genre de tâche que je confie à Maku pour passer à autre chose. Sans quitter ma session OpenCode, je délègue :

```text
/maku handoff the config reference has the wrong Slack app budget; fix it to dailyUSD 5, maxCostUSD 2
```

Et voici ce qui se passe :

1. 📝 **Le planner de Maku rédige l'issue.** À partir de ma phrase, il construit une première proposition (ce qui ne va pas, ce qui est attendu, le critère d'acceptation) que je peux ajuster avant de la valider.

2. ✅ **Je confirme.** Un formulaire, auquel mon coding agent ne peut pas répondre à ma place, me montre l'issue, le workflow (`standard`) et le budget de la tâche (5,10 $ au maximum). Je valide : l'[issue #479](https://github.com/Smana/ai-native-ref/issues/479) est créée avec mon compte GitHub, la tâche démarre, et je retourne à mon travail.

3. 🤖 **Un agent s'y met.** Quelque part sur le cluster, il corrige la page, lance les checks du dépôt (6 sur 6), puis ouvre la [PR #480](https://github.com/Smana/ai-native-ref/pull/480) : une ligne modifiée dans un fichier.

4. 👀 **Un autre agent relit.** Il repart de zéro, sans connaître le raisonnement du premier, relance les checks et rend son verdict : `approve`. S'il avait demandé des changements (`changes`), l'implementer aurait repris la PR pour traiter ses remarques : le reviewer, lui, n'a pas le droit de pousser du code.

5. 🔔 **On me prévient.** Je n'ai rien surveillé : mon coding agent suivait la tâche en arrière-plan, et la room me dit ce qu'on attend de moi :

   ```text
   Needs you · 1
   Approve the pull request
   a maintainer approves PR #480: approve the head you read on the PR page, […]; the merger merges that head
   Why: it would auto-merge, and the merge gate is in shadow
   ```

6. 🎉 **J'approuve, c'est mergé.** Je relis le diff, la CI est verte, je clique sur **Approve**. Trente secondes plus tard, la PR est mergée et l'issue fermée.

De mon côté : une phrase dans le terminal, un formulaire, la relecture d'une ligne et un clic. Douze minutes de bout en bout, pour 0,14 $.

Pour en arriver là, l'installation tient en une commande :

```bash
# Sur mon poste, une fois par coding agent
maku setup opencode      # ou claude, codex, gemini, cursor, copilot
```

Cette commande ouvre le SSO, enregistre le serveur MCP `maku` et, pour Claude Code et OpenCode, ajoute aussi la commande `/maku` :

* `/maku handoff <description>` : celle qu'on vient de voir
* `/maku task [#issue]` : où en est la tâche, ce qu'elle attend de moi, combien elle a coûté
* `/maku inbox` : toutes mes tâches qui attendent une action humaine
* `/maku cancel <tâche>` : arrêter une tâche, ou l'abandonner avec sa PR et sa branche

{{% notice info "Prérequis" %}}
`maku setup` se branche sur une factory **déjà déployée** : il demande l'URL de ses rooms. Pas encore de cluster ? `task demo` monte tout sur un laptop (voir [plus bas](#-la-factory-chez-vous-)).
{{% /notice %}}

## 🔍 L'envers du décor

Une phrase, une issue, deux agents, un verdict, un merge : qui a fait quoi ? C'est le moment de regarder sous le capot.

Maku suit le modèle des **opérateurs Kubernetes** : tout est déclaré dans des CRD (`Task`, `Room`, `Project`, `AgentRun`, `MergePolicy`…) que quelques contrôleurs écrits en Go réconcilient en boucle. Une tâche est donc une ressource Kubernetes comme une autre : on peut faire un `kubectl get tasks`, et ça, je kiffe ! 😄

{{< img src="maku-components.png" alt="Les composants de Maku : quatre portes d'entrée (coding agent, Web UI, Slack, GitHub), le control plane dans agent-system avec maku-broker, maku-slack, maku-factory, maku-run-controller et maku-bridge (externe), la sandbox Agent Substrate (gVisor ou microVM) de chaque run sans aucun secret à l'intérieur avec maku-harness/opencode/codex et atenet-egress, et maku-gateway comme unique porte de sortie vers les modèles et les outils MCP" width="1300" link="true" caption="Quatre portes d'entrée, un control plane, une sandbox Agent Substrate par run — aucun secret dans la sandbox." >}}
<br>

Reprenons la démo, composant par composant :

* 📓 **`maku-broker`**, la mémoire. Son planner a rédigé l'issue à partir de mon prompt, via le serveur MCP auquel mon coding agent est branché. Il tient aussi le journal de chaque **room** dans PostgreSQL et sert la Web UI.

* 💬 **`maku-slack`**, la passerelle Slack. Il écoute les mentions `@factory`, déroule le même flux de planification dans un thread et poste des points d'étape concis.

* 🏭 **`maku-factory`**, l'aiguilleur. Il a repéré mon issue, créé la `Task`, choisi le workflow et le budget, lancé les agents, puis appliqué le **merge gate** à la fin. Il expose aussi un service gRPC **`CredentialProvider`** (en mTLS) qui génère les tokens GitHub éphémères à la demande, afin qu'aucun secret ne soit monté dans la sandbox.

* 🚀 **`maku-run-controller`**, le lanceur. Pour chaque agent, il crée une sandbox isolée via **[Agent Substrate](https://github.com/agent-substrate/substrate)** (par défaut depuis la `v0.65.0`) : **gVisor** pour les dépôts `public`, et des **microVMs Kata Containers / Cloud Hypervisor** pour les dépôts `internal`, avec un egress fermé par défaut (`ActorEgressPolicy`) et des certificats SPIFFE éphémères émis via `PodCertificateRequest` (Kubernetes `1.37+`). Un mode `pod` reste disponible en repli, notamment pour les démos locales.

* 🤖 **`maku-harness`**, l'agent. C'est l'image qui tourne dans la sandbox : [OpenHands](https://github.com/OpenHands/OpenHands) par défaut (ou `maku-opencode` pour OpenCode et `maku-codex` pour Codex en opt-in), `gh`, et de quoi ouvrir la PR — **sans aucun secret** sur le disque ni en variable d'environnement. Les tokens GitHub et les JWT de modèle sont injectés à la volée hors de la sandbox par `atenet-egress`.

* 🌉 **`maku-bridge`**, le messager. Déployé **hors de la sandbox** dans `agent-system` (il communique avec le harnais en mTLS via `atenet-router`, avec repli en sidecar natif en mode `pod`), il remonte les événements de l'agent vers la room et redescend mes consignes (les *steers*, on y revient plus bas). L'agent, lui, ne détient jamais le token de la room.

* 🚪 **`maku-gateway`**, la porte de sortie. Il s'agit en fait d'[agentgateway](https://agentgateway.dev/), que Maku se contente de configurer. C'est le seul chemin vers les modèles et les outils MCP. Elle vérifie l'identité de chaque run (injectée par `atenet-egress`) et applique les plafonds de dépense : c'est d'elle que viennent le budget et le coût affichés dans la room.

Côté GitHub, chez moi, trois GitHub Apps se partagent les droits : celle de la factory (issues, labels, commentaires), celle des agents (qui poussent une branche et ouvrent la PR), et celle du *merger*, la seule autorisée à merger.

## 🎛️ La room : tout voir, garder la main

Chaque tâche a sa **room** : l'espace où l'on suit tout ce qui s'y passe. Dans la démo, son lien s'affichait dans mon terminal.

{{< img src="room.gif" alt="Trafalgar Law déployant sa sphère Room dans One Piece" width="480" >}}

Dans *One Piece*, la *Room* de Trafalgar Law est une sphère hors de laquelle son pouvoir ne fonctionne pas, mais où il peut tout examiner, tout découper et tout réassembler, sans que rien ne meure. Une room Maku joue le même rôle pour une tâche : tout s'y voit, tout s'y pilote, et rien ne s'y perd.

Pourquoi ne pas se contenter des logs du pod ? Parce qu'ils disparaissent avec lui, et qu'ils mélangent ce que l'agent *dit* faire et ce qu'il fait *vraiment*. La room, elle, reste. Elle est :

* 🔒 **Append-only** : le broker peut ajouter et lire des événements, jamais les modifier ni les supprimer. À la fermeture, le journal est scellé.

* 🕵️ **Attribuée et nettoyée** : chaque événement porte l'identité vérifiée de son auteur (humain, agent ou factory), et les secrets sont masqués par [gitleaks](https://github.com/gitleaks/gitleaks) avant l'écriture.

* 🎮 **Pilotable en direct** : on peut laisser une consigne pour le prochain run, réorienter l'agent en cours de route (c'est le *steer*), ou approuver une demande.

* 👥 **Partagée** : une room accueille plusieurs humains et agents. Tout le monde suit et échange, mais un seul *driver* à la fois peut réorienter l'agent, et celui qui a guidé un run ne peut pas approuver ses demandes.

Dans la Web UI, le bandeau d'état résume la situation en une ligne (quand la tâche attend une action, une carte **Needs you** s'affiche juste en dessous), avec le budget consommé, le bilan des runs et le rail d'exécution à droite :

{{< img src="maku-room.png" alt="Une room Maku terminée sur Smana/maku-agent-ready-demo (#42 → PR #44) : la barre de navigation (Rooms, Projects, Routines, Repositories), le bandeau « Done — merged by hand », le budget consommé (0,19 $ sur 5,10 $), le mode du merge gate (review · unarmed), la carte Outcome (4 checks verts, 2 runs, 8 min), les lignes dépliables implementer et reviewer avec le nombre d'appels d'outils et le coût, le rail Runs à droite (implementer glm-5.4 et reviewer gemini-4-neon), et le champ en bas pour ajouter une consigne au prochain run" width="1100" caption="La room du run réel visible dans la vidéo d'intro (#42 → PR #44) : résultat, budget, détail par agent, rail des étapes et boîte de consigne (à manipuler dans la [démo interactive](https://maku.build/demo/))." >}}
<br>

Et quand plusieurs tâches tournent ou s'enchaînent, la liste des rooms les regroupe par état (avec en tête celles qui attendent votre action, à côté des vues **Projects**, **Routines** et **Repositories**) :

{{< img src="maku-rooms.png" alt="La liste des rooms de Maku avec la barre de navigation (Rooms, Projects, Routines, Repositories), le bouton New task, les onglets Open et Closed, le filtre par dépôt et la recherche, au-dessus des rooms regroupées en Needs you (3), Running (2) et Waiting (3)" width="1100" link="true" caption="La liste des rooms : tâches regroupées par priorité (`Needs you`, `Running`, `Waiting`), filtres par dépôt et bouton `New task`." >}}
<br>

### 🧩 D'une tâche à un projet multi-dépôts

Un changement déborde parfois sur plusieurs dépôts d'un même propriétaire (une librairie, puis les services qui la consomment). En `v0.68.0`, les **projets multi-dépôts** permettent de partir d'un seul handoff pour tout orchestrer : Maku prépare une page d'approbation du plan, affiche les blocages étape par étape et donne les commandes **Start / Pause / Stop** sous un **plafond de budget partagé**.

Entre deux dépôts, une tâche peut attendre qu'une release correspondante soit publiée (`releases: "v*"`) avant de passer le relais à l'agent suivant (*handover*). Plus besoin de recoller les morceaux à la main entre plusieurs issues.

{{< img src="maku-projects.png" alt="La vue détail d'un projet multi-dépôts dans Maku (Smana/maku-agent-ready-demo#53) : avancement (0 sur 2 terminées, 1 needs you), budget partagé consommé (0,06 $ sur 10,20 $), bouton Pause project, bannière Approve pull request #55 et enchaînement des étapes entre maku-agent-ready-demo#54 (étape 1) et image-gallery#99 (étape 2 en attente)" width="1100" link="true" caption="Un projet multi-dépôts (`/projects/<id>`) : plafond de budget partagé, commande `Pause project` et dépendances explicites entre `maku-agent-ready-demo` et `image-gallery`." >}}
<br>

## 🚪 Les autres portes d'entrée

Le coding agent est ma porte préférée, mais ce n'est pas la seule. Derrière, le circuit est exactement le même.

### 💬 Depuis Slack

Une remarque au détour d'un canal peut devenir une tâche. On mentionne `@factory`, avec ses propres mots :

```text
@factory le lien d'installation dans le README pointe encore vers l'ancienne page, il devrait cibler docs/install.md
```

Maku répond dans le thread avec une carte de plan :

```text
Plan for Smana/ai-native-ref (revision 1)
docs: the install link in the README is dead
Workflow  [ standard (implementer, reviewer) ▾ ]
Budget    up to $2.00
[ Confirm ]  [ Cancel ]
```

On ajuste en répondant dans le thread, puis un mainteneur clique sur **Confirm** et c'est parti. Ensuite, Slack reste discret : un message au démarrage, un si la tâche a besoin de vous, un à l'ouverture de la PR, et une ligne de bilan à la fin (PR mergée, coût, durée).

En `v0.68.0`, les **rooms d'équipe** se prolongent directement dans Slack : une `@mention` notifie la personne directement dans le canal lié ou ouvre un **fil DM conversationnel en 1:1** synchronisé avec la room d'équipe — avec un bouton **Mute** pour couper le bruit, et une carte neutre sans métadonnées (*Lock 3*, la barrière de Maku pour les dépôts privés dans le chat) dès qu'un dépôt privé est concerné. L'**App Home** a également été repensé autour de trois vues directes : **Needs** (ce qui attend votre action), **Open projects** et **Open rooms**.

### 🐙 Depuis GitHub

La voie classique : on écrit une issue, on pose le label `factory/ready`, et Maku s'en charge. Quelques labels permettent de piloter la suite : `workflow:careful` pour une tâche délicate, `factory/hold` pour geler le merge, `factory/stop` pour tout arrêter.

Sur l'issue, Maku raconte chaque étape : le run en cours, la branche, le budget consommé, et le lien vers la room.

## 🔄 Workflows et merge policies, en deux mots

Dans la démo, deux agents se sont relayés, et la PR m'a attendu au lieu de se merger toute seule. Deux mécanismes en décident ; **le prochain article leur est entièrement consacré**.

### 👥 Les workflows : qui travaille sur la tâche ?

Un agent seul qui écrit le code puis évalue son propre travail finit vite par se convaincre qu'il a terminé. Un **workflow** définit donc quels rôles se relaient sur une tâche :

* **`standard`**, le workflow par défaut, celui de la démo : un **implementer** écrit le changement et ouvre la PR, puis un **reviewer** la relit avec un regard neuf.
* **`quick`** : l'implementer seul, pour les changements triviaux.
* **`careful`** : le workflow `standard`, encadré par un **scoper** qui cadre d'abord la tâche (et pose une question si l'issue est floue) et un **judge** qui vérifie les critères d'acceptation avant la review.

Depuis la `v0.68.0`, la page **`/workflows`** permet d'inspecter chaque workflow étape par étape dans son ordre d'exécution, avec des libellés de modèles lisibles plutôt que des identifiants bruts. On peut aussi y essayer une modification avec une **estimation de coût** avant de commiter le moindre YAML — et chaque dépôt peut désormais choisir son workflow par défaut dans `.github/maku.yaml`.

{{< img src="maku-workflows.png" alt="La page Workflows de Maku (/workflows) affichant dans l'ordre d'exécution les étapes, modèles et plafonds de budget de quick (jusqu'à 5,10 $), standard (par défaut sur 8 dépôts, jusqu'à 5,10 $), careful (jusqu'à 13,60 $) et thorough (jusqu'à 13,60 $), avec les flèches d'escalade « if it fails » et le badge « yours » sur les réglages propres à la plateforme" width="1100" link="true" caption="La page `/workflows` : étapes dans l'ordre d'exécution, modèles, plafonds de coût, escalade en cas d'échec et badge `yours` sur les réglages personnalisés par la plateforme." >}}
<br>

<center>
<video width="540" autoplay loop muted playsinline>
  <source src="maku-workflows.mp4" type="video/mp4">
  Votre navigateur ne supporte pas la lecture vidéo.
</video>
</center>
<center><i>Le workflow choisit les rôles ; le merge gate juge le diff.</i></center>
<br>

{{% notice tip "Et pour une tâche complexe ?" %}}
La factory ne se limite pas aux petits correctifs. Pour une nouvelle fonctionnalité, tout repose sur une **issue bien rédigée** : des specs claires et des critères d'acceptation vérifiables. Avec `careful`, le scoper s'en sert pour cadrer le travail, le judge pour vérifier le résultat, et l'équipe suit le tout dans la même room.
{{% /notice %}}

### 🚦 Les merge policies : qui a le droit de merger ?

Par défaut, c'est un mainteneur qui merge. Chez moi, j'ai activé l'option `approveToMerge` : **mon approbation du commit courant suffit**, et la GitHub App *merger* s'en charge. Dans la démo, une policy couvrait ce genre de correctif de doc, mais elle est encore en `shadow` : en `live`, elle aurait mergé seule ; là, c'est moi qui ai tranché.

Le merge automatique, lui, se mérite. Une `MergePolicy` décrit une famille de changements à faible risque (corriger la doc, par exemple) : fichiers autorisés, taille du diff, CI verte, verdict du reviewer. Et elle évolue par étapes :

1. **`shadow`** : la policy observe. Elle note ce qu'elle *aurait* décidé, mais c'est toujours un humain qui merge.
2. **`live`** : quand elle a suffisamment de bonnes décisions à son actif, on la promeut en changeant une ligne. Elle merge alors seule, avec un plafond quotidien.
3. **Retour à la case départ** : au premier incident, un disjoncteur coupe la voie et rend la main aux humains.

Pour ne pas repartir de zéro, Maku `v0.68.0` embarque **5 politiques de fusion prêtes à l'emploi** dans son catalogue (dont `deps-minor` et `observability-rules`) : chaque plateforme choisit lesquelles activer ou complète le catalogue avec ses propres règles, en les démarrant en `shadow` avant de les promouvoir dépôt par dépôt :

{{< img src="maku-repositories.png" alt="La vue Repositories de Maku listant huit dépôts avec le nombre de policies live et shadow, les PR mergées automatiquement ou après approbation sur 30 jours et la prochaine étape avant promotion, au-dessus du catalogue des huit policies actives sur cette plateforme (dont alert-rules, dead-links, deps-minor, deps-patch, docs, docs-links, kb-entries et tested-fix)" width="1100" link="true" caption="La vue `Repositories` (`/policies`) : état des merge policies (`shadow` et `live`) par dépôt, progression vers la promotion et catalogue actif sur mon cluster (policies fournies par Maku combinées aux règles maison d'`ai-native-ref`, comme `alert-rules` ou `tested-fix`)." >}}
<br>

### 🧹 Les routines d'entretien

Au-delà des tâches lancées à la demande, les **routines** prennent en charge l'entretien récurrent de vos dépôts. La `v0.68.0` embarque **11 routines de départ** dans le catalogue (avec l'ajout de `ci-optimize`, `tests-coverage-gaps`, `codegen-drift` et `vuln-triage`) ainsi que **6 sondes GitHub Actions en lecture seule** prêtes à l'emploi (`actions-findings`).

Pour confronter ça au réel, `Smana/maku` en utilise déjà 4 sur lui-même : dès son premier passage, `probe-ci-audit.yaml` a repéré deux jobs CI non mis en cache qui prenaient entre 11 et 24 minutes sur `main`. 😅

## 🧭 La factory chez vous ?

**Maku se suffit à lui-même.** Un cluster Kubernetes, un chart Helm, et vous branchez ce que vous avez déjà : votre fournisseur OIDC, votre PostgreSQL, votre CNI. Rien ne vous oblige à reprendre mon infrastructure. Et pour un premier essai, `task demo` monte le tout sur un laptop en un quart d'heure (en mode `pod`, sans Agent Substrate ni gVisor, sur un dépôt public, avec votre propre clé de modèle).

Dans mon cas, j'ai réparti les choses sur trois dépôts (on en parlait dans l'[article précédent](/fr/post/series/agentic_ai/agent-factory-1-vue-ensemble/)) :

* **[`maku`](https://github.com/Smana/maku)** : le contrôleur et ses charts, ce que vous installez.
* **[`ai-native-ref`](https://github.com/Smana/ai-native-ref)** : ma configuration de la factory (budgets, modèles autorisés, policies). Elle vit dans son propre dépôt, **hors de portée des agents**.
* **[`cloud-native-ref`](https://github.com/Smana/cloud-native-ref)** : le cluster qui héberge le tout.

C'est un choix parmi d'autres, pas un prérequis.

{{% notice tip "Je cherche un partenaire 🤝" %}}
J'ai passé beaucoup de temps sur ce projet (et pas mal de tokens 😅). Pour la suite, j'aimerais confronter la solution au terrain : je cherche une **entreprise partenaire** prête à l'essayer avec ses équipes, sur de vrais cas d'usage. Si ça vous tente, faites-moi signe !
{{% /notice %}}

## 💭 Dernières remarques

Au départ, je voulais juste une petite interface web pour lancer des agents dans des sandboxes et garder une trace de ce qu'ils faisaient. Puis je me suis pris au jeu, et de fil en aiguille c'est devenu l'Agent Factory, dont Maku est le cœur.

La boussole, elle, n'a pas bougé : que ce soit **naturel pour le développeur**. Qu'on parte de Claude Code, d'OpenCode, d'un thread Slack ou d'une issue GitHub, toute la machinerie de sécurité reste en coulisses, et l'humain garde le dernier mot là où son jugement compte. L'architecture continue aussi de s'épurer au fil de l'usage : en `v0.68.0`, l'ancien mécanisme de `coordination` a été retiré au profit des **Projects**, plus lisibles et plus simples à maintenir.

Quelques limites à connaître :

* la planification conversationnelle sur un dépôt privé est opt-in (elle demande une route de planner `internal` et une validation explicite ; sinon, on crée l'issue directement ou via un handoff structuré) ;
* l'approbation qui vaut merge est une option, désactivée par défaut ;
* je suis pour l'instant le seul mainteneur à l'utiliser au quotidien ;
* le coût d'une tâche dépend beaucoup du modèle choisi.

Dans le prochain article, on regardera de près les **workflows** et les **merge policies** : comment les rôles se passent le relais, et comment une policy gagne (ou perd) le droit de merger toute seule.

## 🔖 Références

* [`maku`](https://github.com/Smana/maku) : le dépôt · [site et documentation](https://maku.build/) · [architecture](https://maku.build/docs/concepts/architecture/) · [installation](https://maku.build/docs/install/) · [quickstart sur un laptop](https://maku.build/docs/get-started/quickstart/) · [guide utilisateur](https://maku.build/docs/use/) · [feuille de route](https://maku.build/docs/status/)
* [Vidéo de présentation (sur maku.build)](https://maku.build/) et [démo interactive : un run complet et sa room à manipuler](https://maku.build/demo/)
* [`ai-native-ref`](https://github.com/Smana/ai-native-ref) : le déploiement de référence · [documentation](https://airef.ogenki.io/) · [Maku sur Cloud Native Ref](https://airef.ogenki.io/docs/maku-deployment/) · [état du déploiement](https://airef.ogenki.io/docs/status/)
* [ADR-0057 : pourquoi `ai-native-ref` a son propre dépôt](https://airef.ogenki.io/docs/decisions/0057-ai-platform-own-repository/)
* [Agent Substrate](https://github.com/agent-substrate/substrate) ([sandboxing dans Maku](https://maku.build/docs/concepts/sandboxing/)) · [gVisor](https://gvisor.dev/) · [Kata Containers](https://katacontainers.io/) · [agentgateway](https://agentgateway.dev/) · [OpenHands](https://github.com/OpenHands/OpenHands) · [gitleaks](https://github.com/gitleaks/gitleaks) · [Model Context Protocol](https://modelcontextprotocol.io/)
