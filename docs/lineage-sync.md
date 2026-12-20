# LineageOS platform sync

This repository is a **device tree + patch series + build scripts**. It does **not**
vendor a full Android/LineageOS platform tree. Platform updates arrive when the build
syncs official LineageOS; they are not cherry-picked into `patches/` here.

## How Lineage is pinned

| Piece | Mechanism | Notes |
| --- | --- | --- |
| LineageOS platform | Floating branch `lineage-23.2` | `repo init -u https://github.com/LineageOS/android.git -b lineage-23.2` (`LINEAGE_BRANCH` in `scripts/build/buildserver-pipeline.sh`, `scripts/ci/hcloud-build.sh`, `scripts/ci/check-patches.sh`) |
| Device / vendor | Uploaded by build scripts | Not in a local manifest; see `scripts/ci/hcloud-build.sh` |
| MindTheGapps | SHA pin | `manifests/flavors/gapps.xml` (`revision=` on `baklava`) |
| roomservice | None | No `roomservice.xml` / default roomservice in this tree |

There is **no** SHA pin for `frameworks/*`, `system/*`, `vendor/lineage`, or other
platform projects. A fresh `repo sync` on `lineage-23.2` is what moves the platform.

Custom e-ink and device fixes live under `patches/` and are applied with
`scripts/ci/apply-patches.sh` after sync. Keep those series applying on tip
(`scripts/ci/check-patches.sh`).

## Product policy (unchanged by platform sync)

- **gapps only:** `HIBREAK_FLAVOR` must be `gapps` (`device/bigme/hibreakpro/device.mk`).
- **No Jelly:** `PRODUCT_PACKAGES_REMOVE += Jelly` (WebView stays).

## Official lineage-23.2 tip (checked 2026-12-20 Asia/Shanghai)

Builds that sync tip of `lineage-23.2` already include the December 2026 ASB string and
the mid-December trust-store / profiles UX changes that showed up on official nightlies
around `20261216`–`20261219`. Observed tips:

| Project | Tip SHA (short) | What landed |
| --- | --- | --- |
| `LineageOS/android` (manifest) | `34807ee` | `manifest: Forks for 2026-12 ASB` |
| `android_vendor_lineage` | `6525640` | `release: Bump Security String to 2026-12-01` → `RELEASE_PLATFORM_SECURITY_PATCH=2026-12-01` |
| `android_system_ca-certificates` | `41c76cd` | NSS 3.117/3.124 root updates; remove Entrust / emSign G1 / Chunghwa / NetLock |
| `android_external_conscrypt` | `f7f98a6` | Matching APEX / conscrypt CA updates |
| `android_packages_apps_LineageParts` | `db85a9f` | Warn before disabling lock screen from a profile |

### Gerrit (lineage-23.2)

- Security string: [511754](https://review.lineageos.org/c/LineageOS/android_vendor_lineage/+/511754/)
- NSS / CA store: [519973](https://review.lineageos.org/c/LineageOS/android_system_ca-certificates/+/519973), [519974](https://review.lineageos.org/c/LineageOS/android_system_ca-certificates/+/519974) (+ matching conscrypt)
- Profiles lock warning: [520499](https://review.lineageos.org/c/LineageOS/android_packages_apps_LineageParts/+/520499)

December 2026 ASB (platform) is **not missing** on tip; it was already in official
nightlies before the 20261219 trust-store polish cut. Vendor ASB items tied to closed
GPU/SoC blobs remain stock/device-side and are out of scope for this repo.

## In-repo pins checked with this note

- MindTheGapps `baklava` tip == `manifests/flavors/gapps.xml` revision
  `f8cdcffc2fb9181b8cc5a9b02d4b5908b64e5cdd` (no bump needed).
- No platform SHAs to move in this repository; next cloud/local build that runs
  `repo sync` on `lineage-23.2` picks up the table above.

## Out of scope here

- Cloning or committing LineageOS platform sources into this GitHub repo
- Re-implementing NSS / LineageParts / ASB as `patches/*` when tip already has them
- Updating Bigme vendor/kernel/firmware for vendor ASB blobs
