# rod-docs

## Shared Rod context

Read the [shared rules](docs/ai/shared-rules.md), [context map](docs/ai/map.md), and [repository registry](docs/ai/repositories.md) at the same ref as this guide. The current context branch is `docs/rep-7-context-map`.

## Purpose

This repository owns Rod project documentation, architecture and operating guides, Rod Enhancement Proposals (REPs), and shared agent context.

## Repository map

- For shared agent context, start in [`docs/ai/`](docs/ai/README.md).
- For proposals, start in [`docs/proposals/`](docs/proposals/README.md).
- For other documentation, use the [documentation entry point](docs/README.md) and read the guide and examples for the affected topic.

## Local rules

Keep project-wide guidance in this repository. For module interfaces and product configuration, use the owning repository identified in the registry to verify the behavior you document.

## Checks

Check the changed Markdown links and headings, then run `git diff --check`.
