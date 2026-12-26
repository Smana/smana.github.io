+++
author = "Smaine Kahlouch"
title = "Self-hosted LLM stack : poser les fondations d'une plateforme open-weight évolutive"
date = "2026-05-13"
lastmod = "2026-12-26"
summary = "Une plateforme self-hosted pour héberger les modèles open-weight sur Kubernetes : `InferenceService` v0.10.0, poids en images OCI signées (`ImageVolume`), scale-to-zero via KEDA et `agentgateway`. Une fondation épurée et pensée pour évoluer."
featured = true
codeMaxLines = 30
usePageBundles = true
toc = true
series = ["Agentic AI"]
tags = ["ai", "kubernetes", "vllm", "self-hosted"]
thumbnail = "thumbnail.png"
+++

{{% notice info "Série Agentic AI — Partie 3" %}}
Cet article fait suite à [Agentic Coding : concepts et cas concrets](/fr/post/series/agentic_ai/ai-coding-agent/) (les fondamentaux des coding agents) et [Quelques mois avec Claude Code](/fr/post/series/agentic_ai/ai-coding-tips/) (tips et retours d'expérience au quotidien). **Ici, on prend du recul** : Que peut-on raisonnablement faire en self-hosted aujourd'hui ?
{{% /notice %}}

{{% notice info "Mise à jour — décembre 2026" %}}
Six mois après la publication initiale, la couche serving a été **entièrement repensée** dans [`ai-native-ref`](https://github.com/Smana/ai-native-ref) (PRs #784–#795) et [`crossplane-configuration`](https://github.com/Smana/crossplane-configuration) `v0.10.0` pour devenir beaucoup plus simple, plus sûre et moins chère :

1. **Poids des modèles** — adieu Amazon S3 Files (NFS / EFS CSI). Les poids sont désormais packagés en **images OCI `ImageVolume`** épinglées par digest et signées **cosign**, construites par GitHub Actions (`.github/workflows/model-weights.yaml`, `weights_image.py` + `oras`) et poussées vers ECR / Artifact Registry. Zéro egress Hugging Face au runtime, zéro driver CSI.
2. **`InferenceService` v0.10.0 + vrai scale-to-zero** — API `v1alpha1` allégée (`model.image` par digest uniquement, plus de chemin S3/PVC/téléchargement HF). KEDA arrête le modèle après 30 minutes d'inactivité et le réveille sur `agentgateway_requests_total` — **sans fallback hébergé** (HTTP `503` immédiat tant que le pod démarre, [ADR-0067](https://airef.ogenki.io/docs/decisions/0067-scale-to-zero-on-gateway-metric-without-fallback/)). Karpenter tourne sur Bottlerocket `aws-k8s-1.37-nvidia` (`WhenEmpty`, plafond à 1 GPU), et un outil jetable `model-lab/lab.sh` permet de tester un modèle pendant 2 heures.
3. **Consolidation de la gateway ([ADR-0066](https://airef.ogenki.io/docs/decisions/0066-one-gateway-technology-for-serving-and-agents/))** — Envoy AI Gateway, vLLM Semantic Router (Iris), le rate-limit server global et son Valkey sont retirés au profit du contrôleur **`agentgateway`** partagé (`agentgateway-system`). `ai-gateway` reste totalement isolé d'`agent-gateway` (Maku) : clés personnelles poussées dans OpenBao via `PushSecret`, limites locales séparées, network policies séparées, aucun classificateur sur le _hot path_.

Les sections ci-dessous reflètent cette architecture de décembre 2026 ; les captures de mai 2026 sont conservées et légendées en conséquence.
{{% /notice %}}

J'utilise désormais l'agentic coding de façon quotidienne, comme beaucoup d'entre nous. Je suis globalement satisfait de l'expérience avec Claude Code, mais je garde un œil attentif sur l'**écosystème open-weight**[^open-weight], qui est lui aussi en pleine effervescence : Qwen, Gemma, Mistral, GLM, DeepSeek — et sur la bataille que se mènent les différents acteurs du secteur.

[^open-weight]: Pour la définition précise — et la distinction avec *open-source* — voir [Open Weights, par l'Open Source Initiative](https://opensource.org/ai/open-weights).

Je me suis alors lancé un petit défi : **comment pourrions-nous héberger nos propres LLMs dans notre infrastructure ?** Souveraineté des données, choix du modèle, indépendance vis-à-vis d'un fournisseur, et surtout — la curiosité technique de voir ce qui est aujourd'hui *vraiment* faisable avec les outils modernes à notre disposition.

{{% notice note "Cet article est une démonstration" %}}
En mai 2026, la démo faisait tourner quatre modèles **7-8B paramètres** en continu sur des **GPU L4 24GB**. En décembre 2026, nous passons à **un seul modèle par défaut** — **Gemma 4 26B-A4B (NVFP4)** — sur un **L4 Spot** en **scale-to-zero**. L'expérience s'est nettement améliorée, mais sur des tâches agentiques complexes, un modèle tenant sur un seul L4 reste **en retrait** face à un modèle _frontier_.

Les modèles open-weight qui rivalisent vraiment (DeepSeek V4 Pro, Kimi K2.6) demandent toujours un matériel hors de portée à titre personnel.

Cet article a pour objectif de **poser les fondations** d'une alternative sobre et réaliste à faire évoluer à mesure que l'écosystème rattrape son retard.
{{% /notice %}}

## :dart: Objectifs

* Comprendre les **briques d'une stack LLM self-hosted** épurée sur Kubernetes
* Découvrir les choix retenus fin 2026 : **images OCI `ImageVolume` signées**, **`InferenceService` v0.10.0**, **scale-to-zero KEDA sans fallback**, gateway unique **`agentgateway`**
* Voir comment consommer cette plateforme depuis **OpenWebUI**, **Continue VSCode**, **OpenCode CLI** (et désormais Claude Code / Codex CLI)
* Évaluer honnêtement ce qui a été simplifié, ce qui a cassé en route (coucou S3 Files et Iris…), et ce que ça coûte vraiment

{{% notice tip "Les repos de référence" %}}
La couche IA vit désormais dans son propre dépôt [**`ai-native-ref`**](https://airef.ogenki.io) ([sources sur GitHub](https://github.com/Smana/ai-native-ref)), déployée par GitOps sur le socle [**`cloud-native-ref`**](https://cnref.ogenki.io) ([sources sur GitHub](https://github.com/Smana/cloud-native-ref)) — qui fonctionne sur AWS EKS et GCP GKE :

* **GitOps** — Flux, réconciliation continue (`OCIRepository/ai-native-ref`)
* **Platform engineering** — Crossplane (`InferenceService` `v0.10.0` dans [`crossplane-configuration`](https://github.com/Smana/crossplane-configuration))
* **Observabilité** — VictoriaMetrics, VictoriaLogs, Grafana
* **Sécurité & accès** — OpenBao, External Secrets (`PushSecret`), exposition privée via Tailscale

{{% /notice %}}

---

## :world_map: Vue d'ensemble de la stack

Voici l'architecture cible de **décembre 2026**, réduite à l'essentiel :

```text
  Hugging Face (révision figée)
            │
            ▼
  GitHub Actions (model-weights.yaml)
  weights_image.py + oras + cosign
            │
            ▼  (digest unique, signé keyless)
  ECR / Artifact Registry (xplane-models)
            │
            │ ImageVolume read-only (NVMe RAID0)
            ▼
  ┌──────────────────────────────────────────────────────────┐
  │ Cluster EKS / GKE (exposition privée Tailscale)          │
  │                                                          │
  │  OpenCode / OpenWebUI / promptfoo                        │
  │    (1 clé API par client, générée → OpenBao)             │
  │         │                                                │
  │         ▼                                                │
  │  ai-gateway (agentgateway, isolé de Maku)                │
  │    ├─ auth stricte avant routage (strip Authorization)   │
  │    ├─ /v1/chat/completions, /v1/completions              │
  │    ├─ /v1/messages, /v1/responses                        │
  │    └─ agentgateway_requests_total ──► KEDA ScaledObject  │
  │         │                              │                 │
  │         │ (503 immédiat si arrêté,     │ réveil + arrêt  │
  │         │  aucun fallback hébergé)     │ après 30m idle  │
  │         ▼                              ▼                 │
  │  vLLM Deployment (0 ou 1 pod sur gpu-l4 Spot, 1 GPU max) │
  │    └─ Karpenter Bottlerocket 1.37 (WhenEmpty)            │
  └──────────────────────────────────────────────────────────┘
```

La stack reste organisée en **trois couches**, du socle vers la porte d'entrée :

1. **Stockage** — les poids des modèles packagés en **images OCI signées** (`ImageVolume`), montées en lecture seule sur le NVMe local.
2. **Inférence** — un pod **vLLM** en **scale-to-zero** sur un GPU Spot L4 (`0` ou `1` réplica), piloté par KEDA et Karpenter.
3. **Accès** — **`ai-gateway`** basé sur **`agentgateway`**, partagé au niveau du contrôleur avec Maku mais strictement isolé à l'exécution.

À titre de comparaison, voici le schéma d'origine de **mai 2026** (avant la refonte — S3 Files, Envoy AI Gateway et Semantic Router Iris) :

{{< img src="architecture-vllm.png" width="1200" caption="Architecture initiale de mai 2026 (archivée) : S3 Files, 4 modèles always-warm, Envoy AI Gateway et vLLM Semantic Router (Iris). Remplacée en décembre 2026 par le flux ci-dessus." >}}

---

## :electric_plug: La pièce maîtresse : l'abstraction `InferenceService`

Si vous avez lu certains de [mes articles précédents](/fr/post/crossplane_composition_functions/), vous savez que j'apprécie particulièrement `Crossplane` pour exposer une **interface simple et adaptée**. `InferenceService` est packagée et versionnée dans [crossplane-configuration](https://github.com/Smana/crossplane-configuration) — passée en **`v0.10.0`** avec une API `v1alpha1` volontairement amincie ([référence complète](https://airef.ogenki.io/docs/reference/inference-service/)).

### Déclarer un nouveau modèle

Plus de `repository`, plus de `revision` Hugging Face, plus de `preload`, plus de `routing.tier`. Une claim minimale pointe uniquement vers un **digest OCI immuable** et active le scale-to-zero par défaut (`minReplicas: 0`, `idleSeconds: 1800`) :

```yaml
# Exemple issu de la référence v0.10.0 (apps/base/ai/llm/)
apiVersion: cloud.ogenki.io/v1alpha1
kind: InferenceService
metadata:
  name: xplane-example
  namespace: llm
spec:
  model:
    image: registry.example/xplane-models/example@sha256:0000000000000000000000000000000000000000000000000000000000000001
    contextWindow: 32768
    maxNumSeqs: 8
  gateway:
    enabled: true
```

Une claim complète ajoute au besoin `toolCallParser`, `reasoningParser`, `engineArgs` (filtrés par règles CEL), `cache.kvOffload`, `loraAdapters[]`, `gateway.canaries[]` ou `gateway.completions: true` (limité à une claim par gateway pour `/v1/completions`).

### Ce que la composition génère pour nous

Fini le Job de préchargement et la seconde `CiliumNetworkPolicy`. La composition `v0.10.0` reste strictement minimale :

* 🧠 **[vLLM](https://github.com/vllm-project/vllm) (`Deployment`)** — image `vllm/vllm-openai`, volumes d'images montés **en lecture seule** sur `/models/base` (et `/models/loras/<name>` si des adaptateurs LoRA sont déclarés). Le pod ne porte **aucun Secret**, **aucun token API**, tourne non-root avec rootfs en lecture seule, toutes les capabilities retirées, et Hugging Face forcé hors-ligne (`HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`).
* 🔌 **`Service`** — cible le port `8000` du pod vLLM.
* ⚡ **`ScaledObject` KEDA** — deux triggers : réveil sur **`agentgateway_requests_total`**, maintien en vie et scale-out sur **`vllm:num_requests_running + vllm:num_requests_waiting`**. *([détails en Couche 2](#autoscaling-avec-keda))*
* 🛡️ **Une seule `CiliumNetworkPolicy`** (default-deny) — ingress autorisé uniquement depuis les proxys `ai-gateway` et `vmagent` ; egress DNS uniquement. Zéro accès Internet depuis le pod de serving.
* 📊 **`VMServiceScrape` + `VMRule`** — métriques vLLM scrapées par VictoriaMetrics et alertes livrées avec le modèle, dont `InferenceServiceNotStarting` (déclenchée si un pod demandé n'est toujours pas disponible après 20 minutes). *([approche détaillée dans la série Observabilité](/fr/post/series/observability/metrics/))*
* 🚪 **`AgentgatewayModel`** — publié sur `Gateway/ai-gateway` quand `gateway.enabled: true` (plus `HTTPRoute` et `AgentgatewayBackend` si `gateway.completions: true`).

Autre détail opérationnel précieux : un modèle arrêté reste **`Ready`** côté Crossplane (pour ne pas passer Flux au rouge), tandis qu'une condition dédiée **`Serving`** indique l'état réel (`Stopped`, `Starting`, ou `Available`). Et pour forcer un modèle allumé ou éteint sans toucher à Git :

```bash
# Épingler on / off / automatique sur le ScaledObject KEDA
kubectl -n llm annotate scaledobject/<claim> autoscaling.keda.sh/paused-replicas=1
kubectl -n llm annotate --overwrite scaledobject/<claim> autoscaling.keda.sh/paused-replicas=0
kubectl -n llm annotate scaledobject/<claim> autoscaling.keda.sh/paused-replicas-
```

**Pour basculer d'un modèle à un autre**, on change une seule ligne — le digest dans `spec.model.image` (plus, si besoin, les parsers) :

```diff
# apps/base/ai/llm/example.yaml
spec:
  model:
-    image: registry.example/xplane-models/old-model@sha256:1111...
+    image: registry.example/xplane-models/gemma-4-26b@sha256:2222...
     contextWindow: 32768
     maxNumSeqs: 8
```

{{% notice tip "KCL v0.10.0 : des tests qui ont vraiment sauvé la mise" %}}
La composition est toujours écrite en [**KCL**](https://kcl-lang.io/) via [function-kcl](https://github.com/crossplane-contrib/function-kcl), testée en CI (`kcl test`) et validée par **7 règles CEL** côté API server (par exemple `minReplicas <= maxReplicas`, digests `@sha256:` obligatoires, somme des poids canaries ≤ 99, blocage des flags vLLM dangereux comme `--trust-remote-code`).

La revue de décembre a d'ailleurs mis au jour deux bugs très concrets dans l'ancienne version : **`0 or 1` s'évalue à `1` en KCL** (empêchant silencieusement `minReplicas: 0`), et `function-kcl` v0.13.3 supprimait un espace devant `--revision`, cassant le téléchargement. Les deux sont corrigés en `v0.10.0` — avec des tests de régression dédiés.
{{% /notice %}}

---

## :brain: Couche 1 — Les modèles et leur stockage

Deux décisions structurantes ici : **quels modèles open-weight valent le coup fin 2026 sur du matériel accessible**, et **comment acheminer leurs poids vers les GPU sans driver CSI ni accès Internet au runtime**.

### L'écosystème : de mai à décembre 2026

En **mai 2026**, sur **SWE-bench Verified**[^swebench], les références open-weight étaient **DeepSeek V4 Pro (Max)** (80,6 %) et **Kimi K2.6** (80,2 %), face à Claude Opus 4.7 (87,6 %) et GPT-5.5 (88,7 %). Mais faire tourner un modèle de 1T+ paramètres demandait 8 à 16× H100 (40 000 à 80 000 $/mois en 24/7, encore > 15 000 $/mois en spot/reserved) — totalement hors de portée à titre personnel. Sur un simple L4 24GB, on restait donc cantonné à des modèles 7-8B (`Qwen2.5-Coder-7B`, `Qwen3-8B`).

[^swebench]: Verified est aujourd'hui considéré comme partiellement contaminé : OpenAI a [cessé de le reporter](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) au profit de [SWE-bench Pro](https://labs.scale.com/leaderboard/swe_bench_pro_public), où Kimi K2.6 menait les open-weight à 58,6 % en mai 2026.

En **décembre 2026**, la donne a nettement bougé grâce aux **architectures MoE quantifiées en NVFP4/AWQ 4-bit** qui rentrent enfin dans les 24 GB VRAM d'un L4 :

* **Cible par défaut sur L4 Spot** : [`RedHatAI/gemma-4-26B-A4B-it-NVFP4`](https://huggingface.co/RedHatAI/gemma-4-26B-A4B-it-NVFP4) (Gemma 4 26B-A4B NVFP4) — beaucoup plus capable que les 7-8B de mai sur le coding et le tool-calling.
* **Autres candidats L4 évalués** : [`meta-models/Muse-Glimmer-1.5-30B-NVFP4`](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) et [`cyankiwi/Devstral-Small-2-24B-Instruct-2512-AWQ-4bit`](https://huggingface.co/cyankiwi/Devstral-Small-2-24B-Instruct-2512-AWQ-4bit).
* **Option H100 ponctuelle** : [`mistralai/NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) (Mistral 5 Nano, 95B total / 7B actifs) sur une instance H100 unique pour des sessions dédiées.

#### `model-lab` : tester un modèle en 2 heures, hors plateforme

Plutôt que d'alourdir le pipeline GitOps pour chaque essai, [`scripts/ops/k8s/model-lab/lab.sh`](https://github.com/Smana/ai-native-ref/blob/main/scripts/ops/k8s/model-lab/lab.sh) déploie un `Job` éphémère dans un namespace `model-lab` (PSS `restricted`, `activeDeadlineSeconds: 7200`, pas de gateway, pas de clé API). À la fin des 2 heures, le Job s'arrête et Karpenter libère le GPU :

```bash
# Démarrer un essai ponctuel (gemma | muse | devstral | nano) et s'y connecter
./scripts/ops/k8s/model-lab/lab.sh start gemma
kubectl -n model-lab port-forward job/gemma 8000:8000
# Arrêter immédiatement après le test
./scripts/ops/k8s/model-lab/lab.sh stop gemma
```

### Stockage des poids : des images OCI `ImageVolume` signées

**Amazon S3 Files** a vécu. Depuis décembre 2026, **la CI est le seul endroit qui parle à Hugging Face** :

```text
models/<name>.yaml (repo, révision 40 hex, licence, SHA-256 par fichier)
        │
        ▼
.github/workflows/model-weights.yaml (GitHub OIDC → AWS & GCP)
  1. scripts/models/weights_image.py streame chaque fichier en couche tar
     non compressée directement vers ECR (zéro écriture disque)
  2. oras cp copie le même digest vers Artifact Registry
  3. cosign sign (keyless) + cosign verify sur les deux registres
        │
        ▼
kubelet monte l'ImageVolume en lecture seule sur /models/base (NVMe RAID0)
```

Ce que ce design apporte concrètement :

* **Registres durables gérés par OpenTofu** — dans `cloud-native-ref` (`opentofu/aws/model-registry`), préfixe ECR privé `xplane-models/` en `eu-west-3` (règle de rétention : 5 dernières images par modèle) et dépôt Artifact Registry `xplane-models` en `europe-west4`. Les registres survivent aux reconstructions de clusters.
* **Catalogue auditable en Git** — un fichier `models/<name>.yaml` liste chaque fichier avec son SHA-256. [`weights_image.py`](https://github.com/Smana/ai-native-ref/blob/main/scripts/models/weights_image.py) applique une **allow-list stricte** (`.safetensors`, `.json`, `.jinja`, tokenizers, fichiers `license*`/`notice*`) et refuse `.py`, `.bin`, `.pt`, `.pkl` : aucun code ni pickle ne peut atteindre le pod.
* **Streaming pur** — un seul shard peut dépasser les 14 Go de disque d'un runner GitHub Actions standard (16,4 Go sur le modèle par défaut). Le script streame donc chaque couche tar **directement vers le registre via `oras blob push`**, avec timestamps/ownership figés pour un **digest reproductible**.
* **Multi-cloud à digest identique & signature keyless** — `oras cp` recopie vers Artifact Registry sans changer le digest, puis `cosign` signe et vérifie **dans chaque registre** (cosign v2 et v3 stockant les signatures différemment, une copie peut les perdre).
* **Zéro egress Hugging Face et zéro driver CSI** — les pods vLLM n'ont besoin ni de token HF, ni d'IAM supplémentaire, ni de PVC RWX.

> **État de l'admission** : la policy Kyverno `ImageValidatingPolicy` (vérifiant en _fail-closed_ la provenance et la signature keyless sur le namespace `llm`) est prête, mais bloquée par la montée de version vers **Kyverno 1.20.1** (1.20.0 ne sait pas lire les `ImageVolume`). En attendant, le digest `@sha256:` épinglé dans chaque claim fige le contenu.

{{% notice warning "Pourquoi nous avons retiré Amazon S3 Files (NFS / EFS CSI)" %}}
Sur le papier, S3 Files (GA en avril 2026) semblait idéal. En pratique, l'exploitation sur Kubernetes a accumulé quatre pièges pénibles :

1. **Deadlock `fcntl` sur `hf download`** — `huggingface_hub` prend un verrou `.gitignore.lock` qui se bloque sur NFS (un `echo hi` répond instantanément pendant que `ls /models` pend indéfiniment). Il a fallu forcer `--max-workers 1` + fichier marqueur.
2. **`root_directory` obligatoire sur l'Access Point** — sans sous-répertoire dédié, la racine appartient à `root:root` (`0755`) et kubelet échoue sur `subPath mkdir` pour l'UID `1001`. Et modifier `root_directory` recrée l'Access Point (`fsap-*`), forçant la recréation des PV/PVC (`volumeHandle` immuable).
3. **OOMKilled du DaemonSet `efs-csi-node`** — par défaut sans request/limit mémoire suffisante (souvent 256 Mi), il meurt sous les montages concurrents. Le montage noyau survit mais les nouveaux montages renvoient un trompeur `mount.nfs4: access denied`.
4. **Access Points orphelins invisibles à OpenTofu** — impossible de détruire le filesystem S3 Files tant qu'un AP hors-state y reste attaché, et il faut passer par l'API CloudControl pour les lister et les nettoyer à la main.

Passer aux images OCI `ImageVolume` a supprimé l'intégralité de cette classe de problèmes.
{{% /notice %}}

---

## :gear: Couche 2 — La couche d'inférence : vLLM en scale-to-zero

Une fois les poids disponibles en lecture seule dans un registre privé, il reste à les **servir efficacement** — et surtout à **ne payer le GPU que lorsqu'on s'en sert**.

### vLLM durci et à jour

[**vLLM**](https://github.com/vllm-project/vllm) reste notre moteur d'inférence (API OpenAI-compatible native, _continuous batching_, _paged attention_, _prefix caching_, parsers de tool-calling et de raisonnement). En décembre 2026, le passage à **`vllm/vllm-openai:v0.35.0`** fait passer le nombre d'advisories publiés correspondants de **73** (`v0.25.0`) à **4**.

{{% notice info "_Continuous batching_ et _paged attention_, en deux phrases" %}}
**Continuous batching** : au lieu d'attendre qu'un lot complet de requêtes soit plein, vLLM insère chaque nouvelle requête dans le batch GPU en cours — le GPU ne dort pas entre deux requêtes.

**Paged attention** : au lieu d'allouer un bloc contigu maximal pour le _KV cache_ de chaque séquence, vLLM le pagine à la demande comme un OS pagine la mémoire virtuelle — des requêtes courtes et longues cohabitent sans fragmentation VRAM.
{{% /notice %}}

Autre correction discrète mais majeure dans `v0.10.0` : l'option `cache.kvOffload` pointait auparavant vers `--cpu-offload-gb` (qui décharge les **poids** du modèle en RAM, pas le KV cache…). Elle passe désormais correctement `--kv-offloading-size` pour décharger le KV cache évincé en mémoire hôte.

Côté **quantification**, le **FP8** (divise la VRAM par 2 sur L4/L40S/H100) est désormais complété par **NVFP4 / AWQ 4-bit**, indispensables pour faire tenir un MoE 26B-A4B comme Gemma 4 avec une fenêtre de contexte confortable sur un seul L4 24GB. Et **`enablePrefixCaching: true`** reste crucial pour réutiliser le KV cache des préfixes partagés (autocomplete IDE et sessions agentiques répétant le même contexte).

### Autoscaling avec KEDA

En mai 2026, nous gardions `minReplicas: 1` parce qu'un `ScaledObject` branché uniquement sur les métriques vLLM entre en **deadlock** à zéro réplica : plus de pod → plus de série `vllm:*` → impossible de se réveiller. Quatre modèles `always-warm` consommaient donc 4 GPU L4 en permanence.

#### Réveiller sur `agentgateway_requests_total`, sans fallback hébergé

En décembre 2026 ([ADR-0067](https://airef.ogenki.io/docs/decisions/0067-scale-to-zero-on-gateway-metric-without-fallback/)), `scaling.minReplicas` vaut **`0`** par défaut et `scaling.idleSeconds` vaut **`1800`** (30 minutes). Le `ScaledObject` KEDA combine deux triggers :

1. **Trigger de réveil** — les requêtes sur les 2 dernières minutes via **`agentgateway_requests_total`**, filtrées sur le label `backend` du modèle. **Point subtil** : `agentgateway_gen_ai_server_request_duration` remplace le modèle par `_OTHER` quand le backend est arrêté — impossible de s'en servir pour savoir quel pod réveiller ! `agentgateway_requests_total`, lui, conserve le vrai label `backend` même en échec.
2. **Trigger de charge** — **`vllm:num_requests_running + vllm:num_requests_waiting`**, qui garde le pod éveillé pendant les générations longues et scale-out si `maxReplicas > 1`.

**Et pendant que le modèle est éteint ?** `ai-gateway` renvoie immédiatement un **HTTP `503`**, **sans retry interne et sans fallback hébergé**. Pourquoi ? Parce que rediriger silencieusement un prompt destiné au self-hosted vers une API tierce franchirait la frontière de confiance à l'insu de l'utilisateur (et masquerait la vraie demande GPU). `GET /v1/models` continue néanmoins de lister les modèles arrêtés puisqu'ils sont réveillables. Pour démarrer un modèle avant une session interactive, un helper dédié [`scripts/ops/wake-model.sh`](https://github.com/Smana/ai-native-ref/blob/main/scripts/ops/wake-model.sh) envoie une requête minimale et attend le HTTP `200` :

```bash
# Réveiller un modèle arrêté (timeout par défaut : 1200s)
MODEL_KEY="$OPENAI_API_KEY" ./scripts/ops/wake-model.sh \
  https://llm.priv.aws.ogenki.io/v1 xplane-gemma-4-26b
```

{{% notice note "Quelques cas limites assumés du réveil par métrique" %}}
* À la création d'une claim, un pod démarre brièvement avant que KEDA ne le redescende à zéro.
* Une rafale de ≥ 10 premières requêtes dans la même fenêtre de scrape de 30 s sur une gateway neuve peut rater la détection d'`increase()` — la requête suivante réveille le modèle.
* Si le store de métriques perd son historique, un modèle ayant moins de 10 requêtes au compteur peut démarrer une fois.
{{% /notice %}}

#### Karpenter : Bottlerocket 1.37 et plafond à 1 GPU

Sous KEDA, [**Karpenter**](https://karpenter.sh/) provisionne le nœud `gpu-l4` à la demande (`infrastructure/base/karpenter-nodepools-gpu/`) :

* **AMI Bottlerocket `aws-k8s-1.37-nvidia`** — alignée sur EKS 1.37 (auparavant restée sur 1.35), volume racine `gp3` **8Gi** chiffré, et stockage conteneur sur **NVMe RAID0** (instance store rapide, sans EBS additionnel).
* **Instances mono-GPU `g6` uniquement** (`instance-gpu-count: ["1"]`) — exclut les SKUs multi-GPU (`g6.12xlarge`, `g6.48xlarge`), en mode **`spot` prioritaire** (avec fallback `on-demand` surveillé par alerte).
* **Plafond strict** : `nvidia.com/gpu: "1"`.
* **`consolidationPolicy: WhenEmpty`** (`consolidateAfter: 30s`) — un nœud hébergeant un pod actif n'est jamais évincé pour cause de faible utilisation CPU/RAM ; il est rendu 30 s après la descente à zéro de vLLM.

{{% notice info "Combien de temps dure vraiment un cold-start L4 ?" %}}
Lors de notre session **`model-lab`**, nous avons mesuré le chemin **Hugging Face → NVMe** (et non le chemin `ImageVolume` signé, qui évite l'egress HF) sur un `g6.xlarge` Spot pour **Gemma 4 26B-A4B NVFP4** :

* **~8m27s** de bout en bout à partir de zéro nœud GPU
* dont **82 s** de téléchargement HF, **40 s** de chargement en VRAM et **49 s** de compilation CUDA/vLLM
* **~55 tok/s** en génération pour **0,14 $/h** en Spot

C'est précisément ce coût temporel qui justifie `idleSeconds: 1800` (on ne coupe pas entre deux cafés) et `wake-model.sh` avant de démarrer une session de code.
{{% /notice %}}

---

## :twisted_rightwards_arrows: Couche 3 — La couche d'accès : consolidation sur `agentgateway`

En mai 2026, la plateforme faisait cohabiter **deux stacks de gateway** : **Envoy AI Gateway + Agent Router + vLLM Semantic Router (Iris) + Valkey** pour `ai-gateway`, et **`agentgateway`** pour Maku (`agent-gateway`). En décembre 2026 ([ADR-0066](https://airef.ogenki.io/docs/decisions/0066-one-gateway-technology-for-serving-and-agents/)), **tout passe sur `agentgateway`** — tout en gardant une isolation complète à l'exécution.

### Pourquoi nous avons retiré Envoy AI Gateway et Iris

Ce n'est pas de la mode technologique, mais quatre constats factuels issus de la revue de décembre :

1. **Double surface de patch** — **16 advisories publiés** par plage de versions entre Envoy Gateway `1.9.2` (10) et Agent Router `1.2.0` (6). Maintenir deux contrôleurs et deux jeux de CRDs n'avait plus de sens.
2. **Un point de panne unique devant *tout* le trafic** — le pod unique du Semantic Router (Iris) était traversé par chaque requête `ai-gateway` (y compris vers les modèles hébergés !), **sans bypass en cas de panne**.
3. **Prompts non authentifiés exposés** — le filtre `ext_proc` d'Iris était inséré à l'index `0` par `EnvoyPatchPolicy`, donc **avant** la vérification de clé API. Contrairement à ce que disait la doc de l'époque, des prompts non authentifiés pouvaient atteindre le classificateur.
4. **Complexité injustifiée** — maintenir un classificateur mmBERT sur CPU devant **1 modèle self-hosted + 1 modèle hébergé** n'apportait rien. Si demain plusieurs modèles locaux nécessitent à nouveau du routage automatique, `agentgateway` supporte ce chemin.

### Un contrôleur partagé, deux gateways strictement isolées

Le contrôleur et les CRDs vivent dans un umbrella partagé **`agentgateway-system`**. En revanche, `ai-gateway` (`infrastructure/base/ai-gateway/`) et `agent-gateway` (Maku) ne partagent **aucun Secret, aucune policy, aucun rate limit et aucun chemin réseau** :

* **Compatibilité multi-protocoles** — sur le même hostname privé Tailscale, `ai-gateway` sert **OpenAI `/v1/chat/completions`**, **`/v1/completions`**, **Anthropic `/v1/messages`** et **`/v1/responses`** (traduits pour vLLM).
* **Auth stricte avant routage** — `apiKeyAuthentication: { mode: Strict }` rejette tout appel sans clé valide en `401` avant le choix du modèle et **retire le header `Authorization`** avant de contacter le backend.
* **Confidentialité des logs** — `accessLog` et `metrics` n'enregistrent que `client` et `requested_model`. Jamais le prompt, jamais la complétion, jamais le body.
* **Clés personnelles via OpenBao (`PushSecret`)** — un fichier sous `infrastructure/base/ai-gateway/clients/` par personne ou outil (`smana`, `openwebui`, `promptfoo`). Un `ExternalSecret` (`refreshPolicy: CreatedOnce` + générateur `Password` 48 caractères) crée la clé avec le label `ai-gateway.ogenki.io/api-key: "true"`, puis un **`PushSecret`** la réplique dans OpenBao sous `platform/ai-gateway/clients/` (via un rôle OpenBao dédié à ce seul préfixe). **Révoquer un client = supprimer son fichier YAML.**
* **Limites horaires locales (sans Valkey)** — `3 000 000` tokens/heure sur les modèles self-hosted, `1 000 000` tokens/heure sur `tier-frontier`, en mémoire par réplica proxy (2 réplicas). C'est une protection contre les emballements, pas un plafond mensuel strict — le budget quotidien sur le trafic hébergé est désormais surveillé par l'alerte **`HostedModelSpendHigh`**.

```yaml
# Extrait de infrastructure/base/ai-gateway/policy.yaml
apiVersion: agentgateway.dev/v1alpha1
kind: AgentgatewayPolicy
metadata:
  name: clients
  namespace: ai-gateway
spec:
  targetRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: ai-gateway
  traffic:
    apiKeyAuthentication:
      mode: Strict
      secretSelector:
        matchLabels:
          ai-gateway.ogenki.io/api-key: "true"
    rateLimit:
      conditional:
        - condition: llm.requestModel == "tier-frontier"
          policy:
            local:
              - key: apiKey.client
                tokens: 1000000
                unit: Hours
        - policy:
            local:
              - key: apiKey.client
                tokens: 3000000
                unit: Hours
```

> `agentgateway.dev/v1alpha1` reste encore en alpha : les deux gates CI (`assert-ai-gateway.py` et son équivalent Maku) vérifient les invariants à chaque PR — notamment que chaque Secret de clé porte bien `metadata.client`, sinon tous les clients tomberaient dans le même bucket de rate limit.

---

## :computer: Les clients

Les deux screencasts ci-dessous datent de la démo initiale de mai 2026, mais illustrent bien l'usage au quotidien — chat web et agent CLI :

<div style="display:flex;gap:16px;flex-wrap:wrap;margin:1.5em 0;align-items:flex-start;">
  <figure style="flex:1 1 0;min-width:280px;margin:0;text-align:center;">
    <video class="screencast-2x" style="width:100%;border-radius:6px;" autoplay muted loop playsinline preload="metadata">
      <source src="openwebui-screencast.mp4" type="video/mp4">
      Votre navigateur ne supporte pas la lecture vidéo.
    </video>
    <figcaption style="font-size:0.9em;color:#666;margin-top:6px;"><em>OpenWebUI — chat web (démo mai 2026)</em></figcaption>
  </figure>
  <figure style="flex:1 1 0;min-width:280px;margin:0;text-align:center;">
    <video class="screencast-2x" style="width:100%;border-radius:6px;" autoplay muted loop playsinline preload="metadata">
      <source src="opencode-screencast.mp4" type="video/mp4">
      Votre navigateur ne supporte pas la lecture vidéo.
    </video>
    <figcaption style="font-size:0.9em;color:#666;margin-top:6px;"><em>OpenCode — agent CLI (démo mai 2026)</em></figcaption>
  </figure>
</div>

<script>document.querySelectorAll('video.screencast-2x').forEach(v => { v.playbackRate = 2.0; });</script>

* **[OpenWebUI](https://openwebui.com/)** — durci en décembre 2026 : **inscriptions publiques fermées** (`ENABLE_LOGIN_FORM: "false"`, `ENABLE_SIGNUP: "false"`), **nouveaux comptes en `pending`** (`DEFAULT_USER_ROLE: "pending"`), authentification uniquement via **Zitadel OIDC SSO**, et sa propre clé API `ai-gateway` (plus de clé partagée avec les développeurs). L'entrée virtuelle `MoM` a disparu avec Iris : on sélectionne directement le modèle voulu (`xplane-gemma-4-26b` ou `tier-frontier`).
* **[Continue](https://continue.dev/)** — autocomplete FIM sur `/v1/completions` et chat/édits sur `/v1/chat/completions`, à configurer avec sa clé personnelle.
* **[OpenCode](https://opencode.ai/), Claude Code & Codex CLI** — OpenCode reste mon agent CLI OSS favori (shim `AGENTS.md` ↔ `CLAUDE.md`, skills, MCPs, sous-agents). Et grâce à **`agentgateway`**, `ai-gateway` expose désormais aussi `/v1/messages` (Anthropic) et `/v1/responses` (Codex) sur le même endpoint privé. Un petit dépôt de démo ([`examples/serving/demo/`](https://github.com/Smana/ai-native-ref/tree/main/examples/serving/demo)) fournit des tâches de coding reproductibles pour comparer les candidats.

---

## :bar_chart: Supervision et évaluation continue

La stack d'observabilité existante (VictoriaMetrics, VictoriaLogs, Grafana) reste identique, mais les métriques gateway, les panneaux GPU et les alertes ont été mis à jour pour le scale-to-zero.

### Santé de la plateforme — métriques `vLLM` et suivi GPU 14 jours

[`vLLM` expose nativement](https://docs.vllm.ai/en/stable/usage/metrics/) un endpoint Prometheus complet (`model_name`) :

* **Charge** : `vllm:num_requests_running`, `vllm:num_requests_waiting`, `vllm:kv_cache_usage_perc`
* **Performance** : `vllm:time_to_first_token_seconds`, `vllm:inter_token_latency_seconds`, `vllm:e2e_request_latency_seconds`
* **Throughput & cache** : `vllm:prompt_tokens_total`, `vllm:generation_tokens_total`, `vllm:prefix_cache_hits_total`

Le dashboard Grafana `LLM Platform — Self-hosted vLLM Fleet` (`apps/base/ai/llm/grafana-dashboard.yaml`) inclut désormais trois panneaux dédiés au scale-to-zero et au FinOps GPU :

* **`Time spent starting (last hour)`** — mesure le temps passé en démarrage (`spec.replicas > available`)
* **`GPU hours (14 days)`** — heures GPU réellement allouées sur 14 jours glissants (`kube_node_status_allocatable{resource="nvidia_com_gpu"}`)
* **`GPU cost (14 days, estimate)`** — estimation financière sur la même fenêtre

{{< img src="grafana-dashboard-llm.png" alt="Dashboard Grafana — vue d'ensemble de la fleet LLM (mai 2026)" width="1200" caption="Capture de mai 2026 (4 modèles always-warm au repos). Les panneaux actuels ajoutent le temps de démarrage et le suivi GPU/coût sur 14 jours." >}}

### Usage, coûts et alertes — métriques `agentgateway_*`

Au-dessus de vLLM, le dashboard `LLM Gateway — AI Gateway GenAI Telemetry` (`apps/base/ai/llm/grafana-dashboard-gateway.yaml`) s'appuie sur les métriques **`agentgateway_*`**, enrichies des attributs `client`, `requested_model`, `gen_ai_request_model` et `backend` :

| Métrique | Mesure |
|---|---|
| `agentgateway_requests_total` | Compteur par modèle, backend et code HTTP (source du réveil KEDA ; exclut `503` du taux d'erreur) |
| `agentgateway_gen_ai_client_token_usage_sum` | Tokens consommés par modèle, type (`input`/`output`) et `client` |
| `agentgateway_gen_ai_server_request_duration_bucket` | Latence end-to-end côté gateway |
| `agentgateway_gen_ai_server_time_to_first_token_bucket` | TTFT p95 côté gateway |
| `agentgateway_gen_ai_server_time_per_output_token_bucket` | Latence inter-token p95 (comparaison base vs canary) |
| `agentgateway_gen_ai_client_cost_usd_total` | Coût estimé du trafic hébergé par client |

Côté alertes (`VMRule`), cinq signaux clés remplacent ou complètent les SLO classiques ([voir l'article observability/alerting](/fr/post/series/observability/alerts/)) :

* **`HostedModelSpendHigh`** — déclenchée si les modèles hébergés via `ai-gateway` dépassent **34 $ sur 24h** (remplace le cap quotidien global Valkey).
* **`LLMGpuNodeOnDemand`** — AWS uniquement : alerte si le nœud `gpu-l4` tourne en **on-demand depuis plus d'une heure** (~9× le prix Spot).
* **`InferenceServiceNotStarting`** — livrée par la composition : un pod demandé n'est toujours pas disponible après **20 minutes** (indispensable puisqu'une claim arrêtée reste `Ready`).
* **`LLMPlatformFleetAbortRateHigh`** — taux d'aborts vLLM > 5 % sur 10 minutes.
* **`PromptfooRegression`** — taux de réussite < 85 % sur une catégorie de la dernière suite Promptfoo.

### Évaluation qualitative avec `Promptfoo` (à la demande)

[**Promptfoo**](https://www.promptfoo.dev/) (`tooling/base/promptfoo/`) évalue désormais une **suite d'acceptation coding** ciblant `xplane-gemma-4-26b` sur cinq catégories : **`tool_call`**, **`tool_loop`**, **`structured`**, **`edit`** et **`long_input`**. Les résultats sont poussés vers VictoriaMetrics (`promptfoo_test_pass_rate{category="..."}`).

Changement pragmatique avec le scale-to-zero : le **`CronJob` est désormais en `suspend: true`**. Un run nocturne aurait réveillé un GPU L4 toutes les nuits pour rien. On le lance **à la main**, après `wake-model.sh`, à chaque changement de modèle ou de version vLLM.

---

## :thought_balloon: Dernières remarques

### Ce que six mois d'itération m'ont appris

En mai 2026, j'avais bâti une belle vitrine technique… avec quatre GPU allumés 24/7, deux stacks de gateway, un classificateur en amont de l'auth, et un stockage NFS fragile. Sur le papier, c'était impressionnant ; dans la vraie vie, c'était trop lourd à opérer pour une plateforme de référence.

La refonte de décembre 2026 est un vrai pas en avant parce qu'elle a **retiré des briques** au lieu d'en ajouter : plus de S3 Files, plus d'EFS CSI, plus de Job de préchargement, plus d'Envoy AI Gateway, plus d'Iris, plus de Valkey côté serving, et zéro GPU payé quand personne ne travaille.

### Ce qui reste honnêtement vrai

* **Le cold-start existe** — ~8m27s mesurés sur `model-lab` (chemin HF → NVMe). C'est le prix du scale-to-zero strict sans fallback hébergé. Il faut l'assumer côté UX (`wake-model.sh`, `idleSeconds: 1800`) ou garder un modèle épinglé à `1` pendant les horaires de bureau.
* **L'écart avec le frontier se resserre, mais le coût reste roi** — Gemma 4 26B-A4B NVFP4 sur L4 Spot (0,14 $/h) rend enfin la démo agréable à utiliser, et Mistral 5 Nano montre la voie sur H100. Pourtant, à mon échelle d'usage personnel, je continue d'utiliser Claude au quotidien pour le rapport qualité/prix.
* **La souveraineté change tout** — pour une organisation réglementée dont les prompts ne peuvent pas quitter le cluster, ce pattern (poids signés en registre privé, `HF_HUB_OFFLINE=1`, auth stricte, zéro fallback hébergé) est immédiatement exploitable.

### Et après ?

Les prochaines étapes documentées dans [`ai-native-ref`](https://airef.ogenki.io) sont claires : valider la suite complète sur **GKE (`gcp-0`)** après AWS, activer la policy Kyverno `ImageValidatingPolicy` dès la mise à jour vers **Kyverno 1.20.1**, et continuer de comparer les nouveaux modèles quantifiés dès qu'un candidat L4 ou H100 sort. Grâce au duo **`models/<name>.yaml` + digest dans `InferenceService`**, tester la prochaine génération prend quelques lignes — et ne casse plus rien à côté.

**Ironie de l'histoire** : cette refonte de décembre, comme la stack de mai, a été conçue et implémentée avec l'aide de **Claude Code** 🙃.

---

## :bookmark: Références

### Dépôts & documentation
- [`ai-native-ref`](https://airef.ogenki.io) — Documentation de la plateforme IA · [sources sur GitHub](https://github.com/Smana/ai-native-ref)
- [`cloud-native-ref`](https://cnref.ogenki.io) — Plateforme socle (EKS, GKE, OpenTofu, Flux, observabilité) · [sources sur GitHub](https://github.com/Smana/cloud-native-ref)
- [`crossplane-configuration`](https://github.com/Smana/crossplane-configuration) — Compositions Crossplane (`InferenceService` `v0.10.0`)
- [Référence `InferenceService` v0.10.0](https://airef.ogenki.io/docs/reference/inference-service/) — API, validations CEL, conditions et pinning KEDA
- [ADR-0066 — Une seule technologie de gateway pour le serving et les agents](https://airef.ogenki.io/docs/decisions/0066-one-gateway-technology-for-serving-and-agents/)
- [ADR-0067 — Scale-to-zero sur métrique gateway sans fallback hébergé](https://airef.ogenki.io/docs/decisions/0067-scale-to-zero-on-gateway-metric-without-fallback/)
- [Workflow `model-weights.yaml`](https://github.com/Smana/ai-native-ref/blob/main/.github/workflows/model-weights.yaml) & [`weights_image.py`](https://github.com/Smana/ai-native-ref/blob/main/scripts/models/weights_image.py)
- [`model-lab/lab.sh`](https://github.com/Smana/ai-native-ref/blob/main/scripts/ops/k8s/model-lab/lab.sh), [`wake-model.sh`](https://github.com/Smana/ai-native-ref/blob/main/scripts/ops/wake-model.sh) & [`examples/serving/demo/`](https://github.com/Smana/ai-native-ref/tree/main/examples/serving/demo)

### Composants techniques
- [vLLM](https://github.com/vllm-project/vllm) — Moteur d'inférence LLM (`v0.35.0`)
- [agentgateway](https://github.com/agentgateway/agentgateway) — Gateway unique pour `ai-gateway` et Maku
- [ORAS](https://oras.land/) & [Sigstore Cosign](https://docs.sigstore.dev/) — Packaging et signature keyless OCI
- [KEDA](https://keda.sh/) & [Karpenter](https://karpenter.sh/) — Scale-to-zero et provisionnement GPU
- [Promptfoo](https://www.promptfoo.dev/) — Suite d'évaluation coding à la demande
- [Continue](https://continue.dev/), [OpenCode](https://opencode.ai/) & [OpenWebUI](https://openwebui.com/) — Clients open-source

### Modèles open-weight cités (décembre 2026)
- [RedHatAI/gemma-4-26B-A4B-it-NVFP4](https://huggingface.co/RedHatAI/gemma-4-26B-A4B-it-NVFP4) — Cible par défaut sur L4 Spot
- [meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) — Candidat L4
- [cyankiwi/Devstral-Small-2-24B-Instruct-2512-AWQ-4bit](https://huggingface.co/cyankiwi/Devstral-Small-2-24B-Instruct-2512-AWQ-4bit) — Candidat L4
- [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) — Mistral 5 Nano (option H100)

### Références historiques (mai 2026)
- [Qwen2.5-Coder-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct) & [Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B)
- [DeepSeek V4 / V4-Pro](https://api-docs.deepseek.com/) & [vLLM-Omni](https://github.com/vllm-project/vllm-omni)
- [Amazon S3 Files (retiré)](https://aws.amazon.com/blogs/aws/launching-s3-files-making-s3-buckets-accessible-as-file-systems/), [Envoy AI Gateway (retiré)](https://github.com/envoyproxy/ai-gateway) & [vLLM Semantic Router / Iris (retiré)](https://github.com/vllm-project/semantic-router)

### Articles précédents de la série
- [Agentic Coding : concepts et cas concrets](/fr/post/series/agentic_ai/ai-coding-agent/) — Partie 1
- [Quelques mois avec Claude Code : tips et workflows](/fr/post/series/agentic_ai/ai-coding-tips/) — Partie 2
