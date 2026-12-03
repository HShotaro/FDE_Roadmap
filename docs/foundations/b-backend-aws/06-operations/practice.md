# B-6 実践: ログとアラームを足し、push でデプロイされるようにする

[理論](theory.md) を読み、確認問題に答えてから始める。

> **この章は、執筆のときに Terraform の `plan`・`apply`、AWS、GitHub Actions を実行していない**。
> 確かめたのは、Python のコード（テストと mypy、手元で API を動かして全部の行が JSON になること、氏名がログに出ないこと）、B-5 にこの章の追加を足した Terraform のコードが `init -backend=false`・`fmt -check`・`validate` を通ること（Terraform 1.17.3、AWS プロバイダー 6.74.0）、`.terraform.lock.hcl` に Linux 用の記録を足せること、ワークフローの YAML の形とアクションの入力の名前だけ。
> `plan`・`apply`・ワークフローの実行でエラーや想定と違う結果が出たら、エラーの文と、各道具の文書（Terraform の AWS プロバイダー、GitHub Actions、各アクションの README）で直し、直したことを `notes.md` に書く。

> **作った構成には、動かしている間ずっと費用がかかる**（B-4、B-5 と同じ）。CloudWatch のアラームとログにも費用がかかる。手順 14 の片付けまで、1〜2 日で終える。

B-5 の構成に、次の 3 つを足す。

1. API と minato のログを 1 行 1 件の JSON にし、CloudWatch Logs で調べられるようにする
2. AWS の数字とログから作った数字にアラームを付け、メールで知らせる
3. GitHub Actions で、プルリクエストではテストと plan、main に入ったら承認のあとに配備する。AWS の鍵は持たない（OIDC）

この章の成果物:

| ファイル | 中身 |
|---|---|
| `practice/foundations/b6/jsonlog.py` | ログを 1 行 1 件の JSON で標準出力に出す |
| `practice/foundations/b6/tests/test_jsonlog.py` | その確認 |
| `practice/foundations/b1/app.py`（直す） | `LOG_FORMAT=json` で JSON のログに |
| `practice/pyproject.toml`（足す） | 型の検査で、本編のコードの指摘を出さない設定 |
| `practice/minato/llm.py`（直す） | `MINATO_LOG_STDOUT=1` で記録を標準出力に |
| `practice/Dockerfile`（直す） | `foundations/b6/` を入れる |
| `practice/foundations/b5/monitoring.tf` | 通知の宛先、アラーム、ログから数字を作る設定 |
| `practice/foundations/b5/github_oidc.tf` | GitHub Actions が引き受ける 3 つのロール |
| `practice/foundations/b5/ecs.tf`（直す） | ログの形を決める環境変数 |
| `.github/workflows/ci.yml` | テスト・型の検査・イメージの作成・plan のコメント |
| `.github/workflows/deploy.yml` | イメージを置き、承認のあとに配備する |
| `practice/foundations/b5/README.md`（足す） | アラームの一覧と対応、配備と戻し方 |
| `practice/foundations/b6/notes.md` | 確かめた結果、決めたこと |

## 手順 1: 準備

- B-5 を手順 12 まで終え、構成を片付けてある（この章で作り直す）
- 練習用のリポジトリが **非公開** であること（理論 §8）。plan の結果をプルリクエストに貼るので、IP アドレスやアカウント ID が入る
- GitHub の CLI（`gh`）が使えること（`gh auth status`）

```sh
export AWS_PROFILE=practice
aws sso login
colima start            # Colima の場合
cd practice
mkdir -p foundations/b6/tests
touch foundations/b6/__init__.py foundations/b6/tests/__init__.py
```

## 手順 2: ログを JSON にする部品

`practice/foundations/b6/jsonlog.py`:

```python
"""ログを 1 行 1 件の JSON で標準出力に出す。

CloudWatch Logs では、JSON の項目ごとに絞り込み・集計ができる（メトリクスフィルター、Logs Insights）。
項目は logging の extra で渡す: log.info("request", extra={"fields": {"status": 200, "ms": 12}})
"""

import json
import logging
import sys
from datetime import UTC, datetime


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        entry: dict[str, object] = {
            "time": datetime.fromtimestamp(record.created, UTC).isoformat(timespec="milliseconds"),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        entry.update(getattr(record, "fields", {}))
        if record.exc_info:
            # スタックトレースも 1 行の JSON の中に入れる。複数行に分かれると、CloudWatch で別々の行になって追えない
            entry["exception"] = self.formatException(record.exc_info)
        return json.dumps(entry, ensure_ascii=False, default=str)


def setup(level: int = logging.INFO) -> None:
    """ルートのロガーの出力を、標準出力への JSON にする。コンテナのログは標準出力が集められる（B-2 理論 §5）。"""
    handler = logging.StreamHandler(sys.stdout)
    handler.setFormatter(JsonFormatter())
    root = logging.getLogger()
    root.handlers[:] = [handler]
    root.setLevel(level)
    # uvicorn は自分のロガーに自分の形式の出力先を付けている。外して、ルート（JSON）に流す。
    # uvicorn はアプリを読み込む前にログを設定するので、アプリの読み込み時に呼ぶこの関数で上書きできる
    for name in ("uvicorn", "uvicorn.error"):
        logger = logging.getLogger(name)
        logger.handlers.clear()
        logger.propagate = True
    # uvicorn のアクセスログは、ミドルウェアのログ（event=request）と重なるので出さない
    logging.getLogger("uvicorn.access").setLevel(logging.WARNING)
    # HTTP の通信の道具（Anthropic の SDK が使う httpx2 など）は、1 回の呼び出しごとに 1 行出す。警告以上だけにする
    for name in ("httpx", "httpx2"):
        logging.getLogger(name).setLevel(logging.WARNING)
```

- 出力の形（`Formatter`）だけを変える。コードの中の `log.info(...)` はそのまま使える（理論 §2）
- 項目は `extra={"fields": {...}}` で渡す。`fields` を JSON の中に混ぜる
- uvicorn は、自分のロガーに自分の形の出力先を付けている。外さないと、起動と停止の行だけ JSON にならない
- uvicorn のアクセスログ（`"POST /v1/classify HTTP/1.1" 200`）は止める。手順 3 で足すミドルウェアのログと同じ中身で、2 倍の行になる

`practice/foundations/b6/tests/test_jsonlog.py`:

