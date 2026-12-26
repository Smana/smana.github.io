+++
author = "Smaine Kahlouch"
title = "`Agent Factory` : workflows et merge policies, l'humain là où il compte"
date = "2026-12-26"
summary = "Les agents produisent plus de PR qu'on ne peut en relire sérieusement. Un workflow qui soigne la qualité avant la PR, trois questions pour savoir si un merge peut se passer de nous, et trois cas concrets : la doc, les dépendances (et leurs vulnérabilités), une règle d'alerte."
featured = false
draft = true
codeMaxLines = 30
usePageBundles = true
toc = true
series = ["Agentic AI"]
tags = ["ai", "kubernetes", "security", "platform-engineering"]
thumbnail = "thumbnail.jpg"
+++

{{% notice info "Série Agent Factory 🏭" %}}
1. [Vue d'ensemble : agents et humains, même équipage](/fr/post/series/agentic_ai/agent-factory-1-vue-ensemble/)
2. [Maku, le chef d'orchestre](/fr/post/series/agentic_ai/agent-factory-2-maku/)
3. **Workflows et merge policies** (vous êtes ici)
4. Le harnais : une sandbox pour chaque agent (à venir)
5. Observer et maîtriser une flotte d'agents (à venir)
6. D'agent à agent : RunLore confie ses correctifs à la factory (à venir)
{{% /notice %}}

❓ Qui n'a jamais approuvé une PR un peu trop vite, parce que c'était la huitième de la journée ?

Avec les coding agents, le plus long n'est plus d'écrire du code, mais de le **relire**. [Faros AI](https://www.faros.ai/blog/ai-software-engineering) l'a mesuré en 2025 auprès de plus de 10 000 développeurs : quand une équipe adopte fortement l'IA, elle merge **98 % de PR en plus**, et son temps de review augmente de **91 %**. La file s'allonge, alors les PR attendent, ou bien elles sont approuvées sans être vraiment lues.

Je préfère **relire moins, mais mieux** : laisser partir seuls les changements qu'une machine sait vérifier, et garder notre attention pour les autres.

Dans l'[article précédent](/fr/post/series/agentic_ai/agent-factory-2-maku/), la correction d'une ligne de doc traversait toute la factory, puis attendait mon approbation. Aurait-elle pu partir seule ? Et surtout, **sur quels critères ?**

## 🎯 Objectifs de cet article

* 👥 Voir comment un **workflow** adapté améliore la qualité d'un changement avant même qu'on le relise
* 🚦 Décider si une PR peut se passer d'un humain, grâce à **trois questions**
* 🔍 Les appliquer à **trois cas concrets** : la doc, les dépendances et leurs vulnérabilités, une règle d'alerte
* 🌗 Accorder cette autonomie **progressivement**, et savoir la retirer

{{% notice info "D'où viennent les exemples ?" %}}
De mes dépôts publics, avec [Maku](https://maku.build/) en **v0.66.0**. Les trois questions, elles, valent quel que soit l'outil.
{{% /notice %}}

## 👥 La qualité se joue avant la PR

Automatiser le merge d'un code médiocre, c'est livrer des problèmes plus vite. Avant de parler de merge, regardons donc comment le changement est produit.

Dans Maku, un **workflow** définit les agents qui se relaient sur une tâche. Trois sont livrés, à choisir selon la difficulté :

| Workflow | Qui intervient | Pour quoi |
|---|---|---|
| **`quick`** | implementer | Un changement qu'un simple check sait valider |
| **`standard`** (défaut) | implementer → reviewer | Le cas général |
| **`careful`** | scoper → implementer → judge → reviewer | Une tâche large ou floue : on la cadre d'abord, puis on vérifie que la demande est bien satisfaite |

Le nombre d'agents ne fait pas tout. La qualité vient surtout de quatre habitudes, que les bonnes équipes connaissent déjà :

* 📋 **Dire ce que « terminé » veut dire.** Sans critère d'acceptation vérifiable dans l'issue, la tâche s'arrête et demande une précision, avant d'avoir écrit la moindre ligne.
* 🧪 **Vérifier avant de faire relire.** Les tests et le lint du dépôt tournent dans la sandbox de l'agent, mais c'est le harnais qui les lance : l'agent ne peut pas prétendre qu'ils passent.
* 👀 **Relire avec un regard neuf.** Le reviewer ne voit pas le raisonnement de l'implementer. Chez moi, il utilise même un modèle d'une autre famille (Gemini relit GLM).
* 📝 **Valider l'intention avant le code.** Sur un sujet délicat, le label `plan-first` demande un plan, et aucun code n'est écrit tant qu'un humain ne l'a pas approuvé.

Cette dernière habitude est une vraie économie de review : dix lignes de plan se relisent mieux que trois cents lignes de code.

{{< img src="plan-gate-github-comment.png" alt="Le commentaire de plan posté par la factory sur une issue : la tâche bornée, les fichiers attendus, trois critères d'acceptation exécutables, puis les trois réponses possibles : approuver, réviser ou découper le plan" width="850" caption="Le plan proposé sur l'[issue #593](https://github.com/Smana/ai-native-ref/issues/593) : le périmètre, les fichiers attendus et les critères d'acceptation, avant la première ligne de code." >}}
<br>

Et sur un vrai projet ? J'ai fait construire de zéro [`headlamp-crossplane-trace`](https://github.com/Smana/headlamp-crossplane-trace), un plugin Headlamp : **41 PR et 582 tests**, sans écrire moi-même une ligne de code applicatif ([étude de cas](https://maku.build/docs/use/built-with-maku/)). En revanche, aucune de ces PR n'est partie sans mon accord, et la suite explique pourquoi.

## 🚦 Trois questions avant de se passer d'un humain

La CI est verte et le reviewer a approuvé : on merge ? Pas si vite. Ces deux signaux répondent à « est-ce que quelque chose est cassé ? », pas à « **est-ce le bon changement ?** ».

Je me pose donc trois questions :

1. 📏 **Le changement est-il borné ?** Des fichiers connus, peu de lignes, une forme prévisible.
2. 🔬 **Son sens a-t-il été vérifié par autre chose que son auteur ?** Il faut un contrôle qui ne peut pas réussir sans avoir examiné ce qui change. L'avis d'un agent reviewer ne suffit pas : il peut bloquer un merge, il ne prouve pas que le changement est juste.
3. ↩️ **Une erreur serait-elle visible, et facile à annuler ?**

**Trois « oui », et la PR peut partir seule. Un seul « non », et un humain la relit.**

{{< img src="merge-three-questions.png" alt="Une PR dont la CI est verte passe trois questions : le changement est-il borné, son sens est-il vérifié par autre chose que son auteur, une erreur est-elle réversible ? Trois oui mènent à un merge sans humain, avec une surveillance de main et un revert si besoin. Un seul non envoie la PR à un humain, avec la raison écrite sur la PR" width="1240" link="true" caption="Borné, vérifié, réversible : trois questions posées à chaque PR." >}}
<br>

Dans Maku, ces réponses s'écrivent dans une **merge policy** : une ressource Kubernetes (`MergePolicy`), versionnée dans Git, qui décrit une famille de changements. À chaque PR, le **merge gate** lit le diff et cherche une policy qui le couvre. S'il en trouve une, il peut merger. Sinon il passe la main, **en disant pourquoi**.

Deux précautions valent pour toutes les policies :

* C'est **le diff qui compte**, pas un label ni la description de la PR : un agent ne peut pas se déclarer « simple correction de doc ».
* Certains fichiers restent **toujours** sous contrôle humain, comme `.github/` ou `CODEOWNERS`. Un agent ne modifie pas la règle qui le juge.

## 🔍 Trois cas concrets

### 📚 La doc : un lien n'est pas un paragraphe

Les liens d'une documentation finissent toujours par casser, et personne ne rêve de relire ces corrections. Exemple avec la [PR #2697](https://github.com/Smana/cloud-native-ref/pull/2697) : un lien mort remplacé par sa copie sur web.archive.org. Une ligne, **mergée sans humain en cinq minutes** (puis annulée exprès, pour tester le rollback).

* **Borné ?** Oui : uniquement des liens dans du Markdown, 20 lignes au maximum.
* **Sens vérifié ?** Oui : Maku compare les deux versions de la page. Seule la cible du lien a le droit de changer, et elle doit mener au même site ou à l'archive de cette page.
* **Réversible ?** Oui, et un lien erroné ne casse rien.

J'ai essayé de piéger la règle en faisant pointer un lien GitHub vers un autre propriétaire ([PR #520](https://github.com/Smana/ai-native-ref/pull/520)). Refusé, et heureusement : ce serait un bon moyen d'envoyer vos lecteurs vers un dépôt malveillant.

Un **paragraphe réécrit**, c'est différent : aucun outil ne sait dire si une phrase est vraie. La deuxième réponse est « non ». Comme l'erreur est peu grave et facile à corriger, j'accepte ici la seule exception à la règle : le reviewer doit approuver et, une fois l'automatisation activée, Maku soumet quand même **un merge sur cinq** à un mainteneur. S'il n'est pas d'accord, l'automatisation se met en pause.

### 🛡️ Les dépendances et leurs vulnérabilités

C'est là que se trouve le volume : sur les 400 dernières PR mergées dans `cloud-native-ref`, **166 viennent de Renovate**. C'est aussi là que se trouve l'urgence, car un correctif de sécurité qui attend une review, c'est une faille qui reste ouverte. Sur une plateforme Kubernetes, il arrive souvent sous la forme d'une simple version *patch* d'un chart ou d'une image.

La tentation est grande : version *patch* et CI verte, donc on merge. C'est d'ailleurs ce que Renovate fait chez moi aujourd'hui. Prenons deux de ces PR, d'**une ligne chacune** :

* **[KEDA 2.21.2](https://github.com/Smana/cloud-native-ref/pull/3071)** : 30 objets Kubernetes modifiés, et uniquement des numéros de version.
* **[CloudNativePG, chart 0.29.2](https://github.com/Smana/cloud-native-ref/pull/2876)** : 13 objets modifiés, et ceci au milieu :

```diff
# Ce que montre la PR
-      version: "0.29.1"
+      version: "0.29.2"

# Ce que reçoit le cluster : ClusterRole cloudnative-pg (extrait)
   - leases
   verbs:
   - create
+  - delete
   - get
```

L'opérateur gagne le droit de supprimer des `leases`. C'est sans doute légitime, mais c'est **une permission de plus**, et le diff de la PR n'en dit rien : il fallait ouvrir le rendu publié par la CI. Renovate a mergé tout seul, quatre heures plus tard. 😅

La réponse à la deuxième question ne se trouve donc pas dans la PR, mais dans **ce qui sera réellement déployé**. C'est le principe du *rendered proof* : la CI génère les manifests avant et après la mise à jour, et la policy n'accepte que des changements de version.

```yaml
# MergePolicy deps-patch (extrait)
spec:
  author: {adopt: {logins: ["renovate[bot]"], branches: ['^renovate/']}}
  # 1. Borné
  diffShape: semver-patch
  maxPatchFiles: 3
  maxModifiedLines: 10
  # 2. Sens vérifié, sur une release qui a eu le temps de mûrir
  proof: {kind: rendered, allow: versions}
  releaseAgeCheck: renovate/stability-days
  # 3. Retour arrière délicat, donc un humain
  protectedFiles: ['^security/base/zitadel/']
  maxPerDay: 2
```

Avec cette règle, KEDA peut partir seul. CloudNativePG attend un humain, avec le nom de l'objet à regarder : il ne relit plus 13 objets, mais **une ligne qui mérite une décision**.

**Et une faille dans votre propre code ?** Dans [cette PR](https://github.com/Smana/image-gallery/pull/77), `govulncheck` signalait des vulnérabilités dans les dépendances d'une application Go. La correction touche `go.mod`, `go.sum`, et potentiellement le comportement de l'application : un humain approuve. Mais il a sous les yeux six failles corrigées, un scan redevenu propre et des tests verts. La review reste obligatoire, elle est simplement **déjà préparée**.

{{% notice warning "Point d'attention pour la prod" %}}
Renovate lève le délai de maturité pour ses PR marquées `[SECURITY]`, et ne publie donc pas le statut `renovate/stability-days`. Une policy qui exige ce statut, comme ci-dessus, les laissera à un humain. Pour les automatiser, prévoyez une policy dédiée, sans ce délai mais avec la preuve par le rendu.
{{% /notice %}}

### 🚨 Une règle d'alerte : une ligne, et pourtant un humain

Dernier cas, à l'opposé. L'alerte `MetricsServerUnavailable` sonne en continu alors que tout va bien (je l'avais cassée exprès, pour un test). Voici deux corrections possibles :

```diff
# Correction A : le nom du Deployment était mal orthographié
-  expr: absent(kube_deployment_…_available{deployment="metrics-servr"} > 0)
+  expr: absent(kube_deployment_…_available{deployment="metrics-server"} > 0)

# Correction B : on patiente un peu plus avant d'alerter
-  for: 5m
+  for: 24h
```

Dans les deux cas : une ligne, un YAML valide, une CI verte, et **l'alerte se tait**. La première la répare. La seconde la rend muette, et on ne le découvrira que le jour où `metrics-server` tombera vraiment.

* **Borné ?** Oui, une ligne.
* **Sens vérifié ?** Non : rien ne distingue A de B automatiquement.
* **Réversible ?** Non, car l'erreur ne se voit pas.

C'est ici que notre attention est utile. Ma policy impose donc un plan validé avant le code, puis une approbation de la PR ([la vraie correction](https://github.com/Smana/cloud-native-ref/pull/2754) était bien la A). Et si j'essayais de l'automatiser, Maku refuserait : **une policy qui touche à de la configuration ou à du code, sans rien pour en vérifier le sens, ne merge jamais seule**.

### 🧾 En résumé

| Changement | Borné ? | Sens vérifié ? | Réversible ? | Qui décide ? |
|---|---|---|---|---|
| Un lien corrigé | ✅ | ✅ les deux pages sont comparées | ✅ | La factory |
| Un paragraphe de doc | ✅ | ❌ | ✅ | La factory, avec un humain une fois sur cinq |
| Un *patch* qui ne change que des versions | ✅ | ✅ les manifests sont comparés | ✅ | La factory |
| Un *patch* qui ajoute une permission | ✅ | ❌ | ✅ | **Un humain** |
| Une règle d'alerte | ✅ | ❌ | ❌ | **Un humain**, dès le plan |
| Du code applicatif | ❌ | ❌ | Ça dépend | **Un humain** |

La plupart de ces exemples tiennent en une ligne : la taille du diff ne dit pas grand-chose du risque.

## 🌗 La confiance se gagne, et se perd

Même avec trois « oui », je n'active rien à l'aveugle. Une policy démarre toujours en **`shadow`** : elle décide, écrit sur la PR ce qu'elle *aurait* fait, et c'est un humain qui merge. Pour passer en **`live`**, il lui faut :

1. **Assez de décisions confirmées** par un mainteneur : 5 quand le sens se vérifie mécaniquement, 20 sinon.
2. **Aucune erreur depuis** : la moindre mauvaise décision remet le compteur à zéro.
3. **Un exercice de rollback réussi** sur le dépôt.

La promotion est elle-même une PR d'une ligne, qu'un humain relit. La factory ne s'accorde jamais ses propres droits.

Une fois la policy `live`, le filet reste tendu :

* ⏱️ **`main` est surveillée** pendant 30 minutes après le merge. Si la CI passe au rouge, un revert est ouvert.
* ↩️ **On peut revenir en arrière** avec le label `factory/revert` (pendant 7 jours), ou signaler une erreur découverte plus tard avec `factory/wrong`.
* 🔌 **Un disjoncteur** rend la main aux humains : chez moi, un seul incident parmi les dix derniers merges suffit.

{{< img src="merge-policies-page.png" alt="La page Policies de Maku : huit dépôts, avec pour chacun le nombre de policies live et shadow, les PR mergées seules et après approbation sur 30 jours, et ce qui manque pour la prochaine promotion. Seul cloud-native-ref a une policy live, et aucune PR n'a été mergée seule sur la période" width="1000" link="true" caption="Pour chaque dépôt : ce qui est `live`, ce qui a été mergé, et ce qui manque avant la prochaine promotion." >}}
<br>

{{% notice note "Où j'en suis" %}}
Soyons honnêtes : sur huit dépôts, **une seule policy est `live`** (les liens de la doc, sur `cloud-native-ref`), et sur les 30 jours de cette capture elle n'a rien mergé. Celle des dépendances n'exige la preuve par le rendu que depuis quelques jours, et reste en `shadow`.

Ce qui me soulage déjà au quotidien, c'est tout ce qui précède le merge : la PR arrive testée, relue, avec la raison de son attente. J'approuve le commit, et la factory s'occupe du reste.
{{% /notice %}}

{{% notice tip "Côté développeur" %}}
Quelques labels GitHub suffisent : `factory/review` pour un second regard sur votre propre PR, `plan-first` pour valider l'approche avant le code, `workflow:careful` pour plus d'encadrement, `factory/hold` pour bloquer un merge.
{{% /notice %}}

## 💭 Dernières remarques

En commençant, je pensais que le plus dur serait d'écrire les bonnes règles : combien de fichiers, combien de lignes. En réalité, c'est de **savoir ce que les chiffres ont le droit de dire**. Vingt merges sans incident, ce ne sont pas vingt merges corrects : ce sont vingt merges dont personne ne s'est plaint.

Quelques limites à garder en tête :

* **Mon échantillon est minuscule** : un seul mainteneur (moi), et très peu de merges autonomes. Les seuils de 5 et 20 décisions sont des choix raisonnables, pas des vérités statistiques.
* **Le rendu montre ce qui change dans les manifests**, pas ce que fera la nouvelle version une fois lancée. D'où le délai de maturité, et la surveillance après le merge.
* **Les objets sensibles ne sont pas reconnus automatiquement** (RBAC, `NetworkPolicy`, `Secret`…). En dehors des mises à jour de dépendances, c'est à vous de protéger leurs chemins.

Le but n'est pas de supprimer la review humaine, mais de lui **rendre du temps**. Le workflow élève la qualité de ce qui arrive jusqu'à nous, la policy écarte ce qui n'a pas besoin de nous, et il reste les PR qui méritent vraiment qu'on s'y arrête.

Dans le prochain article, on descendra d'un étage : le **harnais**, cette sandbox dans laquelle chaque agent s'exécute, et ce qui l'empêche d'en sortir. 🔒

## 🔖 Références

* Maku : [site et documentation](https://maku.build/) · [les merge policies](https://maku.build/docs/use/automation/merge-policies/) · [la preuve par le rendu](https://maku.build/docs/use/automation/rendered-proof/) · [bien rédiger une tâche](https://maku.build/docs/use/workflow/writing-a-good-task/) · [les rôles des agents](https://maku.build/docs/concepts/roles/)
* Pour aller plus loin : [toutes les options des policies](https://maku.build/docs/reference/merge-policies/) · [plans et découpage](https://maku.build/docs/use/workflow/plans-and-splits/) · [routines d'entretien](https://maku.build/docs/use/automation/upkeep-routines/)
* Ma configuration : [`ai-native-ref`](https://github.com/Smana/ai-native-ref/tree/main/tooling/base/agent-factory/resources) · [`cloud-native-ref`](https://github.com/Smana/cloud-native-ref/blob/main/.github/maku.yaml)
* [Faros AI, *The AI Productivity Paradox* (2025)](https://www.faros.ai/blog/ai-software-engineering)
* Renovate : [`minimumReleaseAge`](https://docs.renovatebot.com/configuration-options/#minimumreleaseage) · [`vulnerabilityAlerts`](https://docs.renovatebot.com/configuration-options/#vulnerabilityalerts)
