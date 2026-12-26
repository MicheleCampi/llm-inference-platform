# Case study: an LLM inference platform, built and tested one claim at a time

> **Updated 26 December 2026**, with the results of the 14-day soak (11-25 December 2026).
> Rows marked *not yet* are planned steps that have not run. Nothing here has served real users.

<!-- Closing checklist (remove before merge). Every value comes from
     experiments/soak/report/analyze.py's out/tables.md (eks PR #160), once the
     soak evidence docs/evidence/soak-2026-12-11.md is merged:
     1. Layer table, last row: status -> "proven on kind, one VM" or what H1 says; link the evidence.
     2. "Weeks, not minutes" row: availability and latency good over 14 days, C6 and C8 time to page,
        planned changes failed requests, MTTA in on-call hours, EUR per million good tokens week 1 / 2.
     3. Cost table: soak VM row from BUDGET H-001 (bill), B-012 session 3 from the billing export.
     4. "Not yet": drop the soak line; keep every refuted soak hypothesis as a line of its own.
     5. Banner: replace with "Updated <date>" and drop "Draft".
     6. grep -n "pending\|FILL\|to be read" docs/reference-architecture.md must print nothing. -->

One page that joins the evidence spread across six repositories. Every row
links to the file that proves it; every number carries its hardware, version
and date. Where a hypothesis was refuted, the page says so.

## The question

Can one engineer build an inference platform that a company could adopt —
GPU allocation, routing, delivery of signed models, rollback, fault handling,
observability, cost per token — and prove each part with a written hypothesis
and a reproducible run, for a few euros of cloud spend?

## Validity envelope

- **GPU:** one NVIDIA L4 on GKE, us-central1, in short billed sessions (Google granted this project
  one GPU; a second was refused on 13 December 2026). No tensor parallelism, no multi-GPU node.
- **CPU:** EKS in eu-west-1 and kind on GitHub-hosted runners, with vLLM's CPU image and
  Qwen2.5-0.5B-Instruct. CPU numbers prove control-plane behaviour, not GPU capacity.
- **Models:** Qwen2.5-7B-Instruct on the L4, Qwen2.5-0.5B-Instruct on CPU.
- **Traffic:** synthetic or replayed from a public production trace; no real users.

## Architecture

    Git (signed tags, Renovate) -> CI (pinned tools, SAST, Scorecard, SLSA provenance)
      -> Terraform (GKE, EKS) -> Argo CD (app of apps)
        -> Kyverno: only attested operator images and signed weights are admitted
        -> Gateway API + InferencePool -> llm-d EPP (prefix-aware, endpoint-attribute scorers)
          -> vllm-coldstart-operator (Rust): VllmService, Ready only when warm,
             GPU through a DRA ResourceClaim, no drain on a faulty device
            -> vLLM replicas  <- model-promotion-bridge (Go): MLflow revision -> served revision
      -> Prometheus, DCGM exporter, OpenTelemetry -> Grafana Cloud: SLOs, burn-rate alerts
      -> billing export: euros per million good tokens

| Layer | Where it is proven | Status |
|---|---|---|
| GPU allocation through DRA, fault to eviction | real L4 (A-033) and kind with two simulated GPUs | proven |
| Ingress: Gateway API + InferencePool + EPP | kind, three runs | proven on kind; not yet on GKE's managed Gateway |
| Prefix-aware routing with the llm-d EPP | EKS, two zones, CPU (A-025) and kind | proven |
| Operator: cold start, warm-up, conditions, Pod Security `restricted` | kind CI, real L4 | proven |
| Signed weights and attested images at admission | kind CI, EKS (A-031) | proven |
| Model promotion and rollback (Go controller) | kind end to end with a real MLflow | proven on kind |
| Autoscaling on inference signals | kind, KEDA on vLLM signals | proven on CPU; DCGM in the loop not yet |
| Tracing Envoy -> EPP -> vLLM | kind, two runs | proven on kind; not yet on GPU |
| SLOs, burn-rate alerts, on-call loop over weeks | 14-day soak, kind on one VM, CPU | SLOs held over 14 days; the alerts and the on-call loop did **not** meet their hypotheses ([soak evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/soak-2026-12-11.md)) |

## Decisions

