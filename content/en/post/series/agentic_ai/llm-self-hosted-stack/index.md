+++
author = "Smaine Kahlouch"
title = "Self-hosted LLM stack: a solid foundation for an open-weight platform built to evolve"
date = "2026-05-13"
lastmod = "2026-12-26"
summary = "A self-hosted platform to run open-weight models on Kubernetes: slim `InferenceService` v0.10.0, signed OCI `ImageVolume` weights, KEDA scale-to-zero, and `agentgateway`. A lean foundation designed to evolve."
featured = true
codeMaxLines = 30
usePageBundles = true
toc = true
series = ["Agentic AI"]
tags = ["ai", "kubernetes", "vllm", "self-hosted"]
thumbnail = "thumbnail.png"
+++

{{% notice info "Agentic AI Series — Part 3" %}}
This article follows [Agentic Coding: concepts and hands-on use cases](/post/series/agentic_ai/ai-coding-agent/) (the fundamentals of coding agents) and [A few months with Claude Code](/post/series/agentic_ai/ai-coding-tips/) (daily tips and lessons learned). **Here, we take a step back**: what can we reasonably do self-hosted today?
{{% /notice %}}

{{% notice info "Update — December 2026" %}}
Six months after the original post, the serving layer was **redesigned from the ground up** across [`ai-native-ref`](https://github.com/Smana/ai-native-ref) (PRs #784–#795) and [`crossplane-configuration`](https://github.com/Smana/crossplane-configuration) `v0.10.0` to be dramatically simpler, safer, and cheaper to keep around:

1. **Model weights** — Amazon S3 Files (NFS / EFS CSI) is gone. Weights now ship as digest-pinned, **cosign-signed OCI `ImageVolume`** artifacts in private ECR / Artifact Registry, built by GitHub Actions (`.github/workflows/model-weights.yaml`, `weights_image.py` + `oras`). Zero runtime Hugging Face egress, zero CSI driver.
2. **`InferenceService` v0.10.0 + true scale-to-zero** — slim `v1alpha1` API (digest-only `model.image`, no S3/PVC/HF download path). KEDA stops the model after 30 minutes idle and wakes it on `agentgateway_requests_total` with **no hosted fallback** (immediate HTTP `503` while cold, [ADR-0067](https://airef.ogenki.io/docs/decisions/0067-scale-to-zero-on-gateway-metric-without-fallback/)). Karpenter runs Bottlerocket `aws-k8s-1.37-nvidia` (`WhenEmpty`, 1-GPU cap), and a throwaway `model-lab/lab.sh` script handles 2-hour one-off trials.
3. **Gateway consolidation ([ADR-0066](https://airef.ogenki.io/docs/decisions/0066-one-gateway-technology-for-serving-and-agents/))** — Envoy AI Gateway, vLLM Semantic Router (Iris), the global rate-limit server, and its Valkey are retired in favor of the shared **`agentgateway`** controller (`agentgateway-system`). `ai-gateway` stays strictly isolated from Maku's `agent-gateway`: per-client keys pushed to OpenBao via `PushSecret`, separate local limits, separate network policies, and no classifier in the hot path.

The sections below reflect this December 2026 architecture; the original May 2026 captures are kept and captioned for context.
{{% /notice %}}

I now use agentic coding daily, like many of us. I'm happy with my Claude Code setup overall, but I keep a close eye on the **open-weight ecosystem**[^open-weight], which keeps moving fast: Qwen, Gemma, Mistral, GLM, DeepSeek — and the fierce race between labs.

[^open-weight]: For the precise definition — and the distinction from *open-source* — see [Open Weights, by the Open Source Initiative](https://opensource.org/ai/open-weights).

So I set myself a challenge: **how could we host our own LLMs inside our own infrastructure?** Data sovereignty, model choice, vendor independence, and above all the curiosity to see what's *actually* practical today with modern Kubernetes tooling.

{{% notice note "This article is a demonstration" %}}
In May 2026, the demo kept four **7-8B parameter** models warm around the clock on **L4 24GB GPUs**. In December 2026, we run **one default model** — **Gemma 4 26B-A4B (NVFP4)** — on a **spot L4** with **scale-to-zero**. The quality jump is real, though on complex agentic tasks a single-L4 model still trails _frontier_ models.

The open-weight models that truly go toe-to-toe (DeepSeek V4 Pro, Kimi K2.6) still require hardware well beyond personal reach.

This article aims to **lay down lean, realistic foundations** you can keep alive without burning money while the ecosystem keeps catching up.
{{% /notice %}}

## :dart: Goals

* Understand the **building blocks of a lean self-hosted LLM stack** on Kubernetes
* Walk through the December 2026 choices: **signed OCI `ImageVolume` weights**, **`InferenceService` v0.10.0**, **KEDA scale-to-zero with no fallback**, and a single gateway stack on **`agentgateway`**
* See how clients connect: **OpenWebUI**, **Continue VSCode**, **OpenCode CLI** (plus Claude Code and Codex CLI)
* Honestly look at what we simplified, what broke along the way (looking at you, S3 Files and Iris…), and what it really costs

{{% notice tip "The reference repos" %}}
The AI layer now lives in its own repository, [**`ai-native-ref`**](https://airef.ogenki.io) ([source on GitHub](https://github.com/Smana/ai-native-ref)), deployed via GitOps onto [**`cloud-native-ref`**](https://cnref.ogenki.io) ([source on GitHub](https://github.com/Smana/cloud-native-ref)) — running on both AWS EKS and GCP GKE:

* **GitOps** — Flux, continuous reconciliation (`OCIRepository/ai-native-ref`)
* **Platform engineering** — Crossplane (`InferenceService` `v0.10.0` in [`crossplane-configuration`](https://github.com/Smana/crossplane-configuration))
* **Observability** — VictoriaMetrics, VictoriaLogs, Grafana
* **Security & access** — OpenBao, External Secrets (`PushSecret`), private exposure via Tailscale

{{% /notice %}}

---

## :world_map: Stack overview

Here is the **December 2026** architecture, stripped down to what earns its keep:

```text
  Hugging Face (pinned commit)
            │
            ▼
  GitHub Actions (model-weights.yaml)
  weights_image.py + oras + cosign
            │
            ▼  (single digest, keyless signed)
  ECR / Artifact Registry (xplane-models)
            │
            │ read-only ImageVolume (NVMe RAID0)
            ▼
  ┌──────────────────────────────────────────────────────────┐
  │ EKS / GKE cluster (private Tailscale access)             │
  │                                                          │
  │  OpenCode / OpenWebUI / promptfoo                        │
  │    (1 API key per client, generated → OpenBao)           │
  │         │                                                │
  │         ▼                                                │
  │  ai-gateway (agentgateway, isolated from Maku)           │
  │    ├─ strict auth before routing (strips Authorization)  │
  │    ├─ /v1/chat/completions, /v1/completions              │
  │    ├─ /v1/messages, /v1/responses                        │
  │    └─ agentgateway_requests_total ──► KEDA ScaledObject  │
  │         │                              │                 │
  │         │ (immediate 503 when stopped, │ wake + stop     │
  │         │  no hosted fallback)         │ after 30m idle  │
  │         ▼                              ▼                 │
  │  vLLM Deployment (0 or 1 pod on gpu-l4 Spot, 1 GPU cap)  │
  │    └─ Karpenter Bottlerocket 1.37 (WhenEmpty)            │
  └──────────────────────────────────────────────────────────┘
```

The stack still breaks into **three layers**, from the foundation up to the front door:

1. **Storage** — model weights packaged as **signed OCI images** (`ImageVolume`), mounted read-only on local NVMe.
2. **Inference** — one **vLLM** pod scaling to zero on a spot L4 GPU (`0` or `1` replica), driven by KEDA and Karpenter.
3. **Access** — **`ai-gateway`** running on **`agentgateway`**, sharing only the controller with Maku while staying completely isolated at runtime.

For comparison, here is the original **May 2026** diagram (before the redesign — S3 Files, Envoy AI Gateway, and Semantic Router Iris):

{{< img src="architecture-vllm.png" width="1200" caption="Original May 2026 architecture (archived): S3 Files, 4 always-warm models, Envoy AI Gateway, and vLLM Semantic Router (Iris). Replaced in December 2026 by the layout above." >}}

---

## :electric_plug: The centerpiece: the `InferenceService` abstraction

If you've read [my previous Crossplane posts](/post/crossplane_composition_functions/), you know how much I value giving users a **small, purpose-built interface**. `InferenceService` lives in [crossplane-configuration](https://github.com/Smana/crossplane-configuration) and moved to **`v0.10.0`** with a much slimmer `v1alpha1` API ([full reference](https://airef.ogenki.io/docs/reference/inference-service/)).

### Declaring a new model

No more `repository`, no more Hugging Face `revision`, no `preload`, no `routing.tier`. A minimal claim names an **immutable OCI digest** and defaults to scale-to-zero (`minReplicas: 0`, `idleSeconds: 1800`):

```yaml
# From the v0.10.0 reference (apps/base/ai/llm/)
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

When you need more control, the claim still supports `toolCallParser`, `reasoningParser`, CEL-guarded `engineArgs`, `cache.kvOffload`, `loraAdapters[]`, `gateway.canaries[]`, and `gateway.completions: true` (one claim per gateway for `/v1/completions`).

### What the composition generates for us

The preload Job and second `CiliumNetworkPolicy` are gone. The `v0.10.0` composition renders only what the serving pod needs:

* 🧠 **[vLLM](https://github.com/vllm-project/vllm) (`Deployment`)** — runs `vllm/vllm-openai` with **read-only image volumes** mounted at `/models/base` (and `/models/loras/<name>` for any LoRA adapters). The pod carries **no Secret**, **no API token**, runs non-root with a read-only root filesystem, drops all capabilities, and forces Hugging Face offline (`HF_HUB_OFFLINE=1`, `TRANSFORMERS_OFFLINE=1`).
* 🔌 **`Service`** — targets port `8000`.
* ⚡ **KEDA `ScaledObject`** — two triggers: wake on **`agentgateway_requests_total`**, keep warm and scale out on **`vllm:num_requests_running + vllm:num_requests_waiting`**. *([details in Layer 2](#autoscaling-with-keda))*
* 🛡️ **One `CiliumNetworkPolicy`** (default-deny) — ingress only from `ai-gateway` proxies and `vmagent`; egress DNS only. Zero internet access from the serving pod.
* 📊 **`VMServiceScrape` + `VMRule`** — scrapes vLLM metrics into VictoriaMetrics and ships per-model alerts, including `InferenceServiceNotStarting` (fires if a requested pod is still unavailable after 20 minutes). *([observability approach](/post/series/observability/metrics/))*
* 🚪 **`AgentgatewayModel`** — attaches to `Gateway/ai-gateway` when `gateway.enabled: true` (plus `HTTPRoute` and `AgentgatewayBackend` when `gateway.completions: true`).

One great operational touch: a stopped model stays **`Ready`** in Crossplane (so Flux health checks stay green), while a dedicated **`Serving`** condition reports `Stopped`, `Starting`, or `Available`. Need to pin a model on or off without touching Git?

```bash
# Pin on / off / back to automatic on the KEDA ScaledObject
kubectl -n llm annotate scaledobject/<claim> autoscaling.keda.sh/paused-replicas=1
kubectl -n llm annotate --overwrite scaledobject/<claim> autoscaling.keda.sh/paused-replicas=0
kubectl -n llm annotate scaledobject/<claim> autoscaling.keda.sh/paused-replicas-
```

**Swapping models** is now a one-line digest change in `spec.model.image` (plus parser flags if the model family changes):

```diff
# apps/base/ai/llm/example.yaml
spec:
  model:
-    image: registry.example/xplane-models/old-model@sha256:1111...
+    image: registry.example/xplane-models/gemma-4-26b@sha256:2222...
     contextWindow: 32768
     maxNumSeqs: 8
```

{{% notice tip "KCL v0.10.0: tests that caught real bugs" %}}
The composition is written in [**KCL**](https://kcl-lang.io/) via [function-kcl](https://github.com/crossplane-contrib/function-kcl), unit-tested in CI (`kcl test`), and guarded by **7 CEL validation rules** at the API server (such as `minReplicas <= maxReplicas`, mandatory `@sha256:` digests, canary weights summing to ≤ 99, and blocking unsafe vLLM flags like `--trust-remote-code`).

Our December review actually uncovered two nasty bugs in the old composition: **`0 or 1` evaluates to `1` in KCL** (silently turning `minReplicas: 0` into `1`), and `function-kcl` v0.13.3 dropped a space before `--revision`, breaking downloads. Both are fixed in `v0.10.0` with regression tests.
{{% /notice %}}

---

## :brain: Layer 1 — Models and their storage

Two decisions shape the foundation: **which open-weight models are actually worth running on affordable GPUs in late 2026**, and **how to deliver their weights without a CSI driver or runtime internet access**.

### The ecosystem: May to December 2026

In **May 2026**, **DeepSeek V4 Pro (Max)** (80.6%) and **Kimi K2.6** (80.2%) led open-weight scores on **SWE-bench Verified**[^swebench], chasing Claude Opus 4.7 (87.6%) and GPT-5.5 (88.7%). Running those 1T+ parameter giants still required 8–16× H100 ($40k–$80k/month 24/7, or >$15k/month spot/reserved), so a personal L4 24GB setup was stuck with 7-8B models (`Qwen2.5-Coder-7B`, `Qwen3-8B`).

[^swebench]: Verified is now widely treated as partially contaminated: OpenAI [stopped reporting it](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/) in favor of [SWE-bench Pro](https://labs.scale.com/leaderboard/swe_bench_pro_public), where Kimi K2.6 led open-weight models at 58.6% in May 2026.

By **December 2026**, **quantized MoE models (NVFP4 / AWQ 4-bit)** changed what fits inside a single 24 GB L4:

* **Default L4 Spot target**: [`RedHatAI/gemma-4-26B-A4B-it-NVFP4`](https://huggingface.co/RedHatAI/gemma-4-26B-A4B-it-NVFP4) (Gemma 4 26B-A4B NVFP4) — a night-and-day step up from May's 7-8B models on coding and tool calling.
* **Other L4 candidates tested**: [`meta-models/Muse-Glimmer-1.5-30B-NVFP4`](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) and [`cyankiwi/Devstral-Small-2-24B-Instruct-2512-AWQ-4bit`](https://huggingface.co/cyankiwi/Devstral-Small-2-24B-Instruct-2512-AWQ-4bit).
* **Optional H100 session**: [`mistralai/NemoChonk-Nano-95B-A7B-Preview`](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) (Mistral 5 Nano, 95B total / 7B active) on a single H100 for one-off evaluations.

#### `model-lab`: quick 2-hour trials outside the platform

Rather than pushing GitOps PRs just to audition a new release, [`scripts/ops/k8s/model-lab/lab.sh`](https://github.com/Smana/ai-native-ref/blob/main/scripts/ops/k8s/model-lab/lab.sh) spins up a throwaway `Job` in a `model-lab` namespace (PSS `restricted`, `activeDeadlineSeconds: 7200`, no gateway, no API key). After two hours it terminates and Karpenter reclaims the GPU:

```bash
# Launch a 2-hour trial (gemma | muse | devstral | nano) and port-forward
./scripts/ops/k8s/model-lab/lab.sh start gemma
kubectl -n model-lab port-forward job/gemma 8000:8000
# Stop it early when done
./scripts/ops/k8s/model-lab/lab.sh stop gemma
```

### Weight storage: signed OCI `ImageVolume` artifacts

**Amazon S3 Files** is retired. As of December 2026, **CI is the only place that ever talks to Hugging Face**:

```text
models/<name>.yaml (repo, 40-char commit, licence, SHA-256 per file)
        │
        ▼
.github/workflows/model-weights.yaml (GitHub OIDC → AWS & GCP)
  1. scripts/models/weights_image.py streams each file as an uncompressed
     tar layer straight into ECR (zero local disk usage)
  2. oras cp copies the exact same digest to Artifact Registry
  3. cosign sign (keyless) + cosign verify in both registries
        │
        ▼
kubelet mounts the read-only ImageVolume at /models/base (NVMe RAID0)
```

What this buys us:

* **Durable registries owned by OpenTofu** — in `cloud-native-ref` (`opentofu/aws/model-registry`), private ECR prefix `xplane-models/` in `eu-west-3` (keeps the last 5 images per model) and Artifact Registry `xplane-models` in `europe-west4`. Registries outlive cluster rebuilds.
* **Auditable Git catalogue** — each `models/<name>.yaml` pins every file with its SHA-256 hash. [`weights_image.py`](https://github.com/Smana/ai-native-ref/blob/main/scripts/models/weights_image.py) enforces a **strict allow-list** (`.safetensors`, `.json`, `.jinja`, tokenizers, `license*`/`notice*`) and rejects `.py`, `.bin`, `.pt`, and `.pkl` — no executable model code or pickle can reach the pod.
* **Zero-disk streaming** — a single shard can exceed the 14 GB disk on standard GitHub Actions runners (the default model includes a 16.4 GB file). Each layer is streamed **directly into the registry via `oras blob push`**, with fixed timestamps and ownership for a **reproducible digest**.
* **Same digest on both clouds, keyless signed** — `oras cp` mirrors to Artifact Registry preserving the digest, then `cosign` signs and verifies **in each registry** (cosign v2 and v3 store signatures differently, so a copy can drop them).
* **No HF egress, no CSI driver** — serving pods need no Hugging Face token, no extra IAM identity, and no RWX PVC.

> **Admission status**: a fail-closed Kyverno `ImageValidatingPolicy` enforcing registry prefix and keyless workflow signature on namespace `llm` is ready, but gated on upgrading from Kyverno 1.20.0 (which cannot read `ImageVolume` fields) to **Kyverno 1.20.1**. Until then, the `@sha256:` digest in each claim pins the content.

{{% notice warning "Why we retired Amazon S3 Files (NFS / EFS CSI)" %}}
On paper, S3 Files (GA April 2026) looked like a clean fit. In practice, running it on Kubernetes surfaced four painful failure modes:

1. **`hf download` fcntl deadlocks** — `huggingface_hub` grabs a `.gitignore.lock` that hangs on NFS (`echo hi` returns instantly while `ls /models` blocks forever). The workaround required `--max-workers 1` plus a marker file.
2. **Access Point `root_directory` required** — without a dedicated sub-tree, `/` stays owned by `root:root` (`0755`) and kubelet fails `subPath mkdir` for UID `1001`. Changing `root_directory` replaces the `fsap-*` resource, forcing every PV/PVC consumer to be recreated (`volumeHandle` is immutable).
3. **`efs-csi-node` OOMKills disguised as permission errors** — with undersized default limits (often 256 Mi), the node plugin OOMs under concurrent mounts. The kernel mount stays alive, but every *new* mount fails with a misleading `mount.nfs4: access denied`.
4. **Orphan access points invisible to OpenTofu** — S3 Files blocks `tofu destroy` while any out-of-state AP remains attached, requiring manual cleanup through the CloudControl API.

Moving to OCI `ImageVolume` wiped out this entire class of operational bugs.
{{% /notice %}}

---

## :gear: Layer 2 — Inference: vLLM with true scale-to-zero

With weights delivered read-only from a private registry, the inference layer focuses on two things: **staying current** and **paying for GPUs only when someone actually sends a request**.

### Hardened, up-to-date vLLM

[**vLLM**](https://github.com/vllm-project/vllm) remains our engine (OpenAI-compatible API, _continuous batching_, _paged attention_, _prefix caching_, tool-call and reasoning parsers). Upgrading to **`vllm/vllm-openai:v0.35.0`** drops matching published advisories from **73** (`v0.25.0`) down to **4**.

{{% notice info "_Continuous batching_ and _paged attention_, in two sentences" %}}
**Continuous batching**: instead of waiting for a full batch, vLLM slots each arriving request into the running GPU batch — the GPU stays busy between requests.

**Paged attention**: instead of reserving one contiguous worst-case block per request for the _KV cache_, vLLM pages it on demand like virtual memory — short and long prompts share VRAM without fragmentation.
{{% /notice %}}

`v0.10.0` also fixes a subtle bug in `cache.kvOffload`: it previously mapped to `--cpu-offload-gb` (which offloads **model weights** to host RAM, not KV cache). It now passes `--kv-offloading-size` to spill evicted KV cache to host memory.

On the **quantization** side, **FP8** (halving VRAM on L4/L40S/H100) is joined by **NVFP4 / AWQ 4-bit**, making a 26B-A4B MoE like Gemma 4 fit with generous context on a single L4 24GB. **`enablePrefixCaching: true`** remains essential so repeated prompt prefixes (IDE autocomplete, agentic loops) hit cache instead of recomputing.

### Autoscaling with KEDA

In May 2026, we kept `minReplicas: 1` because a `ScaledObject` driven only by vLLM metrics deadlocks at zero: no pod means no `vllm:*` series, so nothing can wake it. Four always-warm models quietly burned four L4 GPUs 24/7.

#### Waking on `agentgateway_requests_total`, with no hosted fallback

In December 2026 ([ADR-0067](https://airef.ogenki.io/docs/decisions/0067-scale-to-zero-on-gateway-metric-without-fallback/)), `scaling.minReplicas` defaults to **`0`** and `scaling.idleSeconds` to **`1800`** (30 minutes). Each claim's `ScaledObject` pairs two triggers:

1. **Wake trigger** — requests in the last 2 minutes on **`agentgateway_requests_total`**, matched by the model's `backend` label. **Important detail**: `agentgateway_gen_ai_server_request_duration` collapses failed requests to `_OTHER`, so it cannot tell KEDA which model to wake. `agentgateway_requests_total` preserves the real `backend` label even on failure.
2. **Busy trigger** — **`vllm:num_requests_running + vllm:num_requests_waiting`**, keeping the pod up during long generations and scaling out when `maxReplicas > 1`.

**What happens while the model is stopped?** `ai-gateway` returns **HTTP `503` immediately** — no internal retry and **no silent hosted fallback**. Sending a prompt meant for a self-hosted model to a third-party API would quietly break the trust boundary and hide real GPU demand. `GET /v1/models` still lists stopped models because they can be woken. Before an interactive session, [`scripts/ops/wake-model.sh`](https://github.com/Smana/ai-native-ref/blob/main/scripts/ops/wake-model.sh) sends a tiny ping and waits for HTTP `200`:

```bash
# Wake a stopped model (default timeout: 1200s)
MODEL_KEY="$OPENAI_API_KEY" ./scripts/ops/wake-model.sh \
  https://llm.priv.aws.ogenki.io/v1 xplane-gemma-4-26b
```

{{% notice note "Known trade-offs of metric-based wake" %}}
* Creating a claim briefly starts one pod before KEDA scales it down to zero.
* A burst of ≥ 10 first requests inside a single 30 s scrape on a brand-new gateway can miss the `increase()` check; the next request wakes it.
* If the metrics store loses its history, a model with fewer than 10 recorded requests may wake once.
{{% /notice %}}

#### Karpenter: Bottlerocket 1.37 and a 1-GPU cap

Below KEDA, [**Karpenter**](https://karpenter.sh/) manages the `gpu-l4` NodePool (`infrastructure/base/karpenter-nodepools-gpu/`):

* **Bottlerocket `aws-k8s-1.37-nvidia` AMI** — aligned with EKS 1.37 (previously stuck on 1.35), encrypted `8Gi` gp3 root volume, and container storage on **RAID0 NVMe** instance store (fast ephemeral disk, no extra EBS cost).
* **Single-GPU `g6` instances only** (`instance-gpu-count: ["1"]`) — excludes multi-GPU SKUs (`g6.12xlarge`, `g6.48xlarge`), **Spot-first** with `on-demand` fallback (alerted if it stays on-demand).
* **Strict cap**: `nvidia.com/gpu: "1"`.
* **`consolidationPolicy: WhenEmpty`** (`consolidateAfter: 30s`) — never evicts a node while a pod is running, and reclaims it 30 s after vLLM scales back to zero.

{{% notice info "How long does a real L4 cold start take?" %}}
During today's **`model-lab`** run, we measured the **Hugging Face → NVMe** path (not the signed `ImageVolume` path, which skips HF egress) on a Spot `g6.xlarge` running **Gemma 4 26B-A4B NVFP4**:

* **~8m27s** end to end starting from zero GPU nodes
* Breakdown: **82 s** download, **40 s** VRAM load, **49 s** compile
* **~55 tok/s** generation at **$0.14/h** on Spot

That cold-start cost is exactly why `idleSeconds: 1800` keeps the node alive between short breaks and why `wake-model.sh` exists for starting a session.
{{% /notice %}}

---

## :twisted_rightwards_arrows: Layer 3 — Access: consolidating on `agentgateway`

In May 2026, we ran **two separate gateway stacks**: **Envoy AI Gateway + Agent Router + vLLM Semantic Router (Iris) + Valkey** for `ai-gateway`, and **`agentgateway`** for Maku (`agent-gateway`). In December 2026 ([ADR-0066](https://airef.ogenki.io/docs/decisions/0066-one-gateway-technology-for-serving-and-agents/)), **everything consolidated onto `agentgateway`** — with strict runtime isolation between the two gateways.

### Why we retired Envoy AI Gateway and Iris

Four concrete findings from our December review settled it:

1. **Double patching surface** — **16 published advisories** by version range across Envoy Gateway `1.9.2` (10) and Agent Router `1.2.0` (6). Maintaining two controllers and two CRD trains wasn't worth it.
2. **A single point of failure in front of *all* traffic** — the single Semantic Router (Iris) pod sat in front of every `ai-gateway` request (hosted models included), with **no failure bypass**.
3. **Unauthenticated prompts reaching the classifier** — `EnvoyPatchPolicy` inserted the Iris `ext_proc` filter at index `0`, **before** API-key authentication. Despite what our earlier docs claimed, unauthenticated prompts could hit the router pod.
4. **Unneeded complexity** — running an mmBERT classifier on CPU in front of **1 self-hosted model + 1 hosted model** solved a problem we didn't have.

### Shared controller, strictly isolated gateways

Only the controller and CRDs are shared in **`agentgateway-system`**. `ai-gateway` (`infrastructure/base/ai-gateway/`) and Maku's `agent-gateway` share **zero Secrets, zero policies, zero rate limits, and zero network paths**:

* **Multi-protocol endpoint** — behind the same private Tailscale hostname, `ai-gateway` serves **OpenAI `/v1/chat/completions`**, **`/v1/completions`**, **Anthropic `/v1/messages`**, and **`/v1/responses`** (translating for vLLM).
* **Strict auth before routing** — `apiKeyAuthentication: { mode: Strict }` rejects missing or invalid keys with `401` before model selection and **strips the `Authorization` header** before calling any backend.
* **No prompt logging** — `accessLog` and `metrics` record only `client` and `requested_model`. Never prompts, completions, or bodies.
* **Per-client keys pushed to OpenBao (`PushSecret`)** — one manifest per person or tool under `infrastructure/base/ai-gateway/clients/` (`smana`, `openwebui`, `promptfoo`). An `ExternalSecret` (`refreshPolicy: CreatedOnce` + 48-char `Password` generator) mints the key labeled `ai-gateway.ogenki.io/api-key: "true"`, and a **`PushSecret`** mirrors it into OpenBao under `platform/ai-gateway/clients/` via a role scoped strictly to that prefix. **Revoking access means deleting one file.**
* **Local hourly token limits (no Valkey)** — `3,000,000` tokens/hour on self-hosted models and `1,000,000` tokens/hour on `tier-frontier`, tracked in memory per proxy replica (2 replicas). That protects against runaway loops; daily hosted spend is tracked by the **`HostedModelSpendHigh`** alert.

```yaml
# Excerpt from infrastructure/base/ai-gateway/policy.yaml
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

> `agentgateway.dev/v1alpha1` is still alpha: CI render gates (`assert-ai-gateway.py` and Maku's counterpart) validate policy invariants on every PR — including requiring `metadata.client` on every API key Secret so rate-limit buckets can't accidentally collapse into one.

---

## :computer: The clients

The two screencasts below are from the original May 2026 demo, showing the same open-source client workflow — web chat and CLI agent:

<div style="display:flex;gap:16px;flex-wrap:wrap;margin:1.5em 0;align-items:flex-start;">
  <figure style="flex:1 1 0;min-width:280px;margin:0;text-align:center;">
    <video class="screencast-2x" style="width:100%;border-radius:6px;" autoplay muted loop playsinline preload="metadata">
      <source src="openwebui-screencast.mp4" type="video/mp4">
      Your browser does not support video playback.
    </video>
    <figcaption style="font-size:0.9em;color:#666;margin-top:6px;"><em>OpenWebUI — web chat (May 2026 demo)</em></figcaption>
  </figure>
  <figure style="flex:1 1 0;min-width:280px;margin:0;text-align:center;">
    <video class="screencast-2x" style="width:100%;border-radius:6px;" autoplay muted loop playsinline preload="metadata">
      <source src="opencode-screencast.mp4" type="video/mp4">
      Your browser does not support video playback.
    </video>
    <figcaption style="font-size:0.9em;color:#666;margin-top:6px;"><em>OpenCode — CLI agent (May 2026 demo)</em></figcaption>
  </figure>
</div>

<script>document.querySelectorAll('video.screencast-2x').forEach(v => { v.playbackRate = 2.0; });</script>

* **[OpenWebUI](https://openwebui.com/)** — hardened in December 2026: **closed signup** (`ENABLE_LOGIN_FORM: "false"`, `ENABLE_SIGNUP: "false"`), **new accounts default to `pending`** (`DEFAULT_USER_ROLE: "pending"`), **Zitadel OIDC SSO** only, and its own dedicated `ai-gateway` API key (no longer shared with developers). The virtual `MoM` entry retired alongside Iris; users pick `xplane-gemma-4-26b` or `tier-frontier` directly.
* **[Continue](https://continue.dev/)** — FIM autocomplete on `/v1/completions` and chat/edits on `/v1/chat/completions`, authenticated with each developer's personal key.
* **[OpenCode](https://opencode.ai/), Claude Code & Codex CLI** — OpenCode stays my favorite open-source CLI agent (`AGENTS.md` ↔ `CLAUDE.md`, skills, MCPs, sub-agents). Thanks to **`agentgateway`**, `ai-gateway` now speaks `/v1/messages` (Anthropic) and `/v1/responses` (Codex) on the same endpoint too. A small demo harness ([`examples/serving/demo/`](https://github.com/Smana/ai-native-ref/tree/main/examples/serving/demo)) provides reproducible coding tasks for comparing candidates.

---

## :bar_chart: Monitoring and continuous evaluation

The observability stack itself (VictoriaMetrics, VictoriaLogs, Grafana) didn't need any new components, just updated gateway metrics, GPU cost panels, and alerts tailored to scale-to-zero.

### Platform health — `vLLM` metrics and 14-day GPU tracking

[`vLLM` natively exposes](https://docs.vllm.ai/en/stable/usage/metrics/) a full Prometheus endpoint keyed by `model_name`:

* **Load**: `vllm:num_requests_running`, `vllm:num_requests_waiting`, `vllm:kv_cache_usage_perc`
* **Latency**: `vllm:time_to_first_token_seconds`, `vllm:inter_token_latency_seconds`, `vllm:e2e_request_latency_seconds`
* **Throughput & cache**: `vllm:prompt_tokens_total`, `vllm:generation_tokens_total`, `vllm:prefix_cache_hits_total`

The `LLM Platform — Self-hosted vLLM Fleet` dashboard (`apps/base/ai/llm/grafana-dashboard.yaml`) now adds three scale-to-zero and cost panels:

* **`Time spent starting (last hour)`** — tracks cold-start time (`spec.replicas > available`)
* **`GPU hours (14 days)`** — allocated GPU hours over a rolling 14-day window (`kube_node_status_allocatable{resource="nvidia_com_gpu"}`)
* **`GPU cost (14 days, estimate)`** — estimated spend over the same window

{{< img src="grafana-dashboard-llm.png" alt="Grafana dashboard — LLM fleet overview (May 2026)" width="1200" caption="May 2026 screenshot (4 always-warm models at idle). The current dashboard adds start-time tracking and 14-day GPU hours/cost panels." >}}

### Usage, cost, and alerts — `agentgateway_*` metrics

One layer up, `LLM Gateway — AI Gateway GenAI Telemetry` (`apps/base/ai/llm/grafana-dashboard-gateway.yaml`) queries **`agentgateway_*`** metrics tagged with `client`, `requested_model`, `gen_ai_request_model`, and `backend`:

| Metric | Measures |
|---|---|
| `agentgateway_requests_total` | Request count per model, backend, and status (drives KEDA wake; excludes `503` from error rate) |
| `agentgateway_gen_ai_client_token_usage_sum` | Tokens by model, token type (`input`/`output`), and `client` |
| `agentgateway_gen_ai_server_request_duration_bucket` | End-to-end request duration at the gateway |
| `agentgateway_gen_ai_server_time_to_first_token_bucket` | Gateway p95 TTFT |
| `agentgateway_gen_ai_server_time_per_output_token_bucket` | Gateway p95 inter-token latency (base vs canary) |
| `agentgateway_gen_ai_client_cost_usd_total` | Estimated hosted-model spend per client |

Five `VMRule` alerts sit alongside our standard SLOs ([covered in observability/alerting](/post/series/observability/alerts/)):

* **`HostedModelSpendHigh`** — fires when hosted-model spend through `ai-gateway` crosses **$34 in 24h** (replaces the old Valkey global daily cap).
* **`LLMGpuNodeOnDemand`** — AWS only: fires if `gpu-l4` runs an **on-demand node for over an hour** (~9× Spot pricing).
* **`InferenceServiceNotStarting`** — shipped by the composition: fires if a requested pod isn't available after **20 minutes** (essential since a stopped claim stays `Ready`).
* **`LLMPlatformFleetAbortRateHigh`** — fleet vLLM abort rate > 5% over 10 minutes.
* **`PromptfooRegression`** — any category below 85% pass rate in the latest Promptfoo run.

### Qualitative evaluation with `Promptfoo` (on demand)

[**Promptfoo**](https://www.promptfoo.dev/) (`tooling/base/promptfoo/`) now runs a **coding acceptance suite** targeting `xplane-gemma-4-26b` across five categories: **`tool_call`**, **`tool_loop`**, **`structured`**, **`edit`**, and **`long_input`**, pushing `promptfoo_test_pass_rate{category="..."}` to VictoriaMetrics.

One pragmatic adjustment for scale-to-zero: the **`CronJob` ships with `suspend: true`**. A nightly schedule would wake a GPU every night just to grade an idle cluster. Instead, we trigger it **manually** after `wake-model.sh` whenever a model or vLLM version changes.

---

## :thought_balloon: Closing thoughts

### What six months of iteration taught me

In May 2026, I had built a neat showcase… carrying four always-warm GPUs, two gateway stacks, a classifier sitting ahead of authentication, and a brittle NFS layer. Impressive on a slide; heavier than it deserved to be in real life.

The December 2026 redesign feels like a real step forward precisely because it **deleted moving parts**: no S3 Files, no EFS CSI, no preload Job, no Envoy AI Gateway, no Iris, no serving-side Valkey, and zero GPU spend when nobody is using it.

### What stays honestly true

* **Cold starts are real** — ~8m27s measured on `model-lab` (HF → NVMe path). That's the honest trade-off of strict scale-to-zero with no hosted fallback. You either accept it (`wake-model.sh`, `idleSeconds: 1800`) or pin a model at `1` during working hours.
* **The frontier gap is narrowing, though economics still win** — Gemma 4 26B-A4B NVFP4 on a $0.14/h Spot L4 makes the demo genuinely pleasant, and Mistral 5 Nano points to what a single H100 can do. Still, at my personal usage volume, Claude remains hard to beat on cost-adjusted quality.
* **Sovereignty changes the equation** — for regulated environments where prompts cannot leave the cluster, this pattern (signed weights in a private registry, `HF_HUB_OFFLINE=1`, strict auth, zero hosted fallback) is practical right now.

### What's next?

The roadmap in [`ai-native-ref`](https://airef.ogenki.io) is straightforward: run the full demo end-to-end on **GKE (`gcp-0`)** after AWS, enable the Kyverno `ImageValidatingPolicy` once **Kyverno 1.20.1** lands, and keep auditioning quantized releases as they arrive. With **`models/<name>.yaml` + one digest in `InferenceService`**, trying the next wave is a few lines — without dragging the rest of the stack with it.

**The kicker**: this December redesign, like the May stack, was designed and built with the help of **Claude Code** 🙃.

---

## :bookmark: References

### Repos & documentation
- [`ai-native-ref`](https://airef.ogenki.io) — AI platform documentation · [source on GitHub](https://github.com/Smana/ai-native-ref)
- [`cloud-native-ref`](https://cnref.ogenki.io) — Host platform (EKS, GKE, OpenTofu, Flux, observability) · [source on GitHub](https://github.com/Smana/cloud-native-ref)
- [`crossplane-configuration`](https://github.com/Smana/crossplane-configuration) — Crossplane compositions (`InferenceService` `v0.10.0`)
- [`InferenceService` v0.10.0 reference](https://airef.ogenki.io/docs/reference/inference-service/) — API, CEL validation, conditions, and KEDA pinning
- [ADR-0066 — One gateway technology for serving and agents](https://airef.ogenki.io/docs/decisions/0066-one-gateway-technology-for-serving-and-agents/)
- [ADR-0067 — Scale to zero on a gateway metric without hosted fallback](https://airef.ogenki.io/docs/decisions/0067-scale-to-zero-on-gateway-metric-without-fallback/)
- [`model-weights.yaml`](https://github.com/Smana/ai-native-ref/blob/main/.github/workflows/model-weights.yaml) & [`weights_image.py`](https://github.com/Smana/ai-native-ref/blob/main/scripts/models/weights_image.py)
- [`model-lab/lab.sh`](https://github.com/Smana/ai-native-ref/blob/main/scripts/ops/k8s/model-lab/lab.sh), [`wake-model.sh`](https://github.com/Smana/ai-native-ref/blob/main/scripts/ops/wake-model.sh) & [`examples/serving/demo/`](https://github.com/Smana/ai-native-ref/tree/main/examples/serving/demo)

### Technical components
- [vLLM](https://github.com/vllm-project/vllm) — LLM inference engine (`v0.35.0`)
- [agentgateway](https://github.com/agentgateway/agentgateway) — Shared gateway technology for `ai-gateway` and Maku
- [ORAS](https://oras.land/) & [Sigstore Cosign](https://docs.sigstore.dev/) — OCI packaging and keyless signing
- [KEDA](https://keda.sh/) & [Karpenter](https://karpenter.sh/) — Scale-to-zero and GPU node provisioning
- [Promptfoo](https://www.promptfoo.dev/) — On-demand coding evaluation suite
- [Continue](https://continue.dev/), [OpenCode](https://opencode.ai/) & [OpenWebUI](https://openwebui.com/) — Open-source clients

### Open-weight models referenced (December 2026)
- [RedHatAI/gemma-4-26B-A4B-it-NVFP4](https://huggingface.co/RedHatAI/gemma-4-26B-A4B-it-NVFP4) — Default L4 Spot target
- [meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4) — L4 candidate
- [cyankiwi/Devstral-Small-2-24B-Instruct-2512-AWQ-4bit](https://huggingface.co/cyankiwi/Devstral-Small-2-24B-Instruct-2512-AWQ-4bit) — L4 candidate
- [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) — Mistral 5 Nano (optional H100)

### Historical references (May 2026)
- [Qwen2.5-Coder-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct) & [Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B)
- [DeepSeek V4 / V4-Pro](https://api-docs.deepseek.com/) & [vLLM-Omni](https://github.com/vllm-project/vllm-omni)
- [Amazon S3 Files (retired)](https://aws.amazon.com/blogs/aws/launching-s3-files-making-s3-buckets-accessible-as-file-systems/), [Envoy AI Gateway (retired)](https://github.com/envoyproxy/ai-gateway) & [vLLM Semantic Router / Iris (retired)](https://github.com/vllm-project/semantic-router)

### Previous articles in the series
- [Agentic Coding: concepts and hands-on use cases](/post/series/agentic_ai/ai-coding-agent/) — Part 1
- [A few months with Claude Code: tips and workflows](/post/series/agentic_ai/ai-coding-tips/) — Part 2
