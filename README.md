# Tikora-UI-UX-References

Tikora reference collection — UI/UX, visual references, layouts, profiles, badges, design systems and accessibility.

Production source of truth: https://github.com/ravaunrichards/Tikora
Central directory: https://github.com/ravaunrichards/Tikora-References

Reference-only material. Preserve source attribution, pinned commit and original paths. Do not store secrets, credentials, customer data or unrelated projects.

## Retrieve all pinned references

Clone this repository with its pinned source collections:

```bash
git clone --recurse-submodules https://github.com/ravaunrichards/Tikora-UI-UX-References.git
```

If already cloned, initialize or refresh the pinned collections with:

```bash
git submodule update --init --recursive
```

See `manifests/SOURCE-MANIFEST.csv` for direct file migrations and pinned source commit records.

## Consolidated visual reference collection

The `references/Tikora-UI-UX/Screenshots/` directory contains the 520 visual assets migrated from the temporary `Temporary-Reference-` intake repository. All 520 destination Git blob IDs were verified against their source files. The complete SHA-256 audit is in [TEMPORARY-REFERENCE-IMAGE-MIGRATION.csv](manifests/TEMPORARY-REFERENCE-IMAGE-MIGRATION.csv).

The repository is a permanent category collection connected through the [Tikora-References master index](https://github.com/ravaunrichards/Tikora-References/blob/main/INDEX.md). Temporary intake repositories are not dependencies.
