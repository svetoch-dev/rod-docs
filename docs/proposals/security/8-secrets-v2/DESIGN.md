# Secrets Management System — Design Document

**Status:** Draft  
**Version:** 0.1  
**Date:** 2026-10-22

## 1. Overview

This document proposes a Kubernetes-native secrets management system that generates, encrypts, stores, and distributes secrets using custom resources (CRs). Encrypted values are persisted in Kubernetes as `EncryptedSecret` resources. Plaintext is only handled transiently during generation or authorized delivery.

The system uses four CR kinds:

- `SecretGenerator` — describes how secret values are generated.
- `SecretEngine` — describes how secrets are encrypted and how encryption key material is accessed.
- `EncryptedSecret` — stores encrypted key-value data and refers to a `SecretEngine`.
- `SecretReceiver` — binds an `EncryptedSecret` to a delivery destination or authorized caller.

The application consists of two Go services, **Generator** and **Supplier**, plus a web frontend. The services share one Go codebase, binary, and container image, with the running mode selected by a CLI argument. The frontend is built separately within the monorepo and embedded in the Go binary; Generator serves it.

## 2. Goals

- Provide a Kubernetes-native declarative representation for encrypted secrets and their destinations.
- Support different generation methods, initially key-value inputs and random value generation.
- Support pluggable encryption methods and external key-management backends.
- Keep plaintext out of `EncryptedSecret` resources and out of Kubernetes Secrets when using the Caller delivery mode.
- Support both push delivery to target systems and on-demand retrieval by authenticated Kubernetes workloads.
- Reuse Kubernetes ServiceAccount authentication with the TokenReview API.
- Make secret access grants explicit and administratively controlled through `SecretReceiver`.
- Deploy Generator and Supplier independently from a single Go binary/image.
- Provide a frontend that dynamically adapts its forms to the selected `SecretGenerator`.

## 3. Non-goals (initial release)

