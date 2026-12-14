# MuseLite-iOS16

给 **iOS 16** 用的 muse.ai 网页壳 App。官方 Muse App 要求 iOS 18，上游的 MuseLite 要求 iOS 17，这个版本把门槛降到了 **iOS 16.0**，已在 iPhone 14 Pro / iOS 16.3 上实测可通过巨魔安装。

它不是 Meta 官方 App，也不是官方 App 的修改版：本质是一个全屏 WKWebView，加载官方网页版 https://muse.ai ，登录状态保存在 WebView 的 cookie 存储里，关掉重开不用重新登录。

## 和上游的区别

上游项目是 [QAQ60/MuseLite](https://github.com/QAQ60/MuseLite)，经 [9178djid/MuseLite](https://github.com/9178djid/MuseLite) 修复了若干问题（长按选取、附件下载、空间加载、键盘发送键等）。本仓库在此基础上只做 iOS 16 适配：

1. **部署目标 17.0 → 16.0**（`project.yml` 三处），Bundle ID 改为 `com.qaq60.muselite16`。
2. **构建工具链降级**：GitHub Actions 改用 `macos-15` + Xcode 16.4（iOS 18 SDK）。上游用 Xcode 26 / iOS 26 SDK 编译的二进制，即使改低版本号，iOS 16.3 也拒绝注册（巨魔安装报错误 181），必须用旧工具链重新编译。
3. **修复 iOS 16 启动闪退**：初始导航时 `WKFrameInfo.request` 在 iOS 16 上为 nil（Swift 声明为非空），直接读取会触发桥接陷阱崩溃；改为 KVC 安全读取。
4. App 图标以 base64 文本存放在仓库里，构建时由 workflow 还原成 PNG（方便通过只支持文本的推送方式维护仓库）。

## 构建

推送到 `main` 会自动触发 GitHub Actions（`.github/workflows/build.yml`），产出未签名 IPA：

- 环境：`macos-15`，Xcode 16.4，XcodeGen 生成工程
- `xcodebuild archive`，`CODE_SIGNING_ALLOWED=NO`
- 产物：`MuseLite-unsigned.ipa` + `checksum.txt`（SHA-256），在构建页面底部的 Artifacts 里下载
- 手动 Run workflow 并填写 tag 时，会同时发布一个 Release

本地构建需要 Mac + Xcode 16.x：装好 XcodeGen 后 `xcodegen generate`，打开生成的工程即可。

## 安装

IPA 未签名，需要自己签名或用巨魔安装：

- **巨魔（TrollStore）**：把 IPA 传到手机，用巨魔打开安装即可，无需证书、不过期。
- **Sideloadly / AltStore 等**：用自己的 Apple ID 签名安装，免费账号 7 天需刷新一次，装好后在「设置 → 通用 → VPN 与设备管理」里信任证书。

打开 App 后用 Meta 账号登录 muse.ai 即可。

## 已知限制

- 没有推送通知：网页壳没有 APNs 通道，Muse 的回复和定时提醒不会弹窗，这是 iOS 对网页壳的限制。
- 内核与 Safari 相同（系统 WebKit），网页本身在旧系统上的兼容性问题壳也解决不了；UA 伪装成 Safari 17，只能绕过按版本号拦截的情况。
- 附件菜单的自定义 UI 需要 iOS 18.4+，iOS 16 上走系统默认的文件/照片选择。

## 致谢与声明

- 原始项目：[QAQ60/MuseLite](https://github.com/QAQ60/MuseLite)
- 修复版上游：[9178djid/MuseLite](https://github.com/9178djid/MuseLite)（本仓库基于其 v1.0.9 源码）
- 本项目与 Meta 无关，Muse 及相关标识归其权利方所有；仅供个人学习与自用。