```python
import json
import logging

import pytest
from fastapi.testclient import TestClient

from foundations.b6 import jsonlog


@pytest.fixture
def json_logs(capsys: pytest.CaptureFixture[str]):  # type: ignore[no-untyped-def]
    """JSON のログを設定し、出た行を読む関数を返す。

    設定はテストの本体の中で行う。前準備の段階で設定すると、pytest がテストの実行中に差し替える標準出力とは別のものに書いてしまう。
    """

    def read() -> list[dict[str, object]]:
        return [json.loads(line) for line in capsys.readouterr().out.splitlines() if line.strip()]

    yield read
    logging.getLogger().handlers.clear()


def test_fields_are_merged_into_one_json_line(json_logs) -> None:  # type: ignore[no-untyped-def]
    jsonlog.setup()
    logging.getLogger("t").info("request", extra={"fields": {"event": "request", "status": 200, "ms": 12}})
    [entry] = json_logs()
    assert (entry["event"], entry["status"], entry["ms"], entry["level"]) == ("request", 200, 12, "INFO")
    assert entry["time"].endswith("+00:00")


def test_exception_stays_in_one_line(json_logs) -> None:  # type: ignore[no-untyped-def]
    jsonlog.setup()
    try:
        raise ValueError("boom")
    except ValueError:
        logging.getLogger("t").exception("failed", extra={"fields": {"event": "error"}})
    [entry] = json_logs()
    assert "ValueError: boom" in entry["exception"]


def test_api_request_log_is_json(json_logs) -> None:  # type: ignore[no-untyped-def]
    from foundations.b1.app import app, get_assistant
    from foundations.b1.backend import FakeAssistant

    jsonlog.setup()
    app.dependency_overrides[get_assistant] = FakeAssistant
    TestClient(app).post("/v1/classify", json={"text": "佐藤花子です。GX-2410 でエラー"}, headers={"X-Request-ID": "req-1"})
    app.dependency_overrides.clear()

    requests = [e for e in json_logs() if e.get("event") == "request"]
    assert requests[0]["request_id"] == "req-1"
    assert requests[0]["status"] == 200
    assert all("佐藤" not in json.dumps(e, ensure_ascii=False) for e in requests)  # 本文はログに出ない
```

- 3 つ目のテストは、本文に氏名を入れて API を呼び、ログに氏名が出ないことを確かめる（理論 §2「何を書かないか」）
- **落とし穴**: `jsonlog.setup()` を前準備（fixture）の中で呼ぶと、ログが `capsys` で取れない。pytest は、テストの本体を実行する直前に標準出力を差し替えるので、前準備の時点の標準出力に書いてしまう。テストの本体で呼ぶ

```sh
uv run pytest foundations/b6
```

## 手順 3: API と minato のログを直す

`practice/foundations/b1/app.py` を 3 か所直す。

1 つ目。ログの設定を、環境変数で切り替える。手元の開発では読みやすい文のまま、コンテナでは JSON にする。

```python
from ..b6 import jsonlog
from .backend import Assistant, AssistantUnavailable, CannotAnswer, FakeAssistant, MinatoAssistant
from .schemas import ClassifyResponse, DraftAnswerResponse, ErrorCode, ErrorResponse, InquiryRequest, RepairIntakeResponse

log = logging.getLogger("minato.api")
if os.environ.get("LOG_FORMAT") == "json":
    jsonlog.setup()  # B-6: 1 行 1 件の JSON で標準出力に出す
else:
    logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
```

2 つ目と 3 つ目。ミドルウェアの中の 2 つのログに、項目を付ける。

```python
    except Exception:
        # 想定外の例外。中身（例外の文、スタックトレース、プロンプト）は応答に出さず、ログに request_id と一緒に残す
        log.exception("unexpected error", extra={"fields": {"event": "error", "request_id": request_id}})
        response = error(request, 500, "internal_error", "予期しないエラーが起きました。")
    response.headers["X-Request-ID"] = request_id
    # 問い合わせの本文（個人情報を含みうる）はログに残さない。残すのは経路・結果・時間だけ
    fields = {
        "event": "request",
        "request_id": request_id,
        "method": request.method,
        "path": request.url.path,
        "status": response.status_code,
        "ms": round((time.monotonic() - started) * 1000),
    }
    log.info(" ".join(f"{k}={v}" for k, v in fields.items()), extra={"fields": fields})
    return response
```

- `message` には、文のログと同じ中身を残す。JSON にしない設定でも、同じ情報が読める
- `event` は、出来事の種類。手順 5 で、この値でログを絞って数字にする

本編の `practice/minato/llm.py` の `_append` の先頭に足す。

```python
def _append(path: Path, entry: dict) -> None:
    if os.environ.get("MINATO_LOG_STDOUT") == "1":
        # コンテナでは、ファイルではなく標準出力に 1 行の JSON で出す（B-6）。
        # 問い合わせ文と出力は、マスキング済みでも業務の中身を含むので、ログの集約先には送らない
        summary = {k: v for k, v in entry.items() if k not in ("inputs", "output")}
        summary.setdefault("event", "llm_call" if path == LOG_PATH else summary.get("kind", "event"))
        print(json.dumps(summary, ensure_ascii=False), flush=True)
        return
    path.parent.mkdir(exist_ok=True)
    ...
```

- 呼び出しの記録（`llm.jsonl` に書いていたもの）は `event=llm_call`、出来事の記録（`events.jsonl`）は種類（`guardrail`、`api_error`）が `event` になる
- `inputs` と `output` を外す（理論 §2）。手元で動かすとき（環境変数なし）は、今までどおりファイルに全部を書く。ステージ 5 の評価や `monitor.py` はそのまま使える

`practice/pyproject.toml` に、型の検査の設定を足す。

```toml
# 本編のコード（minato、evals）は読み込むが、その中の指摘は出さない
[[tool.mypy.overrides]]
module = ["minato.*", "evals.*"]
follow_imports = "silent"
```

B-1 の `backend.py` は、本番の入口（`minato.service`）を読み込む。本編のコードがあると、mypy はそれも読み、本編のコードの中の指摘まで出す（本編のコードは型を細かく書いていない）。執筆のときに本編のコードをそろえて確かめると、設定が無いときは本編の側で 50 件ほどの指摘が出て、`foundations` の検査が通らなかった。手順 11 の CI も同じ `mypy foundations` を実行するので、ここで直しておく。この設定で、本編のコードは読むが、指摘は出さない。

