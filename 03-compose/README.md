# 03 Compose (パターン 3)

Docker Compose を使って、**アプリ + データベース + キャッシュ** の複数サービスをまとめて起動する構成。

## ポイント

- `devcontainer.json` の `dockerComposeFile` で Compose ファイルを参照
- `service` で「VS Code が接続する開発用サービス」を指定
- 残りのサービス (`db`, `cache`) は同じネットワーク内で起動し、サービス名で接続できる
- 実プロジェクトに最も近い構成 — Web アプリ開発の標準パターン

## ディレクトリ構造

```
03-compose/
└── .devcontainer/
    ├── devcontainer.json    # "dockerComposeFile": "docker-compose.yml" を指定
    └── docker-compose.yml   # app + db + cache の 3 サービスを定義
```

## サービス構成

| サービス | 用途 | アクセス方法 |
|---------|------|-------------|
| `app` | 開発用コンテナ (Python 3.12) | VS Code が接続 |
| `db` | PostgreSQL 16 | `postgres://postgres:postgres@db:5432/app` |
| `cache` | Redis 7 | `redis://cache:6379` |

## 動作確認手順

1. このディレクトリを VS Code で開く
2. **"Dev Containers: Reopen in Container"** を実行
3. コンテナ内ターミナルで接続確認

```bash
# PostgreSQL
python -c "import psycopg2; conn = psycopg2.connect('postgres://postgres:postgres@db:5432/app'); print('PostgreSQL OK')"

# Redis
python -c "import redis; r = redis.Redis(host='cache'); r.ping(); print('Redis OK')"
```

## 設計上のポイント

- **ボリュームマウント**: `..:/workspace:cached` で `03-compose/` だけをコンテナにマウント (`..` は `docker-compose.yml` から見て 1 階層上 = `03-compose/`)
- **`sleep infinity`**: アプリ用コンテナは「ただ起動しているだけ」の状態を維持し、VS Code が任意のコマンドを実行できるようにする
- **`depends_on`**: app より先に db / cache が起動するよう順序を制御
- **ボリューム永続化**: `postgres-data` ボリュームでコンテナ再作成後もデータを保持

## 他パターンとの使い分け

| 観点 | パターン 1 (Single) | パターン 2 (Dockerfile) | パターン 3 (Compose) |
|------|-------------------|---------------------|-------------------|
| シンプルさ | ◎ | ○ | △ |
| 複数サービス連携 | × | × | ◎ |
| カスタマイズ性 | △ (Features 頼み) | ◎ | ◎ |
| 実プロジェクト適合度 | △ | ○ | ◎ |
