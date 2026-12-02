# B-2 実践: API をコンテナにして手元で動かす

[理論](theory.md) を読み、確認問題に答えてから始める。

B-1 で作ったオペレーター補助の API を、Docker のイメージにする。
まず素朴に作って問題を見つけ、次に小さく安全なイメージに作り直す。偽物の中身なら費用はかからない。

この章の成果物（`practice/` の直下）:

| ファイル | 中身 |
|---|---|
| `Dockerfile.naive` | 素朴な版（比べるために作る。あとで消す） |
| `.dockerignore` | Docker に送らないもの |
| `Dockerfile` | 小さく安全な版 |
| `pyproject.toml`、`uv.lock` | API に要る依存のグループを足す |
| `foundations/b2/notes.md` | 測ったこと、確かめたこと |

## 手順 1: コンテナを動かす道具を用意する

次のどれかを入れる。会社の PC なら、どれを使ってよいかを先に確かめる（理論 §7）。

| 道具 | 特徴 |
|---|---|
| Docker Desktop | 画面付き。会社の規模によって、商用利用に有料の契約が要る |
| OrbStack | Mac 向けで軽い。商用利用の条件を確かめる |
| Colima | コマンドだけで使う。オープンソース |

Colima の場合:

```sh
brew install colima docker docker-buildx
mkdir -p ~/.docker
```

`~/.docker/config.json` に、`docker-buildx` の置き場所を足す（ファイルが無ければ作る）。

```json
{
  "cliPluginsExtraDirs": ["/opt/homebrew/lib/docker/cli-plugins"]
}
```

```sh
colima start --cpu 2 --memory 4
docker run --rm hello-world
docker buildx version
```

`Hello from Docker!` と、buildx の版が表示されれば完了。使い終わったら `colima stop` で止める。

## 手順 2: API に要る依存のグループを作る

`practice/` には、A トラックの pandas や DuckDB なども入っている。API に要るのはその一部なので、**依存のグループ** で分ける。

```sh
cd practice
uv add --group api fastapi uvicorn anthropic pydantic
```

`pyproject.toml` に `[dependency-groups]` の `api` ができる。API のイメージには、このグループだけを入れる。

## 手順 3: 素朴な版を作る

`practice/Dockerfile.naive`:

```dockerfile
# 素朴な版: プロジェクトをまるごとコピーし、すべての依存を入れる（比べるために作る。使わない）
FROM python:3.12

COPY --from=ghcr.io/astral-sh/uv:0.13.12 /uv /bin/uv
WORKDIR /app
COPY . .
RUN uv sync
ENV ANTHROPIC_API_KEY=sk-ant-dummy-baked-into-image
CMD ["uv", "run", "uvicorn", "foundations.b1.app:app", "--host", "0.0.0.0"]
```

`practice/.env` に、ダミーの秘密を置いておく（本物のキーは書かない）。

```sh
echo "ANTHROPIC_API_KEY=sk-ant-dummy" > .env
```

作って、中を見る。

```sh
docker build -f Dockerfile.naive -t assist-api:naive .
docker images assist-api
docker run --rm assist-api:naive ls -a /app
docker run --rm assist-api:naive cat /app/.env
docker history --no-trunc assist-api:naive --format '{{.CreatedBy}}' | grep -i api_key
```

`foundations/b2/notes.md` に、見つけた問題を書く。少なくとも次の 4 つがある。

- イメージの大きさ（手元で試したときは 2.5GB ほど）
- イメージの中に入ってしまったもの（`.env`、`.git`、`data/raw/`、手元の `.venv` など）
- `docker history` で読める秘密
- API に要らない依存（pandas、matplotlib、DuckDB）まで入っている

## 手順 4: 送るものを絞る

`practice/.dockerignore`:

```
# イメージを作るときに、Docker に送らないもの。秘密・顧客のデータ・手元の環境・生成物
.env
.env.*
.venv/
.git/
logs/
**/__pycache__/
**/.pytest_cache/
**/.mypy_cache/

# データは、API が読む知識（取扱説明書・FAQ・エラーコード表）だけを送る
data/
!data/knowledge/
foundations/**/data/
```

- 秘密・手元の環境・生成物・顧客のデータを、そもそも Docker に送らない（理論 §3）
- データは、API が読む知識（`data/knowledge/`）だけを送る。`!` で始まる行は「除いた中から、これだけは送る」の意味