```sh
uv run pytest foundations
uv run mypy foundations
```

## 手順 4: Dockerfile を直し、手元で確かめる

`practice/Dockerfile` の 2 段目に、`foundations/b6/` を足す。

```dockerfile
COPY foundations/__init__.py foundations/
COPY foundations/b1/ foundations/b1/
COPY foundations/b6/ foundations/b6/
```

まず、コンテナに入れずに確かめる。

```sh
LOG_FORMAT=json uv run uvicorn foundations.b1.app:app
```

別のターミナルで呼ぶ。

```sh
curl -s -X POST localhost:8000/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": "佐藤花子です。GX-2410 でエラーが出ます"}'
curl -s -X POST localhost:8000/v1/classify -H 'Content-Type: application/json' -d '{}'
```

uvicorn のターミナルに、次のような行が出る（執筆のときに偽物で動かし、2 回呼んでから Ctrl+C で止めた結果）。

```
{"time": "2026-12-02T09:08:53.851+00:00", "level": "INFO", "logger": "uvicorn.error", "message": "Started server process [12689]"}
{"time": "2026-12-02T09:08:53.851+00:00", "level": "INFO", "logger": "uvicorn.error", "message": "Waiting for application startup."}
{"time": "2026-12-02T09:08:53.851+00:00", "level": "INFO", "logger": "uvicorn.error", "message": "Application startup complete."}
{"time": "2026-12-02T09:08:53.852+00:00", "level": "INFO", "logger": "uvicorn.error", "message": "Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)"}
{"time": "2026-12-02T09:08:53.959+00:00", "level": "INFO", "logger": "minato.api", "message": "event=request request_id=b0c035449f59 method=POST path=/v1/classify status=200 ms=1", "event": "request", "request_id": "b0c035449f59", "method": "POST", "path": "/v1/classify", "status": 200, "ms": 1}
{"time": "2026-12-02T09:08:53.975+00:00", "level": "INFO", "logger": "minato.api", "message": "event=request request_id=d89ec06199b9 method=POST path=/v1/classify status=422 ms=1", "event": "request", "request_id": "d89ec06199b9", "method": "POST", "path": "/v1/classify", "status": 422, "ms": 1}
{"time": "2026-12-02T09:08:54.053+00:00", "level": "INFO", "logger": "uvicorn.error", "message": "Shutting down"}
{"time": "2026-12-02T09:08:54.154+00:00", "level": "INFO", "logger": "uvicorn.error", "message": "Waiting for application shutdown."}
{"time": "2026-12-02T09:08:54.154+00:00", "level": "INFO", "logger": "uvicorn.error", "message": "Application shutdown complete."}
{"time": "2026-12-02T09:08:54.154+00:00", "level": "INFO", "logger": "uvicorn.error", "message": "Finished server process [12689]"}
```

確かめること（`notes.md` に書く）:

- **全部の行** が JSON になっている（起動と停止の行も）
- 氏名（佐藤）が、どの行にも出ていない
- 422 の行の `request_id` が、応答の `request_id` と同じ

次に、イメージを作り、コンテナで minato につないで確かめる（Claude API を呼ぶので費用がかかる。数円）。

```sh
docker build -t assist-api:b6 .
docker run --rm -p 8000:8000 --env-file .env \
  -e LOG_FORMAT=json -e MINATO_LOG_STDOUT=1 \
  assist-api:b6
```

`.env` は B-2 の手順 7 で作ったもの（`MINATO_BACKEND=minato` と API キー）。

同じように呼び、`event=llm_call` の行に `cost_usd`・`stop_reason`・`model` があり、問い合わせの本文と出力が無いことを確かめる。

## 手順 5: 監視を構成に足す

`practice/foundations/b5/ecs.tf` のコンテナの環境変数に、2 つ足す。

```hcl
      { name = "MINATO_BACKEND", value = var.backend },
      { name = "MINATO_PROVIDER", value = "bedrock" },
      { name = "AWS_REGION", value = var.region },
      { name = "LOG_FORMAT", value = "json" },     # B-6: API のログを 1 行 1 件の JSON に
      { name = "MINATO_LOG_STDOUT", value = "1" }, # B-6: minato の記録をファイルではなく標準出力に
```

`practice/foundations/b5/monitoring.tf`:

