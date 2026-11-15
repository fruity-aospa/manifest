# AOSPAAsteroids manifest (android-17 / 6.1 kernel)

Use this manifest for a fresh asteroids source checkout. It selects the
device, blobs, sm7635 kernel, modules, devicetrees and ROM forks, including
OmniJaws, without a separate local manifest.

## Sync

    repo init -u https://github.com/fruity-aospa/manifest.git -b calcite-6.1
    repo sync

## Notes

- Base platform comes from AOSP/CLO/AOSPA remotes declared by this
  manifest (android-17.0.0_r1 / AOSPA calcite).
- The `fru` remote defaults to `calcite`, including ParanoidSettings,
  Bluetooth, Telecomm, system/core and OmniJaws. Device and kernel branch
  overrides remain explicit in `default.xml`.
- Do not add the old `asteroids.xml` or `asteroids-weather.xml` local
  manifests; their projects are already declared here.

## calcite-6.1

- Device, blobs, hardware/nothing and the sm7635 kernel family track
  `calcite-6.1` (kernel 6.1 stack on C5.0 blobs).
- Nothing Camera lives in `hardware/nothing/camera` (git-lfs).
- Launcher3 carries QuickSpace (off by default).
