# Platform status

How far the platform is, counted against the maintainer's checklist of a full
company platform. Percentage = (done + partial/2) / items. CI
(`ci/check-status.py`) recomputes the totals from this table and fails if the
README stops matching it.

The layer counts were last recomputed on 13 November 2026. The EKS live
sessions below, up to 5 December 2026, are not yet folded into them.

## Layers

| Layer | Items | Done | Partial |
|---|---|---|---|
| Foundations: truth and verification | 22 | 22 | 0 |
| Provisioning on two clouds | 3 | 2 | 0 |
| Delivery: GitOps and models | 3 | 3 | 0 |
| Self-service contract | 8 | 3 | 2 |
| Signals | 4 | 0 | 1 |
| Security and tenancy | 2 | 2 | 0 |
| Reliability | 8 | 8 | 0 |
| Cost | 2 | 2 | 0 |
| Operations and readiness | 5 | 4 | 0 |
| **Platform layers (foundations excluded)** | **35** | **24** | **3** |

## Billed GPU sessions

| Session | GPU run (UTC) | Region | L4 hours | Net cost | Billing read | Outcome |
|---|---|---|---|---|---|---|
| B-005 | 27 October 2026, apply 06:40, destroy 10:06 (cluster up without GPU on 26 October) | us-central1 | 2.86 | 2.48 EUR (2.484147; gross 2.56) | 28 October 2026 | Whole chain end to end; VllmTtftBudgetBurnSlow and Fast fired and emailed. Analysis in ADR-0022 of the operator. |
| B-006 | 4 November 2026, apply from CI failed on a GCE stockout; cluster in ERROR without VMs, targeted destroy | us-central1 | 0 | 0.0073 EUR | 13 November 2026 | No GPU. Postmortem PM-003. |
| B-007 | 5 November 2026, first apply from CI to a ready cluster, no GPU used | us-east1 | 0 | 0.1196 EUR | 13 November 2026 | Tenancy proven live: quota, LimitRange, default-deny between teams. |
| B-008 | 8 November 2026, apply 11:24, destroy 13:28 | us-east1 | 0 | 0.3491 EUR | 13 November 2026 | L4 stockout in us-east1-c and -d, no GPU node. External Secrets and the team Role verified live. |
| B-009 | 9 November 2026, apply 19:41, destroy 21:33 | us-central1 | 1.477 | 1.2689 EUR | 13 November 2026 | DR drill: RTO 46 min 11 s, first 200 in 1.68 s. Showback: team-demo 68.8%, platform 31.2%. |
| B-010 | 12 November 2026, apply 17:41, destroy 18:57 | us-central1 | 0.472 | 0.5217 EUR | 13 November 2026 | Model delivery live: a FleetService rendered by model-promotion-bridge, synced by ArgoCD, answered 200 from the L4. TPOT mean 61.9 ms, 21 of 21 requests (light sequential load). Showback: team-demo 50.4%. |
| B-011 | 7 December 2026, apply 13:11, destroy 14:35 | us-central1 | about 1.0 | 0.8227 EUR (gross 0.8535; estimated 0.89, cap 2.50) | 9 December 2026 | vLLM v0.34.0 on the L4 (driver R580): at the objectives 2 req/s of 512-in/128-out, 0.76 EUR per million output tokens; 821 requests, 0 failed; the operator scaled the GPU pool from zero. `monitoring` stayed OutOfSync (ExternalSecret). [evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a032-2026-12-07.md) |

The billing CSV of B-005 is kept in the maintainer's private evidence store, not published.

## Live EKS sessions

CPU only (no GPU on the AWS account): Qwen2.5-0.5B-Instruct on vLLM's CPU
image, eu-west-1. Cost: gross usage of the session's day from Cost Explorer
(read 9 December 2026, USD, by UTC day, no other live on those days), fully
covered by AWS credits, so 0 net. The `Session` cost tag is active since
4 December, so later sessions can be read by tag.