```hcl
variable "alarm_email" {
  description = "アラームの通知を受け取るメールアドレス"
  type        = string
}

variable "hourly_llm_cost_limit_usd" {
  description = "1 時間あたりの Claude の費用の上限（超えたら知らせる）"
  type        = number
  default     = 2
}

locals {
  metric_namespace = "Minato/AssistApi"
}

# --- 通知の宛先 ---
resource "aws_sns_topic" "alarms" {
  name = "${var.project}-assist-api-alarms"
}

# 作ったあと、届いた確認のメールのリンクを開くまで、通知は届かない
resource "aws_sns_topic_subscription" "email" {
  topic_arn = aws_sns_topic.alarms.arn
  protocol  = "email"
  endpoint  = var.alarm_email
}

# --- AWS が自動で出す数字のアラーム ---
resource "aws_cloudwatch_metric_alarm" "alb_5xx" {
  alarm_name          = "${var.project}-assist-api-5xx"
  alarm_description   = "API が 5 分間に 5 回以上、5xx を返した"
  namespace           = "AWS/ApplicationELB"
  metric_name         = "HTTPCode_Target_5XX_Count"
  dimensions          = { LoadBalancer = aws_lb.api.arn_suffix }
  statistic           = "Sum"
  period              = 300
  evaluation_periods  = 1
  threshold           = 5
  comparison_operator = "GreaterThanOrEqualToThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alarms.arn]
  ok_actions          = [aws_sns_topic.alarms.arn]
}

resource "aws_cloudwatch_metric_alarm" "alb_latency_p95" {
  alarm_name          = "${var.project}-assist-api-latency-p95"
  alarm_description   = "応答時間の 95% 点が 20 秒を超えた状態が 10 分続いた（本編ステージ 6 の修理受付のしきい値）"
  namespace           = "AWS/ApplicationELB"
  metric_name         = "TargetResponseTime"
  dimensions          = { LoadBalancer = aws_lb.api.arn_suffix }
  extended_statistic  = "p95"
  period              = 300
  evaluation_periods  = 2
  threshold           = 20
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alarms.arn]
  ok_actions          = [aws_sns_topic.alarms.arn]
}

resource "aws_cloudwatch_metric_alarm" "unhealthy_tasks" {
  alarm_name          = "${var.project}-assist-api-unhealthy"
  alarm_description   = "ロードバランサーのヘルスチェックに通らないタスクがある状態が 2 分続いた"
  namespace           = "AWS/ApplicationELB"
  metric_name         = "UnHealthyHostCount"
  dimensions          = { LoadBalancer = aws_lb.api.arn_suffix, TargetGroup = aws_lb_target_group.api.arn_suffix }
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 2
  threshold           = 1
  comparison_operator = "GreaterThanOrEqualToThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alarms.arn]
  ok_actions          = [aws_sns_topic.alarms.arn]
}

resource "aws_cloudwatch_metric_alarm" "ecs_cpu" {
  alarm_name          = "${var.project}-assist-api-cpu"
  alarm_description   = "タスクの CPU の使用率が 80% を超えた状態が 15 分続いた"
  namespace           = "AWS/ECS"
  metric_name         = "CPUUtilization"
  dimensions          = { ClusterName = aws_ecs_cluster.this.name, ServiceName = aws_ecs_service.api.name }
  statistic           = "Average"
  period              = 300
  evaluation_periods  = 3
  threshold           = 80
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alarms.arn]
}

# --- アプリのログ（1 行 1 件の JSON）から作る数字 ---
resource "aws_cloudwatch_log_metric_filter" "llm_cost" {
  name           = "llm-cost"
  log_group_name = aws_cloudwatch_log_group.api.name
  pattern        = "{ $.event = \"llm_call\" }"

  metric_transformation {
    name      = "LlmCostUsd"
    namespace = local.metric_namespace
    value     = "$.cost_usd"
  }
}

resource "aws_cloudwatch_log_metric_filter" "no_answer" {
  name           = "llm-no-answer"
  log_group_name = aws_cloudwatch_log_group.api.name
  pattern        = "{ $.event = \"llm_call\" && ($.stop_reason = \"refusal\" || $.stop_reason = \"max_tokens\") }"

  metric_transformation {
    name      = "LlmNoAnswer"
    namespace = local.metric_namespace
    value     = "1"
  }
}

resource "aws_cloudwatch_log_metric_filter" "guardrail" {
  name           = "guardrail"
  log_group_name = aws_cloudwatch_log_group.api.name
  pattern        = "{ $.event = \"guardrail\" }"

  metric_transformation {
    name      = "GuardrailTriggered"
    namespace = local.metric_namespace
    value     = "1"
  }
}

resource "aws_cloudwatch_log_metric_filter" "api_5xx" {
  name           = "api-5xx"
  log_group_name = aws_cloudwatch_log_group.api.name
  pattern        = "{ $.event = \"request\" && $.status >= 500 }"

  metric_transformation {
    name      = "Api5xx"
    namespace = local.metric_namespace
    value     = "1"
  }
}

resource "aws_cloudwatch_metric_alarm" "llm_cost" {
  alarm_name          = "${var.project}-assist-api-llm-cost"
  alarm_description   = "1 時間の Claude の費用が上限を超えた"
  namespace           = local.metric_namespace
  metric_name         = aws_cloudwatch_log_metric_filter.llm_cost.metric_transformation[0].name
  statistic           = "Sum"
  period              = 3600
  evaluation_periods  = 1
  threshold           = var.hourly_llm_cost_limit_usd
  comparison_operator = "GreaterThanThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alarms.arn]
}

resource "aws_cloudwatch_metric_alarm" "no_answer" {
  alarm_name          = "${var.project}-assist-api-no-answer"
  alarm_description   = "15 分に 3 回以上、Claude から使える答えが返らなかった（断られた・上限で切れた）"
  namespace           = local.metric_namespace
  metric_name         = aws_cloudwatch_log_metric_filter.no_answer.metric_transformation[0].name
  statistic           = "Sum"
  period              = 900
  evaluation_periods  = 1
  threshold           = 3
  comparison_operator = "GreaterThanOrEqualToThreshold"
  treat_missing_data  = "notBreaching"
  alarm_actions       = [aws_sns_topic.alarms.arn]
}
```

- 前半は、AWS が自動で出す数字のアラーム（理論 §4）。後半は、ログの行を数字にするメトリクスフィルターと、その数字のアラーム
- メトリクスフィルターの `pattern` の `{ $.event = "llm_call" }` は、「JSON の `event` 項目が `llm_call` の行」の意味。JSON でないログには使えない（手順 2 で全部の行を JSON にした理由）
- `cost_usd` のように、項目の値をそのまま数字にできる（`value = "$.cost_usd"`）。数えるだけなら `value = "1"`
- `treat_missing_data = "notBreaching"`: リクエストの無い時間に鳴らない（理論 §5）
- `ok_actions`: 戻ったときにも知らせる。CPU・費用・答えなしには付けていない。付けるかを考えて `notes.md` に書く
- ガードレールの数字（`GuardrailTriggered`）には、アラームを付けていない。どのくらいが普通かが分かってから決める（理論 §5「しきい値は最初は仮に」）。ダッシュボードで見る

## 手順 6: GitHub から操作するためのロールを足す

`practice/foundations/b5/github_oidc.tf`:

