# Decision Log: Secrets Management Solution

**Decision:** Selection of a secrets management solution for Kubernetes  
**Status:** Proposed

## Context

We need a secrets management solution that supports secret generation, encrypted storage, and secure delivery to applications running in Kubernetes. The solution should work across cloud providers and support highly dynamic Kubernetes environments.

## Evaluation Criteria

1. **Cloud agnostic:** The solution must not require cloud-specific services or infrastructure. Object storage buckets are permitted, including S3-compatible storage.
2. **Dynamic environment:** The solution must operate reliably in Kubernetes environments where nodes are frequently created and destroyed. It should not depend on persistent node identity or local node storage.
3. **Minimal secret exposure:** The number of components, services, and infrastructure systems with access to plaintext secrets or decryption keys must be minimized. In particular, avoiding unnecessary exposure to Argo CD, Kubernetes Secrets, and etcd is desirable.
4. **Ease of use for developers and QA:** Developers and QA engineers should be able to create, update, and consume secrets with minimal platform-team involvement, using clear interfaces and manageable credentials. Self-service interfaces and straightforward local/test workflows are preferred.

## Alternatives Considered

- HashiCorp Vault / OpenBao
- External Secrets Operator
- Bitnami Sealed Secrets
- SOPS with Argo CD
- Infisical
- Proposed Kubernetes-native Secrets Management system

## Comparison

The assessments below refer to the described deployment patterns, not every possible product configuration. Symbols mean:

- `+` — meets the criterion in the evaluated deployment.
- `+/-` — partially meets the criterion or requires significant additional infrastructure/configuration.
- `-` — does not meet the criterion in the evaluated deployment.

| Solution | Cloud agnostic | Dynamic environment | Minimal exposure | Developer / QA usability |
|---|:---:|:---:|:---:|:---:|
| Vault / OpenBao | +/- | +/- | + | +/- |
| External Secrets Operator | +/- | + | - | +/- |
| Sealed Secrets | + | + | - | +/- |
| SOPS + Argo CD | + | + | - | +/- |
| Infisical (self-hosted) | +/- | +/- | + | + |
| Proposed solution | + | + | + | +/- |

*The proposed solution is designed for self-service through the Generator UI, but this usability advantage is not yet demonstrated.*

Minimal exposure is evaluated primarily for **pull/agent-based delivery without creating Kubernetes Secrets**. For solutions whose standard delivery writes plaintext Kubernetes Secrets, the rating is `-`. A `+` does not mean plaintext never exists: the serving service and consuming application must process it.

### 1. HashiCorp Vault / OpenBao

**Cloud agnostic:** Both products can be self-hosted without cloud-specific services. Integrated Raft storage does not require an external database. However, each server starts sealed after restart: Shamir unseal requires manual key-share submission, while automated unsealing requires a seal provider (for example cloud KMS, Transit backed by another Vault/OpenBao instance, or an HSM). Cloud KMS is not mandatory, but fully unattended cloud-agnostic operation adds infrastructure or bootstrapping complexity.

**Dynamic environment:** Vault/OpenBao can operate in a dynamic Kubernetes environment using StatefulSets and persistent volumes. Raft requires a stable quorum, persistent storage, and cluster-membership management. The deployment must ensure storage survives node replacements and that sufficient Raft members remain available. Node churn also restarts sealed instances, so reliable automated recovery depends on a working auto-unseal mechanism or human intervention.

**Minimal secret exposure:** Applications can retrieve secrets directly using Kubernetes authentication without creating native Kubernetes Secrets. However, Vault/OpenBao is an additional highly sensitive system that stores encrypted secrets and processes decrypted values.

**Developer / QA usability:** Vault and OpenBao provide CLIs, APIs, and web interfaces, but users must learn authentication, policies, mounts, and secret paths; onboarding and local/test setup may require platform support.

**Assessment:** A capable alternative, but introduces a stateful service with storage, unsealing, high availability, and backup requirements.

