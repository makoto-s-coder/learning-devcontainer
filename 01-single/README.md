# 01 Single (パターン 1)

`.devcontainer/` 配下に **`devcontainer.json` 1 ファイルだけ** を置く構成。Dockerfile も Compose も使わずに、すべてを JSON プロパティで宣言する。

## 使用しているプロパティ

| プロパティ | この例での役割 |
|-----------|-------------|
| `image` | ベースイメージとして Python 3.12 公式 Dev Container イメージを指定 |
| `features` | GitHub CLI と Node.js 20 を追加（Python だけでなく `gh` / `node` も使える） |
| `forwardPorts` | コンテナのポート 8000 をホストに自動転送 |
| `postCreateCommand` | コンテナ作成後に `ruff` をインストール (ライフサイクルフックの一例) |
| `customizations.vscode` | 拡張機能 + 保存時フォーマットの設定を注入 |
| `remoteUser` | コンテナ内で `vscode` ユーザーとして操作 (ファイル権限問題の回避) |

## 動作確認手順

1. このディレクトリを VS Code で開く
2. **"Dev Containers: Reopen in Container"** を実行
3. ターミナルで各ツールが入っていることを確認

```bash
python --version    # Python 3.12.x
node --version      # v20.x
gh --version        # gh 2.x
ruff --version      # ruff 0.x
```

## このパターンを選ぶとき

- 既存の公式 Dev Container イメージで足りる
- 単一のアプリケーション開発（DB は外部もしくは不要）
- 設定をシンプルに保ちたい

→ 追加のシステムパッケージが必要なら **パターン 2 (Dockerfile)** へ、DB / Redis などを連携させたいなら **パターン 3 (Compose)** へ。

## ライフサイクルフックについて

`postCreateCommand` 以外にも複数のフックがあり、実行タイミングと回数が異なる。

| フック | 実行場所 | タイミング | 回数 |
|--------|---------|----------|------|
| `initializeCommand` | ホスト | コンテナ起動の前 | 起動のたび |
| `onCreateCommand` | コンテナ | 作成直後 | **一度だけ** |
| `postCreateCommand` | コンテナ | onCreate の後 | **一度だけ** |
| `postStartCommand` | コンテナ | 起動後 | **起動のたび** |
| `postAttachCommand` | コンテナ | VS Code 接続後 | **接続のたび** |

使い分けの目安:

- 重い依存インストール → `postCreateCommand` (一度きり)
- DB マイグレーション → `postStartCommand` (再起動でも実行)
- ウェルカムメッセージ → `postAttachCommand`
