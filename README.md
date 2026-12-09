<p align="center">
  <img src="brand/logos/full/circle.png" width="180" alt="Cowlsly Labs">
</p>

<!-- cowlsly-labs-animated-banner -->
<p align="center"><img src="https://raw.githubusercontent.com/Cowlsly-Labs/cowlsly-labs-public-repository-template/cf6003f67e857e25a65debe9ced98c147dbd7ad2/assets/branding/animations/cowlsly-labs-beach-trio.gif" width="540" alt="Cowlsly Labs: Marla, Ussylia and Sascha on the beach" /></p>
<!-- /cowlsly-labs-animated-banner -->

# Cowlsly Labs Forbidden Library

A collection scaffold for learning from authorised app and website materials. The folders are prepared for future uploads; they do not contain decompiled apps or website collections yet.

**Status:** maintenance · **Version:** 1.1.0 · **Updated:** 2026-12-08

## Start a collection

1. Check that you have permission to obtain, decompile, retain and share the material, including third-party components.
2. Follow the [collection layout and intake guide](docs/architecture/collection-layout.md) to add an app or website consistently.
3. Review files for secrets and personal data before committing; keep restricted material outside this repository.

## Project structure

```text
  assets/res/<category>/<app>/       collected app assets
  docs/res/<category>/<app>/         app source, metadata and notes
  websites/assets/res/<category>/    website assets, grouped by site
  websites/docs/res/<category>/      website source, metadata and notes
  docs/architecture/                 layout and intake guidance
  app/                               existing Android starter scaffold
  assets/branding/, brand/logos/     existing Cowlsly Labs artwork
```

## Security and permissions

- **Data:** Collection folders are currently placeholders, not evidence that any app or site has been reviewed.
- **Permissions:** Obtain and record rights before adding third-party material. This repository's licence does not grant rights to third-party files.
- **Secrets:** Never commit credentials, private keys or personal data. See the intake guide for more detail.
- **Reporting a vulnerability:** See [SECURITY.md](SECURITY.md).

## Licence

Apache License 2.0 — see [LICENSE](LICENSE).

---

©2026 Cowlsly Labs.
