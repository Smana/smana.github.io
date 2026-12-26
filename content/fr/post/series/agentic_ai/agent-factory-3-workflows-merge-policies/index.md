+++
author = "Smaine Kahlouch"
title = "`Agent Factory` : workflows et merge policies, l'humain là où il compte"
date = "2026-12-26"
summary = "Les agents produisent plus de PR qu'on ne peut en relire sérieusement. Un workflow qui soigne la qualité avant la PR, trois questions pour savoir si un merge peut se passer de nous, et trois cas concrets : les dépendances (et leurs vulnérabilités), une règle d'alerte, un bug applicatif."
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
* 🔍 Les appliquer à **trois cas concrets** : les dépendances et leurs vulnérabilités, une règle d'alerte, un bug applicatif
* 🌗 Accorder cette autonomie **progressivement**, et savoir la retirer

{{% notice info "D'où viennent les exemples ?" %}}
De mes dépôts publics, avec [Maku](https://maku.build/) en **v0.66** et **v0.67**. Le tri des PR, les tests rejoués et les validations des tâches suivies plus bas ont été faits avec Claude Code, sur mes instructions. Les trois questions, elles, valent quel que soit l'outil.
{{% /notice %}}

## 👥 La qualité se joue avant la PR

Automatiser le merge d'un code médiocre, c'est livrer des problèmes plus vite. Regardons donc d'abord comment le changement est produit.

Dans Maku, un **workflow** définit les agents qui se relaient sur une tâche. Trois sont livrés :

| Workflow | Qui intervient | Pour quoi |
|---|---|---|
| **`quick`** | implementer | Un changement qu'un simple check sait valider |
| **`standard`** (défaut) | implementer → reviewer | Le cas général |
| **`careful`** | scoper → implementer → judge → reviewer | Une tâche large ou floue, à cadrer d'abord |

Le nombre d'agents ne fait pas tout. La qualité vient surtout de cinq habitudes, que les bonnes équipes connaissent déjà :

* 📋 **Dire ce que « terminé » veut dire.** Sans critère d'acceptation vérifiable dans l'issue, la tâche s'arrête et demande une précision.
* 🧪 **Vérifier avant de faire relire.** Les tests et le lint du dépôt tournent dans la sandbox de l'agent, mais c'est le harnais qui les lance : l'agent ne peut pas prétendre qu'ils passent.
* 🔴 **Écrire le test avant la correction, et par quelqu'un d'autre.** Un agent _tester_ écrit un test qui échoue. L'implementer doit le faire passer, sans avoir le droit d'y toucher.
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

**Trois « oui », et la PR peut partir seule. Un seul « non », et un humain la relit.** Autrement dit, on n'automatise pas ce qui est petit, on automatise **ce qu'on sait vérifier**.

{{< img src="merge-three-questions.png" alt="Une PR dont la CI est verte passe trois questions : le changement est-il borné, son sens est-il vérifié par autre chose que son auteur, une erreur est-elle réversible ? Trois oui mènent à un merge sans humain, avec une surveillance de main et un revert si besoin. Un seul non envoie la PR à un humain, avec la raison écrite sur la PR" width="1240" link="true" caption="Borné, vérifié, réversible : trois questions posées à chaque PR." >}}
<br>

Dans Maku, ces réponses s'écrivent dans une **merge policy** : une ressource Kubernetes (`MergePolicy`), versionnée dans Git, qui décrit une famille de changements. À chaque PR, le **merge gate** lit le diff et cherche une policy qui le couvre. S'il en trouve une, il peut merger. Sinon il passe la main, **en disant pourquoi**.

Deux précautions valent pour toutes les policies :

* C'est **le diff qui compte**, pas un label ni la description de la PR : un agent ne peut pas se déclarer « simple correction de doc ».
* Certains fichiers restent **toujours** sous contrôle humain, comme `.github/` ou `CODEOWNERS`. Un agent ne modifie pas la règle qui le juge.

## 🔍 Trois cas concrets

{{% notice tip "Pour s'échauffer : la doc" %}}
Un lien mort remplacé par sa copie sur web.archive.org ([PR #2697](https://github.com/Smana/cloud-native-ref/pull/2697)) : une ligne, **mergée sans humain en cinq minutes** (puis annulée exprès, pour tester le rollback). Maku compare les deux versions de la page : seule la cible du lien peut changer, et elle doit mener au même site ou à l'archive de cette page. Trois « oui ».

Pour un **paragraphe réécrit**, aucun outil ne sait dire si une phrase est vraie. L'erreur est peu grave et facile à corriger, alors j'accepte une exception : une fois l'automatisation activée, Maku soumet quand même **un merge sur cinq** à un mainteneur.
{{% /notice %}}

### 🛡️ Les dépendances et leurs vulnérabilités

C'est là que se trouve le volume : sur les 400 dernières PR mergées dans `cloud-native-ref`, **166 viennent de Renovate**. C'est aussi là que se trouve l'urgence : un correctif de sécurité qui attend une review, c'est une faille qui reste ouverte.

La tentation est grande : version *patch* et CI verte, donc on merge. C'est ce que Renovate faisait chez moi jusqu'ici. Prenons deux de ces PR, d'**une ligne chacune** :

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

Ce n'est pas un cas isolé. J'ai trié ces 166 PR d'après leur rendu : 65 modifient ce qui est déployé, dont 47 ne changent que des versions. **Cinq touchent à des droits RBAC, et Renovate en a mergé quatre sans personne.**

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

**Et une faille dans votre propre application ?** Pendant l'écriture de cet article, la CI d'`image-gallery`, une petite application Go, est passée au rouge sur une PR sans aucun rapport : `govulncheck` signalait deux nouvelles failles dans `golang.org/x/net`, atteignables depuis son code. Le scan prouve que la [correction](https://github.com/Smana/image-gallery/pull/89) les élimine, mais **pas que les nouvelles versions se comportent bien** : c'est donc un humain qui décide, avec une review **déjà préparée** (un scan redevenu propre et des tests verts).

{{% notice warning "Point d'attention pour la prod" %}}
Renovate ne publie pas le statut `renovate/stability-days` sur ses PR marquées `[SECURITY]`, faute de délai à respecter. Une policy qui l'exige, comme ci-dessus, les laissera à un humain. Pour les automatiser, prévoyez une policy dédiée, avec la preuve par le rendu.
{{% /notice %}}

### 🚨 Une règle d'alerte : réparée, ou toujours muette ?

L'alerte `KarpenterCanNotRegisterNewNodes` doit me prévenir quand un nœud démarre, mais ne rejoint jamais le cluster. En réalité, **elle ne pouvait pas sonner** : Karpenter n'expose aucune des deux métriques qu'elle compare. [Une PR](https://github.com/Smana/cloud-native-ref/pull/2795) avait pourtant corrigé une faute de frappe dans son texte : deux lignes, une CI verte, approuvée et mergée sans que personne ne remarque le problème. 😅

Il suffit donc de changer de métrique ? Voici deux corrections possibles :

```diff
# Correction A : la bonne métrique
-  expr: sum by (nodepool) (karpenter_nodeclaims_launched) - …
+  expr: max by (nodepool) (…{type="Registered",reason="NodeNotFound"})
   for: 15m

# Correction B : la bonne métrique, et un délai plus court
-  expr: sum by (nodepool) (karpenter_nodeclaims_launched) - …
+  expr: max by (nodepool) (…{type="Registered",reason="NodeNotFound"})
-  for: 15m
+  for: 10m
```

Les deux sont valides, et se ressemblent beaucoup dans un diff. Pourtant, **la première reste muette** : au bout de 15 minutes, Karpenter abandonne le nœud, et la métrique disparaît avec lui, juste avant que l'alerte ne sonne.

Ce qui manque ici, ce n'est pas un relecteur plus attentif : c'est **un test qui dit quand l'alerte doit sonner**.

```yaml
# Le test de l'alerte (extrait)
- name: a NodeClaim that never registers fires after 10 minutes
  input_series:
    - {series: 'operator_nodeclaim_…{reason="NodeNotFound",…}', values: "1x15"}
  alert_rule_test:
    - {eval_time: 9m, alertname: KarpenterCanNotRegisterNewNodes, exp_alerts: []}
    - eval_time: 12m
      alertname: KarpenterCanNotRegisterNewNodes
      exp_alerts: [{exp_labels: {severity: warning, nodepool: default}}]
```

J'ai rejoué plusieurs versions de la règle avec ce test :

| Ce que le test vérifie | Règle d'origine | A : 15 minutes | Trop pressée : 1 minute | B : 10 minutes |
|---|---|---|---|---|
| Un nœud n'arrive jamais : l'alerte sonne | ❌ | ❌ | ✅ | ✅ |
| Un nœud met 3 minutes à arriver : silence | ✅ | ✅ | ❌ | ✅ |
| **Résultat** | **refusée** | **refusée** | **refusée** | **acceptée** |

La policy `alert-rules` exige donc deux étapes : un **plan**, approuvé par un humain avant le code, puis un **test**, écrit par un autre agent que celui qui corrige (`requires: [plan, tests]`). La factory a ainsi livré la correction B ([PR #3134](https://github.com/Smana/cloud-native-ref/pull/3134)) en une demi-heure, pour **0,79 $**.

Voici comment Maku résume cette policy, avant et après l'ajout de ces deux étapes :

> **Avant** : _Never merges without you: nothing checks what a change to YAML under `observability/` means._
>
> **Après** : _Would merge after you approve the plan, without a review of the diff […]. Meaning checked by the test contract: red before the change, green after._

L'humain n'a pas disparu, il est **remonté d'un cran** : il valide l'intention, et le test vérifie qu'elle est respectée.

### 🐛 Un bug applicatif : le test d'abord

Même idée, cette fois sur du code. `image-gallery` limite les noms de fichiers à 255 caractères, mais compte en réalité des **octets**. Or « é » en occupe deux : un nom de 128 lettres accentuées est donc refusé, avec un message qui parle de 255 caractères.

La correction tient en quelques lignes, mais il y a deux façons de se tromper. **Relever la limite** : le message d'erreur disparaît, les tests existants restent verts, et c'est la base de données qui refusera les noms trop longs. Ou **n'en corriger que la moitié**, car la limite est contrôlée à deux endroits : l'image, puis l'envoi du fichier.

J'ai confié ce bug à la factory, avec une policy `tested-fix` qui exige un plan, un test et une review, sur cinq fichiers et 150 lignes au maximum. Voici ce que donne le test, écrit par un agent **avant** la correction :

| Ce que le test vérifie | Code actuel | Limite relevée à 510 | Une moitié de correction | On compte des caractères |
|---|---|---|---|---|
| Image, 255 lettres accentuées : acceptée | ❌ | ✅ | ✅ | ✅ |
| Envoi, 255 lettres accentuées : accepté | ❌ | ✅ | ❌ | ✅ |
| 256 caractères : refusé | ✅ | ❌ | ✅ | ✅ |
| **Résultat** | | **refusée** | **refusée** | **acceptée** |

Par accident, j'ai aussi un point de comparaison : lors d'un premier essai, la policy n'était pas encore en service. Même issue, même modèle pour écrire le code :

| | Sans la policy ([PR #92](https://github.com/Smana/image-gallery/pull/92)) | Avec la policy ([PR #94](https://github.com/Smana/image-gallery/pull/94)) |
|---|---|---|
| Le bug est corrigé, la CI est verte | ✅ | ✅ |
| Plan validé, test écrit par un autre agent | ❌ | ✅ |
| Ce qu'il faut relire | 7 fichiers, dont 2 sans rapport avec le bug | **9 lignes de code**, et un test verrouillé |

Sur la seconde, Maku conclut : _Policy `tested-fix` would have merged this. Meaning checked by the test contract._ Coût total : **1,60 $**, en un peu plus d'une heure.

Tout n'a pas été fluide : j'ai dû relancer la tâche deux fois. La seconde vaut le détour : le linter refusait une ligne **du test**, que l'implementer n'a pas le droit de modifier. Au lieu de contourner la règle, il a rendu la main. Depuis, [un second bug](https://github.com/Smana/image-gallery/pull/97) a suivi le même chemin sans relance, pour 0,63 $.

{{% notice tip "Que chercher en relisant un plan ?" %}}
Ce qu'il **oublie**. Le premier test que j'avais préparé ne couvrait que l'image : la moitié de correction serait passée au vert. L'issue et le plan citent donc les deux endroits, un par un.
{{% /notice %}}

### 🧾 En résumé

| Changement | Borné ? | Sens vérifié ? | Réversible ? | Qui décide, une fois la policy active ? |
|---|---|---|---|---|
| Un lien corrigé | ✅ | ✅ les deux pages sont comparées | ✅ | La factory |
| Un paragraphe de doc | ✅ | ❌ | ✅ | La factory, avec un humain une fois sur cinq |
| Un *patch* qui ne change que des versions | ✅ | ✅ les manifests sont comparés | ✅ | La factory |
| Un *patch* qui ajoute une permission | ✅ | ❌ | ✅ | **Un humain** |
| Une faille corrigée dans `go.mod` | ✅ | ❌ le scan ne dit rien du comportement | ✅ | **Un humain**, preuves à l'appui |
| Une alerte ou un bug, **avec** un test écrit avant | ✅ | ✅ rouge avant, vert après | ✅ | **Un humain** pour le plan, la factory pour le merge |
| Une alerte ou un bug, **sans** ce test | ✅ | ❌ | ❌ l'erreur peut passer inaperçue | **Un humain** |
| Une nouvelle fonctionnalité | ❌ | ❌ | Ça dépend | **Un humain** |

La plupart de ces exemples tiennent en quelques lignes : la taille du diff ne dit pas grand-chose du risque.

## 🌗 La confiance se gagne, et se perd

Même avec trois « oui », je n'active rien à l'aveugle. Une policy démarre toujours en **`shadow`** : elle décide, écrit sur la PR ce qu'elle *aurait* fait, et c'est un humain qui merge. Pour passer en **`live`**, il lui faut :

1. **Assez de décisions confirmées** par un mainteneur : 5 pour les liens et les *patchs*, 20 pour le reste.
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
Soyons honnêtes : sur huit dépôts, **une seule policy est `live`**, celle des liens de la doc. Les trois cas de cet article sont en `shadow` : Maku écrit ce qu'il ferait, et je merge.

* **Dépendances : 0 accord sur 5.** Renovate mergeait avant moi, et un merge sans humain ne prouve pas qu'un humain était d'accord. Il laisse désormais à Maku les versions *patch* et mineures de tout ce qui est déployé.
* **Alertes : 1 accord sur 20. Bugs : 2 sur 20.** Ce sont les PR citées plus haut. Elles montrent que le circuit fonctionne, pas encore que ces policies méritent ma confiance.

Ce qui me soulage déjà au quotidien, c'est tout ce qui précède le merge : la PR arrive testée, relue, avec la raison de son attente.
{{% /notice %}}

## 💭 Dernières remarques

Je pensais que le plus dur serait d'écrire les bonnes règles : combien de fichiers, combien de lignes. En réalité, c'est de **savoir ce que les chiffres ont le droit de dire**. Vingt merges sans incident, ce sont surtout vingt merges dont personne ne s'est plaint.

Quelques limites à garder en tête :

* **Mon échantillon est minuscule** : un seul mainteneur (moi), et très peu de merges autonomes. Les seuils de 5 et 20 décisions sont des choix, pas des vérités statistiques.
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
