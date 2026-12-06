[English](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.md) · [简体中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hans.md) · [繁體中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hant.md) · [日本語](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ja.md) · [한국어](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ko.md)

# OpenType 0.1.12 (13)

維護版本：螢幕提問的隱私說明現在準確寫明會傳送什麼，圖片搜尋的暫存檔也會更安全地清理。

> **系統需求：macOS 26.0+ · Apple 晶片（arm64）**

## 新增與改進

- **螢幕提問的隱私說明更準確**：在「設定 → 螢幕提問 → 隱私與權限」中，現在會明確說明哪些內容會離開你的 Mac。送出時，選取的圖片和問題會傳送至設定的 AI 服務；網路搜尋啟用時改為傳送至 DeepSeek `deepseek-flash`。截圖不會存入「歷史」，關閉「儲存文字」後，新的歷史記錄只含統計資料。
- **圖片搜尋的暫存檔更安全**：交給瀏覽器開啟、內含截圖的本機 HTML 檔，現在建立在依使用者隔離的私有暫存目錄中（目錄 `0700`、檔案 `0600`），而且 OpenType 只處理自己產生的檔案。殘留檔案會在啟動時與每次新的搜尋前清理，每個檔案約兩分鐘後自動刪除；同時拒絕符號連結，清理過程不會影響磁碟上的其他檔案。
- **隱私文件同步更新**：五種語言的 README 與 `docs/privacy-and-security.md` 現在完整列出每一條網路去向——包括螢幕提問在網路搜尋開啟或關閉時、以及圖片搜尋經 Google Lens 或 Bing 上傳時——並寫明哪些資料留在本機。

## 系統需求

- **macOS 26.0 及以上**。
- **僅支援 Apple 晶片（arm64）**，不支援 Intel Mac。
- 需要在系統設定的「隱私權與安全性」中授予 **麥克風**、**輔助使用**、**輸入監控** 權限；使用螢幕提問還需要 **螢幕錄製** 權限。
- 需要自備阿里雲百煉或 DeepSeek（語音辨識）的 API 金鑰，以及所選大型語言模型服務的 API 金鑰。

## 安裝與升級

如果你正在使用 0.1.3 或更新版本，可在應用程式內更新（設定 → 檢查更新）。否則請下載 `OpenType-0.1.12-arm64.dmg`（或 `OpenType-0.1.12-arm64.zip`），將 `OpenType.app` 拖入「應用程式」檔案夾，取代舊版本。

此版本使用自簽憑證簽署，未經 Apple 公證，因此首次啟動時會被 Gatekeeper 攔截。可透過以下任一方式放行：

- 在「系統設定 → 隱私權與安全性」中點按「仍要打開」；
- 或在終端機中執行：

```bash
xattr -dr com.apple.quarantine /Applications/OpenType.app
```

> 只要升級時使用同一個憑證簽署，你已授予的輔助使用 / 輸入監控權限就會保留。

## 下載

| 檔案 | 說明 |
|---|---|
| `OpenType-0.1.12-arm64.dmg` | 磁碟映像，拖入「應用程式」即可（macOS 26.0+，arm64） |
| `OpenType-0.1.12-arm64.zip` | 壓縮檔，解壓縮後得到 `OpenType.app`（macOS 26.0+，arm64） |
