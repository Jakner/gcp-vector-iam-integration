# GCP IAM Logs → Vector → OpenSearch

This repository documents and provides example configs for a full pipeline:

- **Google Cloud Audit Logs – Admin Activity (IAM)**
- **Log Router Sink → Pub/Sub Topic**
- **Pub/Sub Subscription (pull)**
- **Vector Agent (Docker / GKE)**
- **VRL Transform (parsing & normalization)**
- **Output to OpenSearch / Elastic / Loki / Kafka**

## Contents

- `docs/full_docs.md` – Full documentation of the integration (PT-BR).
- `diagrams/architecture.md` – Mermaid diagram for the log pipeline.
- `vector/vector.toml` – Example Vector configuration.
- `gke/` – Example manifests for running Vector on GKE.
- `.github/workflows/ci-vector-validate.yml` – CI to validate Vector config.

## Quick Start (Docker + Pub/Sub)

1. Create a **Pub/Sub Topic** and **Subscription**:
   - Topic: `gcp-iam-admin-logs`
   - Subscription: `gcp-iam-admin-logs-sub`

2. Create a **Log Router Sink** to forward IAM Admin Activity logs to Pub/Sub.

3. Create a `gcp-iam-creds.json` for a service account with:
   - `roles/pubsub.subscriber` on the subscription

4. Place:
   - `vector/vector.toml` → inside this repo
   - `gcp-iam-creds.json` → in a secure path (ex: `C:\vector\gcp-iam-creds.json`)

5. Run Vector via Docker:

   ```powershell
   docker run -d `
     -v "C:\vector\vector.toml:/etc/vector/vector.toml:ro" `
     -v "C:\vector\gcp-iam-creds.json:/etc/vector/creds/gcp-iam-creds.json:ro" `
     -p 8686:8686 `
     --name vector-agent `
     timberio/vector:0.51.1-debian `
     --config /etc/vector/vector.toml
6. Generate IAM events (add/remove a role) and watch:
    
    docker logs vector-agent -f

