# UI/UX reference link repair — 2026-12-16

- All 1,531 December intake paths resolve to permanent destinations with exact Git blob SHA matches.
- 440 unique files are physically present under `references/imported/` and SHA-verified.
- 917 records were exact matches already present; 174 duplicate entries resolve to identical permanent files.
- Recursive Git tree validation found zero missing intake destination paths and zero SHA mismatches.
- The Temporary-References-1, Temporary-References-2 and legacy Reference upstream repositories currently return GitHub 404.
- Their broken submodule entries and gitlink paths have been removed. The UI/UX repository now clones without submodule initialization.
- Original source commit IDs, paths, blob SHAs and destination mappings remain in the permanent manifests.
- The legacy Reference source has 438 exact permanent copies; 81 remain unavailable and explicitly marked in the production manifest.