```hcl
variable "github_repository" {
  description = "GitHub のリポジトリ（owner/name）"
  type        = string
}

variable "state_bucket" {
  description = "Terraform の状態ファイルを置いた S3 のバケット（B-5 の手順 11）"
  type        = string
}

# GitHub Actions が、鍵を持たずに AWS のロールを引き受けるための信頼の設定（OIDC）
resource "aws_iam_openid_connect_provider" "github" {
  url            = "https://token.actions.githubusercontent.com"
  client_id_list = ["sts.amazonaws.com"]
}

locals {
  github_sub = "token.actions.githubusercontent.com:sub"
  github_aud = "token.actions.githubusercontent.com:aud"
}

# --- plan 用: プルリクエストから。読むだけ ---
data "aws_iam_policy_document" "github_plan_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = local.github_aud
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = local.github_sub
      values   = ["repo:${var.github_repository}:pull_request"]
    }
  }
}

resource "aws_iam_role" "github_plan" {
  name               = "${var.project}-github-plan"
  assume_role_policy = data.aws_iam_policy_document.github_plan_trust.json
}

resource "aws_iam_role_policy_attachment" "github_plan_read" {
  role       = aws_iam_role.github_plan.name
  policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}

# plan でも、状態ファイルを読み、鍵（.tflock）を書く
data "aws_iam_policy_document" "state_access" {
  statement {
    actions   = ["s3:ListBucket"]
    resources = ["arn:aws:s3:::${var.state_bucket}"]
  }
  statement {
    actions   = ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"]
    resources = ["arn:aws:s3:::${var.state_bucket}/minato/*"]
  }
}

resource "aws_iam_role_policy" "github_plan_state" {
  name   = "terraform-state"
  role   = aws_iam_role.github_plan.id
  policy = data.aws_iam_policy_document.state_access.json
}

# --- イメージを置く用: main ブランチからだけ。ECR にイメージを置くことしかできない ---
data "aws_iam_policy_document" "github_push_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = local.github_aud
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = local.github_sub
      values   = ["repo:${var.github_repository}:ref:refs/heads/main"]
    }
  }
}

resource "aws_iam_role" "github_push" {
  name               = "${var.project}-github-push"
  assume_role_policy = data.aws_iam_policy_document.github_push_trust.json
}

data "aws_iam_policy_document" "ecr_push" {
  statement {
    actions   = ["ecr:GetAuthorizationToken"]
    resources = ["*"]
  }
  statement {
    actions = [
      "ecr:BatchCheckLayerAvailability",
      "ecr:InitiateLayerUpload",
      "ecr:UploadLayerPart",
      "ecr:CompleteLayerUpload",
      "ecr:PutImage",
      "ecr:BatchGetImage",
    ]
    resources = [aws_ecr_repository.api.arn]
  }
}

resource "aws_iam_role_policy" "github_push" {
  name   = "ecr-push"
  role   = aws_iam_role.github_push.id
  policy = data.aws_iam_policy_document.ecr_push.json
}

# --- 配備用: main ブランチの、承認の要る environment（production）からだけ ---
data "aws_iam_policy_document" "github_deploy_trust" {
  statement {
    actions = ["sts:AssumeRoleWithWebIdentity"]
    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }
    condition {
      test     = "StringEquals"
      variable = local.github_aud
      values   = ["sts.amazonaws.com"]
    }
    condition {
      test     = "StringEquals"
      variable = local.github_sub
      values   = ["repo:${var.github_repository}:environment:production"]
    }
  }
}

resource "aws_iam_role" "github_deploy" {
  name               = "${var.project}-github-deploy"
  assume_role_policy = data.aws_iam_policy_document.github_deploy_trust.json
}

# 練習用のアカウントだけの、強い権限。Terraform はロールやセキュリティグループも作るので、
# 最小権限に絞るのは手間がかかる。顧客のアカウントでは、この形にしない（理論 §9）
resource "aws_iam_role_policy_attachment" "github_deploy_admin" {
  role       = aws_iam_role.github_deploy.name
  policy_arn = "arn:aws:iam::aws:policy/AdministratorAccess"
}

output "github_plan_role_arn" {
  value = aws_iam_role.github_plan.arn
}

output "github_push_role_arn" {
  value = aws_iam_role.github_push.arn
}

output "github_deploy_role_arn" {
  value = aws_iam_role.github_deploy.arn
}
```

- `aws_iam_openid_connect_provider`: 「GitHub が発行するトークンを信じる」という、アカウントに 1 つの設定（理論 §7）
- 3 つのロールの違いは、信頼ポリシーの `sub` と、付ける権限だけ。`sub` の形を理論 §7 の表と照らし合わせる
- 配備用のロールの `AdministratorAccess` は、練習用のアカウントだけ（理論 §7、§9）

`terraform.tfvars.example` と `terraform.tfvars` の最後に、足した変数を書く。

```hcl
# B-6 で足す値
alarm_email       = "you@example.com"             # アラームの通知を受け取るメールアドレス
github_repository = "your-name/your-repo"         # GitHub のリポジトリ（owner/name）
state_bucket      = "minato-tfstate-123456789012" # 状態ファイルのバケット（手順 7）
```

`.tfvars.example` の値は見本のまま、`terraform.tfvars` に自分の値を入れる。

## 手順 7: 手元から作る

GitHub Actions が使うロールは、この構成の中で作る。だから最初の 1 回は、手元から作る（B-5 理論 §6 の鶏と卵）。

B-5 の手順 11 と同じように、状態ファイルのバケットを作り直す。`versions.tf` の `backend "s3"` は B-5 のまま残しておく（バケットの名前が同じなら、書き換えなくてよい）。

```sh
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
STATE_BUCKET=minato-tfstate-$ACCOUNT_ID
aws s3api create-bucket --bucket $STATE_BUCKET \
  --create-bucket-configuration LocationConstraint=ap-northeast-1
aws s3api put-bucket-versioning --bucket $STATE_BUCKET \
  --versioning-configuration Status=Enabled

cd foundations/b5
terraform init -reconfigure
terraform fmt -check -diff
terraform validate
```

**`plan` の前に**、作られる資源の数を予想して `notes.md` に書く（B-5 の数 + 手順 5・6 で足した `resource` の数）。執筆のときに数えた合計は 39。

```sh
terraform plan -out=plan.bin     # desired_count = 0 のまま
terraform apply plan.bin
```

B-5 の手順 6 と同じように、イメージを置いて、`desired_count` を 1 にする。

```sh
cd ../..
REPO=$(terraform -chdir=foundations/b5 output -raw ecr_repository_url)
IMAGE_TAG=$(git rev-parse --short=7 HEAD)
aws ecr get-login-password | docker login --username AWS --password-stdin ${REPO%%/*}
docker build -t $REPO:$IMAGE_TAG .
docker push $REPO:$IMAGE_TAG
cd foundations/b5
# terraform.tfvars の image_tag を $IMAGE_TAG に、desired_count を 1 にする
terraform plan -out=plan.bin
terraform apply plan.bin
aws ecs wait services-stable --cluster minato --services assist-api
```

`git rev-parse --short=7` で、長さを 7 文字に決める。手順 12 のワークフローが付けるタグ（コミットの ID の先頭 7 文字）とそろえる。

## 手順 8: 確認のメールと、ログを調べる

`alarm_email` に、AWS から確認のメール（AWS Notification - Subscription Confirmation）が届く。リンクを開く。開くまで、アラームの通知は届かない（理論 §5）。