## 手順 5: 小さく安全な版を作る

`practice/Dockerfile`:

```dockerfile
# オペレーター補助 API のイメージ
#
#   docker build -t assist-api .
#   docker run --rm -p 8000:8000 assist-api

# --- 1 段目: 依存を入れる ---
FROM python:3.12-slim AS builder

COPY --from=ghcr.io/astral-sh/uv:0.13.12 /uv /bin/uv
ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never
WORKDIR /app

# 依存の定義だけを先にコピーする。コードを直しても、依存が同じならこの段はキャッシュが効く
COPY pyproject.toml uv.lock ./
# API に要る依存（api グループ）だけを、uv.lock で固定した版のとおりに入れる
RUN uv sync --locked --only-group api --no-install-project

# --- 2 段目: 動かすためのイメージ ---
FROM python:3.12-slim

# root で動かさない。本編の minato が呼び出しの記録を書く logs/ だけは、app ユーザーが書けるようにする
# （コンテナの中に書いた記録は、コンテナを消すと一緒に消える。B-6 で外に出す）
RUN useradd --create-home --uid 10001 app \
    && mkdir -p /app/logs \
    && chown app:app /app/logs
WORKDIR /app

COPY --from=builder /app/.venv /app/.venv
COPY foundations/__init__.py foundations/
COPY foundations/b1/ foundations/b1/
# 本編（ステージ 6）の minato と、それが読む知識（取扱説明書・FAQ・エラーコード表）。
# 本編を進めていない場合は、次の 2 行を消す（偽物の中身だけで動く）
COPY minato/ minato/
COPY data/knowledge/ data/knowledge/

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1
USER app
EXPOSE 8000

# コンテナの外から生きているかを確かめる（slim のイメージには curl が無いので Python で）
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]

# exec 形式（配列）で書く。停止の合図（SIGTERM）が uvicorn に直接届き、処理中のリクエストを終えてから止まる
CMD ["uvicorn", "foundations.b1.app:app", "--host", "0.0.0.0", "--port", "8000"]
```

作りのポイント（理論との対応）:

- 2 段に分ける（理論 §3）。1 段目で uv を使って依存を入れ、2 段目には仮想環境（`.venv`）とコードだけを持っていく。uv は動かすイメージに入らない
- 依存の定義（`pyproject.toml`・`uv.lock`）を、コードより先にコピーする（理論 §2「層とキャッシュ」）
- `uv sync --locked --only-group api --no-install-project` で、`uv.lock` で固定した版のとおりに、`api` グループだけを入れる。`--locked` は、`uv.lock` が `pyproject.toml` と食い違っていたら止まる
- 土台のイメージ（`python:3.12-slim`）と uv（`0.13.12`）の版を固定する
- `app` ユーザーを作って、root で動かさない。本編の `minato` が記録を書く `logs/` だけは、`app` ユーザーが書けるようにする
- コードは必要なディレクトリだけをコピーする。本編を進めていない場合は、`minato/` と `data/knowledge/` の 2 行を消す
- `HEALTHCHECK` で、B-1 の `/health` を呼ぶ。土台のイメージには curl が無いので、Python で呼ぶ
- `CMD` は配列の形で書き、`0.0.0.0` で待ち受ける（理論 §5）

```sh
docker build -t assist-api:slim .
docker images assist-api
docker run --rm assist-api:slim sh -c 'ls -a /app; whoami'
docker history --no-trunc assist-api:slim --format '{{.CreatedBy}}' | grep -ci api_key
```

`notes.md` に、素朴な版と比べた大きさ（手元で試したときは 270MB ほど、約 9 分の 1）、中身、動かすユーザー、履歴に秘密が無いことを書く。

## 手順 6: 動かす

偽物の中身で動かす。

```sh
docker run -d --name assist-api -p 8000:8000 assist-api:slim
curl -s localhost:8000/health
curl -s -X POST localhost:8000/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": "GX-2410 でエラーが出ます"}'
docker inspect --format '{{.State.Health.Status}}' assist-api
docker logs assist-api
```

確かめること（`notes.md` に書く）:

- ヘルスチェックが `healthy` になるまでの時間
- `docker logs` に出るログの時刻が、日本時間からいくつずれているか（理論 §5）
- `docker stop assist-api` にかかる時間と、止まるときのログ（`Waiting for application shutdown` など）。処理中のリクエストを終えてから止まる作りになっているか

