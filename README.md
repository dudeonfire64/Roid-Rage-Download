# Roid Rage downloads

This public repository hosts approved playable Roid Rage builds and signed update metadata. The game source and signing keys remain private.

## Channels

- Development: playtest builds only. Build 003 is approved, with boss-only run upgrades.
- Stable: reserved for an approved milestone.

## Downloads
[GitHub Releases](https://github.com/dudeonfire64/Roid-Rage-Download/releases)

The Build 003 release is ready to receive the following three unchanged files:
- Roid_Rage_dev-0003.apk (Android)
- Roid_Rage_dev-0003_Windows_Portable.zip (Windows fresh install)
- Roid_Rage_dev-0003.pck (Windows launcher update)

Publish the release with tag `dev-0003` as a **pre-release**. The verification workflow will check the SHA-256 of all three release files before activating the signed development channel. Merely staging signed metadata does not activate the update. If verification fails, the channel remains unchanged.

The updater verifies signed metadata; never install files from an unrelated account or repository.
