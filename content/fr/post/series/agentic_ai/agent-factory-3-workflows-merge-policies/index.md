+++
author = "Smaine Kahlouch"
title = "`Agent Factory` : workflows et merge policies, à chaque changement sa dose de process"
date = "2026-12-12"
summary = "Combien de process pour un changement, et quand peut-il partir sans humain ? Workflows, Default Spec, routines d'entretien, merge policies et signaux de justesse… jusqu'à un plugin Headlamp complet bâti de zéro, sans écrire une ligne de code applicatif à la main."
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

Dans l'[article précédent](/fr/post/series/agentic_ai/agent-factory-2-maku/), une correction d'une ligne dans la doc traversait toute la factory : un implementer, un reviewer, une CI verte… puis la PR m'attendait, avec ce message dans la room :

```text
Why: it would auto-merge, and the merge gate is in shadow
```

Autrement dit : « j'aurais pu la merger seule, mais on ne me fait pas encore confiance ». Ce message résume les deux décisions que la factory prend pour chaque tâche :

* **Combien de process ce changement mérite-t-il ?** Un agent seul, une relecture, un plan validé avant d'écrire la moindre ligne, ou une routine qui veille en arrière-plan ?
* **Peut-il être mergé sans humain ?** Et si oui, sur quelle base — et comment savoir si ce merge était *juste*, pas seulement *silencieux* ?

Dans [Maku](https://maku.build/), la première relève des **workflows**, la seconde des **merge policies**. Et pour voir si tout cet édifice tient vraiment la route au-delà d'une correction de doc, nous irons jusqu'au bout : un vrai plugin open-source pour Headlamp, [**`headlamp-crossplane-trace`**](https://github.com/Smana/headlamp-crossplane-trace), construit **de zéro** par la factory en ne lui donnant que des mots. Spoiler : le résultat m'a bluffé. 🚀

## 🎯 Objectifs de cet article

* 👥 Choisir la bonne dose de process : les **workflows** `quick`, `standard`, `careful`, un workflow sur mesure, le **Default Spec** et les **upkeep routines**
* ⬆️ Comprendre le **step-up**, le **plan gate** et les **sandbox checks** : quand la factory en fait plus, quand elle vérifie dans sa sandbox, et quand elle attend votre accord
* 🚦 Maîtriser les **merge policies** : lire une décision du gate, comprendre les **signaux de justesse** (*correctness signals*), et suivre le chemin de `shadow` à `live`
* 🚀 Voir tout cela réuni en conditions réelles avec **`headlamp-crossplane-trace`**, un projet *greenfield* livré de bout en bout sans écrire une seule ligne de code applicatif à la main

{{% notice info "D'où viennent les exemples ?" %}}
Cet article reflète l'état de Maku en **v0.61.1**, déployé sur mon cluster de référence `gcp-0` avec huit dépôts connectés (dont `Smana/maku` lui-même et `Smana/headlamp-crossplane-trace`). Les premiers exercices (*drills*) cités datent de fin novembre (v0.54, [compte rendu public](https://github.com/Smana/ai-native-ref/blob/main/docs/runbooks/agent-factory/results-gcp-0-2026-11-25.md)), complétés par les validations `v0.59.0` de début décembre ([résultats aws-0](https://github.com/Smana/ai-native-ref/blob/main/docs/runbooks/agent-factory/results-aws-0-2026-12-02.md)) et l'expérience *greenfield* Headlamp des 9–11 décembre ([étude de cas](https://maku.build/docs/use/built-with-maku/) et [journal de friction](https://github.com/Smana/maku/blob/main/docs/superpowers/reports/headlamp-crossplane-trace-friction.md)).
{{% /notice %}}

## 🧭 Deux questions, deux mécanismes

Avant d'entrer dans le détail, une distinction qui évite bien des confusions (je me suis moi-même emmêlé plus d'une fois) :

| | **Workflow** | **Merge policy** |
|---|---|---|
| La question | Qui travaille sur la tâche, et dans quel ordre ? | Ce diff peut-il être mergé sans humain ? |
| Quand | Au démarrage de la tâche (triage) | À la fin, sur le commit exact de la PR |
| Ce qui est regardé | La tâche : sa source, un label, le défaut du dépôt | Le **diff** : fichiers, taille, forme, signal de justesse, verdict du reviewer |
| Qui le choisit | Vous (ou le planner, la routine, ou le défaut du dépôt) | Personne : le gate le déduit du diff |

Les deux sont indépendants, à une exception près que nous verrons plus bas : une policy peut **exiger** une étape de workflow (`plan`, `tests`) dès le triage.

## 👥 Workflows : à chaque tâche sa dose de process

Corriger une faute de frappe et ajouter une fonctionnalité ne demandent pas le même encadrement. Un **workflow** décrit donc la liste ordonnée des **stages** (les rôles qui se relaient), le budget alloué, et éventuellement le modèle utilisé par rôle.

### Les trois workflows livrés

| Workflow | Stages | Pour quoi |
|---|---|---|
| **`quick`** | implementer | Un changement qu'un check sait vérifier : un lien mort, un revert, une routine mécanique |
| **`standard`** (défaut) | implementer → reviewer | Le cas général. L'implementer lance les checks du dépôt dans sa sandbox ; le reviewer repart de zéro (souvent sur un autre modèle) et peut demander deux rounds de corrections |
| **`careful`** | scoper → (tester) → implementer → reviewer | Une tâche large ou floue. Le scoper cadre et peut découper en 4 parties au plus ; un *judge* vérifie les critères d'acceptation avant la review |

Voici leur définition, telle que Maku la livre :

```yaml
# Factory : les workflows livrés par défaut (extrait)
workflows:
  quick:
    description: "One implementer. For changes a check can verify."
    budget: standard
    stepUp: standard
    stages:
      - {role: implementer, stall: true}
  standard:
    description: "An implementer and a reviewer. The default."
    budget: standard
    stepUp: careful
    stages:
      - {role: implementer, stall: true}
      - {role: reviewer, maxRounds: 2}
  careful:
    description: "Scoped first, judged before review. For wide or unclear tasks."
    budget: frontier
    stages:
      - {role: scoper, split: {maxParts: 4}, gate: {when: plan-first}}
      - {role: tester, when: repository.testFirst}
      - {role: implementer, search: true, stall: true, judge: evidence}
      - {role: reviewer, maxRounds: 2}
```

Qui choisit ? Dans l'ordre : un mainteneur qui **épingle** un workflow (le label `workflow:careful` sur l'issue, ou le menu de la carte de plan dans Slack et dans le coding agent), puis la **source** de la tâche (`quick` pour un revert ou un finding d'oracle, le workflow configuré sur une routine), et enfin le **défaut du dépôt** (`standard`).

Il est aussi possible d'épingler un modèle pour une tâche précise via le label `model:<alias>` (pour les tâches publiques), ou de router un rôle précis vers un autre fournisseur dans `Factory`. Sur mon cluster, par exemple, l'implementer tourne sur `glm-5.4` pendant que le reviewer et le scoper tournent sur `gemini-standard` (Gemini sur Vertex AI) — avoir un **second regard d'une autre famille de modèles** attrape régulièrement des oublis que le premier n'a pas vus.

### 📋 Bien formuler la tâche : le Default Spec et le handoff multi-PR

Avant même de démarrer un pod, Maku vérifie que l'issue explique comment savoir que le travail est terminé. Si aucun critère d'acceptation n'est présent, la tâche bascule en `needs_author` sans dépenser un seul token.

Pour passer sans friction du petit correctif à une vraie fonctionnalité, Maku s'appuie désormais sur un format unique et élastique, le **Default Spec** (plafonné à 14 KiB) :

* **Trois sections obligatoires** pour un correctif rapide : `## What is wrong` (ou `## Goal`), `## What it should be` (ou `## Requirements`) et `## Acceptance check` (une commande qui sort à 0, ou un résultat observable).
* **Trois sections optionnelles** pour une fonctionnalité : `## Scope` (`Touches:` / `Leave alone:`), `## Checklist` (les étapes de la PR), et `## Decisions` (les choix déjà tranchés, que le scoper ne rouvrira jamais).

Deux détails qui changent la vie au quotidien :

1. **Un `## Scope` bien posé évite de payer un scoper** : une issue pré-spécifiée reste en `standard`, et Maku transmet directement `Touches:` et `Leave alone:` à l'implementer et au reviewer.
2. **Deux portes d'entrée convergent vers le même formulaire de confirmation** : la voie texte (`handoff({text})`, utilisée depuis Slack ou l'interface Web, où le planner du broker rédige le brouillon sans lire le dépôt) et la voie **brouillon déterministe** (`handoff({issues})`). Depuis votre coding agent local, `/maku handoff` lit votre spec locale et compile **1 à 5 tranches de PR** indépendantes et chaînées (`dependsOn` / `Waits for #N`) pour **0 $ de coût LLM côté broker**. Un clic sur **Start all N**, et la factory déroule chaque tranche dès que la précédente est mergée.

### 🧪 Sandbox checks : vérifier une fois par commit, avant le reviewer

Depuis `v0.61.0`, quand `checks: true` est actif sur le stage `implementer`, c'est le **harnais** (et non l'agent) qui exécute les vérifications définies dans `.github/agent-checks.yaml` sur le commit `HEAD` produit, en ne sélectionnant que les étapes pertinentes pour le diff.

