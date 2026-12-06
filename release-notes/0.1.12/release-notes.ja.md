[English](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.md) · [简体中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hans.md) · [繁體中文](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.zh-Hant.md) · [日本語](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ja.md) · [한국어](https://github.com/KryptonGao/OpenType/blob/v0.1.12/release-notes/0.1.12/release-notes.ko.md)

# OpenType 0.1.12 (13)

メンテナンスリリースです。「画面に質問」は何が送信されるかを正確に説明し、「画像検索」の一時ファイルはより安全に削除されます。

> **動作環境：macOS 26.0+ · Apple シリコン（arm64）**

## 新機能と改善

- **「画面に質問」のプライバシー説明を正確に**：「設定 → 画面に質問 → プライバシーと権限」に、Mac の外へ出る内容が具体的に書かれるようになりました。質問を送信すると、選択した画像と質問が設定済みの AI サービスに送られます。ウェブ検索が有効な場合は DeepSeek `deepseek-flash` に送られます。スクリーンショットは「履歴」に保存されず、「テキストを保存」をオフにすると新しい履歴には統計のみが記録されます。
- **「画像検索」の一時ファイルをより安全に**：スクリーンショットを含み、ブラウザで開くローカル HTML ファイルは、ユーザーごとに分離された非公開の一時フォルダ（ディレクトリ `0700`、ファイル `0600`）に作成され、OpenType は自身が生成したファイルだけを扱います。残ったファイルは起動時と新しい検索の前に削除され、各ファイルは約 2 分後に自動的に削除されます。シンボリックリンクは拒否するため、削除処理がディスク上のほかのファイルに及ぶことはありません。
- **プライバシー文書を更新**：5 言語の README と `docs/privacy-and-security.md` に、すべての送信先が記載されました。ウェブ検索のオン / オフそれぞれの「画面に質問」、Google Lens または Bing への「画像検索」を含み、Mac に残るデータも明記しています。

## 動作環境

- **macOS 26.0 以降**。
- **Apple シリコン（arm64）専用**です。Intel Mac には対応していません。
- システム設定の「プライバシーとセキュリティ」で、**マイク**、**アクセシビリティ**、**入力監視**の権限を許可してください。画面に質問には**画面収録**の権限も必要です。
- Alibaba Cloud Bailian または DeepSeek（音声認識）の API キーと、選択した LLM サービスの API キーをご自身で用意してください。

## インストールとアップデート

0.1.3 以降をお使いの場合は、アプリ内でアップデートできます（設定 → アップデートを確認）。それ以外の場合は `OpenType-0.1.12-arm64.dmg`（または `OpenType-0.1.12-arm64.zip`）をダウンロードし、`OpenType.app` を「アプリケーション」フォルダにドラッグして古いバージョンを置き換えてください。

このビルドは自己署名証明書で署名されており、Apple による公証は受けていないため、初回起動時に Gatekeeper にブロックされます。次のいずれかで許可してください。

- システム設定 → プライバシーとセキュリティで「このまま開く」をクリックする。
- または、ターミナルで次を実行する。

```bash
xattr -dr com.apple.quarantine /Applications/OpenType.app
```

> 同じ証明書で署名されたアップデートであれば、許可済みのアクセシビリティ / 入力監視の権限は保持されます。

## ダウンロード

| ファイル | 説明 |
|---|---|
| `OpenType-0.1.12-arm64.dmg` | ディスクイメージ。「アプリケーション」へドラッグします（macOS 26.0+、arm64） |
| `OpenType-0.1.12-arm64.zip` | アーカイブ。展開すると `OpenType.app` が得られます（macOS 26.0+、arm64） |