### 2. External Secrets Operator

**Cloud agnostic:** The operator is cloud-independent, but it requires a secrets backend. This can be Vault, a cloud secret manager, or another supported provider. Cloud independence therefore depends on the selected backend.

**Dynamic environment:** The operator uses Kubernetes controllers and does not require persistent node-local storage. Controller Pods can be rescheduled without losing desired configuration.

**Minimal secret exposure:** Its standard workflow retrieves plaintext secrets from an external backend and writes them into native Kubernetes Secrets. Consequently, plaintext values become accessible to the operator, Kubernetes API server, and principals authorized to retrieve the resulting Secrets.

**Developer / QA usability:** Developers can consume regular Kubernetes Secrets through familiar Pod references after an ExternalSecret is configured. Creating or changing source secrets usually requires access to the external provider and coordination around SecretStore permissions.

**Assessment:** Suitable for multi-provider synchronization but does not satisfy the goal of avoiding plaintext Kubernetes Secrets in its standard workflow.

### 3. Bitnami Sealed Secrets

**Cloud agnostic:** Sealed Secrets uses Kubernetes resources and locally managed cryptographic keys, without cloud-specific services.

**Dynamic environment:** The controller can be rescheduled, and encrypted resources persist in the Kubernetes API. The controller's private sealing keys are stored in Kubernetes Secrets and must survive recreation or migration of the cluster.

**Minimal secret exposure:** Encrypted values remain protected until the controller decrypts them. The controller then creates native Kubernetes Secrets containing plaintext values.

**Developer / QA usability:** `kubeseal` provides a clear CLI workflow, but creating and updating encrypted values is less direct than editing regular YAML, especially for QA users who do not routinely use CLI tools.

**Assessment:** Provides encrypted, GitOps-compatible Kubernetes resources, but its standard delivery mechanism exposes plaintext through Kubernetes Secrets. It also lacks a general on-demand retrieval API authorized by ServiceAccount identity.

### 4. SOPS + Argo CD

**Cloud agnostic:** SOPS supports age encryption and can operate without cloud services. Decryption keys can be supplied independently of a cloud KMS.

**Dynamic environment:** Argo CD components are replaceable Kubernetes workloads. Neither SOPS nor Argo CD requires node-local secret storage, assuming decryption identities are made available after rescheduling.

**Minimal secret exposure:** With a conventional Argo CD configuration-management plugin, SOPS decrypts manifests during generation. Argo CD then handles plaintext manifests, including caching generated manifests in Redis. This increases the number of components that can access plaintext and requires the decryption identity within Argo CD's execution environment.

**Developer / QA usability:** Developers familiar with Git workflows can edit and commit SOPS-encrypted files. However, encryption tooling, private-key access for authorized editors, and managing encrypted diffs impose a learning curve; there is no built-in self-service UI in this combination.

**Assessment:** Does not meet the secret-exposure criterion when decryption happens inside Argo CD. SOPS itself is not inherently incompatible with the requirement; an in-cluster decryption controller would change the assessment.

### 5. Infisical

**Cloud agnostic:** Infisical can be self-hosted without cloud-specific managed services, but its deployment requires persistent backing infrastructure, notably a database and supporting services. The assessment is conditional on providing these dependencies without managed cloud offerings.

**Dynamic environment:** Application agents and Kubernetes integrations can operate across frequently replaced nodes. The central Infisical installation still requires persistent storage, availability management, and database recovery.

**Minimal secret exposure:** Infisical supports workload authentication and secret retrieval without creating Kubernetes Secrets, including agent-based and CSI-based delivery. Its Kubernetes operator can alternatively synchronize values into native Secrets.

**Developer / QA usability:** Infisical provides a dedicated web UI, API, and CLI for editing and accessing secrets, making self-service practical after identities and project permissions are configured.

**Assessment:** A strong alternative for minimizing plaintext exposure, but introduces a separate secrets platform and persistent infrastructure.

