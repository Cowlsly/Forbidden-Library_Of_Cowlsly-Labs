<p align="center">
  <img src="brand/logos/master/cowlsly-labs-master-1024.png" alt="Cowlsly Labs" width="360">
</p>

# Cowlsly Labs Private Repository Template

The starting point for a new private Cowlsly Labs repository: README, licence, contribution and security files, plus the canonical brand assets.

**Status:** maintenance · **Version:** 1.1.0 · **Updated:** 2026-12-08

## What it is

A template repository for private work. Use it as the GitHub template for a new private project, then replace the README body, `PROJECT.yml`, the `docs/` examples and the `packages/` placeholder with the real thing.

It carries the same 21 brand assets as the public template under `brand/logos/`; the public template remains the pinned source for the rest of the estate.

## Quick start

**Prerequisites**

- Node.js 20+ (template check only)

```bash
gh repo create <org>/<name> --template Cowlsly-Labs/cowlsly-labs-private-repository-template --private
git clone https://github.com/<org>/<name>.git
cd <name>
```

Then edit `README.md`, `PROJECT.yml` and the files in `docs/`. The template check workflow runs on pull requests.

## Project structure

```text
  README.md, PROJECT.yml, LICENSE, SECURITY.md, CONTRIBUTING.md
  docs/             schema, template guidance and example documents
  packages/         placeholder package layout
  .github/          CI and issue/PR templates
  brand/logos/      the 21 canonical brand assets (master, simple, lockups)
```

## Security and permissions

- **Data:** Template content only; nothing produced by this repository is stored here.
- **Permissions:** None.
- **Secrets:** Never committed. Keep keys for a generated project in its platform secret store, not in the repository.
- **Reporting a vulnerability:** See [SECURITY.md](SECURITY.md).

## Licence

Apache License 2.0 — see [LICENSE](LICENSE).

---

©2026 Cowlsly Labs.
