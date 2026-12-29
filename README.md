# KK Launcher Repository (Remote Content CDN)

Public read-only declarative JSON content repository powering **KK Launcher** (zero executable code, Play-Store-safe).

## Structure
- \/launchers\ — 9 brand-inspired launcher style JSON packs (\ios\, \oneplus\, \
othing\, \hyperos\, \coloros\, \oxygenos\, \oneui\, \xos\, \og\)
- \/icons\ — Declarative KK Icon Packs (\ios\, \oneplus\, \
othing\, \hyperos\, \custom\)
- \/widgets\ — Native KK Widget descriptors + stock-compatible metadata
- \/manifest/manifest.json\ — Master versioned index with SHA-256 checksums, compatibility, enable/disable flags & release notes
- \.github/workflows/validate-manifest.yml\ — Automated CI rejecting executables, unsafe URLs, broken JSON, or checksum mismatches.