### 6. Proposed Kubernetes-native Secrets Management System

**Cloud agnostic:** The solution relies on Kubernetes CRDs, age encryption, and optional object storage buckets. No cloud-specific services are mandatory.

Its four resources are:

- `SecretGenerator` — describes how secret values are generated.
- `SecretEngine` — defines encryption configuration and where the age identity is stored.
- `EncryptedSecret` — holds encrypted key-value pairs.
- `SecretReceiver` — declares authorized consumers and delivery mechanisms.

**Dynamic environment:** Generator and Supplier are stateless services deployed through Kubernetes. Encrypted secrets and delivery configuration are stored in the Kubernetes API rather than on individual nodes. Services can be restarted or rescheduled without losing encrypted values. Kubernetes etcd availability and access to the age private identity remain essential.

**Minimal secret exposure:** The design separates encryption from decryption:

- Generator uses the public age recipient and processes plaintext during creation.
- Supplier uses the private age identity and decrypts on demand for `Caller` receivers.
- Argo CD handles only encrypted manifests.
- Applications authenticate through ServiceAccount tokens validated using TokenReview.
- `SecretReceiver` acts as the explicit authorization grant.
- Native Kubernetes Secrets containing plaintext are created only when explicitly requested by a receiver.

If `SecretEngine` references a Kubernetes Secret containing the age private identity, sensitive key material enters etcd. A protected object storage bucket can avoid that particular storage location but moves key protection and access control to object storage.

The implementation must also prevent plaintext logging, accidental API exposure, and overly broad Supplier permissions.

**Developer / QA usability:** The planned Generator frontend will let developers and QA choose a namespace, a `SecretGenerator`, and a `SecretEngine`, then provide values through schema-driven forms. This is a design goal, not a feature already available or usability-tested.

**Assessment:** Designed to meet the four criteria without requiring a separate stateful secrets platform. However, it is a custom security-sensitive implementation that needs testing, maintenance, auditing, and operational hardening.

## Decision

**Proposed selection: Kubernetes-native Secrets Management system.**

The proposed solution is favored because it can satisfy all four evaluation criteria while retaining Kubernetes as the source of truth for encrypted secrets and their delivery configuration.

Unlike Vault, OpenBao, or Infisical, it does not introduce another persistent secrets database and unseal workflows that require cloud resources. Unlike standard External Secrets Operator and Sealed Secrets workflows, it can deliver plaintext directly to authorized workloads without creating native Kubernetes Secrets. Unlike SOPS integrated into Argo CD's manifest-generation phase, it does not require Argo CD to decrypt secrets.

This decision is conditional on validating the following security properties before production adoption:

- Only authorized users can create or modify `SecretReceiver` grants.
- Supplier authenticates callers and enforces receiver permissions correctly.
- Private age identities are securely protected, available after node replacement, and recoverable after disaster.
- Generator and Supplier cannot be used to bypass namespace or secret-access boundaries.
- Secret delivery and decryption do not expose plaintext in logs, Kubernetes API objects, or unintended caches.

The principal trade-off is ownership of a custom secrets-management implementation in exchange for cloud independence, stateless Kubernetes operation, tighter control over plaintext exposure, and a tailored developer/QA workflow.

## References

- [Vault seal/unseal behavior](https://developer.hashicorp.com/vault/docs/concepts/seal)
- [Vault Transit auto-unseal](https://developer.hashicorp.com/vault/tutorials/auto-unseal/autounseal-transit)

- [HashiCorp Vault](https://developer.hashicorp.com/vault/docs)
- [OpenBao](https://openbao.org/)
- [External Secrets Operator](https://external-secrets.io/)
- [Bitnami Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets)
- [SOPS](https://github.com/getsops/sops)
- [Argo CD security considerations](https://argo-cd.readthedocs.io/en/stable/operator-manual/secret-management/)
- [Infisical](https://infisical.com/docs)