```sh
docker stop assist-api
docker logs assist-api | tail -3
docker rm assist-api
```

`-p 8000:8000` は「Mac の 8000 番を、コンテナの 8000 番につなぐ」の意味。`CMD` の `--host 0.0.0.0` を `127.0.0.1` に変えて作り直し、外から呼べなくなることも確かめる（確かめたら戻す）。
このときヘルスチェックは `healthy` のままになる。ヘルスチェックはコンテナの中から呼ぶので、中からは届くため。**ヘルスチェックが通っていても、外から使えるとは限らない**。B-4 では、ロードバランサーが外側から確かめる。

## 手順 7: 本物につなぐ（任意・費用あり）

本編のステージ 6 まで進めていて、`practice/minato/` がある場合だけ。Claude API の費用がかかる。

秘密は、イメージに入れず起動のときに渡す（理論 §4）。`practice/.env` は `.dockerignore` で送らないようにしてあるが、起動のときに `--env-file` で読ませる。

```sh
cat > .env <<'EOF'
MINATO_BACKEND=minato
ANTHROPIC_API_KEY=（自分の API キー）
EOF

docker run -d --name assist-api --env-file .env -p 8000:8000 assist-api:slim
curl -s -X POST localhost:8000/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": "佐藤花子です。GX-2410 で E11 が出ます"}'
docker exec assist-api sh -c 'wc -l /app/logs/llm.jsonl; grep -c 佐藤 /app/logs/llm.jsonl'
docker rm -f assist-api
```

- 呼び出しの記録がコンテナの中に書かれ、氏名が残っていないこと（0 件）を確かめる
- コンテナを消すと、その記録も消えることを確かめる（もう一度起動して `ls /app/logs`）。残すには外に出す必要がある（B-6）

root で動かさないことの影響も確かめる。`Dockerfile` の `mkdir -p /app/logs` と `chown` の行を外して作り直し、本物につないで呼ぶと何が起きるか（応答と `docker logs`）を `notes.md` に書く。確かめたら戻す。

## 手順 8: キャッシュを確かめる

コードだけを変えて、作り直す。

```sh
echo "# 確かめ" >> foundations/b1/app.py
docker build --progress=plain -t assist-api:slim . 2>&1 | grep -E "uv sync|CACHED"
```

`uv sync` の段が `CACHED` になり、すぐに終わるはず。`app.py` に足した行は消す。
次に、依存を 1 つ足して（`uv add --group api httpx`）作り直し、`uv sync` の段が作り直されることを確かめる。確かめたら `uv remove --group api httpx` で戻す。

## 手順 9: 片付け

```sh
rm Dockerfile.naive
docker rmi assist-api:naive
colima stop    # Colima の場合
```

`.env` に本物の API キーを書いた場合は、リポジトリに入らないことを確かめる（`git status` に出ないこと。本編のステージ 1 で `.gitignore` に入れてある）。

## 手順 10: 自分で足す

1. **x86_64 向けに作る**: `docker build --platform linux/amd64 -t assist-api:amd64 .` で作り、時間を比べる（Mac の上で別の CPU を真似して作るので遅い）。`docker run --platform linux/amd64` で動かし、B-4 でどちらの CPU のサーバーを選ぶかの材料にする
2. **書き込みを禁止して動かす**: `docker run --read-only --tmpfs /tmp ...` で、コンテナの中への書き込みを禁止して動かす。偽物と本物でそれぞれどうなるかを確かめ、本物で記録を書けるようにするには何が要るかを考える（B-6 につながる）
3. **compose で動かす**: `compose.yaml` を書き、`docker compose up` で偽物と本物の 2 つの API を、別々のポートで同時に動かす

## 終わったら

- [ ] 素朴な版の問題を 4 つ以上見つけて書いた
- [ ] `.dockerignore` と 2 段の `Dockerfile` で作り直し、大きさ・中身・ユーザー・履歴を比べた
- [ ] コンテナを動かして API を呼び、ヘルスチェック・ログ・停止の仕方を確かめた
- [ ] （任意）本物につなぎ、秘密を起動のときに渡し、root で動かさないことの影響を確かめた
- [ ] コードだけを変えたときに、依存の段が使い回されることを確かめた
- [ ] 片付けをした
- [ ] 自分で足した 3 つを試した

次: [B-3 理論: AWS の基本](../03-aws-basics/theory.md)