| Decision | Chosen | Instead of | Record |
|---|---|---|---|
| Serving control | own operator (Rust, kube-rs) on top of vLLM | KServe | eks [ADR 0002](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0002-own-operator-or-kserve.md) |
| Ingress for inference | Gateway API + InferencePool (agentgateway on kind, GKE Inference Gateway on GKE) | the standalone router chart | eks [ADR 0005](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0005-gateway-api-inference-pool.md), accepted 16 December 2026 |
| GPU requests | DRA ResourceClaims | `nvidia.com/gpu` limits | operator [ADR-0037](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0037-devices-through-dra-claims.md) |
| Pod on a faulty GPU | leave without the 110 s drain | the drain meant for spot reclaims | operator [ADR-0038](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0038-no-drain-for-a-pod-on-a-faulty-device.md) |
| Readiness | Ready only when the current spec serves, after a warm-up shaped like real traffic | Ready when the process starts | operator [ADR-0031](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0031-warmup-with-the-shape-of-real-traffic.md), [ADR-0034](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0034-ready-means-the-current-spec-serves.md) |
| Model integrity | OpenSSF Model Signing, verified in the pod before load | trusting the bucket | operator [ADR-0033](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/adr/0033-weights-run-only-if-their-signature-verifies.md) |
| Progressive delivery | Argo Rollouts canary with SLO analysis | rolling update | eks [ADR 0003](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0003-canary-rollout-tool.md) |
| Recovery | rebuild from Git and the weights bucket, RTO 45 min, RPO 0 | cluster backups | eks [ADR 0004](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/adr/0004-disaster-recovery.md) |
| Permanent control host | none: CI, Terraform from CI, Argo CD in the cluster | a 20 EUR/month VM | decided 13 December 2026 (private notes) |

## The six failure scenarios

The target design names six scenarios. Each row states what has run and where.

