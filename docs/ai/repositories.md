# Rod repository registry

Template refs below record the public [Rod template at `ff0c5d2`](https://github.com/svetoch-dev/rod/tree/ff0c5d2636291268a5e5d8ecf6dc8f591f32a351), checked on 2026-11-12. Context branches contain the AI instructions under development, verified on 2026-11-30. Use these branches until context tags are selected. For code, follow the consuming repository's dependency refs. For shared context, follow its root `AGENTS.md`.

| Repository | Template code ref | Context branch | Agent instructions |
|---|---|---|---|
| [rod](https://github.com/svetoch-dev/rod) | [`ff0c5d2`](https://github.com/svetoch-dev/rod/tree/ff0c5d2636291268a5e5d8ecf6dc8f591f32a351), reference snapshot | — | No root `AGENTS.md` at the template ref |
| [rod-docs](https://github.com/svetoch-dev/rod-docs) | — | [`docs/rep-7-context-map`](https://github.com/svetoch-dev/rod-docs/tree/docs/rep-7-context-map) | [Shared `docs/ai/AGENTS.md`](https://github.com/svetoch-dev/rod-docs/blob/docs/rep-7-context-map/docs/ai/AGENTS.md) |
| [bazel-lib](https://github.com/svetoch-dev/bazel-lib) | [`v0.30.0`](https://github.com/svetoch-dev/bazel-lib/tree/v0.30.0) | [`docs/rod-ai-context`](https://github.com/svetoch-dev/bazel-lib/tree/docs/rod-ai-context) | [Root `AGENTS.md`](https://github.com/svetoch-dev/bazel-lib/blob/docs/rod-ai-context/AGENTS.md) |
| [tf-modules](https://github.com/svetoch-dev/tf-modules) | [`v0.26.0`](https://github.com/svetoch-dev/tf-modules/tree/v0.26.0) | [`docs/rod-ai-context`](https://github.com/svetoch-dev/tf-modules/tree/docs/rod-ai-context) | [Root `AGENTS.md`](https://github.com/svetoch-dev/tf-modules/blob/docs/rod-ai-context/AGENTS.md) |
| [helm-charts](https://github.com/svetoch-dev/helm-charts) | [`v11.8.2`](https://github.com/svetoch-dev/helm-charts/tree/v11.8.2), matches the submodule gitlink | [`docs/rod-ai-context`](https://github.com/svetoch-dev/helm-charts/tree/docs/rod-ai-context) | [Root `AGENTS.md`](https://github.com/svetoch-dev/helm-charts/blob/docs/rod-ai-context/AGENTS.md) |
| [rules_tf](https://github.com/ggramal/rules_tf) | [`841d00e`](https://github.com/ggramal/rules_tf/tree/841d00ec6a9d619e278c6adf37b343bda7f1a554), commit pin | — | No root `AGENTS.md` at the template ref |
| [rules_bin_tools](https://github.com/ggramal/rules_bin_tools) | [`d3fefc5`](https://github.com/ggramal/rules_bin_tools/tree/d3fefc59031fe28fcc41918f8e9df752c58c3c49), commit pin | — | No root `AGENTS.md` at the template ref |

Update template refs when the reference template changes its pins, and context links when the instruction branches or tags change. Sources: [`MODULE.bazel`](https://github.com/svetoch-dev/rod/blob/ff0c5d2636291268a5e5d8ecf6dc8f591f32a351/MODULE.bazel), [Terraform module source](https://github.com/svetoch-dev/rod/blob/ff0c5d2636291268a5e5d8ecf6dc8f591f32a351/terraform/environments/internal/k8s/main.tf.tpl), [Helm submodule gitlink](https://github.com/svetoch-dev/rod/tree/ff0c5d2636291268a5e5d8ecf6dc8f591f32a351/argocd/charts/infra).
