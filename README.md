# 通用手机入口 V1

扫码打开局域网或互联网网站；主界面为扫码与后台应用两个图标 Tab，进入网站后全屏显示，连续返回两次回主界面，保留网页会话并可继续进入。网站通过限定的异步接口接入系统通知与生命周期。

[Android APK 与 iPhone IPA 已发布](https://github.com/gmono/html-world-phone-baseapp-v1/releases/tag/v0.1.0)。两端完整原生编译通过；APK 完成签名及 16 KiB 对齐，IPA 补齐同源码的 SwiftPM 外壳资源包后签名，原生程序未重新编译。签名、资源与上传后的 SHA-256 均通过核对；成品清单以 release.json 为准。

本公开仓库运行免费标准 GitHub Actions，以专用只读部署密钥从独立私有仓库拉取指定源码提交，在 runner 临时目录构建；这里提交工作流、说明、成品清单与校验文件。应用源码、源码归档、签名证书和口令不进入公开 Git 或 Release。只有仓库 owner 可以按完整 source_ref 手工启动构建。

当前最终外壳源码：f21524a61e802a5d9638bb5b3006401e8838d401。

- [构建进度](https://github.com/gmono/html-world-phone-baseapp-v1/actions/runs/48931307401)
- [正式安装包](https://github.com/gmono/html-world-phone-baseapp-v1/releases)

Android 目标为 ARM64、最低 Android 24；iPhone 目标为 ARM64、最低 iOS 15。指定 iPhone 描述文件覆盖一台设备；相同 Bundle ID 的应用不能并存。没有已授权真机的运行结果时，不把编译或签名校验当作扫码、系统手势和后台通知已验收。
