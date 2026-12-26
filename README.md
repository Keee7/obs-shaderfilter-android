# obs-shaderfilter for OBS for Android

**English** · [简体中文](README_CN.md) · [Plugin Directory](https://keee7.github.io/OBS-for-Android-Plugins/?lang=en)

Android arm64-v8a port of [exeldro/obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter) for [OBS for Android](https://github.com/Keee7/OBS-for-Android).

- Version: `2.6.1`
- Upstream commit: `a6c078c`
- Tier: Pure-C / Tier 1, ABI v1, NDK r30
- Notes: All 164 bundled example shaders are patched via `gles-shaders.patch` for OpenGL ES 3.2 strict typing and built-in compatibility
- License: GPL-2.0-or-later

## Installation

Download the `.obsplugin` archive from [Releases](https://github.com/Keee7/obs-shaderfilter-android/releases):

1. Open the `.obsplugin` file directly with OBS for Android.
2. Or import it inside OBS for Android via **Tools → Plugin Manager → Import Plugin**.

Restart OBS for Android to apply.

## Building from Source

1. Clone upstream into `src/` at commit `a6c078c` and apply both patches:
   ```bash
   git clone https://github.com/exeldro/obs-shaderfilter.git src
   git -C src checkout a6c078c
   git -C src apply ../android-support.patch
   git -C src apply ../gles-shaders.patch
   ```
2. Build `src/CMakeLists.txt` with Android NDK r30 and OBS for Android Plugin SDK.
3. Package `obs-shaderfilter.so` and `src/data/` using `scripts/pack-obsplugin.py` from OBS for Android.