```sh
aws sns list-subscriptions-by-topic \
  --topic-arn $(aws sns list-topics --query 'Topics[?ends_with(TopicArn, `minato-assist-api-alarms`)].TopicArn' --output text)
```

`SubscriptionArn` が `PendingConfirmation` でなくなっていることを確かめる。

本物に切り替えて（`backend = "minato"` で `plan` → `apply`）、何回か呼ぶ。

```sh
ALB=$(terraform output -raw alb_url)
for text in "GX-2410 で E11 が出ます" "佐藤花子です。洗濯機が動きません" "保証期間を知りたい"; do
  curl -s -X POST $ALB/v1/classify -H 'Content-Type: application/json' -d "{\"text\": \"$text\"}"; echo
done
```

AWS の画面の CloudWatch → Logs Insights で、ロググループ `/minato/assist-api` を選び、期間を「1 時間」にして、次を実行する（理論 §3）。

```
filter event = "request"
| stats count(*) as n, pct(ms, 95) as p95_ms by path
```

```
filter event = "llm_call"
| stats count(*) as calls, sum(cost_usd) as usd, avg(seconds) as avg_s by model
```

```
filter event = "request" and status >= 400
| fields @timestamp, request_id, path, status
| sort @timestamp desc
```

確かめること（`notes.md` に書く）:

- 氏名（佐藤）で検索して（`filter @message like /佐藤/`）、1 件も出ないこと
- ヘルスチェックの行が、1 時間に何行あるか。1 日・30 日でどのくらいの量になるか（理論 §3）
- CloudWatch → メトリクス → `Minato/AssistApi` に、`LlmCostUsd` が出ていること（ログが届いてから数分かかる）

## 手順 9: アラームを鳴らす

鳴らないアラームは、本当に鳴るかが分からない（理論 §5）。2 つのやり方で鳴らす。

1 つ目。**通知の経路だけ** を確かめる。アラームの状態を、手で「ALARM」にする。

```sh
aws cloudwatch set-alarm-state --alarm-name minato-assist-api-5xx \
  --state-value ALARM --state-reason "通知が届くかの確認"
```

メールが届くことを確かめる。次の評価（数分後）で、自動で OK に戻り、戻ったメールも届く（`ok_actions`）。

2 つ目。**数字から本当に鳴る** ことを確かめる。費用の上限を、わざと小さくする。

```sh
terraform plan -out=plan.bin -var hourly_llm_cost_limit_usd=0.001
terraform apply plan.bin
```

手順 8 の `curl` を何回か実行し、`minato-assist-api-llm-cost` のアラームが鳴ってメールが届くまでの時間を `notes.md` に書く。確かめたら、`-var` を付けずに `plan` → `apply` して戻す。

最後に、`practice/foundations/b5/README.md`（B-5 で書いた構成の説明）に、アラームの一覧を足す。アラームごとに、「何が起きているか」「最初に見るもの（手順 8 のどの問い合わせか）」「取る手（戻す・数を増やす・人の対応に切り替える・顧客に知らせる）」を書く（理論 §5、§9）。

## 手順 10: GitHub の設定

ここからは、構成の変更を手元からではなく GitHub Actions から行う。

リポジトリの変数（vars）を入れる。どれも秘密ではない（鍵を持たないので、secrets は使わない）。

```sh
cd foundations/b5
gh variable set AWS_PLAN_ROLE_ARN   --body "$(terraform output -raw github_plan_role_arn)"
gh variable set AWS_PUSH_ROLE_ARN   --body "$(terraform output -raw github_push_role_arn)"
gh variable set AWS_DEPLOY_ROLE_ARN --body "$(terraform output -raw github_deploy_role_arn)"
gh variable set STATE_BUCKET   --body "$STATE_BUCKET"
gh variable set ALLOWED_CIDR   --body "（terraform.tfvars の allowed_cidr）"
gh variable set DESIRED_COUNT  --body "1"
gh variable set BACKEND        --body "minato"
gh variable set ALARM_EMAIL    --body "（terraform.tfvars の alarm_email）"
gh variable set MODEL_ARNS     --body '["arn:aws:bedrock:...（1 つ目）", "arn:aws:bedrock:...（2 つ目）"]'
gh variable list
```

- `MODEL_ARNS` は、JSON の配列の形の文字列で入れる。Terraform は、環境変数 `TF_VAR_model_arns` の値を、リストとして読む
- 値は `terraform.tfvars` と同じにする。違うと、手元の `plan` とワークフローの `plan` で結果が変わる

environment を作る。GitHub のリポジトリの画面 → Settings → Environments → New environment で `production` を作り、次を設定する（理論 §8）。

| 設定 | 値 |
|---|---|
| Required reviewers | 自分 |
| Deployment branches and tags | Selected branches で `main` だけ |

非公開のリポジトリで Required reviewers が出てこないときは、GitHub のプランで使えない。その場合は、手順 12 の `deploy.yml` の `on:` を `workflow_dispatch` だけにして、手で起動することを承認の代わりにする。どちらにしたかを `notes.md` に書く。

## 手順 11: CI を置き、プルリクエストで plan を読む

リポジトリのルートの `.github/workflows/ci.yml`:

```yaml
# プルリクエストと main への push で、テスト・型の検査・イメージの作成を行う。
# プルリクエストでは、Terraform の plan の結果をコメントに貼る（読むだけの権限で）。
name: ci

on:
  pull_request:
    paths: ["practice/**", ".github/workflows/**"]
  push:
    branches: [main]
    paths: ["practice/**", ".github/workflows/**"]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-24.04
    defaults:
      run:
        working-directory: practice
    steps:
      - uses: actions/checkout@v7
      - uses: astral-sh/setup-uv@v10
        with:
          working-directory: practice
          enable-cache: true
      - run: uv sync --locked
      - run: uv run pytest foundations
      - run: uv run mypy foundations

  image:
    # Fargate と同じ ARM64 の環境で、イメージが作れることだけを確かめる（置かない）
    runs-on: ubuntu-24.04-arm
    steps:
      - uses: actions/checkout@v7
      - run: docker build -t assist-api:ci practice

  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-24.04
    permissions:
      contents: read
      id-token: write       # OIDC で AWS のロールを引き受けるため
      pull-requests: write  # plan の結果をコメントに貼るため
    defaults:
      run:
        working-directory: practice/foundations/b5
    env:
      TF_VAR_allowed_cidr: ${{ vars.ALLOWED_CIDR }}
      TF_VAR_model_arns: ${{ vars.MODEL_ARNS }}
      TF_VAR_desired_count: ${{ vars.DESIRED_COUNT }}
      TF_VAR_backend: ${{ vars.BACKEND }}
      TF_VAR_alarm_email: ${{ vars.ALARM_EMAIL }}
      TF_VAR_github_repository: ${{ github.repository }}
      TF_VAR_state_bucket: ${{ vars.STATE_BUCKET }}
    steps:
      - uses: actions/checkout@v7
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_PLAN_ROLE_ARN }}
          aws-region: ap-northeast-1
      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_wrapper: false
      - name: Use the short commit ID as the image tag (same as deploy.yml)
        env:
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: echo "TF_VAR_image_tag=${HEAD_SHA::7}" >> "$GITHUB_ENV"
      - run: terraform init -input=false
      - run: terraform plan -input=false -no-color -lock-timeout=5m > plan.txt
      - name: Comment plan on the pull request
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          {
            echo '### terraform plan'
            echo '```'
            tail -c 60000 plan.txt
            echo '```'
          } > comment.md
          gh pr comment ${{ github.event.pull_request.number }} --body-file comment.md
