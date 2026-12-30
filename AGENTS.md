# Client guidance

Inert client scaffold. The product name and interface remain open. Separate personal preferences from interoperability. No endpoints, toolkit assumptions or account behaviour.

Work on scoped documentation and maintenance autonomously. Ask maintainers before defining behaviour, policy, licensing or publishing. Inspect git status and git worktree list. Use your assigned checkout or create a unique branch with git worktree add -b codex/slug ../task-slug HEAD from a clean base. Never nest worktrees, switch a shared checkout or merge another task.

Markdown and Blood sources, manifests and lockfile are authoritative. Exclude generated output, keys and private context. Validate from the repository root with `./check`. Review staged files individually. Report base, scope, check results, open issues and cross-project effects without disclosing confidential details. Leave integration to the coordinator.
