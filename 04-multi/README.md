# 04 Multi (パターン 4)

1 つのリポジトリの中に **複数の Dev Container を持つ** 構成。`.devcontainer/` 配下に **サブディレクトリ** を作り、各ディレクトリに `devcontainer.json` を置く。

> モノレポで「フロントエンドは Node.js、バックエンドは Python」のように、**完全に異なるランタイムが必要なとき** に使う。

## ディレクトリ構造

```
04-multi/
├── .devcontainer/
│   ├── frontend/
│   │   └── devcontainer.json   # Node.js 20 環境
│   └── backend/
│       └── devcontainer.json   # Python 3.12 環境
├── frontend/                   # フロント用のソースコード (この例では空)
└── backend/                    # バックエンド用のソースコード (この例では空)
```

## 各 Dev Container の構成

| サブディレクトリ | ベースイメージ | 主な拡張機能 |
|---------------|--------------|------------|
| `frontend` | `javascript-node:1-20-bookworm` | ESLint / Prettier |
| `backend` | `python:1-3.12-bookworm` | Python / Pylance / Ruff |

## 動作確認手順

### Dev Container を選んで起動する

1. このディレクトリ (`04-multi/`) を VS Code で開く
2. **"Dev Containers: Reopen in Container"** を実行
3. VS Code が **複数の devcontainer.json を検出** し、選択ダイアログを表示

```
> Frontend (Node.js 20)
  Backend (Python 3.12)
```

4. 試したい方を選択
5. コンテナ起動後、ターミナルで `node --version` または `python --version` を確認

### 別の Dev Container に切り替える

- コマンドパレットから **"Dev Containers: Switch Container"** を実行
- 別の devcontainer.json を選択すると、その環境が起動する

### 両方を同時に動かす

別の VS Code ウィンドウを開いて、もう一方を起動すれば **2 つの Dev Container を並行して使う** ことも可能。フロントとバックエンドを別ウィンドウで同時開発するときに便利。

## このパターンを選ぶとき

- 同じリポジトリでも **言語ランタイムが完全に異なる**（例: Go の API + React の UI）
- マイクロサービスのモノレポで **各サービスごとに独立した環境** が欲しい
- 「DB を立てたい」程度なら パターン 3 (Compose) のほうが軽量

## パターン 3 (Compose) との違い

| 観点 | パターン 3 (Compose) | パターン 4 (Multi) |
|------|-------------------|------------------|
| 起動するコンテナ | 1 つの開発用コンテナ + 周辺サービス | 1 つだけ (選択した方) |
| 同時利用 | 全サービスが常に動く | 切り替えるか、別ウィンドウで起動 |
| 想定用途 | アプリ + DB + キャッシュ | 異なるランタイムの並行開発 |
