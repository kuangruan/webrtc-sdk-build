# WebRTC-SDK M150 H.265 fork

This repository builds mobile WebRTC-SDK packages from the forked source
repository:

- Source: `https://github.com/kuangruan/webrtc-sdk`
- Branch: `m150_release`
- Base: upstream `webrtc-sdk/webrtc` `m150_release` commit
  `45da21b2e48019b9b7c4ef158e73aad7cfb7793e` (`150.7871.10`)
- Fork commit: force `rtc_use_h265 = true` in `webrtc.gni` and pass explicit
  `rtc_use_h265=true` GN flags in `scripts/build.py`.

The source fork keeps the complete upstream commit history, so future upstream
updates remain mergeable.

## Updating upstream

```bash
# In a full clone of kuangruan/webrtc-sdk
git remote add upstream https://github.com/webrtc-sdk/webrtc.git
git fetch upstream m150_release
git checkout m150_release
git merge upstream/m150_release   # keep rtc_use_h265 = true in webrtc.gni
git push origin m150_release

# In kuangruan/webrtc-sdk-build
python3 scripts/release.py set-version 150.7871.xx --commit <new-fork-sha>
git commit -am "Pin VERSION to <new-fork-sha>" && git push
```

Then run the **h265-mobile** GitHub Actions workflow with `platform=android`,
`ios`, or `all`. The iOS build defaults to `ios_slices=arm64-device`, producing
a real-device-only `WebRTC.xcframework.zip` (no simulator slices) for the
Flutter app; choose `ios_slices=all` only when simulator slices are needed.
Packages are uploaded as `android-h265` and `ios-h265` artifacts (renamed
`libwebrtc.aar` and `WebRTC.xcframework.zip`).