```

- `test` と `image` は、鍵が要らない。プルリクエストでも main でも動く
- `image` は、Fargate と同じ ARM64 の実行環境（`ubuntu-24.04-arm`）でイメージを作る。非公開のリポジトリで ARM64 の実行環境が使えないときは、`ubuntu-24.04` で `docker/setup-qemu-action` と `docker buildx build --platform linux/arm64` を使う（遅くなる）
- `plan` だけが AWS に触る。`permissions` の `id-token: write` が、OIDC のトークンをもらうのに要る（理論 §7）
- `terraform_wrapper: false`: セットアップのアクションが `terraform` を包む機能を切る。`> plan.txt` で、plan の結果だけをファイルに書くため
- plan に渡すイメージのタグは、プルリクエストの先頭のコミットの 7 文字。まだ ECR に無いタグなので、plan の中のタスク定義の変更は「マージしたらこうなる」の見込み

`.terraform.lock.hcl` がリポジトリに入っていることを確かめる（B-5 の手順 3）。GitHub の実行環境（Linux）で `terraform init` が通らないときは、手元で `terraform providers lock -platform=linux_amd64 -platform=darwin_arm64` を実行して、Linux の分の記録を足す。

ブランチを作ってプルリクエストを出す。中身には、構成が変わる小さな変更を入れる（例: `monitoring.tf` の CPU のしきい値を 80 から 70 に）。

```sh
git switch -c b6-ci
git add .github/workflows/ci.yml practice/
git commit -m "B-6: CI を足し、CPU のアラームのしきい値を 70% に"
git push -u origin b6-ci
gh pr create --fill
gh pr checks --watch
```

確かめること（`notes.md` に書く）:

- 3 つのジョブが通る。落ちたら、ログを読んで直す
- プルリクエストに、plan の結果のコメントが付く。変わるのが CPU のアラーム（`~`）とタスク定義（`-/+`）だけかを読む（B-5 理論 §5）
- 読んだ結果、マージしてよいかを判断する。この判断がレビュー

## 手順 12: CD を置き、承認して配備する

リポジトリのルートの `.github/workflows/deploy.yml`:

```yaml
# main に入った変更を配備する。
# 1. イメージを作って ECR に置く（置くだけでは何も動かない。タグは上書きできないので、前のイメージも残る）
# 2. 承認（environment: production）を待ってから、Terraform で適用する
name: deploy

on:
  push:
    branches: [main]
    paths: ["practice/**"]
  workflow_dispatch:

# 配備は 1 つずつ。前の配備の途中で次を始めない（状態ファイルの鍵の取り合いと、入れ替えの重なりを防ぐ）
concurrency:
  group: deploy-production
  cancel-in-progress: false

permissions:
  contents: read
  id-token: write

env:
  AWS_REGION: ap-northeast-1

jobs:
  image:
    runs-on: ubuntu-24.04-arm   # Fargate と同じ ARM64 でイメージを作る
    outputs:
      tag: ${{ steps.push.outputs.tag }}
    steps:
      - uses: actions/checkout@v7
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_PUSH_ROLE_ARN }}   # ECR に置くことしかできないロール（github_oidc.tf）
          aws-region: ${{ env.AWS_REGION }}
      - id: ecr
        uses: aws-actions/amazon-ecr-login@v2
      - id: push
        env:
          REGISTRY: ${{ steps.ecr.outputs.registry }}
        run: |
          TAG="${GITHUB_SHA::7}"
          docker build -t "$REGISTRY/minato-assist-api:$TAG" practice
          docker push "$REGISTRY/minato-assist-api:$TAG"
          echo "tag=$TAG" >> "$GITHUB_OUTPUT"

  deploy:
    needs: image
    runs-on: ubuntu-24.04
    environment: production
    defaults:
      run:
        working-directory: practice/foundations/b5
    env:
      TF_VAR_image_tag: ${{ needs.image.outputs.tag }}
      TF_VAR_allowed_cidr: ${{ vars.ALLOWED_CIDR }}
      TF_VAR_model_arns: ${{ vars.MODEL_ARNS }}
      TF_VAR_desired_count: ${{ vars.DESIRED_COUNT }}
      TF_VAR_backend: ${{ vars.BACKEND }}
      TF_VAR_alarm_email: ${{ vars.ALARM_EMAIL }}
      TF_VAR_github_repository: ${{ github.repository }}
      TF_VAR_state_bucket: ${{ vars.STATE_BUCKET }}
    steps:
      - uses: actions/checkout@v7
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}
      - uses: hashicorp/setup-terraform@v4
        with:
          terraform_wrapper: false
      - run: terraform init -input=false
      - run: terraform plan -input=false -lock-timeout=5m -out=plan.bin
      - run: terraform apply -input=false -lock-timeout=5m plan.bin
      - name: Wait for the service to become stable
        run: |
          aws ecs wait services-stable --cluster minato --services assist-api
          aws ecs describe-services --cluster minato --services assist-api \
            --query 'services[0].deployments[].[status,rolloutState,taskDefinition]' --output table
