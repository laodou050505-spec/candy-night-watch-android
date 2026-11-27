# 万圣守糖夜 — Android Gradle 工程（Unity 导出）

本仓库是 Unity 工程用 Export Project 在本地导出的 Android Gradle 工程，供云端打包使用。
Unity 源码工程在 [candy-night-watch](https://github.com/laodou050505-spec/candy-night-watch)，本工程由其提交 `1e06693086a210b2c59c097e418faec6aa13115b` 导出。

- Unity 6000.5.5f1，脚本后端 IL2CPP
- IL2CPP 已预编译：libil2cpp.so 在 unityLibrary/src/main/jniLibs/arm64-v8a；Il2CppOutputProject 已移除，buildIl2Cpp 任务保留原样并在 unityLibrary/build.gradle 末尾禁用；清单见 .vibelab-prebuilt.json
- 目标架构只有 arm64-v8a，不导出调试符号（debugSymbolLevel none）
- compileSdk / targetSdk 36，minSdk 29
- 包名 `com.toybox.trickorfreeze`，版本 1.0.12（versionCode 12）

构建：`gradle :launcher:assembleRelease`（需设置 ANDROID_HOME），产物在 `launcher/build/outputs/apk/release/`。
`local.properties` 未提交。
