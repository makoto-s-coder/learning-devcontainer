# Dev Container とは

**Dev Container（開発コンテナ）** は、開発に必要な環境 — 言語ランタイム、ツール、ライブラリ、エディタ拡張機能、環境変数など — を **コンテナ内に宣言的に定義** し、誰でも同じ環境で開発を始められるようにする仕組みである。

`devcontainer/devcontainer.json`という設定ファイルで環境を記述する。
VS Code の "Dev Containers" 拡張、GitHub Codespaces、JetBrains IDE、devcontainer CLI など、複数のツールがこの仕様をサポートしている。

## 仕組み (VS Code とコンテナの関係)

![Dev Container アーキテクチャ](./devcontainer-architecture.drawio.svg)

UI 部分のみホストで動作し、**コードの実行・拡張機能・ターミナル・言語サーバーはすべてコンテナ内** で動作します。開発者から見ると「VS Code がコンテナの中で開いている」体験になる。

## 主要な構成要素

Dev Container は **「`.devcontainer/` 配下のファイル群」** と **「`devcontainer.json` の中に書くプロパティ」** の 2 つのレイヤーで構成される。

### `.devcontainer/` 配下のファイル

| ファイル | 必須 / 任意 | 役割 |
|---------|------------|------|
| `devcontainer.json` | 必須 | コンテナ環境の宣言ファイル。すべての設定の起点 |
| `Dockerfile` | 任意 | カスタムイメージをビルドするときに併置 |
| `docker-compose.yml` | 任意 | 複数サービス構成にするときに併置 (app + db + cache など) |

### `devcontainer.json` の主要プロパティ

| プロパティ | 役割 |
|-----------|------|
| `name` | コンテナの表示名 |
| `image` / `build` | ベースとなるコンテナの指定（どちらか一方を使う） |
| `features` | 再利用可能な部品 (Features) でツール・ランタイムを追加 |
| `customizations.vscode.extensions` | コンテナ内で有効にする VS Code 拡張 |
| `customizations.vscode.settings` | コンテナ内で適用する VS Code 設定 |
| `forwardPorts` / `portsAttributes` | コンテナのポートをホストに転送 |
| `remoteUser` | コンテナ内で操作するユーザー (権限問題の回避に重要) |
| `initializeCommand` / `onCreateCommand` / `postCreateCommand` / `postStartCommand` / `postAttachCommand` | ライフサイクルフック ([01-single/](./01-single/) で実演) |

## 最小構成の例

```jsonc
// .devcontainer/devcontainer.json
{
  "name": "Node.js Dev Container",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:20",
  "features": {
    "ghcr.io/devcontainers/features/git:1": {}
  },
  "postCreateCommand": "npm install",
  "customizations": {
    "vscode": {
      "extensions": ["dbaeumer.vscode-eslint"]
    }
  }
}
```

## ディレクトリ構造のパターン

### パターン 1: 最小構成（`devcontainer.json` のみ）

```
your-project/
├── .devcontainer/
│   └── devcontainer.json     # コンテナ環境の宣言ファイル
├── src/
└── README.md
```

### パターン 2: Dockerfile を併用する構成

```
your-project/
├── .devcontainer/
│   ├── devcontainer.json     # "build": { "dockerfile": "Dockerfile" } を指定
│   └── Dockerfile            # カスタムイメージの定義
├── src/
└── README.md
```

### パターン 3: Docker Compose を併用する構成

```
your-project/
├── .devcontainer/
│   ├── devcontainer.json     # "dockerComposeFile": "docker-compose.yml" を指定
│   ├── docker-compose.yml    # 複数サービスの定義 (app + db + redis など)
│   └── Dockerfile            # 必要に応じて
├── src/
└── README.md
```

### パターン 4: 複数の Dev Container を持つ構成

```
your-project/
├── .devcontainer/
│   ├── frontend/
│   │   └── devcontainer.json
│   └── backend/
│       └── devcontainer.json
└── ...
```

> **補足**: `.devcontainer/devcontainer.json` の代わりに、プロジェクトルート直下に `.devcontainer.json` を 1 ファイルだけ置く形式もサポートされている。

---

# 使用ユースケース

1. **チーム開発で環境を統一したいとき**
   「私のマシンでは動くんだけど…」問題を排除し、OS や個人設定の差異に依存しない開発環境を全員に提供できる。

2. **新メンバーのオンボーディングを高速化したいとき**
   長い環境構築手順を書かなくても、クローン後に **"Reopen in Container"** するだけで開発を開始できる。

3. **複数プロジェクトで異なる依存バージョンを扱うとき**
   Node.js 18 / Python 3.11 / PostgreSQL 14 などを完全に分離でき、ホスト OS を汚さない。

4. **GitHub Codespaces やリモート開発を活用したいとき**
   同じ `devcontainer.json` がクラウド開発環境としても動作する。

5. **CI と開発環境を揃えたいとき**
   同じイメージを使うことで「ローカルでは通るが CI で落ちる」を減らせる。

6. **新しい技術を安全に試したいとき**
   ホスト環境を汚さずに新しい言語/ツール/ライブラリを試行錯誤できる。

---

# 本リポジトリのサンプル

4 つのディレクトリ構造パターンに 1 対 1 で対応する動くサンプルを用意している。

| サンプル | 対応パターン | 学習ポイント |
|---------|------------|------------|
| [01-single/](./01-single/) | パターン 1 (`devcontainer.json` のみ) | image / features / postCreate / ポート転送 / VS Code 拡張を 1 ファイルで宣言 |
| [02-dockerfile/](./02-dockerfile/) | パターン 2 (Dockerfile 併用) | カスタムイメージで `uv` / `ruff` を追加 |
| [03-compose/](./03-compose/) | パターン 3 (Compose 併用) | app + PostgreSQL + Redis の連携 |
| [04-multi/](./04-multi/) | パターン 4 (複数 Dev Container) | フロント (Node.js) / バックエンド (Python) を別環境で並行開発 |

各サンプルの動作確認手順は、それぞれのディレクトリ内 `README.md` を参照。

## Dev Container に入る方法

### 方法 1: VS Code GUI

```bash
code 01-single/   # 試したいサンプルのディレクトリだけを開く
```

VS Code 起動後、右下の通知から **"Reopen in Container"** をクリック。あるいはコマンドパレット (`Ctrl+Shift+P`) から:

- `Dev Containers: Reopen in Container` — 現在のフォルダを Dev Container で開き直す
- `Dev Containers: Switch Container` — 別の Dev Container に切り替える (パターン 4 で利用)

### 方法 2: devcontainer CLI

```bash
npm install -g @devcontainers/cli

devcontainer up --workspace-folder ./01-single
devcontainer exec --workspace-folder ./01-single bash
```

CI で同じ環境を再現する用途にも使える。

### 方法 3: GitHub Codespaces

GitHub 上でリポジトリを開き、**Code → Codespaces → Create codespace** で起動。複数の `devcontainer.json` がある場合は選択ダイアログが出る。

### 前提条件

- VS Code 拡張: [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
- Docker (Docker Desktop もしくは WSL2 上の Docker Engine)
