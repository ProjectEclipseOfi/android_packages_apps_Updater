# EclipseOS OTA Server Setup

## Overview
The EclipseOS Updater app automatically checks for updates from your GitHub OTA repository.

## Repository Structure

Create a GitHub repository: `ProjectEclipseOfi/ota` with branch `eclipse-16`

```
ota/
├── README.md
├── device1/
│   ├── update.json
│   ├── changelog.md
│   └── EclipseOS-1.0-device1-OFFICIAL.zip
├── device2/
│   ├── update.json
│   ├── changelog.md
│   └── EclipseOS-1.0-device2-OFFICIAL.zip
```

## Update JSON Format

Each device folder must contain an `update.json` file:

```json
{
  "response": [
    {
      "datetime": 1730995200,
      "filename": "EclipseOS-1.0-device1-OFFICIAL-20241107.zip",
      "id": "abc123def456",
      "romtype": "OFFICIAL",
      "size": 1073741824,
      "url": "https://github.com/ProjectEclipseOfi/ota/releases/download/v1.0/EclipseOS-1.0-device1-OFFICIAL-20241107.zip",
      "version": "1.0"
    }
  ]
}
```

### Field Descriptions:

- **datetime**: Build date as UNIX timestamp (seconds since epoch)
- **filename**: Name of the update ZIP file
- **id**: Unique identifier (MD5 hash of the file)
- **romtype**: Build type (OFFICIAL, UNOFFICIAL, NIGHTLY, etc.)
  - Must match `ro.eclipse.releasetype` system property
- **size**: File size in bytes
- **url**: Direct download URL (use GitHub Releases for hosting)
- **version**: ROM version number
  - Must match `ro.eclipse.version` system property

## Hosting Updates

### Option 1: GitHub Releases (Recommended)
1. Create a release in your OTA repository
2. Upload the ROM ZIP file as a release asset
3. Use the direct download URL in `update.json`

### Option 2: External Server
- Host files on any web server
- Ensure HTTPS is enabled
- Update the `url` field accordingly

## Changelog Format

Create a `changelog.md` file for each device:

```markdown
# EclipseOS 1.0 Changelog

## November 7, 2024

### New Features
- Privacy-first features enabled by default
- Performance optimizations for better battery life
- Custom EclipseOS Launcher with gesture support

### Improvements
- Updated to Android 16 (LineageOS 23.0)
- Enhanced system stability
- Improved app launch times

### Bug Fixes
- Fixed notification issues
- Resolved camera crash on some devices
- Fixed Bluetooth connectivity problems

## Known Issues
- Minor UI glitches in dark mode
- Some third-party apps may need updates
```

## Testing

### Test Update Check:
```bash
adb shell am start -n org.lineageos.updater/.UpdatesActivity
```

### Manual Update Check:
```bash
adb shell setprop eclipse.updater.uri "https://raw.githubusercontent.com/ProjectEclipseOfi/ota/eclipse-16/{device}/update.json"
```

### View Logs:
```bash
adb logcat | grep Updater
```

## Automatic Update Checks

The app automatically checks for updates:
- **Daily**: Once per day (default)
- **Weekly**: Once per week
- **Monthly**: Once per month
- **Manual**: Only when user clicks refresh

Users can configure this in the Updater app settings.

## Build Properties Required

Ensure your ROM sets these properties in `vendor/eclipse/config/version.mk`:

```makefile
PRODUCT_PROPERTY_OVERRIDES += \
    ro.eclipse.version=1.0 \
    ro.eclipse.releasetype=OFFICIAL \
    ro.eclipse.device=$(LINEAGE_BUILD) \
    ro.eclipse.build.date=$(shell date +%s)
```

## Security

- Always use HTTPS URLs
- Verify file integrity with MD5/SHA256 checksums
- Sign ROM packages with your release keys
- Keep update server URLs secure

## Example Workflow

1. Build new ROM version
2. Generate MD5 hash: `md5sum EclipseOS-*.zip`
3. Upload to GitHub Releases
4. Update `update.json` with new version info
5. Commit and push to `eclipse-16` branch
6. Users will receive update notification within 24 hours

---

**EclipseOS** - Privacy First • Performance Optimized • Developer Friendly
