# 02 Dockerfile

カスタム `Dockerfile` をビルドして使う構成。

## ポイント

- `image` の代わりに `build.dockerfile` を指定し、カスタムイメージをビルド
- 既存の公式イメージをベースに、追加のパッケージ (uv, ruff) をインストール
- 「公式イメージに無いものを足したい」ときの基本パターン

## ディレクトリ構造

```
02-dockerfile/
└── .devcontainer/
    ├── devcontainer.json   # "build": { "dockerfile": "Dockerfile" } を指定
    └── Dockerfile          # カスタムイメージの定義
```

## 動作確認手順

1. このディレクトリを VS Code で開く
2. **"Dev Containers: Reopen in Container"** を実行（初回はイメージのビルドに数分かかる）
3. コンテナ内ターミナルで `uv --version` / `ruff --version` がそれぞれ表示されればOK

## 01-minimal との違い

| 項目 | 01-minimal | 02-dockerfile |
|------|-----------|---------------|
| イメージの提供方法 | 公開済み image を pull | Dockerfile からビルド |
| 起動速度 | 速い (pull のみ) | 初回は遅い (build) |
| カスタマイズ | 不可 | 自由 |
| 利用シーン | 標準ツールで十分なとき | 追加パッケージや独自設定が必要なとき |