Chaque dépôt peut déclarer un egress d'installation temporaire (`checks: {egress: [npm, node]}` ou `[golang, pypi]`), qui se **referme avant même que l'agent ne démarre**. Si un check échoue, le harnais rend la sortie à l'implementer dans le même pod pour une passe de correction, puis publie le résultat structuré dans la room (`room_checks`) et l'injecte dans le brief du reviewer. Le reviewer n'a pas besoin de réinstaller la toolchain ; la CI reste le seul juge final du merge.

### 🔧 Un workflow sur mesure

Les stages se composent librement. Sur ma plateforme, j'ai ajouté `thorough`, qui glisse une relecture orientée sécurité avant la review habituelle :

```yaml
# ai-native-ref : tooling/base/agent-factory/resources/factory.yaml (extrait)
workflows:
  thorough:
    description: "Tests first, then two reviews: correctness and security."
    budget: frontier
    models: {reviewer: gemini-standard}
    effort: {reviewer: medium}
    stages:
      - {role: tester, when: repository.testFirst}
      - {role: implementer, checks: true, stall: true}
      - {role: security-reviewer}
      - {role: reviewer, maxRounds: 2}
roles:
  security-reviewer:
    capability: read
    brief: roles/security-reviewer.md
    model: gemini-standard
    effort: medium
```

