# ことつな！ - Twitch翻訳BOT

Twitchのチャットメッセージをリアルタイムで翻訳するBOTです。

## 概要

- **DeepL API**を使用した高品質な翻訳
- **VOICEVOX**による日本語読み上げ
- **Gladia API**によるリアルタイム音声認識
- Twitchイベント（フォロー、サブスク、Bits等）の検知と通知
- **OBS連携**: チャットHTMLをブラウザソースで直接読み込み可能
- **サードパーティエモート**: BTTV / FFZ / 7TV 対応

## クイックスタート

### EXE版（推奨）

1. [Releases](https://github.com/yukihina1587/kototsuna-bot/releases)から最新の`Kototsuna.exe`をダウンロード
2. EXEを実行
3. GUIでTwitch Client IDとDeepL API Keyを設定
4. トークン認証してBOTを開始

### Python版

1. [セットアップガイド](Getting-Started)を参照してインストール
2. Twitch Client IDとDeepL API Keyを取得
3. `python main.py` で起動
4. GUIで認証してBOTを開始

## ドキュメント

| ページ | 内容 |
|-------|------|
| [はじめに](Getting-Started) | インストールと初期設定 |
| [機能一覧](Features) | すべての機能の詳細 |
| [設定](Configuration) | 設定項目の説明 |
| [トラブルシューティング](Troubleshooting) | よくある問題と解決方法 |
| [API参照](API-Reference) | オーバーレイAPIの仕様 |

## 必要なもの

- **EXE版**: Windows 10/11のみ（追加インストール不要）
- **Python版**: Python 3.10以上（3.12推奨）
- Twitchアカウント
- DeepL APIキー（Free版可）
- VOICEVOX Engine（オプション）
- Gladia APIキー（オプション）

## リンク

- [GitHub リポジトリ](https://github.com/yukihina1587/kototsuna-bot)
- [Releases（ダウンロード）](https://github.com/yukihina1587/kototsuna-bot/releases)
- [Issues（バグ報告・機能要望）](https://github.com/yukihina1587/kototsuna-bot/issues)