```

- `image` ジョブは、イメージを置くだけのロールを使う。置くだけでは、動いているものは変わらない
- `deploy` ジョブは、`environment: production` の承認を待ってから始まる。承認を通ったので、トークンの `sub` が `environment:production` になり、配備用のロールを引き受けられる（理論 §7、§8）
- `plan -out` → `apply plan.bin`: 読んだ（ここでは保存した）plan だけを適用する（B-5 理論 §5）
- 確かめは `aws ecs wait services-stable`。ロードバランサーは自分の IP だけを許しているので、GitHub の実行環境からは `curl` で呼べない
- ECR のタグは上書きできない（B-4）。同じコミットでワークフローを全部やり直すと、`image` ジョブがタグの重なりで落ちる。やり直すときは、失敗したジョブだけを再実行する

手順 11 のプルリクエストに `deploy.yml` を足して push し、マージする。

```sh
git add .github/workflows/deploy.yml
git commit -m "B-6: main に入ったら承認のあとに配備する"
git push
gh pr merge --merge
gh run list --workflow deploy.yml
```

GitHub の画面の Actions で、`deploy` の実行が承認待ち（Waiting）になる。承認の前に、プルリクエストの plan のコメントをもう一度読む（理論 §6）。Review deployments → Approve で承認する。

確かめること（`notes.md` に書く）:

- `image` → 承認 → `deploy` の順に進み、最後の表で新しいタスク定義が `PRIMARY`・`COMPLETED` になる
- 手元から `curl $ALB/health` と `/v1/classify` が答える
- `aws cloudwatch describe-alarms --alarm-names minato-assist-api-cpu --query 'MetricAlarms[0].Threshold'` が 70 になっている
- 手元で `terraform plan` を実行すると、`No changes.` になる（ワークフローと手元が同じ状態ファイルと同じ値を使っている）
- AWS の画面の CloudTrail で、配備の操作が `minato-github-deploy` のロールで行われている（誰がやったかが残る）

## 手順 13: 戻す

壊れた版を出して、戻す（理論 §6）。

1. `practice/foundations/b1/app.py` の `/health` が 500 を返すように壊し、プルリクエスト → マージ → 承認で配備する
2. B-4 で設定した自動の戻し（サーキットブレーカー）が働き、前の版に戻ることを確かめる。`deploy` ジョブは `wait services-stable` で落ちる（または時間切れになる）
3. 健康でないタスクのアラーム（`minato-assist-api-unhealthy`）のメールが届いたかを確かめる
4. 壊した変更を `git revert` で戻し、同じ流れで配備する

```sh
git revert <壊したコミット>
git push    # main に直接、またはプルリクエストで
```

AWS の画面で前のタスク定義に戻すのではなく、コードを戻して同じ流れで出す理由を `notes.md` に書く（B-5 理論 §8）。

## 手順 14: 片付ける

ワークフローを止める。止めないと、片付けたあとの push で配備が動いて失敗する。

```sh
gh workflow disable deploy.yml
gh workflow disable ci.yml
```

手元から消す。

```sh
cd practice/foundations/b5
terraform plan -destroy        # 消える数が手順 7 の数と合うか
terraform destroy
```

- OIDC の設定（`aws_iam_openid_connect_provider`）と 3 つのロールも消える。GitHub Actions は、もう AWS に触れない
- SNS の購読も消える。確認のリンクを開かなかった購読は、Terraform から消せずに残ることがある。数日で自動で消える

消え残りを確かめる（B-5 の手順 12 のコマンドに加えて）。

```sh
aws cloudwatch describe-alarms --alarm-name-prefix minato --query 'MetricAlarms[].AlarmName'
aws iam list-open-id-connect-providers
aws sns list-topics
```

状態ファイルのバケットを、B-5 の手順 12 と同じように空にしてから消す。GitHub の変数と environment を消す。

```sh
for v in AWS_PLAN_ROLE_ARN AWS_PUSH_ROLE_ARN AWS_DEPLOY_ROLE_ARN STATE_BUCKET ALLOWED_CIDR DESIRED_COUNT BACKEND ALARM_EMAIL MODEL_ARNS; do
  gh variable delete $v
done
colima stop    # Colima の場合
```

environment は、Settings → Environments で消す。翌日に、Billing and Cost Management で費用を確かめる。

## 手順 15: 自分で足す

1. **ヘルスチェックの行を減らす**: `/health` で 200 のときは、ミドルウェアのログを出さないようにする。減らした分の行数と、失うもの（ヘルスチェックが遅くなったことに気づけない）を `notes.md` に書く
2. **ダッシュボード**: `aws_cloudwatch_dashboard` で、リクエストの数・5xx・応答時間の 95% 点・Claude の費用・答えなし・ガードレールを 1 枚に並べる。運用担当が最初に開く画面として、`README.md` から案内する
3. **plan に削除があれば止める**: `deploy` ジョブで、`terraform show -json plan.bin` から削除（`delete`）を含む変更を数え、1 つでもあれば `apply` の前に失敗させる。意図した削除のときにどう通すかも決める
4. **配備用のロールを絞る**: `AdministratorAccess` を外し、この構成が作る資源の種類（ECS、ELB、IAM のロール、CloudWatch、SNS、ECR）だけの権限にする。IAM の権限は、ロールの名前を `minato-*` に絞る。`plan` → `apply` が通るまで、足りない権限を CloudTrail の拒否の記録から探して足す（理論 §9）

## 終わったら

- [ ] 手元で API を動かし、全部の行が JSON で、氏名が出ないことを確かめた
- [ ] コンテナで minato につなぎ、`llm_call` の行に費用があり、本文と出力が無いことを確かめた
- [ ] 作られる資源の数を `plan` の前に予想し、合っているかを確かめた
- [ ] 確認のメールのリンクを開き、Logs Insights で 3 つの問い合わせを実行した
- [ ] アラームを手で鳴らし、費用のアラームを数字から鳴らして、メールが届くことを確かめた
- [ ] アラームの一覧と対応を `README.md` に書いた
- [ ] プルリクエストで、テスト・型の検査・イメージ・plan のコメントが動いた
- [ ] 承認してから配備され、手元の `plan` が `No changes.` になることを確かめた
- [ ] 壊れた版を出し、自動の戻しとアラームを確かめ、`git revert` で戻した
- [ ] ワークフローを止め、`destroy` と状態ファイルのバケット・GitHub の変数を片付け、翌日の費用を確かめた

これで B トラックは終わり。本編のステージ 6 に戻り、本番構成の設計書（審査資料）の監視・配備・権限の部分を、この章で作ったものに照らして見直す。
