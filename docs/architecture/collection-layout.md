# Collection layout and intake

**Purpose:** Organise authorised material for learning. **Status:** Folder scaffold only; no decompilation or automated processing is provided.

## Shared layout

Use the same categories for every app and website. Collection paths are category-first, so files from different subjects remain separate:

```text
assets/res/<category>/<app>/<version>/...
docs/res/<category>/<app>/<version>/...
websites/assets/res/<category>/<site>/<version>/...
websites/docs/res/<category>/<site>/<version>/...
```

For example, `assets/res/drawable/Aether-Debug/`, `assets/res/drawable/Verdroid/`, `assets/res/audio/Aether-Debug/`, `websites/assets/res/drawable/` and `websites/docs/res/source-codes/` are available in the scaffold. A site named `Example-Site` would use `websites/assets/res/drawable/Example-Site/<version>/` and the corresponding documentation categories.

Use one stable, case-sensitive subject name across all categories. The prepared app names are `Aether-Debug`, `Lettuce`, `Chat-Gpt`, `Verdroid`, `Kindroid`, `Laria`, `Agent`, `Open-assistant`, `dev-Tools`, `Shizuku+` and `Termux`. For a new subject, choose a descriptive, filesystem-safe name, avoid collisions and create it under **every** category below. Do not silently rename existing subjects. Put each release or capture in a consistent version folder, such as `1.0.0` or `2026-12-09`, under every populated category; keep different versions separate. Within it, preserve meaningful original subpaths, resource qualifiers and filenames.

### Asset categories

Under `assets/res/` and `websites/assets/res/`:

| Category | Intended contents |
| --- | --- |
| `drawable` | Drawables, icons, vector graphics and their variants |
| `audio`, `video` | Sound and video files |
| `images` | Other images, photos and screenshots |
| `fonts` | Font files |
| `animations` | Animation resources |
| `color`, `layout`, `menu`, `mipmap`, `values`, `xml` | Corresponding resource definitions and variants |
| `raw` | Other raw resources, retaining original paths |
| `other` | Assets that do not fit above; explain them in notes |

These are library categories, not Android build resource directories. For instance, retain `drawable-hdpi` as a subfolder inside a version of `drawable`, and retain original `res/raw` paths when categorising audio or video.

### Documentation and code categories

Under `docs/res/` and `websites/docs/res/`:

| Category | Intended contents |
| --- | --- |
| `source-codes` | Authorised source or decompiled code, including original package paths |
| `manifests` | App manifests or website manifests |
| `configs` | Non-secret configuration and build metadata |
| `native-libraries` | Authorised native libraries or their source |
| `metadata` | Source, version, capture date, tool and provenance records |
| `licences` | Applicable licences, copyright and attribution notices |
| `notes` | Research notes, categorisation decisions and limitations |

## Adding a new app or website

1. Confirm authority to acquire, decompile, store **and share** each component. Review applicable licences, terms and third-party rights; do not assume the repository licence grants those rights. If permission is unclear, do not upload the material.
2. Create the subject folder under every asset and documentation category in the appropriate app or website tree. Git does not track empty folders: retain `.gitkeep` in empty categories and remove it when real files are added.
3. Create a version or capture folder in each populated category. Sort files according to the tables above without overwriting existing versions. Preserve original paths within the version folder and note any transformations.
4. In `metadata/<subject>/<version>/`, record the original source and version, acquisition or capture date (UTC), tools and versions used, rights/permission basis, and any changes or missing material. Keep licence and attribution files in the matching `licences/` folder and update [third-party notices](../../THIRD_PARTY_NOTICES.md) as appropriate.
5. Before committing, review the entire upload for credentials, signing keys, tokens, private data and sensitive configuration. Do not commit them, even if a file is ignored. Use a separate access-controlled location for restricted material and do not link to private data or log secrets.
6. Review the staged files, rights and provenance. The existing `.gitignore` excludes some file types, including APKs, keys, databases and logs; do not force-add excluded or sensitive files. Investigate size, licensing and storage constraints before adding large binaries.

The existing `app/` Android starter and Cowlsly Labs branding directories are separate from these collections. The scaffold does not grant permission to access a service, bypass access controls, or publish third-party material.
