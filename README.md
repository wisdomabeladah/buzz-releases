# BUZZ Releases

Official public downloads for apps by Wisdom Abel. APK files are published as
GitHub Release assets (permanent links, no expiry) with SHA-256 checksums.

## Latest builds (28 Dec 2026)

| App | Version | Size | SHA-256 |
|---|---|---|---|
| BUZZ VPN | v2.12.9 | 46,442,390 bytes | `817c2bc1458724b1f924662bc56a7556bf803dcf4c47f7936b446f0c42261aef` |
| Game Editor (Android) | v1.0.19 | 7,377,961 bytes | `08764d696b9863b8b4d0e3e3cabe92dc1ab8ca8ab6d9bdcc195bf262bd992991` |
| ZDesigner (ZGameEditor Android) | v5.1 | 5,120,710 bytes | `80ee7e17dcb00404d55c85e228b2ff3a1b71b05dac443a2ecde63e05b418c36a` |
| Muse2Gate Personal | v1.0 | 37,760 bytes | `c7e14926c6285383c01ef6c69e3d46df463f348267dfa0602d61f67e43f88afb` |

Download from the **Releases** page of this repository. Verify a download with
`sha256sum <file>.apk` and compare with the table / `checksums.txt` asset.

## Publishing a new release

1. Releases → Draft a new release.
2. Tag: `<app>-v<version>` (e.g. `buzz-vpn-v2.12.9`).
3. Title: `<App> <version>`.
4. Attach the APK and an updated `checksums.txt`.
5. Publish. The `verify-release` workflow then downloads the assets and checks
   every SHA-256 in `checksums.txt` automatically.

Source code, signing keys and tokens never belong in this repository.
