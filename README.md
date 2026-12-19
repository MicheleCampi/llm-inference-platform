# LLM inference platform

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/MicheleCampi/llm-inference-platform/badge)](https://scorecard.dev/viewer/?uri=github.com/MicheleCampi/llm-inference-platform)

A reference platform for serving models on GPUs inside a company: a product team declares
a model, a latency objective and a budget; the platform provisions, delivers, secures,
observes and prices it, on GCP or AWS. Every claim is verifiable with a command.

Designed, built and verified under simulated production load, with evidence in CI and
measured sessions on a real NVIDIA L4. It has not served real users.

The full write-up, with architecture, numbers and limits: [platform.md](conversations/2026-11-03-platform-engineer/platform.md). C4 diagrams: [architecture.md](docs/architecture.md); index of evidence: [production-architecture.md](docs/production-architecture.md).

Case study in one page, every row linked to its evidence: [reference architecture](docs/reference-architecture.md).

## Status

Platform layers: about 73% (24 done, 3 partial, of 35); foundations 22 of 22 ([status](docs/status.md), 13 November 2026).
The count is kept in one place, [docs/status.md](docs/status.md), checked in CI; what is missing is listed in
[What is not done yet](#what-is-not-done-yet).

## The problem

Serving an LLM is mostly paying for GPUs. Three forces pull against each other:

- **Cold start.** A new GPU node plus a 15 GB model takes minutes to become ready.
- **Latency objectives.** Time to first token and time per output token, per GPU class.
- **Cost.** Euros per million generated tokens, including the GPU time paid while idle.

## How it fits together

    Terraform (remote state, keyless plan in CI; apply from CI, first run in sessions B-006 and B-007)
      -> GKE: CPU system pool + L4 GPU pool that scales 0..1, Workload Identity
        -> Argo CD (app of apps, sync waves): External Secrets, monitoring, operator, Alloy
          -> vllm-coldstart-operator: VllmService -> Deployment + Service + status
            -> vLLM on the L4 -> metrics -> Alloy -> Grafana Cloud
              -> burn-rate alerts on the L4 objectives -> cost per million generated tokens

The repositories are joined by explicit contracts: the operator's Helm chart pinned to a
release tag, its CRDs, the objective files, and CI tools pinned by SHA-256.

## What a team declares

A team writes one `VllmService`: the model, `objective: {ttftSeconds: 1.0, percentile: 95}`
and `budget: {eurPerMonth: 500}` ([example](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/teams/demo/qwen-7b.yaml)).
Values out of range are rejected by the CRD, and a CI negative test proves it. The operator
(v0.8.0) exports the declared objective and budget as metrics, and the burn-rate alerts page
each team on its own error budget, `1 - percentile/100`: a p99 team pages where a p90 team
stays silent, as a promtool unit test in CI shows. Delivered through gke release v0.6.0, a
signed tag.

A new team is onboarded with one command (`ci/new-team.py`) and one pull request: its own
namespace, GPU quota, LimitRange and a deny-all NetworkPolicy, checked in CI. This is in gke
release v0.6.0, not yet run on a live cluster.

## Repositories

Platform core:

| Repository | Role |
|---|---|
| [gke-llm-inference-platform](https://github.com/MicheleCampi/gke-llm-inference-platform) | Terraform and Argo CD on GKE: scale-to-zero L4 pool, External Secrets via Workload Identity, Alloy to Grafana Cloud. |
| [vllm-coldstart-operator](https://github.com/MicheleCampi/vllm-coldstart-operator) | Kubernetes operator in Rust: VllmService and FleetService, placement, preemption, objectives, cost; GPUs through DRA claims, standard status conditions, Pod Security `restricted`; 38 ADRs. |
| [eks-llm-inference-platform](https://github.com/MicheleCampi/eks-llm-inference-platform) | The AWS twin: Terraform and Argo CD on EKS deploying the same operator. |
| [inference-platform-ci](https://github.com/MicheleCampi/inference-platform-ci) | Pinned tools and shared verification helpers used by the CI of every repository. |
| [model-promotion-bridge](https://github.com/MicheleCampi/model-promotion-bridge) | Kubernetes controller in Go (controller-runtime, v0.4.0, signed image with SLSA provenance): keeps a served model on the exact revision MLflow promoted and reports Ready only once that revision serves. Run [end to end on kind](https://github.com/MicheleCampi/model-promotion-bridge/blob/main/docs/evidence/e2e-kind-f1-2026-12-07.md) with a real MLflow and the operator serving signed weights: a tampered revision is stopped by its signature check while the previous one serves, 0 of 313 requests failed. Not yet run on a managed cluster. |

Measurement:

| Repository | Role |
|---|---|
| [inferscope](https://github.com/MicheleCampi/inferscope) | Profiler in Rust: per-token timing correlated with /proc and NVML on one clock. |
| [vllm-coldstart-probe](https://github.com/MicheleCampi/vllm-coldstart-probe) | eBPF in Rust: decomposes vLLM cold start into phases by tracing syscalls. |

Experiments behind the design decisions:

| Repository | Role |
|---|---|
| [agentic-kv-energy-experiment](https://github.com/MicheleCampi/agentic-kv-energy-experiment) | How many agent trajectories a replica holds, and what waiting costs. |
| [cuda-graphs-experiment](https://github.com/MicheleCampi/cuda-graphs-experiment) | The CUDA graphs trade-off in vLLM: decode speed against throughput and cold start. |
| [lora-multitenancy-experiment](https://github.com/MicheleCampi/lora-multitenancy-experiment) | Cost per generated token of multi-tenant LoRA as adapters and skew grow. |
| [dynamo-kv-router-ab](https://github.com/MicheleCampi/dynamo-kv-router-ab) | A/B of NVIDIA Dynamo's KV-aware router against round-robin on a public trace. |
| [vllm-disagg-profiling](https://github.com/MicheleCampi/vllm-disagg-profiling) | Aggregated against disaggregated prefill/decode on equal hardware. |

Narrative:

| Repository | Role |
|---|---|
| [michelecampi.github.io](https://github.com/MicheleCampi/michelecampi.github.io) | The site, with a one-page summary at [/platform/](https://michelecampi.github.io/platform/). |

## Measured, with its envelope

- **One L4 session (27 October 2026):** the whole chain ran end to end; burn-rate alerts
  fired and notified. Cost of the session: 2.48 EUR ([billed sessions](docs/status.md#billed-gpu-sessions)).
- **L4 objectives:** time to first token 1 s (2 s above 2048 prompt tokens), time per
  output token 100 ms, for 95% of requests, 99.5% served.
- **Cost:** 4.38 to 8.07 EUR per million generated tokens within the L4 objectives (ADR-0025),
  on a load derived from a production trace with long prompts.
- **Current vLLM on the L4 (7 December 2026, B-011):** vLLM v0.34.0 under operator 0.23.0,
  hypotheses written first; at the L4 objectives one L4 holds 2 req/s of 512-in/128-out
  requests at 0.76 EUR per million output tokens (GPU node price), 821 requests, 0 failed.
  The R580 driver that vLLM's CUDA 13 images need was found and set before any spend
  ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a032-2026-12-07.md)).
- **GPU fault to eviction, no human action (13-14 December 2026, B-012):** the L4 handed out through
  Dynamic Resource Allocation; an Xid 79 injected into DCGM reached the exporter in 2 s, the remediator
  fenced the device with a NoExecute DeviceTaintRule, Kubernetes requested the pod's eviction at 3 s and
  the service read Ready=False 1 s later; repair to HTTP 200 in 204 s, 110 s of it a drain a faulty GPU
  does not need ([evidence](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a033-2026-12-13.md)); operator v0.28.0 skips that drain:
  on kind the evicted pod is gone in 23-37 s instead of 117 s ([evidence](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/dra-no-drain-2026-12-15.md)).
- **Gateway API, SLO autoscaling, failure behaviour (16-18 December 2026, kind, simulated model servers):**
  llm-d's scheduler behind Gateway API (InferencePool) routes as it does standalone, for +1.0-1.2 ms p50
  ([ADR 0005](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0005-gateway-api-inference-pool.md)); KEDA scales on requests in flight per replica,
  target 2.0 chosen by a rule written first, within the error budget at 0.54-0.57x a fixed pool's
  replica-seconds ([ADR 0006](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0006-autoscaling-signals.md)); six failure scenarios traced with
  OpenTelemetry, 17 of 20 pre-registered hypotheses hold ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/failure-scenarios-2026-12-17.md)).
  The refuted one, queue refusals reaching clients as 500 instead of 429, traced to agentgateway's 10 s
  policy-call timeout and fixed on kind ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/epp-callout-timeout-2026-12-18.md),
  [write-up](https://michelecampi.github.io/2026/12/18/agentgateway-epp-500-instead-of-429.html)); the chart fix is proposed
  upstream, open ([llm-d-router #5539](https://github.com/llm-d/llm-d-router/pull/5539)).
- **EKS upgrade under probe (5 December 2026, CPU only):** an operator rolling update and an
  in-place upgrade from Kubernetes 1.36 to 1.37 (control plane, system nodes, Karpenter drift)
  with 0 of 350 probe requests failed and p95 unchanged; model weights from S3 load in about 5 s
  ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md), [write-up](https://michelecampi.github.io/2026/12/05/eks-upgrade-under-slo-probe.html),
  [live EKS sessions](docs/status.md#live-eks-sessions)).
- **EKS rebuild from nothing (7 December 2026, CPU only, one sample):** first HTTP 200 in
  21 min 28 s against a 45 min recovery objective, with model weights whose signature is verified
  in the pod before load
  ([evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a031-2026-12-07.md), [write-up](https://michelecampi.github.io/2026/12/07/eks-rebuild-rto-signed-weights.html)).
- **Envelope:** the load simulator is calibrated to one L4's medians, not its tails
  (ADR-0024). It proves the control plane and the logic, not GPU capacity.
- **Full report:** the [R6 report](docs/r6-report.md) lists ten results, each with its source and the command to reproduce it.

## Security posture

A STRIDE [threat model](docs/threat-model.md) covers 23 threats: 13 mitigated, 7 partly
mitigated, 2 not mitigated, 1 not yet assessed. Each row states its status and residual
risk, and the document ends with a prioritised list of what to close next.

Open items, as named in the threat model:

- S4, partly mitigated: EKS nodes block the node IAM role from pods (IMDSv2, hop limit 1) and IRSA binds a role to one service account ([eks #5](https://github.com/MicheleCampi/eks-llm-inference-platform/pull/5)); configured on every node of the live run of 15 November 2026, not yet demonstrated from a pod.
- R2, not mitigated: one shared static key per vLLM service, so no per-client attribution.
  Next: per-client identity (priority 1).
- D3, not mitigated: no rate limits or quotas, so one client can exhaust the GPU.
  Next: edge stack before any public exposure (priority 5).
- I4, not assessed: the Grafana Cloud secret is only referenced; its handling is not yet reviewed.

Last reviewed 16 November 2026 (EKS rows at release v2.2.9); the threat model is reviewed on every security-relevant PR, and
CI fails if the counts above stop matching it.

## How to verify it yourself

Start from the operator's CI: eleven checks on kind clusters, including faults under load,
preemption, scale to zero with KEDA, and load replayed from a public production trace.
Every ADR states its evidence. The GKE repository runs a keyless Terraform plan in CI, and apply from CI as a second
identity, main only, behind a reviewer (used in the disaster-recovery drill of 9 November 2026);
the EKS repository runs `terraform test` in CI with the same pinned tools.

## What is not done yet

- One region, one cloud in operation; GKE and EKS are still two separate definitions.
- Disaster recovery drilled once ([46 min 11 s](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/upgrade-and-dr.md#drill-9-november-2026)); no maintenance window, no standby region.
- No real traffic; no DDoS or edge protection in front of the service yet.
- A production readiness review per component is not written; the platform has a
  [runbook](docs/runbook.md), a [failure-mode analysis](docs/fmea.md) and a [review](docs/prr.md).
- Argo CD and the operator run as single replicas.
- The time-to-first-token threshold per service (operator v0.11.0, gke `v0.8.5`, ADR-0027) is tested with promtool but not yet evaluated on live series; a value off vLLM's 22 bucket edges is measured at 1 s and raises a ticket.
- Showback works per team from the billing export ([finops/](https://github.com/MicheleCampi/gke-llm-inference-platform/tree/main/finops); team-demo 68.8% of B-009, 50.4% of B-010, see [status](docs/status.md)); the declared budget is not yet compared with cost.
- Access per team: Roles per team were verified on a live cluster (B-008); there is no per-client identity and no rate limit at the edge yet (R2 and D3 in the [threat model](docs/threat-model.md)). See the [golden path](docs/golden-path.md).
- Model delivery was proven once on a live L4 (B-010, release `v0.8.3`): a FleetService rendered by [model-promotion-bridge](https://github.com/MicheleCampi/model-promotion-bridge) was synced by the team's Argo CD app and answered 200. The GPU node asked from zero for a FleetService ran live in B-011 (7 December 2026). The bridge has since become a Go controller (v0.1.0) that has not yet run on a live cluster.

## This repository

- `README.md`: this entry point.
- `conversations/`: [platform.md](conversations/2026-11-03-platform-engineer/platform.md), the full write-up of the platform.
- `docs/`: platform documentation, starting with the [threat model](docs/threat-model.md), the [golden path](docs/golden-path.md) of a new team, the [R6 report](docs/r6-report.md), the [postmortems](docs/postmortems/README.md) of real incidents, the [platform runbook](docs/runbook.md) and the [production readiness review](docs/prr.md). How the platform is built, AI-native with a human in the loop: [how I work with AI](docs/how-i-work-with-ai.md).

The platform is under active development; what is missing is listed above.
