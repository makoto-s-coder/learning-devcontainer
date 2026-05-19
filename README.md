# learning-devcontainer

> 📚 Dev Container (開発コンテナ) を体系的に学習するための個人リポジトリ

---

## 📦 Dev Container とは

**Dev Container（開発コンテナ）** は、開発に必要な環境 — 言語ランタイム、ツール、ライブラリ、エディタ拡張機能、環境変数など — を **コンテナ内に宣言的に定義** し、誰でも同じ環境で開発を始められるようにする仕組みです。

[Development Containers Specification (containers.dev)](https://containers.dev/) によって標準化されており、`.devcontainer/devcontainer.json` という設定ファイルで環境を記述します。
VS Code の "Dev Containers" 拡張、GitHub Codespaces、JetBrains IDE、`devcontainer` CLI など、複数のツールがこの仕様をサポートしています。

### 主要な構成要素

| 要素 | 役割 |
|------|------|
| `devcontainer.json` | コンテナ環境の宣言ファイル (image / features / extensions / ports / commands など) |
| Dockerfile / image | ベースとなるコンテナの定義 |
| Features | 言語ランタイムやツールを宣言的に追加できる再利用可能な部品 |
| Lifecycle scripts | コンテナ作成時・起動時に実行されるフック (`onCreateCommand`, `postCreateCommand` など) |

### 最小構成の例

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

---

## 🛠 どんなときに使うのか

以下のような状況で特に効果を発揮します。

1. **チーム開発で環境を統一したいとき**
   「私のマシンでは動くんだけど…」問題を排除し、OS や個人設定の差異に依存しない開発環境を全員に提供できます。

2. **新メンバーのオンボーディングを高速化したいとき**
   README に長い環境構築手順を書かなくても、リポジトリをクローンして **"Reopen in Container"** するだけで開発を開始できます。

3. **複数プロジェクトで異なる依存バージョンを扱うとき**
   プロジェクトごとに Node.js 18 / Python 3.11 / PostgreSQL 14 などを完全に分離でき、ホスト OS を汚しません。

4. **GitHub Codespaces やリモート開発を活用したいとき**
   同じ `devcontainer.json` がそのままクラウド開発環境としても動作します。ローカルとクラウドで設定を分ける必要がありません。

5. **CI と開発環境を揃えたいとき**
   CI と同じイメージを開発でも使うことで、「ローカルでは通るが CI で落ちる」を減らせます。

6. **新しい技術を安全に試したいとき**
   ホスト環境を汚さずに、新しい言語/ツール/ライブラリを試行錯誤できます。

---

## 🎯 なぜ学ぶべきか

- **業界標準になりつつある**
  VS Code、GitHub Codespaces、JetBrains、GitPod など主要な開発ツールが Dev Container 仕様に対応しており、習得した知識が幅広く活きます。

- **再現性は現代開発の基礎スキル**
  コンテナ化された開発環境は、IaC やコンテナベースのデプロイと同じ思想です。Dev Container を理解することは、より大きな DevOps / プラットフォームエンジニアリングの考え方を身につけることに繋がります。

- **学習・実験コストが下がる**
  新しい言語やフレームワークを試すたびに環境構築で消耗することがなくなります。「壊しても捨てればいい」環境は、学習のスピードを大きく上げます。

- **OSS への貢献がしやすくなる**
  Dev Container 対応の OSS リポジトリでは、複雑なセットアップなしに即座にビルド・テストが可能です。OSS 参加のハードルが下がります。

- **キャリア面での価値**
  クラウド開発環境 (Codespaces, Gitpod, Coder など) は今後も重要性が増す領域であり、Dev Container はその入り口となる技術です。

---

## 🗺 学習ロードマップ

このリポジトリで段階的に扱う予定のトピック：

- [ ] **基礎編** — `devcontainer.json` の基本構造とフィールド
- [ ] **Features** — 公式 / コミュニティ Features の使い方
- [ ] **Dockerfile** — 独自イメージでカスタマイズ
- [ ] **Docker Compose** — 複数コンテナ構成 (アプリ + DB など)
- [ ] **Lifecycle hooks** — `postCreateCommand` などフックの使い分け
- [ ] **GitHub Codespaces** — クラウド開発環境としての利用
- [ ] **devcontainer CLI** — CI や自動化での利用
- [ ] **実践** — 言語別 (Python / Node / Go) のテンプレート集

---

## 🔗 参考リンク

- [Development Containers — Official Specification](https://containers.dev/)
- [VS Code: Developing inside a Container](https://code.visualstudio.com/docs/devcontainers/containers)
- [GitHub Codespaces Docs](https://docs.github.com/codespaces)
- [devcontainers/features (公式 Features リポジトリ)](https://github.com/devcontainers/features)
- [devcontainers/templates (公式テンプレート集)](https://github.com/devcontainers/templates)
