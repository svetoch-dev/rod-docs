# Rod context map

This map shows how a consuming repository uses the shared Rod components.

| Consumer → shared component | What flows between them |
|---|---|
| Product build → `bazel-lib` | The product supplies configuration and templates. Shared Bazel macros generate files and define build and infrastructure targets in the product. |
| Product Terraform root → `tf-modules` | The root selects reusable modules through `source`, supplies arguments, and reads their declared outputs. |
| Argo CD → `helm-charts` | Argo CD renders shared charts with product environment configuration and values to produce Applications and Kubernetes manifests. |

Start in the consuming repository for product configuration, GitHub Actions workflows, and dependency selection. Use the [repository registry](repositories.md) to find the owner of shared code and its instructions. Resolve external tooling from the affected repository's dependency declarations.

Link to this map and the [shared rules](shared-rules.md) from `Shared Rod context` in the local `AGENTS.md`. Keep paths and task entry points for the repository itself in its local map.
