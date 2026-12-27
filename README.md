<div align="center">

<img src="docs/images/banner.png" width="320" alt="青译翻译">

# 青译翻译

所见所闻，即刻读懂。iPhone 本机离线翻译原型：屏幕翻译、智能镜头、实时语音字幕。

**中文** | [English](README_EN.md)

<p><a href="https://91vrvd.github.io/qingyi/"><b>观看宣传演示</b></a></p>

</div>

---

## 下载

**最新版本：`v0.1.0` · iOS（未签名 IPA）**

- [下载 Qingyi-0.1.0-iOS.ipa](https://github.com/91vrvd/qingyi/releases/download/v0.1.0/Qingyi-0.1.0-iOS.ipa) · [全部 Release](https://github.com/91vrvd/qingyi/releases/latest)
- 系统要求：iPhone，**iOS 26.0+**（翻译与画中画需真机运行）。
- 安装方式：未签名 IPA，已内置屏幕采集、分享扩展与桌面小组件 3 个扩展，并支持自动匹配侧载重签后的 Bundle ID 与 App Group。使用 **SideStore / AltStore / TrollStore / Sideloadly / ESign** 安装时**请保留扩展（不要勾选移除 Extensions / embedded）**；免费 Apple ID 若受限于 App ID 数量上限，可改用 TrollStore、LiveContainer 或 Xcode 编译安装。

## 功能一览

本软件是 iPhone 本地离线翻译应用，聚集了：**ReplayKit 授权屏幕翻译（Vision OCR 本机识别 + 画中画实时译文/大字幕）**、**智能镜头（相册/剪贴板/快捷指令截图原位译文、原生选字与保存）**、**实时语音字幕（麦克风与设备内录双语画中画字幕）**、**双离线翻译引擎切换（Google ML Kit 与苹果系统 Translation，覆盖 14 种语言）**、**多套界面主题与自定义壁纸**，以及**桌面小组件、系统分享扩展与快捷指令多入口**。

**v0.1.0 发布**：上线首个可下载未签名 IPA 安装包，优化侧载重签时的动态 App Group 与广播扩展 ID 兼容。

<p align="center">
  <img src="docs/images/smart-lens-demo.jpg" width="600" alt="智能镜头演示">
</p>

> 状态说明：个人技术原型，可编译安装到真机使用，尚未上架 App Store。

## 核心功能

- **屏幕翻译**：通过 ReplayKit 采集授权画面，本机 Vision OCR 识别并用画中画小窗实时显示译文。
- **智能镜头**：导入相册、剪贴板或快捷指令截图，在原图原位呈现译文并支持原生文字选择与保存。
- **语音翻译**：采集麦克风或设备内录声音，本机识别并持续生成双语画中画字幕。
- **双离线引擎**：默认 Google ML Kit（首次下载约 30 MB/语言），可切换苹果系统 Translation（支持 14 种语言）。
- **多入口**：桌面小组件、系统分享扩展与 App Intents 快捷指令，提供多套界面主题。

## 系统要求与构建

- iPhone，**iOS 26.0+**（需 Xcode 26+ 与 Apple ID 签名，翻译与画中画需真机测试）。
- 打开 `iOS/Lingjing.xcodeproj`，将四个 Target（`Lingjing`、`LingjingBroadcast`、`LingjingShare`、`LingjingWidget`）的 Team 与 Bundle ID / App Group 改为你自己的前缀后编译运行（代码已自动推导 `group.<主BundleID>` 与 `<主BundleID>.broadcast`）。

---

<p align="center">
  <a href="LICENSE">License</a> ·
  <a href="https://github.com/91vrvd/qingyi/issues">问题反馈</a> ·
  <a href="https://github.com/91vrvd">91vrvd</a>
</p>
