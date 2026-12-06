[English](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.md) · [简体中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hans.md) · [繁體中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hant.md) · [日本語](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ja.md) · [한국어](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ko.md)

# OpenType 0.1.12 (13)

维护版本：屏幕提问的隐私说明现在准确写清会发送什么，图片搜索的临时文件也会更安全地清理。

> **系统要求：macOS 26.0+ · Apple 芯片（arm64）**

## 新增与改进

- **屏幕提问的隐私说明更准确**：在「设置 → 屏幕提问 → 隐私与权限」中，现在会明确说明哪些内容会离开你的 Mac。提交时，选区图片和问题会发给你配置的 AI 服务；联网搜索生效时改发给 DeepSeek `deepseek-flash`。截图不存入「历史」，关闭「保存文字」后，新的历史记录只含统计。
- **图片搜索的临时文件更安全**：交给浏览器打开的那份包含截图的本机 HTML 文件，现在建立在按用户隔离的私有临时目录中（目录 `0700`、文件 `0600`），并且 OpenType 只处理自己生成的文件。残留文件会在启动时和每次新的搜索前清理，每个文件约两分钟后自动删除；同时拒绝符号链接，清理过程不会影响磁盘上的其他文件。
- **隐私文档同步更新**：五种语言的 README 与 `docs/privacy-and-security.md` 现在完整列出每一条网络去向——包括屏幕提问在联网搜索开启或关闭时、以及图片搜索经 Google Lens 或 Bing 上传时——并写明哪些数据留在本机。

## 系统要求

- **macOS 26.0 及以上**。
- **仅支持 Apple 芯片（arm64）**，不支持 Intel Mac。
- 需要在系统设置的「隐私与安全性」中授予**麦克风**、**辅助功能**、**输入监控**权限；使用屏幕提问还需要**屏幕录制**权限。
- 需要自备阿里云百炼或 DeepSeek（语音识别）的 API 密钥，以及所选大语言模型服务的 API 密钥。

## 安装与升级

如果你正在使用 0.1.3 或更高版本，可在应用内更新（设置 → 检查更新）。否则请下载 `OpenType-0.1.12-arm64.dmg`（或 `OpenType-0.1.12-arm64.zip`），将 `OpenType.app` 拖入「应用程序」文件夹，替换旧版本。

此版本使用自签名证书签名，未经 Apple 公证，因此首次启动时会被 Gatekeeper 拦截。可通过以下任一方式放行：

- 在「系统设置 → 隐私与安全性」中点击「仍要打开」；
- 或在终端中运行：

```bash
xattr -dr com.apple.quarantine /Applications/OpenType.app
```

> 只要升级时使用同一个证书签名，你已授予的辅助功能 / 输入监控权限就会保留。

## 下载

| 文件 | 说明 |
|---|---|
| `OpenType-0.1.12-arm64.dmg` | 磁盘映像，拖入「应用程序」即可（macOS 26.0+，arm64） |
| `OpenType-0.1.12-arm64.zip` | 压缩包，解压后得到 `OpenType.app`（macOS 26.0+，arm64） |