- Replacing Kubernetes authentication, RBAC, or an external KMS.
- Transparent injection of decrypted environment variables into arbitrary container images.
- Automatic rotation of credentials in target applications (for example changing a database user's password).
- Cross-namespace secret references and delivery, unless explicitly designed later.
- A custom CSI driver.
- A general-purpose Vault replacement with leases, dynamic credentials, and revocation.

## 4. Architecture

```text
                         +---------------------+
                         | Web frontend        |
                         | (served by Generator)|
                         +----------+----------+
                                    |
                                    | REST
                                    v
                         +---------------------+
                         | Generator           |
                         | - validate inputs   |
                         | - generate values   |
                         | - encrypt           |
                         | - write CR          |
                         +----------+----------+
                                    |
                                    v
   +------------------- Kubernetes API --------------------------+
   | SecretGenerator     SecretEngine                            |
   | EncryptedSecret  SecretReceiver                              |
   +----------------------------+--------------------------------+
                                |
                         +------v--------------------+
                         | Supplier                  |
                         |                           |
                         | Controller: push delivery |
                         | HTTP API: caller delivery |
                         +-----+----------------+----+
                               |                |
                   Push receivers           Caller requests
                               |                |
                     +---------v---+     +------v-----------+
                     | K8s Secret /|     | Init container / |
                     | GCP Secret  |     | workload         |
                     | Manager /...|     | Bearer SA token  |
                     +-------------+     +------------------+
```

Encryption and decryption implementations are shared Go packages. Supplier separates reconciliation of push destinations from synchronous HTTP serving of Caller receivers, even if both run within the same process.

## 5. Custom resources

### 5.1 `SecretGenerator`

Describes how the Generator obtains secret values. Initial generator types:

- **KeyValue:** the creation request supplies plaintext key-value pairs.
- **Random:** the creation request supplies field names; the generator produces random values using configurable length and character rules. Use cryptographically secure randomness.

A generator configuration is reusable. The frontend uses `spec.schema` to render and validate generator-specific generation inputs, while `spec.random` retains the configured random-generation parameters.

**Illustrative resource (schema not finalized):**

```yaml
apiVersion: secrets.example.io/v1alpha1
kind: SecretGenerator
metadata:
  name: random-password
spec:
  type: Random
  random:
    length: 32
    charset: alphanumeric
  schema:
    type: object
    properties:
      keys:
        type: array
        items:
          type: string
        minItems: 1
    required:
      - keys
```

Here, `spec.random` specifies how values are generated; `spec.schema` specifies the input expected from the user (the names of the fields to generate). The Generator service validates submitted input against the schema, and the frontend uses it to build the form.

### 5.2 `SecretEngine`

Specifies the encryption method and where the decryption identity is stored. It **must not** store plaintext private keys in its spec or status. For age encryption, the public recipient is configured directly, while the private identity is retrieved by Supplier from either a Kubernetes Secret or an object storage bucket.

**Decision: `SecretEngine.spec` is immutable.** Enforce with CRD validation (CEL). A protection finalizer prevents deletion while any `EncryptedSecret` references the encryption engine. The reconciler checks references before removing the finalizer; newly created references during the deletion check are an acknowledged low-probability race for the initial design. The Generator should reject use of an encryption engine that is already terminating.

**Illustrative resource — identity stored in a Kubernetes Secret:**

```yaml
apiVersion: secrets.example.io/v1alpha1
kind: SecretEngine
metadata:
  name: production-age-k8s
spec:
  provider: Age
  age:
    recipient: "<AGE_PUBLIC_RECIPIENT>"
    identity:
      type: KubernetesSecret
      kubernetesSecret:
        name: age-identity
        key: identity.txt
```

**Illustrative resource — identity stored in an object storage bucket:**

```yaml
apiVersion: secrets.example.io/v1alpha1
kind: SecretEngine
metadata:
  name: production-age-bucket
spec:
  provider: Age
  age:
    recipient: "<AGE_PUBLIC_RECIPIENT>"
    identity:
      type: Bucket
      bucket:
        provider: S3
        name: encryption-keys
        key: age/production/identity.txt
        endpoint: https://storage.yandexcloud.net
        region: ru-central1
```

The `recipient` is a public age recipient. `identity.type` selects exactly one private-identity source: `KubernetesSecret` (`name` and data `key`) or `Bucket` (`provider`, bucket `name`, and object `key`, with provider-specific optional connection fields such as `endpoint` and `region`). The non-selected configuration must be absent; this should be enforced using CRD validation. References to Kubernetes Secrets are namespace-local to the `SecretEngine` where applicable.

Supplier retrieves the private age identity at runtime; Generator needs only the public recipient. Bucket access credentials must not be stored in this CR and should come from the Supplier's runtime identity or secure configuration. A Kubernetes Secret identity source stores sensitive private-key material in Kubernetes etcd and should be treated accordingly. Since the engine spec is immutable but referenced objects can change, replacing or deleting the referenced identity may make previously encrypted secrets undecryptable. Deletion/recreation under an identical encryption engine name can be mitigated by recording the referenced encryption engine UID.

### 5.3 `EncryptedSecret`

Stores encrypted key-value entries and a reference to the `SecretEngine`. The stored values must be ciphertext, never plaintext.

**Illustrative resource:**

```yaml
apiVersion: secrets.example.io/v1alpha1
kind: EncryptedSecret
metadata:
  name: database-credentials
  namespace: production
spec:
  engineRef:
    name: production-age
  encryptedData:
    username: BASE64_AGE_CIPHERTEXT
    password: BASE64_AGE_CIPHERTEXT
```

Each `encryptedData` value is an opaque encrypted payload produced by the referenced encryption engine. The `EncryptedSecret` schema does not define a separate `spec.encryption` object.

### 5.4 `SecretReceiver`

Describes one secret-delivery relationship: which `EncryptedSecret` is supplied, how it is supplied, and, for Caller mode, which ServiceAccount can retrieve it.

Initial receiver kinds:

- **Caller:** a Kubernetes ServiceAccount can fetch plaintext on demand from Supplier's HTTP API.
- **KubernetesSecret:** Supplier reconciles plaintext data into a native Kubernetes Secret.
- **GCPSecretManager:** Supplier synchronizes data to GCP Secret Manager.

Other destinations can be added later.

**Illustrative Caller resource:**

```yaml
apiVersion: secrets.example.io/v1alpha1
kind: SecretReceiver
metadata:
  name: backend-db-credentials
  namespace: production
spec:
  encryptedSecretRef:
    name: database-credentials
  type: Caller
  caller:
    serviceAccountName: backend
```

**Illustrative push resource:**

```yaml
apiVersion: secrets.example.io/v1alpha1
kind: SecretReceiver
metadata:
  name: database-to-k8s
  namespace: production
spec:
  encryptedSecretRef:
    name: database-credentials
  type: KubernetesSecret
  kubernetesSecret:
    name: database-credentials
```

**Decision: `SecretReceiver` is itself the access grant.** Only privileged principals may create, modify, patch, or delete it. Caller authorization does not require an additional SubjectAccessReview: Supplier validates the token and checks for a matching receiver. Restricting who can manage receivers is security-critical.

References are namespace-local in the initial design. A receiver is not allowed to point at an `EncryptedSecret` in another namespace.

## 6. Services

### 6.1 Generator

Generator is a Go REST service. It:

1. Serves the web frontend and discovery APIs.
2. Lists accessible namespaces, `SecretGenerator` resources, `SecretEngine` resources, and `EncryptedSecret` resources for the UI.
3. Accepts a generation request with namespace, generator, encryption engine, secret name (new or existing), and generator-specific data.
4. Validates the caller's permissions to create/update the target resource and use the selected configuration.
5. Generates or accepts plaintext values, encrypts them, and writes an `EncryptedSecret` to the Kubernetes API.
6. Avoids exposing plaintext through logs, status, tracing, or error messages.

The API must distinguish create from replacement/regeneration, account for retries/idempotency, and use optimistic concurrency for updates.

### 6.2 Supplier

Supplier runs two logical subsystems:

**Controller (push receivers)**

- Watches `SecretReceiver` and affected `EncryptedSecret` resources.
- For KubernetesSecret and external secret-manager receivers, detects required updates and delivers values.
- Decrypts only when delivery is needed.
- Retries failures and reports receiver conditions, observed generation, and synchronized source version.
- Defines drift correction and deletion policies per target.

**HTTP API (Caller receivers)**

- Receives authenticated secret retrieval requests.
- Validates the caller's Kubernetes ServiceAccount token via TokenReview.
- Looks up an appropriate privileged-created `SecretReceiver` of type Caller.
- Decrypts **only on demand**, after successful authentication and authorization.
- Returns the authorized secret data over HTTPS; does not persist plaintext in the Kubernetes API.

Caller receivers do **not** trigger proactive decryption on `EncryptedSecret` updates.

### 6.3 Frontend

The frontend is a web app built in the same repository. It supports:

- Namespace selection.
- `SecretGenerator` selection.
- `SecretEngine` selection.
- Choosing an existing `EncryptedSecret` or entering a new name.
- Dynamic input fields driven by `SecretGenerator` type: key-value inputs for KeyValue, field names and generation options for Random.
- Submitting creation or rotation/replacement requests to Generator.

The initial frontend is served by Generator from static assets embedded in the Go binary using `go:embed`. UI visibility is not a substitute for server-side authorization.

## 7. HTTP APIs (proposed)

Final paths, schemas, and authentication strategy are subject to implementation design. The following are illustrative.

### Generator

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/namespaces` | List namespaces accessible to the user |
| `GET` | `/api/v1/secret-generators` | Discover generation configurations |
| `GET` | `/api/v1/secret-engines` | Discover permitted encryption engines |
| `GET` | `/api/v1/namespaces/{namespace}/encrypted-secrets` | List encrypted secret metadata |
| `POST` | `/api/v1/namespaces/{namespace}/encrypted-secrets` | Generate and create a secret |
| `POST` | `/api/v1/namespaces/{namespace}/encrypted-secrets/{name}/rotate` | Replace/regenerate values explicitly |

### Supplier

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/v1/namespaces/{namespace}/secrets/{name}` | Retrieve an authorized secret on demand |

The Supplier endpoint identifies the requested secret explicitly, instead of a general `GET /secrets` returning all accessible data. Response contract, field-level selection, error codes, and audit events should be defined separately. Avoid emitting plaintext or tokens in access logs. Set `Cache-Control: no-store`.

## 8. Caller authentication and authorization

1. A workload (typically an init container) sends an HTTPS request to Supplier with `Authorization: Bearer <service-account-token>`.
2. Supplier sends the token to the Kubernetes **TokenReview** API.
3. Supplier checks `authenticated`, errors, and the accepted token audience.
4. Supplier uses the authenticated ServiceAccount identity to find a matching `SecretReceiver` of type Caller in the requested namespace.
5. Supplier checks that the receiver references the requested `EncryptedSecret`.
6. Supplier decrypts and returns plaintext only after the checks succeed.

**Decision:** `SecretReceiver` is the authorization source; no SubjectAccessReview is required per read. Kubernetes RBAC is used to control *who can manage receiver grants*.

**Audience note:** A default mounted ServiceAccount token is usually intended for the Kubernetes API. While a TokenReview without a custom audience can authenticate it, production deployments should prefer a projected, short-lived token with a dedicated Supplier audience. If the default token is accepted, document the broader replay/audience-confusion risk.

For stronger binding, a receiver can record the ServiceAccount UID as well as namespace/name; otherwise a newly created ServiceAccount with the same name may inherit the old receiver's grant. Access control should also account for who can create Pods using the allowed ServiceAccount.

## 9. Encryption and key management

- Use a well-established authenticated encryption implementation; age is the initial illustrative encryption backend.
- Store encrypted payloads as opaque values in `EncryptedSecret.encryptedData`.
- Keep private age identities outside CRs. Configure `spec.age.identity` to reference either a Kubernetes Secret (`kubernetesSecret.name` and `kubernetesSecret.key`) or a bucket object (`bucket.provider`, `bucket.name`, `bucket.key`, and optional connection fields). Supplier retrieves the identity; Generator needs only the public recipient.
- Keep encryption and decryption interfaces shared between Generator and Supplier while deploying services with different identities and permissions.
- Make encryption key rotation distinct from application credential rotation.
- Fail closed when decryption keys are unavailable; never silently regenerate or replace lost data.
- Back up encrypted CRs **and** preserve access to their encryption keys / required key versions.

## 10. Reconciliation, dependencies, and deletion

### Encryption engine protection

- Enforce `SecretEngine.spec` immutability through CEL validation.
- Add a protection finalizer to each encryption engine.
- When deletion is requested, check for referencing `EncryptedSecret` resources across its reference scope.
- Keep the finalizer while references exist, and periodically requeue.
- Remove the finalizer when no references remain.
- The race where a new reference is created during the final check is explicitly accepted for the initial release; reject terminating encryption engines in the Generator and document this limitation.

### Receiver reconciliation

A receiver is the unit of reconciliation for push delivery. Changes to the receiver, the referenced encrypted secret, or a monitored destination should cause reconciliation. Use a field index on `spec.encryptedSecretRef.name` for efficient mapping. If references are namespaced, include namespace in lookup logic.

The controller should:

- Be idempotent and retry transient failures.
- Avoid stale-source writes during rapid updates.
- Track `status.observedGeneration`, source version, and Ready conditions using valid Kubernetes condition fields.
- Define cleanup semantics when a receiver or source secret is deleted (for example, retain or delete a pushed destination).
- Never include decrypted data in status or events.

## 11. Codebase and deployment

A single Go binary supports two commands:

```bash
secrets-manager generator
secrets-manager supplier
```

One container image is deployed as two Kubernetes Deployments with distinct ServiceAccounts, RBAC permissions, runtime configuration, and scaling policies.

Suggested repository layout:

```text
secrets-manager/
├── cmd/secrets-manager/main.go
├── api/v1alpha1/
├── internal/
│   ├── generator/          # REST server and generation workflows
│   ├── supplier/           # controller, HTTP API, caller auth
│   ├── generation/         # KeyValue, Random, extension points
│   ├── encryption/         # shared crypto and SecretEngine adapters
│   └── receiver/           # delivery adapters
├── frontend/
│   ├── src/
│   ├── package.json
│   └── dist/
├── config/
│   ├── crd/
│   ├── rbac/
│   └── deployments/
├── go.mod
└── Dockerfile
```

The frontend is built by a frontend toolchain (such as Vite) and embedded into the Go binary with `go:embed`; Generator serves the static assets and REST API from the same origin.

## 12. Security requirements

- Only privileged users or controllers may create, update, patch, or delete `SecretReceiver` grants.
- Authenticate Generator users and authorize namespace, generator, encryption engine, and secret operations server-side.
- Keep Supplier's KMS/decryption permissions as narrow as practical.
- Verify TokenReview results; do not trust unverified JWT claims supplied by callers.
- Use HTTPS for Caller delivery and frontend access; use dedicated token audiences when feasible.
- Ensure the system cannot be used to create receivers that expose privileged secrets to unauthorized destinations.
- Never log plaintext values, bearer tokens, wrapped/unwrapped data-encryption keys, or cryptographic material.
- Treat Kubernetes audit logs, admission requests, traces, error messages, backups, and metrics as potential data-exposure channels.
- Ensure external destinations have explicit drift, overwrite, and deletion policies.
- Test authorization revocation behavior, including delays from informer caches.

## 13. Open design decisions

These items were **not yet agreed** and should be resolved before finalizing API schemas:

1. **Scope:** Are `SecretGenerator` and `SecretEngine` namespaced or cluster-scoped?
2. **Encryption backends:** Is age the initial supported method, and which additional encryption engines should be supported later? Confirm the set of supported bucket providers and their authentication configuration.
3. **Provider set:** Which encryption backends and receiver targets are required for v1?
4. **Frontend authentication:** How will browser users authenticate to Generator (OIDC, ingress auth, etc.) and how will Generator enforce Kubernetes-equivalent permissions?
5. **Caller token audience:** Accept default ServiceAccount tokens initially or require projected tokens with a dedicated audience?
6. **Caller API semantics:** JSON response shape, per-field permissions, and whether callers request by secret or receiver name.
7. **Rotation:** Which fields can be replaced, how versioning works, and whether older encrypted versions remain available.
8. **Push lifecycle:** Whether deleting a receiver removes its destination; behavior when destination is modified externally.
9. **SecretGenerator schema:** Define the supported JSON Schema subset and how the frontend renders and validates it alongside generator-specific configuration such as `spec.random`.
10. **Status design:** Conditions, source-version semantics, error classification, and retry policies.

## 14. Initial implementation plan

1. **Core APIs and cryptography:** Define CRD schemas for all four kinds; implement KeyValue generation and one encryption engine backend; support `EncryptedSecret` creation.
2. **Caller path:** Implement Supplier HTTP API, TokenReview authentication, receiver-based authorization, and on-demand decryption.
3. **Push delivery:** Implement the KubernetesSecret receiver, reconciliation/status, retries, and deletion semantics.
4. **Frontend:** Build namespace/generator/encryption-engine/secret selection and generator-aware forms; embed the built assets in Generator.
5. **Extensions:** Add Random generation, external targets (such as GCP Secret Manager), further encryption engine providers, and explicit rotation workflows.

*Examples are design sketches rather than finalized, installable CRD schemas.*
