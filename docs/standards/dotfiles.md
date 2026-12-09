# Reusable Cowlsly dotfiles

Imported from the canonical private Cowlsly/.DotFiles repository, revision df693898a26610f9c07ea74c11f375401fc70025.

- .Prompt-Magic_001 and .config/cowlsly/universal-agent-workflow.md: explicitly load for agent tasks via AGENTS.md.
- .bash_aliases and .inputrc: optional shell preferences; not installed automatically.
- .cowlsly-devcontainer.json and .devcontainer/devcontainer.json: mobile-friendly Node-based development container defaults. Adapt image/features to the project; Android builds require a suitable JDK/Android SDK configuration. Starting a Codespace may consume quota.
- .gitignore and git/gitignore-template: local-state/credential exclusions; not a substitute for secret scanning.

No automated bootstrap, push, merge, host configuration or recurring jobs are enabled by these files. Review project-specific configurations and update only on a deliberate, verified sync.

Additional baseline: `.editorconfig` (formatting), `.gitattributes` (line endings/binary types), `.dockerignore` (build context exclusions), and `docs/architecture/container-profiles.md` (toolchain selection). No automatic execution.
