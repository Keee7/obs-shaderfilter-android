# obs-shaderfilter for OBS for Android

[English](README.md) · **简体中文** · [插件目录](https://keee7.github.io/OBS-for-Android-Plugins/?lang=zh)

[exeldro/obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter) 的 Android arm64-v8a 移植版，适配 [OBS for Android](https://github.com/Keee7/OBS-for-Android)。

- 版本：`2.6.1`
- 上游提交：`a6c078c`
- 插件级别：Pure-C / Tier 1，ABI v1、NDK r30
- 说明：已通过 `gles-shaders.patch` 修复全部 164 个内置示例着色器的 OpenGL ES 3.2 严格类型与内置函数冲突问题
- 许可证：GPL-2.0-or-later

## 安装

从 [Releases](https://github.com/Keee7/obs-shaderfilter-android/releases) 下载 `.obsplugin` 安装包：

1. 直接点击 `.obsplugin` 文件，选择 OBS for Android 打开导入。
2. 在 OBS for Android「工具 → 插件管理器 → 导入插件」中选择该文件。

导入后重启 OBS for Android 生效。

## 从源码构建

1. 拉取上游源码到 `src/`，检出 `a6c078c` 并应用补丁：
   ```bash
   git clone https://github.com/exeldro/obs-shaderfilter.git src
   git -C src checkout a6c078c
   git -C src apply ../android-support.patch
   git -C src apply ../gles-shaders.patch
   ```
2. 使用 Android NDK r30 与 OBS for Android Plugin SDK 编译 `src/CMakeLists.txt`。
3. 使用主仓 `scripts/pack-obsplugin.py` 打包 `obs-shaderfilter.so` 与 `src/data/`。
