[English](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.md) · [简体中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hans.md) · [繁體中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hant.md) · [日本語](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ja.md) · [한국어](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ko.md)

# OpenType 0.1.12 (13)

A maintenance release: Screen Ask now explains exactly what it sends, and Image Search cleans up its temporary files more safely.

> **macOS 26.0+ · Apple Silicon (arm64)**

## What's new

- **Accurate Screen Ask privacy text**: Settings → Screen Ask → Privacy & Permissions now states precisely what leaves your Mac. Submitting sends the selected image and question to your configured AI service, or to DeepSeek `deepseek-flash` when Web Search is active. Screenshots aren’t saved in History, and turning off **Save text** keeps only statistics for new entries.
- **Safer Image Search temporary files**: the local HTML file that hands the screenshot to your browser is now created in a private per-user temporary folder (directory `0700`, file `0600`), and OpenType only touches files it generated itself. Leftover files are swept at launch and before each new search, every file is deleted after about two minutes, and symbolic links are refused so the cleanup can’t be pointed at anything else on disk.
- **Privacy documentation updated**: the README in all five languages and `docs/privacy-and-security.md` now list every destination — Screen Ask with Web Search on or off, and Image Search through Google Lens or Bing — together with what stays on your Mac.

## Requirements

- **macOS 26.0 or later**.
- **Apple Silicon (arm64)**.
- Grant **Microphone**, **Accessibility**, and **Input Monitoring** permissions in System Settings → Privacy & Security. Screen Ask also needs **Screen Recording**.
- You need your own API key for Alibaba Cloud Bailian or DeepSeek (ASR), plus an API key for the LLM service you choose.

## Install and upgrade

If you are on 0.1.3 or later, update from within the app (Settings → Check for Updates). Otherwise download `OpenType-0.1.12-arm64.dmg` (or `OpenType-0.1.12-arm64.zip`) and drag `OpenType.app` into the Applications folder, replacing the old version.

Gatekeeper blocks this self-signed build on first launch because it lacks Apple notarization. Click "Open Anyway" in System Settings → Privacy & Security, or run the following command in Terminal.

```bash
xattr -dr com.apple.quarantine /Applications/OpenType.app
```

> As long as upgrades are signed with the same certificate, your Accessibility / Input Monitoring grants are kept.

## Downloads

| File | Description |
|---|---|
| `OpenType-0.1.12-arm64.dmg` | Disk image. Drag the app into Applications (macOS 26.0+, arm64) |
| `OpenType-0.1.12-arm64.zip` | Archive. Unzip to get `OpenType.app` (macOS 26.0+, arm64) |
