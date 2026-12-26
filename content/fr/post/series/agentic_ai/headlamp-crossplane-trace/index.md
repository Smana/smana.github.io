+++
author = "Smaine Kahlouch"
title = "`Headlamp` : un plugin Crossplane bâti de zéro par des agents"
date = "2026-12-26"
summary = "Un dépôt vide, un vrai besoin opérationnel et une règle : des mots uniquement. Comment l'Agent Factory a livré un plugin Headlamp complet, sans une ligne de code applicatif écrite à la main."
featured = false
draft = true
codeMaxLines = 30
usePageBundles = true
toc = true
series = ["Agentic AI"]
tags = ["ai", "kubernetes", "platform-engineering"]
+++

{{% notice info "Brouillon" %}}
Section extraite de l'article [Workflows et merge policies](/fr/post/series/agentic_ai/agent-factory-3-workflows-merge-policies/), à compléter pour en faire un article à part entière. L'expérience s'est déroulée du 9 au 11 décembre 2026, puis lors d'un second cycle, avec Maku v0.61.1 sur `gcp-0`.
{{% /notice %}}

Jusqu'ici, Maku n'avait tourné que sur des dépôts déjà existants — surtout les siens. Une question me démangeait : **est-ce qu'on peut partir d'un dépôt vide, définir clairement un vrai besoin opérationnel, et déléguer toute la réalisation à la factory pour obtenir un produit fini de qualité ?**

Spoiler : **oui, et c'est incroyablement grisant à vivre !** ✨

Le besoin était très concret. Sur mes clusters Crossplane v2, dès qu'une ressource composite (`XR`) refuse de passer `Ready`, je me retrouve à suivre `spec.crossplane.resourceRefs` et `metadata.ownerReferences` à la main pour dénicher la ressource managée qui coince. J'avais envie d'un vrai plugin open-source pour [Headlamp](https://headlamp.dev/) — [**`Smana/headlamp-crossplane-trace`**](https://github.com/Smana/headlamp-crossplane-trace) — capable de découvrir dynamiquement toutes les `CompositeResourceDefinition` (XRD) au runtime, de tracer l'arbre complet jusqu'aux feuilles, de signaler explicitement les objets manquants ou illisibles (RBAC) au lieu de les cacher, et de pointer la cause racine en un coup d'œil.

