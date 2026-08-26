# GCP IAM Audit Logs → Pub/Sub → Vector → OpenSearch Pipeline

A reference implementation of a centralized IAM audit-log pipeline on GCP: **Cloud Audit Logs (Admin Activity) are routed through Pub/Sub and processed by [Vector](https://vector.dev/) on GKE**, then shipped to a search/observability backend.

```
GCP IAM Admin Activity ──▶ Log Router Sink ──▶ Pub/Sub topic/subscription
                                                       │
                                                       ▼
                                          [ Vector on GKE ]
                                       VRL transform (normalize)
                                                       │
                                    ┌──────────────────┼──────────────────┐
                                    ▼                  ▼                  ▼
                              OpenSearch        Elasticsearch      Loki / Kafka
```

This is the GCP counterpart to [`EksKube2iam`](https://github.com/Jakner/EksKube2iam), which builds the equivalent pipeline on AWS (CloudTrail + SQS + EKS + kube2iam). Building both back to back was a deliberate way to compare how the same log-pipeline pattern maps onto each cloud's native primitives (Log Router + Pub/Sub vs. CloudTrail + S3 + SQS) and IAM model (Workload Identity vs. kube2iam).

## Repository structure

| Path | Purpose |
|---|---|
| `gke/` | Kubernetes manifests for deploying Vector on GKE |
| `vector/` | Vector configuration — Pub/Sub source, VRL `remap` transform for IAM log normalization, output sinks |
| `docs/` | Setup notes and pipeline documentation |
| `diagrams/` | Architecture diagrams |
| `.github/` | CI workflow to validate the Vector configuration on push |

## Quick start

1. Create the Pub/Sub topic and subscription that will receive IAM Admin Activity logs
2. Configure a Log Router Sink to forward IAM logs to that topic
3. Set up a service account with Pub/Sub subscriber permissions (bound to the Vector pod via Workload Identity)
4. Run Vector (locally in Docker, or deployed via `gke/`) with the provided configuration
5. Trigger an IAM event (add/remove a role) and confirm it flows through — via Vector's logs or the configured output sink

## Output flexibility

The Vector config supports multiple destinations (OpenSearch, Elasticsearch, Loki, Kafka) via VRL transforms and sink swapping — the same normalized event stream can fan out to whichever backend a given environment already standardizes on, without touching the ingestion side.

## Status

Reference implementation with a working CI check on the Vector config (`.github/`), not a production deployment. It's meant to demonstrate the pattern — Log Router → Pub/Sub → Vector, IAM-scoped via Workload Identity — that a production rollout would build on.
