# Roid Rage downloads

This public repository hosts approved playable Roid Rage development builds and signed update metadata. Game source, build scripts, and signing keys stay private.

## Downloads

[GitHub Releases](https://github.com/dudeonfire64/Roid-Rage-Download/releases)

Approved releases are published by the private build pipeline. It checks the Android signing certificate, tests both platform paths, uploads the three playable files, verifies the public downloads, and only then activates the signed development channel.

- APK: Android installation or in-place update
- Windows Portable ZIP: fresh Windows installation
- PCK: Windows launcher update payload

Existing supported launchers/apps check the signed development channel on startup. Android requires confirmation through the Android installer. Unverified files and metadata are rejected.

## Channels

- Development: approved playtest releases, not stable.
- Stable: reserved for an explicitly approved milestone.

Archived Build 003 checksums and signed metadata under `pending/` are preserved for the original Drive artifacts only. The legacy manual verification workflow is no longer triggered automatically; the approved private publisher owns new activations. A newly rebuilt, not-yet-published Build 003 may have different binary hashes from the previous Drive export. Do not mix files from those sets.