J'ai posé une règle stricte : **des mots uniquement (*words only*)**. J'ai créé un dépôt presque vide (un README d'un paragraphe), passé `maku repo add`, et je me suis interdit d'écrire la moindre ligne de code applicatif à la main. Mon travail s'est résumé à ce qui a le plus de valeur :

1. **Cadrer le besoin** (une spec claire, un plan découpé en tranches indépendantes, et trois fixtures JSON anonymisées sorties de mon cluster).
2. **Ouvrir les issues** et répondre dans les rooms quand un agent avait besoin d'un arbitrage.
3. **Relire les PR** et cliquer sur *Approve* pour laisser l'App *merger* les intégrer.

## Ce que la factory a livré

En deux cycles complets — du dépôt vide à la `v0.1.3`, puis jusqu'à la **`v0.2.1`** chargée en live dans Headlamp v0.45 sur `gcp-0` (où elle a découvert instantanément mes **22 ressources composites** `App`, `SQLInstance`, `GCPWorkloadIdentity` et `KVStore`) :

* 🎉 **41 PR mergées** par Maku (21 pour `v0.1.3` + 20 pour `v0.2.1`), **zéro ligne de code applicatif écrite à la main**
* ✅ **582 tests qui passent** (`headlamp-plugin tsc`, `eslint --max-warnings 0`, `headlamp-plugin test`, `storybook-build`, plus le package officiel `@kinvolk/headlamp-plugin` 0.14 / React 18 prêt à installer)
* 💸 **60,12 $** pour les 41 PR mergées (**94,28 $** au total en incluant les tentatives échouées ou découpées — soit **1,47 $ en moyenne par PR mergée** !)
* 🎨 Et pas un prototype bricolé : mode sombre natif sur le thème MUI de Headlamp, barre de recherche et filtres synchronisés dans l'URL, modèle de statut à 9 états, bouton **Copy CLI** (`crossplane resource trace`), icône officielle CNCF Crossplane, vraie source Map Headlamp (`KubeObject`), et page de trace avec **diagramme de topologie SVG embarqué** !

{{< img src="headlamp-trace-live.png" alt="La page de trace v0.2.1 en direct dans Headlamp v0.45 sur GKE pour App/image-gallery : 29 nœuds, 28 arêtes, bouton Copy CLI, bandeau Ready et diagramme de topologie SVG embarqué" width="1100" link="true" caption="Le plugin [`headlamp-crossplane-trace`](https://github.com/Smana/headlamp-crossplane-trace) (`v0.2.1`) en direct dans Headlamp v0.45 sur GKE : diagramme SVG embarqué (29 nœuds / 28 arêtes), bouton Copy CLI et diagnostic immédiat." >}}
<br>

## Quand tous les rouages s'emboîtent

Ce qui m'a le plus enthousiasmé, ce n'est pas seulement le résultat final, c'est de voir **toute la mécanique de la factory tourner ensemble** sans accroc sur un vrai projet :

* **Sandbox checks dès la tranche 1** : avec `checks: {egress: [npm, node]}`, chaque implementer a exécuté `npm ci`, `tsc`, `eslint`, `vitest` et `storybook-build` dans sa propre sandbox avant même d'ouvrir sa PR. Sur la tranche 2 (`buildTrace`, pure TypeScript + 23 tests), l'implementer a fini en 11 minutes (0,51 $), le reviewer a approuvé en 3 minutes (0,18 $), la CI a verdi en 14 secondes, et l'App *merger* a mergé en **moins de 5 secondes** après mon approbation.
* **La factory apprend les conventions du dépôt** : avant d'attaquer l'UI, j'ai ouvert une issue `skill: generate` (`#8`). Maku a sondé la config Storybook, rédigé `.agents/skills/crossplane-v2-plugin-conventions/SKILL.md` (protégée par le gate `skill_path` jusqu'à ma validation), puis **chargé automatiquement cette skill** dans tous les runs suivants. En parallèle, un simple commentaire `/factory remember` sur une PR mergée a enregistré la leçon `L-1` (Crossplane v2 uniquement, `src/trace/` sans dépendance React, ne jamais masquer un objet manquant), rappelée sur chaque run.
* **Vérification visuelle en loopback** : avec `screenshots: {enabled: true}`, les runs UI ont compilé `storybook-static/`, l'ont servi sur `127.0.0.1`, pris de vraies captures Playwright et les ont jointes directement dans l'onglet **Evidence** de la room.

{{< img src="room-cycwe5qx-evidence.png" alt="La room cycwe5qx dans l'interface Web de Maku : la Run Skill crossplane-v2-plugin-conventions est chargée, et la capture d'écran Playwright prise en loopback s'affiche directement dans la section Evidence" width="1100" link="true" caption="La room d'une refonte UI : Run Skill chargée automatiquement et capture Storybook prise en loopback, directement relisible avant d'approuver." >}}
<br>

* **Parallélisme naturel et entretien Day-2** : la page Trace et la source Map de Headlamp ont tourné **en parallèle** dans deux rooms séparées et se sont mergées sans aucun conflit. Une fois la `v0.1.0` sortie, j'ai branché une routine hebdomadaire `doc-drift` et la merge policy `docs` en `shadow` — le dépôt est déjà autonome pour son entretien courant.

Bien sûr, tout n'a pas été un long fleuve tranquille, et c'était justement le but du dogfooding : l'expérience a révélé **10 vrais bugs et frictions** dans Maku (le garde-fou des 80 steps sans commit qui a tué un run UI juste avant son `git commit`, une erreur de crédit fournisseur masquée en dépassement de budget de tâche, ou le bootstrap Day-0 de `.github/workflows/ci.yaml` que les agents ne peuvent volontairement pas écrire). Tous sont documentés en transparence dans le [journal de friction](https://github.com/Smana/maku/blob/main/docs/superpowers/reports/headlamp-crossplane-trace-friction.md) et transformés en issues.

Mais le déclic est bien là : **quand le besoin est formulé avec précision et que les garde-fous sont en place, on atteint un vrai objectif produit en déléguant 100 % de l'exécution**, sans sacrifier ni les tests, ni la maintenabilité, ni le contrôle.

## 🔖 Références

* [`Smana/headlamp-crossplane-trace`](https://github.com/Smana/headlamp-crossplane-trace) · [étude de cas *Built with Maku*](https://maku.build/docs/use/built-with-maku/) · [journal de friction complet](https://github.com/Smana/maku/blob/main/docs/superpowers/reports/headlamp-crossplane-trace-friction.md)
