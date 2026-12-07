# 传送门增强 / TaplusEnhance

适用于小米 HyperOS 传送门的 LSPosed 增强模块。

## 功能

- **强制抓取**：普通抓取未获得内容时，识别长按位置的屏幕内容。
- **智能框选**：自动判断文字与图片，可拖动框选、双指缩放选区。
- **本地 OCR**：内置 PP-OCRv5 引擎，可在设备侧识别中英文。
- **识别卡片**：基于 Miuix Compose 的识别界面，横屏为悬浮小窗。
- **复制直达**：识别文字或复制内容命中规则后可打开对应应用。

## 使用

1. 安装本模块 APK。
2. 在 LSPosed 中启用模块，作用域勾选「传送门」（com.miui.contentextension）与「内容抓取服务」（com.miui.contentcatcher）。
3. 如需强制抓取，另勾选「系统框架」（system），重启设备加载 Hook。
4. 在传送门设置的「模块设置」中按需启用增强功能。

源码仓库：https://github.com/peacegm365/TaplusEnhance