| Session | Date | Billable window | Gross cost | Outcome | Evidence |
|---|---|---|---|---|---|
| A-025 | 25 November 2026 | about 3 h 31 min, about 1 h over the approved limit (finding) | 2.01 USD | Prefix-aware routing on EKS: 12 of 12 runs, 1919 of 1920 requests ok; one 503 left open. | [live-a025](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a025-2026-11-25.md) |
| A-026 | 27 November 2026 | about 2 h 14 min | 1.27 USD | The 503 explained (Envoy and uvicorn keep-alive race): 239 of 240 with the chart's config, 240 of 240 with a 4 s upstream idle timeout. | [live-a026](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a026-2026-11-27.md) |
| A-027 | 28 November 2026 | about 1 h 53 min | 1.33 USD | Node shutdown under probe: 98 of 98 through the Service, 97 of 97 through the router. | [live-a027](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a027-2026-11-28.md) |
| A-028 | 4 December 2026 | about 1 h 07 min | 0.72 USD with the weights bucket's setup (A-029), same day | Stopped by its own rule before either goal; two findings: operator admitted before its provenance policy (F1), weight download from the Hub hung (F2). | [live-a028](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a028-2026-12-04.md) |
| A-030 | 5 December 2026 | about 1 h 39 min | 1.48 USD | Operator rolling update and in-place upgrade from Kubernetes 1.36 to 1.37 under an SLO probe: 0 of 350 requests failed, p95 unchanged; F1 and F2 fixed; a 68 s probe gap reported as a measurement gap. Write-up: [Upgrading EKS 1.36 to 1.37 under an SLO probe](https://michelecampi.github.io/2026/12/05/eks-upgrade-under-slo-probe.html). | [live-a030](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md) |
| A-031 | 7 December 2026 | about 47 min | 0.59 USD | Rebuild from nothing (release v2.9.1) timed against the ADR 0004 objective of 45 min: first HTTP 200 in 21 min 28 s, one sample; signed weights verified in both pods before load, two unsigned or unpinned deployments refused at admission; the destroy needed a second run (leftover CNI interface and cluster security group), fixed in eks #134. Write-up: [Rebuilding an EKS inference platform from nothing in 21 minutes](https://michelecampi.github.io/2026/12/07/eks-rebuild-rto-signed-weights.html). | [live-a031](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a031-2026-12-07.md) |

## Since A-030: proofs at zero cost (kind and CI)

| Date | What | Result | Evidence |
|---|---|---|---|
| 5 December 2026 | Disaster recovery: RTO and RPO written first (ADR 0004), rebuild from Git and the weights bucket, monthly and on every tag | empty cluster to first HTTP 200 in 298-310 s on kind, 3 of 3; the EKS RTO (45 min) was then timed live in A-031: 21 min 28 s | [dr-rebuild](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/dr-rebuild-2026-12-05.md) |
| 6 December 2026 | The operator as a product others can install (v0.22.0): signed, attested OCI chart on [Artifact Hub](https://artifacthub.io/packages/helm/vllm-coldstart-operator/vllm-coldstart-operator); EKS and GKE install it from that chart | quickstart run as written in CI, zero to first completion in 151-291 s; Kubernetes 1.34-1.37 × Helm 3 and 4 green | [distribution](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/distribution-2026-12-06.md) |
| 6 December 2026 | Signed model weights (operator v0.23.0): OpenSSF Model Signing at staging, verified in the pod before vLLM loads them | 7 of 7 unsigned, tampered, wrong-signer and offline cases refused before load; 2 s check; no Ready-time cost | [model-signature](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/model-signature-2026-12-06.md) |
| 15 December 2026 | Operator v0.28.0 (ADR-0038): no drain for a pod evicted by a faulty device | on kind the evicted pod is gone in 23-37 s instead of 117 s (110 s of drain in v0.27.0); the 204 s repair measured live on the L4 in B-012 predates it | [dra-no-drain](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/dra-no-drain-2026-12-15.md) |
| 16 December 2026 | Gateway API + InferencePool (ADR 0005), simulated model servers | llm-d's scheduler behind the Gateway routes as standalone, for +1.0-1.2 ms p50 | [ADR 0005](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0005-gateway-api-inference-pool.md) |
| 17 December 2026 | SLO autoscaling with KEDA on requests in flight (ADR 0006) | target 2.0 by a rule written first: 45-61 % of the error budget at 0.54-0.57x a fixed pool's replica-seconds | [ADR 0006](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0006-autoscaling-signals.md) |
| 17 December 2026 | Six failure scenarios traced with OpenTelemetry, declared failure behaviour (ADR 0007) | 17 of 20 pre-registered hypotheses hold; F1: queue refusals reach clients as 500, not 429 | [failure-scenarios](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/failure-scenarios-2026-12-17.md) |
| 18 December 2026 | F1 explained: agentgateway's 10 s policy-call timeout vs the scheduler's queue | with `backend.http.requestTimeout` on the scheduler's Service, 0 x 500 and refusals as 429, 2 runs; reported upstream (llm-d-router [#5538](https://github.com/llm-d/llm-d-router/issues/5538), fix [#5539](https://github.com/llm-d/llm-d-router/pull/5539), open); [write-up](https://michelecampi.github.io/2026/12/18/agentgateway-epp-500-instead-of-429.html) | [epp-callout-timeout](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/epp-callout-timeout-2026-12-18.md) |
