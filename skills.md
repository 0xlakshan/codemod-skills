---
name: codemod
description: >-
  A comprehensive skill guide for Codemod.com — the platform and CLI for
  automating large-scale code transformations, migrations, and refactors.
version: 2026.02.02
tags:
  - codemod
  - cli
  - workflow
  - registry
  - campaigns
  - insights
  - automation
  - enterprise
---

# Codemod Skill Guide (Comprehensive)

## 1. Overview

Codemod provides a **full-stack system** for automating code maintenance and large-scale transformations. It offers tools that cover the entire lifecycle of a code migration:

- **CLI toolkit** — scaffold, test, execute, and publish codemods locally. :contentReference[oaicite:1]{index=1}
- **Registry** — discover and reuse shared codemods from the community. :contentReference[oaicite:2]{index=2}
- **Workflows** — orchestrate complex, multi-step transformations. :contentReference[oaicite:3]{index=3}
- **Studio & MCP** — AI-assisted creation and refinement of transformation rules. :contentReference[oaicite:4]{index=4}
- **Campaigns & Insights** — centralized orchestration and tracking for enterprise migrations. :contentReference[oaicite:5]{index=5}

Codemod is useful for upgrading libraries, enforcing standards, refactoring APIs, addressing compliance concerns, i18n transitions, monorepo consistency, and post-M&A cleanup. :contentReference[oaicite:6]{index=6}

**Primary audiences** Agents should support:

- Individual developers automating repetitive refactors.
- Platform teams coordinating organization-wide migrations.
- Engineering leaders tracking transformation progress and impact.

---

## 2. Core Concepts

### 2.1 Codemod CLI

The CLI (`npx codemod`) is the entry point for interacting with Codemod locally:

**Common commands:**

| Command | Purpose |
|---------|---------|
| `codemod init` | Scaffold a new codemod project. :contentReference[oaicite:7]{index=7} |
| `codemod workflow run` | Execute a workflow from a directory or workflow file. :contentReference[oaicite:8]{index=8} |
| `codemod jssg run` | Run a single AST-grep transformation quickly. :contentReference[oaicite:9]{index=9} |
| `codemod publish` | Publish your package to a registry. :contentReference[oaicite:10]{index=10} |
| `codemod search` | Search the registry for codemods. :contentReference[oaicite:11]{index=11} |
| `codemod login/logout` | Authenticate to and from a registry. :contentReference[oaicite:12]{index=12} |

**Transforms and testing:**

- `jssg` commands help you run or test AST-grep based codemods during development. :contentReference[oaicite:13]{index=13}
- Use `--dry-run` to preview changes without applying them. :contentReference[oaicite:14]{index=14}

---

### 2.2 Workflows

Workflows are YAML specifications (`workflow.yaml`) that describe a **directed graph of steps**:

**Workflow structure:**

```yaml
version: "1"
state:
  schema: []
params:
  schema: {}
templates: []
nodes: []