| # | Scenario | What ran | Result | Evidence |
|---|---|---|---|---|
| 1 | Traffic burst | KEDA on requests in flight per replica, step load, kind CPU | with the threshold at the measured knee (4 in flight) one replica carried the step and never scaled: 1.85 EUR per million good tokens, 809 and 811 of 811 good. A threshold from Little's law (0.21-0.39) scaled early, never scaled down and cost 4.05-4.96; the second replica made the SLO worse on 4 shared vCPUs (probable CPU contention, not isolated) | [autoscaling-knee](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/autoscaling-knee-2026-11-28.md) |
| 2 | Capacity exhausted | one replica on a load ladder 1.5-3.0 req/s, kind CPU, guardrail per class; then four replicas at 12 x their capacity behind the Gateway with flow control | 1.5 req/s inside the SLO at 0.84 EUR per million good tokens; a concurrency guardrail of 12 cut premium misses to 173 % / 87 % of budget at 2.5 req/s, against 422 % / 238 % without it. Behind the Gateway, flow control kept interactive traffic 43-44 % good against 4.0-4.5 % without it (90 % was the target: refuted), and every refused batch request reached the client as **500 after 10.00 s, not 429**: agentgateway's 10 s timeout on the scheduler call, fixed by a policy on the scheduler's Service (2 runs, 0 x 500) and reported upstream | [capacity-ladder](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/capacity-ladder-2026-11-29.md), [guardrail-gate](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/guardrail-gate-2026-11-29.md), [failure-scenarios](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/failure-scenarios-2026-12-17.md), [epp-callout-timeout](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/epp-callout-timeout-2026-12-18.md) |
| 3 | GPU fault | Xid 79 injected into DCGM on a real L4 handed out through DRA | exporter saw it in 2 s; NoExecute DeviceTaintRule by 5 s; eviction requested; service `Ready=False` 1 s later, no human command; repair to HTTP 200 in 204 s | [live-a033](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a033-2026-12-13.md) |
| 3b | GPU fault, move to a second device | kind, two simulated GPUs, operator 0.28.0 | the faulty pod is gone in 23 s (was 117 s with the drain); the replacement lands on the healthy device; on the release tag H5 failed once at 37 s against a 30 s bound, so the claim is "117 s to 23-37 s" | [dra-no-drain](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/dra-no-drain-2026-12-15.md), [dra](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/dra-2026-12-13.md) |
| 3c | Router (EPP) down | Gateway in FailOpen and FailClose, 72 s EPP outage, kind | FailOpen: 1076/1076 and 1078/1078 served; FailClose: refused as designed, first 200 within 0.2 s of the EPP Ready; FailClose therefore needs an EPP with more than one replica | [inference-gateway](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/inference-gateway-2026-12-16.md) |
| 4 | Observability down | telemetry backend removed under traffic; KEDA blind | serving unaffected: 0 non-200, TTFT p50 within 1-2 ms of the baseline; the blind autoscaler held its cap (KEDA `fallback`). Refuted: traces were not back for 95 % of requests within 60 s of the backend's return in 2 of 4 jobs | [failure-scenarios](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/failure-scenarios-2026-12-17.md), [slo-autoscaling](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/slo-autoscaling-2026-12-16.md) |
| 5 | Bad model version | tampered revision promoted through MLflow and the bridge, kind; bad canary under replayed traffic | signature check refused the tampered weights, `Ready=False RolloutStuck` while the old revision served: 7 of 7 hypotheses, 416 requests, 0 failed. Canary aborted 90 s after Ready; error budget burned +1067 / +1304 points against +7632 / +7680 for a rolling update | [bridge e2e](https://github.com/MicheleCampi/model-promotion-bridge/blob/main/docs/evidence/e2e-kind-rollout-stuck-2026-12-12.md), [canary-rollback](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/canary-rollback-2026-11-27.md) |
| 6 | Session expiry and teardown | every billed session ends with a verified destroy | clean in each session listed below; A-025 ran about 1 h over its approved limit (recorded as a finding); A-031's destroy needed a second run, fixed in eks #134 | [status](status.md#live-eks-sessions) |

## Other results that the design rests on

| Claim | Number | Envelope | Evidence |
|---|---|---|---|
| Current vLLM on the L4 at the SLO | 2 req/s of 512-in/128-out at TTFT p95 ≤ 1 s, TPOT p95 ≤ 100 ms; 0.76 EUR per million output tokens (GPU node price); 821 requests, 0 failed | vLLM v0.34.0, Qwen2.5-7B, one L4, 7 December 2026 | [live-a032](https://github.com/MicheleCampi/gke-llm-inference-platform/blob/main/docs/evidence/live-a032-2026-12-07.md) |
| Gateway costs almost nothing over the Service | +1.0 to +1.2 ms p50, +1.7 to +2.4 ms p99; 0 of 2400 failed per run; cache hit rate at parity with the standalone router (diff 0.003-0.042) | kind, simulator, three runs | [inference-gateway](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/inference-gateway-2026-12-16.md) |
| Prefix-aware routing on a real cluster | prefix-cache hit rate 0.519 to 0.844, TTFT p50 1.431 s to 0.427 s; 1919 of 1920 requests | EKS, two zones, CPU, llm-d-router v1.0.0, 25 November 2026 | [live-a025](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a025-2026-11-25.md) |
| Upgrade under an SLO probe | operator rollout and Kubernetes 1.36 to 1.37 in place: 0 of 350 probe requests failed | EKS, CPU, 5 December 2026 | [live-a030](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a030-2026-12-05.md) |
| Rebuild from nothing | first HTTP 200 in 21 min 28 s against a 45 min objective, signed weights verified in the pod | EKS, CPU, one sample, 7 December 2026 | [live-a031](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/live-a031-2026-12-07.md) |
| Supply chain at admission | unsigned, tampered, wrong-signer and offline cases refused before vLLM starts; operator images without SLSA provenance refused | kind CI | [model-signature](https://github.com/MicheleCampi/vllm-coldstart-operator/blob/main/docs/evidence/model-signature-2026-12-06.md), [provenance](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/provenance-2026-11-29.md) |
| Where the time goes in a request | one trace per request across Envoy, EPP and vLLM (198 of 198); in a burst most latency is prefill or queue, not the router; tracing every request cost more than the 10 % allowed (refuted) | kind, CPU, two runs | [tracing](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/tracing-2026-12-12.md) |
| Weeks, not minutes | availability 99.798 % and latency good 97.948 % over 14 days (objectives 99.5 % / 95 %; 40 % of each budget spent), 364,711 requests; the slow version (C6) paged in 20.9 min against 15 (refuted), the telemetry cut (C8) in 10.9 min; of five planned changes only the operator upgrade was free: the promotion (C4) used up the VM's memory, failed 121 requests and [paged nobody](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/soak/incidents/INC-007.md); MTTA not measurable (6 pages, none acknowledged); 4.88 / 4.82 EUR per million good tokens in weeks 1 / 2 | kind on one 16-vCPU VM (AVX2, float32), Qwen2.5-0.5B, 182,011 requests per week replayed from the Azure 2024 trace, 11 sealed injections, one person on call, 11-25 December 2026 | [evidence](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/docs/evidence/soak-2026-12-11.md); protocol written first in [experiments/soak](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/experiments/soak/README.md); report rules fixed before the data in [report](https://github.com/MicheleCampi/eks-llm-inference-platform/blob/main/experiments/soak/report/README.md) |

## Cost

| Session | What | Cost | Source |
|---|---|---|---|
| B-011 (GKE, one L4) | current vLLM at the SLO | 0.8227 EUR net | billing export, [status](status.md#billed-gpu-sessions) |
| B-012 (GKE, one L4, three sessions) | DRA and GPU fault | 1.11 EUR net for sessions 1-2; session 3 **to be read** | billing export |
| A-025 to A-031 (EKS, CPU) | routing, node shutdown, upgrade, rebuild | 0.59-2.01 USD gross each, covered by credits | [status](status.md#live-eks-sessions) |
| H-001 (Hetzner CX53, 14-day soak) | the soak's VM, created 9 December, deleted 26 December 10:55 UTC | 18.86 EUR at list price (398.7 h x 0.0473); bill **to be read** in January (cap 20 EUR) | bill, BUDGET H-001 |
| kind experiments | everything else on this page | 0 (GitHub-hosted runners) | each evidence file |

## Upstream

The work fed back into the projects it uses. Nine pull requests merged, as of 19 December 2026:
llm-d-router [#5319](https://github.com/llm-d/llm-d-router/pull/5319) (the endpoint-attribute scorers become the default),
[#5232](https://github.com/llm-d/llm-d-router/pull/5232) (endpoint-attribute scorer to Beta),
[#4560](https://github.com/llm-d/llm-d-router/pull/4560), [#2393](https://github.com/llm-d/llm-d-router/pull/2393),
[#2037](https://github.com/llm-d/llm-d-router/pull/2037); vLLM [#55016](https://github.com/vllm-project/vllm/pull/55016),
[#54990](https://github.com/vllm-project/vllm/pull/54990); AIPerf [#1020](https://github.com/ai-dynamo/aiperf/pull/1020);
mistral.rs [#2189](https://github.com/EricLBuehler/mistral.rs/pull/2189). Open: llm-d-router
[#5539](https://github.com/llm-d/llm-d-router/pull/5539) (scheduler call timeout with agentgateway, issue
[#5538](https://github.com/llm-d/llm-d-router/issues/5538)), Argo Rollouts
[#5293](https://github.com/argoproj/argo-rollouts/pull/5293).

## Not yet

- **Alerts that page for every outage that matters**: in the soak C6 paged late (20.9 min against 15) and the 24 December outage paged nobody (the fast-burn window probably missed a burst while the telemetry agent was killed).
- **Planned changes at no cost**: the drain, the tampered promotion, the control-plane restart and the promotion all cost requests; the VM ran out of memory in two rollouts (router, DNS and telemetry killed, models spared).
- **A stable week 2 on memory**: the largest vLLM working set moved 7.42 % per week against 5 %; the chart shows steps at version changes, not a slow climb.
- **Isolation under a noisy neighbour**: 9.47 times the slow requests of the matched hours, against 1.5.
- **A measured on-call loop**: none of the 6 pages was acknowledged; postmortems came 168-223 h after their pages, against 72. A second soak with declared on-call shifts is planned for 15-24 January 2027.
- **GKE managed Gateway** with InferencePool on the L4; so far the Gateway runs on kind only.
- **Scaling from one L4 to two** and recovery onto a second real GPU: blocked by quota; shown on kind only.
- **DCGM signals in the scaling loop** and **tracing on the GPU**: on kind with vLLM signals only.
- **EPP with more than one replica**, which FailClose needs.
- One region, one model size per hardware class, no real users.

## How to verify

Each evidence file names its workflow and run. Re-run a kind experiment from the
repository's Actions tab (`inference-gateway`, `canary-rollback`, `tracing`,
the operator's `compatibility`, the bridge's `e2e`); each costs 0. Live sessions
have a runbook and a budget line written before the apply; their numbers are
not reproducible without spend, and the page says which ones are single samples.
