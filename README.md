# OTA Updates Hosting

Structured OTA manifest repository for **ULT1MATE Updates** across multiple devices and ROM projects.

## Directory Structure

```text
<device>/
└── <project>/
    ├── ota.json        # Machine-readable OTA manifest consumed by Settings
    └── changelog.md    # Human-readable release notes
```

### Current Projects
- `gts9u/COS17/` — ColorOS 17 Global Port for Samsung Galaxy Tab S9 Ultra (`gts9u`)

## Manifest URL Format

Point `ro.ult1mate.ota.url` (in `/system/build.prop`) or **Settings → Software update → OTA manifest URL** to:

```text
https://raw.githubusercontent.com/CyberK1911/OTA-Updates-Hosting/main/<device>/<project>/ota.json
```

For `gts9u/COS17`:
```text
https://raw.githubusercontent.com/CyberK1911/OTA-Updates-Hosting/main/gts9u/COS17/ota.json
```

## Publishing a New Update

1. Upload the flashable `.zip` to SourceForge.
2. Update `<device>/<project>/ota.json`:
   - Increment `build_run` (compared against `ro.ult1mate.build.run` on the device).
   - Set `url` to the SourceForge direct download link (`.../files/<filename>.zip/download`).
   - Update `version`, `filename`, `size_bytes`, `sha256` (optional), and `changelog`.
3. Commit and push to `main`.