Un rôle sur mesure est **en lecture seule** : il reçoit le token du reviewer et ne peut rien pousser. Aucun dépôt n'utilise `thorough` par défaut, c'est le label `workflow:thorough` qui le déclenche. Je l'ai essayé sur l'[issue #501](https://github.com/Smana/ai-native-ref/issues/501) : implementer, `security-reviewer`, puis reviewer, avec 0,14 $ dépensés à l'entrée en review, sur un plafond de 13,60 $.

### ⬆️ Le step-up : monter d'un cran, une seule fois

Que se passe-t-il quand `standard` ne suffit pas ? Plutôt que d'abandonner, la factory peut **monter d'un cran** sur l'échelle `quick` → `standard` → `careful`. Le déclencheur est toujours un échec constaté, jamais une impression : budget du run ou de la tâche épuisé, agent bloqué sans commit après 80 steps, rounds de review épuisés, ou CI rouge après correction.

{{< img src="step-up-github-comment.png" alt="Un commentaire de la factory sur une issue GitHub : « Maku stepped this task up from standard to careful: the run's budget was spent. It runs once more, scoped first and judged before review, on the same branch and pull request. New ceiling: $5.10 for the task »" width="900" caption="Le step-up annoncé sur l'issue : même branche, même PR, nouveau plafond." >}}
<br>

Trois réglages par dépôt (`workflow.stepUp`) :

* **`auto`** : la factory monte seule, une fois, et l'annonce. C'est mon réglage sur `ai-native-ref`.
* **`ask`** : elle s'arrête et propose. C'est mon réglage sur `cloud-native-ref` et `headlamp-crossplane-trace`, pour garder la main sur le budget.
* **`off`** : elle escalade sans rien proposer.

Quand elle propose, on accepte d'un commentaire `/factory retry deeper`, avec `maku retry <tâche> --deeper`, ou d'un clic dans la room. Sur l'[issue cnref#2912](https://github.com/Smana/cloud-native-ref/issues/2912), le bouton disait exactement ce qui allait se passer : **Run again deeper (careful, up to $13.60)**.

Deux garde-fous importants. La tâche reste dans la **même room, la même branche et la même PR**, on ne repart pas de zéro. Et le step-up ne dépasse jamais le coût que vous avez confirmé : au-delà, la factory refuse (`deeper_over_cap`) et vous demande de relancer la tâche en connaissance de cause.

### 📝 Le plan gate : valider le plan avant le code

Pour certains changements, je préfère relire **l'intention** plutôt que le diff. C'est le rôle du **plan gate** : avec le label `plan-first` (et `workflow.planGate: ask`), le scoper propose un plan, puis plus rien ne tourne tant qu'un humain n'a pas répondu. (À l'inverse, `workflow.planGate: auto` approuve le plan automatiquement et l'annonce dans la room.)

{{< img src="plan-gate-github-comment.png" alt="Le commentaire de plan posté par la factory sur une issue : la tâche bornée, les fichiers attendus, trois critères d'acceptation exécutables, puis les trois réponses possibles : /factory plan approve, /factory plan revise, /factory plan split" width="850" caption="Le plan proposé sur l'[issue #593](https://github.com/Smana/ai-native-ref/issues/593) : périmètre, fichiers attendus, critères d'acceptation, et trois réponses possibles." >}}
<br>

Trois réponses, depuis l'issue, Slack ou la room :

* **`/factory plan approve`** : le plan devient le périmètre de la PR.
* **`/factory plan revise <commentaire>`** : le scoper refait un tour avec votre remarque (une seule fois par tâche).
* **`/factory plan split`** : le plan est découpé en plusieurs tâches, chacune avec sa PR.

Sur l'[issue #512](https://github.com/Smana/ai-native-ref/issues/512), j'ai demandé une révision puis approuvé. Sur la [#541](https://github.com/Smana/ai-native-ref/issues/541), le scoper a proposé deux parties (coût du plan : 0,01 $) et un clic sur **Split** a ouvert la première. Tant qu'un plan attend, aucun run ne tourne ; sans réponse au bout de 72 heures, il est mis de côté, et la première réponse le relance.

### 🔁 Les upkeep routines : l'entretien récurrent sous plafond

À côté des tâches déclenchées par un humain, Maku embarque désormais un catalogue de sept **upkeep routines** (la CRD `Routine`, gérée dans l'onglet `/routines`) pour l'entretien récurrent d'un dépôt : `dead-links`, `renovate-red`, `doc-drift`, `dead-code`, `flaky-tests`, `dup-unifier` et `kb-gaps` (qui transforme les lacunes de connaissance ouvertes par RunLore en entrées de base de connaissances).

Tout est pensé pour ne jamais noyer une équipe sous le bruit :

* **Sondes à zéro token** : avant de lancer un LLM, une sonde déterministe vérifie qu'il y a vraiment quelque chose à corriger.
* **Modes de livraison progressifs** : on commence en `propose` (une issue en lecture seule) ou `draft` (une PR en brouillon), avant de passer en `pr`.
* **Budget et disjoncteur dédiés** : les routines consomment un budget isolé (`upkeepDailyUSD`, 2 $/jour sur mon cluster) et disposent d'un *yield breaker* qui met la routine en pause si ses PR sont fermées sans être mergées.

Surtout, **une routine ne merge jamais seule** : si elle ouvre une PR, celle-ci passe par les mêmes merge policies que n'importe quelle autre tâche. Chez moi, `ai-native-ref` fait tourner `dead-links` en `draft` et `doc-drift` en `propose` chaque semaine, `runlore-kb` fait tourner `kb-gaps` en `pr`, et `headlamp-crossplane-trace` a déjà sa routine hebdomadaire `doc-drift`.

### 🎁 Quatre résultats possibles

Dernière pièce côté workflows : une tâche ne se termine pas forcément par une PR. Maku distingue quatre **outcomes** :

| Outcome | Comment le demander | Ce que vous obtenez |
|---|---|---|
| **`change`** (défaut) | `factory/ready` sur l'issue | Une PR |
| **`plan-first`** | Le label `plan-first` avant `factory/ready` | Un plan à valider, puis une PR |
| **`report`** | Le label `report` avant `factory/ready` | Des constats postés sur l'issue, aucune branche. `/factory fix` en fait ensuite une tâche `change` |
| **`review`** | Le label `factory/review` sur **votre** PR | Un verdict du reviewer, en lecture seule : ni push, ni merge |

Le dernier reste mon préféré côté développeur : pas besoin de confier son code à la factory pour profiter d'un second regard ([PR #515](https://github.com/Smana/ai-native-ref/pull/515)).

## 🚦 Merge policies : qui a le droit de merger ?

Passons à l'autre bout de la chaîne. La PR existe, la CI est verte, le reviewer a approuvé. Qui appuie sur le bouton ?

Par défaut, un mainteneur — et avec `approveToMerge: true` (mon réglage par défaut), il suffit d'**approuver le commit exact** que vous venez de relire pour que l'App *merger* s'occupe du merge dans la foulée. Une **merge policy** (la CRD `MergePolicy`) décrit quant à elle une famille de changements suffisamment bornée pour se passer d'approbation humaine. Maku en livre trois, actives en `shadow` sur chaque dépôt dès la première PR, sans une ligne de YAML :

| Policy | Ce qu'elle couvre | Sa borne |
|---|---|---|
| **`docs-links`** | Des cibles de liens dans du Markdown, rien d'autre, 20 lignes | La **forme du diff** : `links-only` |
| **`deps-patch`** | Les mises à jour *patch* de Renovate, après leur délai de maturité, 3 fichiers, 10 lignes, 2 par jour | La forme du diff : `semver-patch` |
| **`docs`** | De la prose dans des fichiers Markdown, 5 fichiers, 100 lignes, 2 par jour | Les fichiers autorisés, et l'approbation d'un reviewer |

```yaml
# Le catalogue livré par le chart agent-factory (extrait)
kind: MergePolicy
metadata: {name: docs-links}
spec:
  description: Link targets in Markdown, nothing else.
  diffShape: links-only
  modifyOnly: true
  maxModifiedLines: 20
  evidence: low
---
kind: MergePolicy
metadata: {name: docs}
spec:
  description: Prose in Markdown files, small changes.
  allowedFiles: ['^.+\.mdx?$']
  maxPatchFiles: 5
  maxModifiedLines: 100
  maxPerDay: 2
  evidence: standard
```

Chaque dépôt **lie** ensuite les policies qu'il veut ajuster : passer l'une en `live`, en désactiver une autre, resserrer des chemins. Et au-dessus de tout, des **guardrails** centraux qu'aucune policy ne peut dépasser : par défaut 10 fichiers, 300 lignes, 5 merges par jour, et interdiction de toucher à `.github/`, `AGENTS.md`, `CODEOWNERS` ou `.agents/skills/`. Un agent ne modifie jamais la règle qui le juge — ni ses propres *Run Skills* (les modifications sous `.agents/skills/` déclenchent d'ailleurs un scan de sécurité dédié et exigent systématiquement une validation humaine via `skill_path`).

### 🔍 Le gate, étape par étape

{{< img src="merge-policy-flow.png" alt="Le parcours d'une PR d'agent dans le merge gate : le socle fixe (CI verte, pas de secret, aucun fichier protégé), puis la recherche d'une policy qui tient sur le diff. Tout « non » envoie la PR à un mainteneur, avec la raison. Une policy en shadow consigne « would merge » sans rien merger ; une policy live merge via l'App merger, puis main est surveillée. Les décisions et ce qui suit les merges alimentent les preuves, qui servent à la promotion et au disjoncteur" width="1240" link="true" caption="Tout « non » mène à un humain, avec la raison. Seule une policy `live` qui tient merge seule." >}}
<br>

Deux points méritent qu'on s'y arrête.

**Le gate choisit la policy à partir du diff, pas d'un label.** Il évalue toutes les policies candidates et retient la plus stricte parmi celles qui **tiennent** (*hold*), c'est-à-dire dont toutes les conditions sont vraies sur ce commit. Si celle-ci est en pause ou a atteint son plafond, un humain merge : une policy plus permissive ne prend jamais le relais. Et depuis `v0.61.0`, une PR révisée après une demande de modification repasse proprement par le reviewer, la CI et le gate sur le nouveau commit (`#927`).

**Workflow et policy se rejoignent ici.** Une policy sans forme de diff vérifiable, comme `docs`, exige l'approbation d'un reviewer. Une tâche `quick`, sans reviewer, ne pourra donc jamais merger de la prose toute seule : le gate répond `reviewer_verdict_missing`. Moins de process en amont, c'est moins d'autonomie en aval.

### 📖 Lire une décision

Chaque décision est écrite sur la PR et consultable dans la page dédiée **Policies** (`/policies`) de l'interface Web de Maku (qui a désormais sa propre entrée dans la navigation principale aux côtés de *Rooms*, *Routines*, *Learning* et *System*, avec prévisualisation et *backtest* sur les PR passées). Voici les décisions d'`ai-native-ref`, où tout est encore en `shadow` :

{{< img src="merge-policy-recent-decisions.png" alt="La page Merge policies de Maku pour ai-native-ref : la liste des décisions récentes. La PR #480 apparaît deux fois : « Would merge » sous la policy docs, parce que le gate est en shadow, puis « Merged automatically » après l'approbation d'un mainteneur. D'autres PR ont attendu un mainteneur, avec la raison donnée policy par policy" width="1100" caption="Les décisions récentes d'un dépôt. La [PR #480](https://github.com/Smana/ai-native-ref/pull/480) est celle de la démo de l'article précédent." >}}
<br>

On y retrouve la PR de la démo : `docs` **aurait** mergé (*Would merge*), puis mon approbation a déclenché le merge. Et pour une PR refusée, la raison est donnée **policy par policy**.

Pour m'assurer que `docs-links` ne laisse passer que ce qu'elle prétend, je lui ai soumis quatre PR pièges :

| PR | Le diff | La décision |
|---|---|---|
| [#521](https://github.com/Smana/ai-native-ref/pull/521) | Un lien relatif corrigé | ✅ `docs-links · shadow_would_arm` |
| [#522](https://github.com/Smana/ai-native-ref/pull/522) | Un fichier `icons/manifest.json` | ❌ `no_policy_matched` |
| [#520](https://github.com/Smana/ai-native-ref/pull/520) | Un lien GitHub dont le **propriétaire** change | ❌ `docs-links: class_mismatch` |
| [#524](https://github.com/Smana/ai-native-ref/pull/524) | Une URL d'archive pointant vers une **autre** page | ❌ `no_policy_matched` |

La #520 est la plus intéressante : changer `github.com/Smana/...` en `github.com/quelquun-dautre/...`, c'est techniquement « corriger un lien ». C'est aussi un excellent moyen de rediriger vos lecteurs vers un dépôt malveillant. `links-only` l'a refusée.

En ligne de commande, `maku policy validate` et `maku repo lint` vérifient les fichiers localement avant de pousser, `maku policy list` résume les décisions d'un dépôt et `maku policy explain` détaille ce qu'une policy merge et ce qui bloque sa promotion. La même chronologie existe dans l'interface, ici pour une mise à jour de Renovate sur `cloud-native-ref` :

{{< img src="merge-policy-decision-timeline.png" alt="La chronologie d'une décision du merge gate pour la PR 2876 de cloud-native-ref sous la policy deps-patch : socle fixe passé, auteur adopté, conditions enregistrées (1 fichier sur 3, 2 lignes sur 10, forme du diff ok, délai de maturité ok), ni pause ni plafond, verdict shadow_would_arm" width="900" caption="Une décision, ligne par ligne : ce que le gate a lu, et où il se serait arrêté." >}}
<br>

### 🌗 De `shadow` à `live`

Une policy commence toujours en `shadow` : elle décide, l'écrit, et ne merge rien. Pour passer en `live`, trois conditions :

1. **Assez de décisions confirmées (*agreed*)** : 5 pour une policy dont la forme du diff se vérifie mécaniquement, 20 sinon. Une décision ne compte que si un mainteneur a mergé la PR **telle quelle**, au commit que le gate avait jugé.
2. **Aucun mauvais merge (*wrong call*)** : ni revert, ni correctif ultérieur, ni régression.
3. **Un exercice de rollback réussi** sur le dépôt.

Ce dernier point, je l'ai joué pour de vrai : `maku policy drill Smana/ai-native-ref#505` a ouvert la [PR de revert #584](https://github.com/Smana/ai-native-ref/pull/584) via l'App *merger*, étiquetée `factory/drill`. Je l'ai mergée, et la page des preuves est passée à `drill: passed` sans que le disjoncteur ne compte un incident. Petite leçon au passage : un drill sur un vrai changement retire vraiment ce changement de `main`. Il a fallu une seconde PR pour le remettre. 😅

Quand tout est réuni, le bouton **Promote to live** ouvre une PR qui change **une ligne** (`mode: shadow` → `mode: live`), avec les décomptes dans sa description. Un humain la relit et la merge. La factory ne se promeut jamais elle-même.

{{% notice note "Où j'en suis" %}}
Soyons honnêtes : même avec huit dépôts connectés sur `gcp-0`, **une seule policy est `live`** chez moi, `docs-links` sur `cloud-native-ref`, plafonnée à **un merge sans humain par jour**. Tout le reste est en `shadow`, avec `approveToMerge: true` pour que mon approbation suffise à déclencher le merge.
{{% /notice %}}

### 🔌 Après le merge : surveiller, annuler, disjoncter

Un merge sans humain n'est pas la fin de l'histoire :

* ⏱️ **`main` est surveillée** pendant 30 minutes. Un check rouge sur le commit de merge déclenche un revert automatique (qui peut lui-même se merger via `autoRevert: true`).
* ↩️ **Un mainteneur peut annuler** pendant 7 jours avec le label `factory/revert`.
* 👀 **Un moniteur** suit ensuite certaines policies plus longtemps : Flux applique-t-il toujours correctement ? Une PR ultérieure a-t-elle dû corriger les mêmes lignes ? [RunLore](https://github.com/Smana/runlore) confirme-t-il que l'alerte est résolue ?
* 🔌 **Un disjoncteur** (*breaker*) compte les incidents parmi les derniers merges de chaque policy. Chez moi, un seul revert ou correctif parmi les dix derniers suffit : la policy repasse sous approbation humaine, et seuls trois merges mûrs et validés par des mainteneurs (`recoverAfter: 3`) la réarment.

Et pour geler une PR précise, pas besoin d'outillage : le label `factory/hold` la rend à un humain avant toute évaluation.

### 🔗 Quand une policy impose son workflow dès le triage

Voici l'exception annoncée plus haut. Une règle d'alerte, c'est un petit diff avec un gros rayon d'impact. Ma policy `alert-rules` déclare donc :

```yaml
# ai-native-ref : tooling/base/agent-factory/resources/mergepolicy-alert-rules.yaml (extrait)
kind: MergePolicy
metadata: {name: alert-rules}
spec:
  requires: [plan]
  monitor: {verification: {within: 2h}, followUpWindow: 2h}
```

Au début, cette exigence n'était vérifiée qu'à l'ouverture de la PR, ce qui forçait à relancer un scoper *après coup*. Depuis `v0.61.0` (`#924`), **le triage tranche en amont** : dès que la classe prédite ou les chemins de l'issue (`## Files`) touchent `observability/`, Maku ajoute l'étape `plan` (ou `tests`) avant même de lancer l'implementer. Et si le diff déborde malgré tout sur une zone sensible non annoncée, Maku ne rembobine plus en arrière : il enregistre l'étape manquante (`required_stage_missing`) et passe la main à un mainteneur. Une exigence de policy **ajoute** des étapes, elle n'en retire jamais.

## 🤔 Mais au fait, c'est quoi un « succès » ?

Tout ce qui précède fonctionne. Et pourtant, en relisant ma page de preuves fin novembre, quelque chose me gênait. Elle affichait fièrement des « clean merges ». *Clean* selon qui ?

Reprenons ce que chaque étage **lit** réellement :

| Étage | Ce qu'il lit | Ce qu'il peut affirmer |
|---|---|---|
| Le gate | La CI, le verdict du reviewer, les fichiers, la taille, la forme du diff | Le changement est **dans le périmètre** de la policy |
| Le moniteur | La CI de `main`, l'état de Flux, les correctifs ultérieurs | **Rien de bruyant** ne s'est produit dans la fenêtre |
| Les preuves | Les PR qu'un mainteneur a mergées telles quelles, les reverts | Un humain était d'accord, et rien de bruyant n'a suivi |

**Aucun des trois ne lit ce que le changement veut dire.** La CI et le reviewer répondent à « peut-on merger ? ». Seule la suite répond à « avait-on raison ? ». Et la suite, le moniteur ne l'entend que si elle fait du bruit.

Un exemple qui m'a convaincu. Une alerte sonne trop souvent, un agent propose de relever son seuil. Le YAML est valide, la CI est verte, le reviewer n'y voit rien d'anormal. Après le merge, l'alerte cesse de sonner et RunLore rapporte « résolu ». Tous les voyants sont au vert… alors que l'alerte vient peut-être d'être **rendue muette**. Un timeout trop court, une limite mémoire trop basse qui provoquera un OOM dans dix jours, un paragraphe de runbook devenu faux : même combat. C'est du faux silencieux, et aucun gate ne sait prouver qu'un changement arbitraire est correct.

### 🧪 Les signaux de justesse : ce qui est déjà en place, et la suite

J'ai donc arrêté une règle simple : faire dire à chaque policy **ce qui a vérifié le sens du changement**, et ne plus jamais compter le silence comme une preuve.

Un **signal de justesse** (*correctness signal*) est une vérification indépendante de l'auteur, qui ne peut pas réussir sans avoir lu le changement. La liste est fermée, et dérivée directement des champs que la policy déclare déjà :

* une **forme de diff** déterminante (`links-only`, `semver-patch`, `semver-minor`) : chaque ligne modifiée n'a qu'un sens mécanique possible ;
* un **oracle** (`oracle`) : un détecteur externe a nommé le défaut, et le diff retire exactement celui-là ;
* un **contrat de test** (`requires: [plan, tests]`) : un test écrit *avant* le changement par le stage `tester`, à partir d'un plan approuvé, rouge avant et vert après, que l'implementer ne peut pas toucher.

Une CI verte, un reviewer qui approuve ou un Flux en bonne santé n'en font **pas** partie : ils disent que quelque chose fonctionne encore, pas que le changement est le bon.

**La première moitié est déjà livrée dans Maku.** Chaque décision qui tient enregistre désormais son signal (`signal=links-only:ok`, `signal=contract:ok`, ou `signal=none`). Les mots qui promettent trop ont disparu de `/policies`, de `maku policy explain`, des PR de promotion et des commentaires :

| Le mot | Ce qu'il veut dire | Ce qu'il ne veut **pas** dire |
|---|---|---|
| **holds** (tient) | Toutes les conditions du gate passent sur ce commit | Le changement est juste |
| **signal-checked** | Un signal de justesse a jugé le changement, et l'a validé | Prouvé correct |
| **unchecked** | Rien n'a vérifié le sens (notamment la prose) | Faux |
| **agreed** (au lieu de *clean*) | Un mainteneur a mergé la décision telle quelle | Il a lu chaque ligne |
| **quiet** (au lieu de *healthy*) | La fenêtre du moniteur s'est écoulée sans incident | Tout va bien |
| **wrong call** | Un merge reconnu mauvais, par n'importe quelle voie | Un exercice |

Et une phrase unique, construite par une seule fonction, résume partout ce que la policy garantit — et ce qu'elle ne garantit **pas**. Par exemple pour `docs-links` :

> **Merges without you when** an agent changes only link targets in Markdown, at most 20 lines, and `Check the documentation links 🔗` passes. **Meaning checked by** the `links-only` shape: every changed line is a link target on the same host. **Not checked:** what the new page says. **After the merge** Maku watches main for 30 minutes and opens a revert on red. **Undo:** `factory/revert` within 7 days.

{{% notice warning "Ce qui reste à l'état de design" %}}
Le vocabulaire, la dérivation du signal et cette phrase canonique sont en production. En revanche, les règles de blocage décrites dans le [design complet](https://github.com/Smana/maku/blob/main/docs/superpowers/specs/2026-11-26-merge-policy-correctness-signals-design.md) — empêcher une policy `unchecked` de passer en `live`, auditer 1 merge sur 5 pour la prose, le label `factory/wrong`, et le renvoi systématique vers un humain pour les objets sensibles (`NetworkPolicy`, RBAC, `Secret`, webhooks d'admission) — ne sont **pas encore appliquées par le gate**. Aucun écran ne les promet tant que le code n'y est pas.
{{% /notice %}}

## 🚀 De zéro à un vrai plugin Headlamp : déléguer l'exécution, garder le cap

Jusqu'ici, Maku n'avait tourné que sur des dépôts déjà existants — surtout les siens. Une question me démangeait : **est-ce qu'on peut partir d'un dépôt vide, définir clairement un vrai besoin opérationnel, et déléguer toute la réalisation à la factory pour obtenir un produit fini de qualité ?**

Spoiler : **oui, et c'est incroyablement grisant à vivre !** ✨

Le besoin était très concret. Sur mes clusters Crossplane v2, dès qu'une ressource composite (`XR`) refuse de passer `Ready`, je me retrouve à suivre `spec.crossplane.resourceRefs` et `metadata.ownerReferences` à la main pour dénicher la ressource managée qui coince. J'avais envie d'un vrai plugin open-source pour [Headlamp](https://headlamp.dev/) — [**`Smana/headlamp-crossplane-trace`**](https://github.com/Smana/headlamp-crossplane-trace) — capable de découvrir dynamiquement toutes les `CompositeResourceDefinition` (XRD) au runtime, de tracer l'arbre complet jusqu'aux feuilles, de signaler explicitement les objets manquants ou illisibles (RBAC) au lieu de les cacher, et de pointer la cause racine en un coup d'œil.

J'ai posé une règle stricte : **des mots uniquement (*words only*)**. J'ai créé un dépôt presque vide (un README d'un paragraphe), passé `maku repo add`, et je me suis interdit d'écrire la moindre ligne de code applicatif à la main. Mon travail s'est résumé à ce qui a le plus de valeur :

1. **Cadrer le besoin** (une spec claire, un plan découpé en tranches indépendantes, et trois fixtures JSON anonymisées sorties de mon cluster).
2. **Ouvrir les issues** et répondre dans les rooms quand un agent avait besoin d'un arbitrage.
3. **Relire les PR** et cliquer sur *Approve* pour laisser l'App *merger* les intégrer.

### Ce que la factory a livré

En quelques heures, en partant d'un dépôt vide jusqu'à la **`v0.1.3`** chargée en live dans Headlamp v0.45 sur `gcp-0` (où elle a découvert instantanément mes **22 ressources composites** `App`, `SQLInstance`, `GCPWorkloadIdentity` et `KVStore`) :

* 🎉 **21 PR mergées** par Maku, **zéro ligne de code applicatif écrite à la main**
* ✅ **276 tests qui passent** (`tsc`, `eslint --max-warnings 0`, `vitest`, `storybook-build`, plus le bundle `vite` prêt à charger `dist/main.js` + `dist/package.json`)
* 💸 **21,09 $** pour les 21 PR mergées (**28,68 $** au total en incluant 5 tentatives échouées ou découpées — soit **1,00 $ en moyenne par PR mergée** !)
* 🎨 Et pas un prototype bricolé : barre de recherche, filtres dynamiques par kind / namespace / statut, icône officielle CNCF Crossplane dans la barre latérale, intégration dans la Map native de Headlamp, et une page de trace avec **diagramme de topologie SVG embarqué** !

{{< img src="headlamp-trace-live.png" alt="La page de trace en direct dans Headlamp v0.45 sur GKE : diagramme de topologie SVG embarqué au-dessus de l'arbre dépliable des ressources Crossplane v2, mettant en avant la ressource en échec" width="1100" link="true" caption="Le plugin [`headlamp-crossplane-trace`](https://github.com/Smana/headlamp-crossplane-trace) (`v0.1.3`) en direct dans Headlamp v0.45 sur GKE : diagramme SVG embarqué, arbre complet et diagnostic immédiat." >}}
<br>

### Quand tous les rouages s'emboîtent

Ce qui m'a le plus enthousiasmé, ce n'est pas seulement le résultat final, c'est de voir **toute la mécanique décrite dans cet article tourner ensemble** sans accroc sur un vrai projet :

* **Sandbox checks dès la tranche 1** : avec `checks: {egress: [npm, node]}`, chaque implementer a exécuté `npm ci`, `tsc`, `eslint`, `vitest` et `storybook-build` dans sa propre sandbox avant même d'ouvrir sa PR. Sur la tranche 2 (`buildTrace`, pure TypeScript + 23 tests), l'implementer a fini en 11 minutes (0,51 $), le reviewer a approuvé en 3 minutes (0,18 $), la CI a verdi en 14 secondes, et l'App *merger* a mergé en **moins de 5 secondes** après mon approbation.
* **La factory apprend les conventions du dépôt** : avant d'attaquer l'UI, j'ai ouvert une issue `skill: generate` (`#8`). Maku a sondé la config Storybook, rédigé `.agents/skills/crossplane-v2-plugin-conventions/SKILL.md` (protégée par le gate `skill_path` jusqu'à ma validation), puis **chargé automatiquement cette skill** dans tous les runs suivants. En parallèle, un simple commentaire `/factory remember` sur une PR mergée a enregistré la leçon `L-1` (Crossplane v2 uniquement, `src/trace/` sans dépendance React, ne jamais masquer un objet manquant), rappelée sur chaque run.
* **Vérification visuelle en loopback** : avec `screenshots: {enabled: true}`, les runs UI ont compilé `storybook-static/`, l'ont servi sur `127.0.0.1`, pris de vraies captures Playwright et les ont jointes directement dans l'onglet **Evidence** de la room.

{{< img src="room-cycwe5qx-evidence.png" alt="La room cycwe5qx dans l'interface Web de Maku : la Run Skill crossplane-v2-plugin-conventions est chargée, et la capture d'écran Playwright prise en loopback s'affiche directement dans la section Evidence" width="1100" link="true" caption="La room d'une refonte UI : Run Skill chargée automatiquement et capture Storybook prise en loopback, directement relisible avant d'approuver." >}}
<br>

* **Parallélisme naturel et entretien Day-2** : la page Trace et la source Map de Headlamp ont tourné **en parallèle** dans deux rooms séparées et se sont mergées sans aucun conflit. Une fois la `v0.1.0` sortie, j'ai branché une routine hebdomadaire `doc-drift` et la merge policy `docs` en `shadow` — le dépôt est déjà autonome pour son entretien courant.

Bien sûr, tout n'a pas été un long fleuve tranquille, et c'était justement le but du dogfooding : l'expérience a révélé **10 vrais bugs et frictions** dans Maku (le garde-fou des 80 steps sans commit qui a tué un run UI juste avant son `git commit`, une erreur de crédit fournisseur masquée en dépassement de budget de tâche, ou le bootstrap Day-0 de `.github/workflows/ci.yaml` que les agents ne peuvent volontairement pas écrire). Tous sont documentés en transparence dans le [journal de friction](https://github.com/Smana/maku/blob/main/docs/superpowers/reports/headlamp-crossplane-trace-friction.md) et transformés en issues.

Mais le déclic est bien là : **quand le besoin est formulé avec précision et que les garde-fous sont en place, on atteint un vrai objectif produit en déléguant 100 % de l'exécution**, sans sacrifier ni les tests, ni la maintenabilité, ni le contrôle.

## 👩‍💻 Et côté développeur ?

Tout cela peut sembler être un sujet de *platform engineer*. Pourtant, c'est le développeur qui le vit au quotidien. Ce que j'en retiens, de ce côté-là du clavier :

| Je veux… | Je fais… |
|---|---|
| Un simple second regard sur ma PR | Le label `factory/review` |
| Comprendre un problème avant de décider | Le label `report`, puis éventuellement `/factory fix` |
| Valider l'approche avant le code | Le label `plan-first` |
| Plus d'encadrement sur une tâche délicate | Le label `workflow:careful` (ou `workflow:thorough`) |
| Compiler une spec locale en 1 à 5 PR chaînées | `/maku handoff` depuis mon coding agent (`handoff({issues})`) |
| Enseigner une convention au dépôt | `/factory remember <règle>` sur une PR, ou une issue `skill: generate` |
| Valider mes configs et policies en local | `maku repo lint` et `maku policy validate` |
| Savoir pourquoi ma PR attend | Lire l'encadré **NEXT** de la room, ou `maku policy explain` |
| Empêcher un merge | Le label `factory/hold` sur la PR |
| Annuler un merge de la factory | Le label `factory/revert`, dans les 7 jours |

Et surtout : **une PR qui attend dit toujours pourquoi**, avec la seule action qui vous revient. C'est sans doute ce qui compte le plus pour l'adoption. Un refus sans explication, et on contourne l'outil dès la deuxième fois.

## 💭 Dernières remarques

Quand j'ai commencé à travailler sur les workflows et les merge policies, je pensais que la difficulté serait d'écrire les bonnes règles. Elle est à deux endroits : **savoir ce que les chiffres ont le droit de dire** (vingt merges sans incident, ce n'est pas vingt merges corrects, c'est vingt merges dont personne ne s'est plaint), et **savoir formuler un besoin assez proprement** pour que des agents autonomes livrent du code dont on est fier.

Quelques limites à garder en tête :

* **L'échantillon de merges autonomes reste minuscule.** Une seule policy `live` (`docs-links` sur `cloud-native-ref`), un merge par jour, un seul mainteneur (moi). Les seuils de 5 et 20 décisions sont des choix raisonnables, pas des vérités statistiques.
* **Les règles de blocage des signaux de justesse restent à coder.** Le vocabulaire honnête et la dérivation du signal sont en place, mais l'audit continu de la prose, le label `factory/wrong` et le blocage automatique des objets sensibles attendent encore leur implémentation.
* **Le code applicatif reste sous validation humaine.** Même sur `headlamp-crossplane-trace`, où la factory a écrit 100 % du code, chaque PR a été relue et approuvée par un humain — et c'est très bien ainsi tant qu'un contrat de test strict ne l'encadre pas.
* **La qualité du résultat dépend toujours de la clarté du besoin.** Les 5 tentatives échouées sur Headlamp rappellent vite qu'une tranche trop large ou un critère flou coûte du temps et des tokens.

Si je devais résumer en une phrase : le workflow règle **l'effort**, la policy règle **la confiance**, et quand les deux sont bien calibrés, on peut enfin passer son temps à **concevoir et arbitrer** plutôt qu'à tout coder soi-même.

Dans le prochain article, on descendra d'un étage : le **harnais**, cette sandbox dans laquelle chaque agent s'exécute, et ce qui l'empêche d'en sortir. 🔒

## 🔖 Références

* [`maku`](https://github.com/Smana/maku) : [site et documentation](https://maku.build/) · [merge policies](https://maku.build/docs/use/automation/merge-policies/) · [upkeep routines](https://maku.build/docs/use/automation/upkeep-routines/) · [la factory : workflows, merge gate, moniteur](https://maku.build/docs/concepts/factory/) · [écrire une bonne tâche (Default Spec)](https://maku.build/docs/use/workflow/writing-a-good-task/)
* **Projet Headlamp *from scratch*** : [`Smana/headlamp-crossplane-trace`](https://github.com/Smana/headlamp-crossplane-trace) · [étude de cas *Built with Maku*](https://maku.build/docs/use/built-with-maku/) · [journal de friction complet](https://github.com/Smana/maku/blob/main/docs/superpowers/reports/headlamp-crossplane-trace-friction.md)
* [Design : les signaux de justesse des merge policies](https://github.com/Smana/maku/blob/main/docs/superpowers/specs/2026-11-26-merge-policy-correctness-signals-design.md)
* [`ai-native-ref`](https://github.com/Smana/ai-native-ref) : [Maku sur Cloud Native Ref](https://airef.ogenki.io/docs/maku-deployment/) · [état du déploiement](https://airef.ogenki.io/docs/status/) · [validations v0.59.0 (2 décembre 2026)](https://github.com/Smana/ai-native-ref/blob/main/docs/runbooks/agent-factory/results-aws-0-2026-12-02.md) · [compte rendu v0.54 (25–26 novembre 2026)](https://github.com/Smana/ai-native-ref/blob/main/docs/runbooks/agent-factory/results-gcp-0-2026-11-25.md)
