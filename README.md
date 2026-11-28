# AOSPAAsteroids manifest (android-17 / 6.1 kernel)

Use this manifest for a fresh asteroids source checkout. It selects the
device, blobs, sm7635 kernel, modules, devicetrees, Nothing Camera, Dolby,
and ROM forks without a separate local manifest.

## Sync

    repo init -u https://github.com/fruity-aospa/manifest.git -b calcite-6.1
    repo sync

## Notes

- Base platform comes from AOSP/CLO/AOSPA remotes declared in `default.xml`
  (android-17.0.0_r1 / QSSI 12500 / AOSPA calcite).
- Source/CLO platform and app overrides live in `source.xml` (the `fru`
  remote defaults to `calcite`).
- Device bring-up (`device/nothing/asteroids`, `vendor/nothing/asteroids`,
  `hardware/nothing`, `kernel/nothing/sm7635*`, `vendor/nothing/camera`,
  `hardware/dolby`, and sm8650 HALs) lives in `asteroids.xml`.
- Do not add standalone local manifests that duplicate `source.xml` or
  `asteroids.xml`.

## calcite-6.1

- Device, blobs, `hardware/nothing`, `Launcher3`, and the sm7635 kernel
  family track `calcite-6.1` (kernel 6.1 stack on C5.0 blobs).
- Nothing Camera (`vendor/nothing/camera`) tracks `main` (git-lfs).
- Launcher3 carries QuickSpace (off by default).
