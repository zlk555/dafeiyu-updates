# 大肥鱼 · 更新源

本仓库是大肥鱼 Android 客户端（源码仓库：[zlk555/dafeiyu](https://github.com/zlk555/dafeiyu)）的应用内更新源。

- 更新清单：`update.json`
- 清单地址：<https://raw.githubusercontent.com/zlk555/dafeiyu-updates/main/update.json>
- 最新安装包：[Releases](https://github.com/zlk555/dafeiyu-updates/releases)

## 安装

- 支持 Android 10+；目标设备为 ColorOS 17 / Android 17。
- 首次侧载需允许「安装未知应用」；如遇 Android 17 开发者验证拦截，可使用电脑 `adb install -r dafeiyu-1.0.0.apk`。
- 应用内更新会校验 SHA-256、包名、版本号与签名证书，安装前需用户在系统界面确认。

## 更新机制

应用「设置 → 更新」默认读取 `update.json`。发布新版本时：

1. 构建新版本 APK（源码仓库 `scripts/build.sh`）并上传到本仓库对应 tag 的 Release；
2. 用 `scripts/make_update_json.py` 重新生成 `update.json`，提交到 `main` 分支；
3. 旧版本应用检查更新后即可下载并覆盖安装（同一签名，保留本地会话与设置）。
