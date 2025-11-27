# GCP IAM Logs Centralizing Architecture (Mermaid)

```mermaid
graph TD;
    A[Cloud Audit Logs - Admin Activity (IAM)] --> B[Log Router Sink<br/>Filter IAM / Cloud Resource Manager];
    B --> C[Pub/Sub Topic<br/>gcp-iam-admin-logs];
    C --> D[Pub/Sub Subscription (Pull)<br/>gcp-iam-admin-logs-sub];
    D --> E[Vector Agent<br/>gcp_pubsub source];
    E --> F[VRL Transform<br/>parse_gcp_iam];
    F --> G[OpenSearch / Elastic / Loki / Kafka];
