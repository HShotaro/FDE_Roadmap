# B-1 実践: オペレーター補助を API にする

[理論](theory.md) を読み、確認問題に答えてから始める。

本編で作ったオペレーター補助（分類・修理受付・回答の下書き）を、FastAPI の API にする。
AI の処理は protocol で切り、**偽物（費用なし）と本物（本編の `minato`）を差し替えられる** 作りにする。本編を進めていなくても、偽物で最後まで進められる。

この章の成果物（`practice/foundations/b1/`）:

| ファイル | 中身 |
|---|---|
| `api-design.md` | API の設計（コードより先に書く） |
| `schemas.py` | 入出力の型 |
| `backend.py` | AI の処理の protocol と、偽物・本物の中身 |
| `app.py` | API |
| `blocking_demo.py` | 同期と非同期の違いを確かめる実験 |
| `tests/test_app.py` | テスト |
| `notes.md` | 試したことと、気づいたこと |

## 手順 1: 準備

```sh
cd practice
uv add fastapi uvicorn httpx
mkdir -p foundations/b1/tests
touch foundations/b1/__init__.py foundations/b1/tests/__init__.py
```

- `uvicorn` は、FastAPI のアプリを動かすサーバー
- `httpx` は、HTTP を呼ぶ道具。テスト（`TestClient`）と、実験の送り手で使う

## 手順 2: 設計を書く

コードを書く前に、`practice/foundations/b1/api-design.md` に API の設計を書く（理論 §3）。読み手は、オペレーターの画面を作る開発者（CRM の担当会社）。

```markdown
# オペレーター補助 API の設計

## エンドポイント
| メソッド | パス | 何をするか | 時間の目安 |
|---|---|---|---|

## 入力
| 項目 | 型 | 必須 | 上限 | 説明 |
|---|---|---|---|---|

## 出力（エンドポイントごと）

## エラー
| 状態コード | code | いつ | 画面がすること |
|---|---|---|---|

## 約束
- 送り直してよいか:
- 時間切れ:
- リクエスト ID:
- ログに残すもの・残さないもの:
```

本編のステージ 4・6 の出力（`Classification`、`RepairIntake`、`Draft`）のうち、画面に要る項目だけを選ぶ。理由（例えば `reason` を画面に出すか）も書く。
このあと写すコードの設計と比べて、違うところがあれば、どちらが良いかを `notes.md` に書く。

## 手順 3: 入出力の型

`practice/foundations/b1/schemas.py`:

```python
"""API の入出力の形。ここに書いた型から、API の仕様書（OpenAPI）が自動で作られる。"""

from typing import Literal

from pydantic import BaseModel, Field


Category = Literal["使い方", "故障・修理", "部品・消耗品", "その他", "判断できない"]
ErrorCode = Literal["invalid_request", "cannot_answer", "upstream_unavailable", "internal_error"]


class InquiryRequest(BaseModel):
    text: str = Field(min_length=1, max_length=4000, description="お客様の問い合わせ（電話の書き起こし、またはメール）")


class ClassifyResponse(BaseModel):
    category: Category
    summary: str
    reason: str


class RepairIntakeResponse(BaseModel):
    model_number: str | None
    error_code: str | None
    serial_number: str | None
    missing: list[str]
    questions: list[str]
    repair_judgement: Literal["修理が必要", "案内で直る見込み", "判断できない"]
    guidance: str
    notes: list[str] = Field(description="ガードレールが働いたときの説明")


class Source(BaseModel):
    number: int
    title: str
    cited_text: str


class DraftAnswerResponse(BaseModel):
    text: str
    sources: list[Source]
    notes: list[str]


class ErrorResponse(BaseModel):
    """エラーの形をそろえる。画面の側は code で分岐し、message は人に見せる。"""

    code: ErrorCode
    message: str
    request_id: str
```

- 入力の本文に、長さの下限と上限を付ける。上限は本編ステージ 6 のガードレール（4,000 文字）と同じにする
- 決まった値しか取らない項目（分類、見立て、エラーの `code`）は `Literal` で書く。仕様書にも、取りうる値が載る
- エラーの形を `ErrorResponse` の 1 つにそろえる（理論 §3）

## 手順 4: AI の処理の差し替え口

`practice/foundations/b1/backend.py`:

```python
"""AI の処理の差し替え口。API はこの Protocol だけを知り、中身（偽物か本物か）を知らない。"""

import re
from collections.abc import Callable
from typing import Protocol, TypeVar

from .schemas import Category, ClassifyResponse, DraftAnswerResponse, RepairIntakeResponse, Source


T = TypeVar("T")


class AssistantUnavailable(Exception):
    """AI の処理を呼べなかった（LLM の API の障害、時間切れなど）。時間をおけば直るかもしれない。"""


class CannotAnswer(Exception):
    """この入力には答えられない（断られた、入力が長すぎる、など）。同じ入力で送り直しても同じ。"""


class Assistant(Protocol):
    def classify(self, text: str) -> ClassifyResponse: ...
    def repair_intake(self, text: str) -> RepairIntakeResponse: ...
    def draft_answer(self, text: str) -> DraftAnswerResponse: ...


class FakeAssistant:
    """キーワードと正規表現だけで答える偽物。開発とテストで使う。API の費用がかからず、答えが毎回同じ。"""

    MODEL_NUMBER = re.compile(r"[A-Z]{2}-?\d{4}", re.IGNORECASE)
    ERROR_CODE = re.compile(r"\b[A-Z]\d{2}\b", re.IGNORECASE)

    def classify(self, text: str) -> ClassifyResponse:
        category: Category
        if any(w in text for w in ("動かない", "エラー", "壊れ", "出ない", "水漏れ")):
            category = "故障・修理"
        elif any(w in text for w in ("フィルター", "部品", "リモコン")):
            category = "部品・消耗品"
        elif any(w in text for w in ("使い方", "設定", "どうやって", "方法")):
            category = "使い方"
        else:
            category = "その他"
        return ClassifyResponse(category=category, summary=text[:30], reason="（偽物）キーワードで判定")

    def repair_intake(self, text: str) -> RepairIntakeResponse:
        model = self.MODEL_NUMBER.search(text)
        code = self.ERROR_CODE.search(text)
        missing = [name for name, found in (("型番", model), ("エラーコード", code)) if not found] + ["製造番号", "設置場所"]
        return RepairIntakeResponse(
            model_number=re.sub(r"^([A-Z]{2})-?", r"\1-", model.group(0).upper()) if model else None,
            error_code=code.group(0).upper() if code else None,
            serial_number=None,
            missing=missing,
            questions=[f"{m}を教えていただけますか" for m in missing],
            repair_judgement="判断できない",
            guidance="",
            notes=["（偽物）型番とエラーコードを正規表現で取り出しただけ"],
        )

    def draft_answer(self, text: str) -> DraftAnswerResponse:
        return DraftAnswerResponse(
            text="（偽物）取扱説明書の該当箇所をご案内します。",
            sources=[Source(number=1, title="（偽物）取扱説明書", cited_text="…")],
            notes=[],
        )


class MinatoAssistant:
    """本編（ステージ 6）の本番の入口（minato.service）につなぐ。呼ぶたびに Claude API の費用がかかる。"""

    def __init__(self) -> None:
        # 本編のコードがある環境でだけ読み込む。無い環境でも、この API は偽物で動く
        import anthropic
        from minato import service  # type: ignore[import-not-found]
        from minato.llm import NoAnswerError  # type: ignore[import-not-found]

        self._service = service
        self._no_answer = NoAnswerError
        self._api_error = anthropic.APIError

    def _call(self, fn: Callable[[str], T], text: str) -> T:
        try:
            return fn(text)
        except self._no_answer as e:
            raise CannotAnswer(str(e)) from e
        except self._api_error as e:
            raise AssistantUnavailable(type(e).__name__) from e

    def classify(self, text: str) -> ClassifyResponse:
        c = self._call(self._service.classify_text, text)
        return ClassifyResponse(category=c.category, summary=c.summary, reason=c.reason)

    def repair_intake(self, text: str) -> RepairIntakeResponse:
        r, notes = self._call(self._service.intake_text, text)
        return RepairIntakeResponse(**r.model_dump(include=set(RepairIntakeResponse.model_fields) - {"notes"}), notes=notes)

    def draft_answer(self, text: str) -> DraftAnswerResponse:
        d, notes = self._call(self._service.draft_text, text)
        sources = [Source(number=n, title=title, cited_text=cited) for n, title, cited in d.sources]
        return DraftAnswerResponse(text=d.text, sources=sources, notes=notes)
```

作りのポイント:

- `Assistant` は protocol。API はこれだけを知る（理論 §5）
- `FakeAssistant` は、キーワードと正規表現だけで答える偽物。答えの中身は粗いが、**形は本物と同じ**。画面の開発者に先に渡せる
- `MinatoAssistant` は、本編ステージ 6 の本番の入口（`minato.service`）につなぐ。マスキングとガードレールも、そのまま通る
- 失敗を 2 つの例外に分ける。`CannotAnswer`（送り直しても同じ）と `AssistantUnavailable`（時間をおけば直るかもしれない）。本編の `NoAnswerError` と `anthropic.APIError` を、API の言葉に言い換えている
- 本編のコードは `MinatoAssistant` を作るときにだけ読み込む。本編を進めていない環境でも、偽物で動く

## 手順 5: API

`practice/foundations/b1/app.py`:

```python
"""オペレーター補助の API。

    uv run uvicorn foundations.b1.app:app --reload                   # 偽物で動かす（費用なし）
    MINATO_BACKEND=minato uv run uvicorn foundations.b1.app:app      # 本編の minato につなぐ（費用あり）

動かしたら http://127.0.0.1:8000/docs で、API の仕様書を見ながら試せる。
"""

import logging
import os
import time
import uuid
from collections.abc import Awaitable, Callable
from functools import cache
from typing import Annotated, Any

from fastapi import Depends, FastAPI, Request, Response
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

from .backend import Assistant, AssistantUnavailable, CannotAnswer, FakeAssistant, MinatoAssistant
from .schemas import ClassifyResponse, DraftAnswerResponse, ErrorCode, ErrorResponse, InquiryRequest, RepairIntakeResponse

log = logging.getLogger("minato.api")
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")

ERRORS: dict[int | str, dict[str, Any]] = {
    422: {"model": ErrorResponse, "description": "入力の形が違う（invalid_request）、またはこの入力には AI が答えられない（cannot_answer）。送り直しても同じ"},
    503: {"model": ErrorResponse, "description": "AI の処理を一時的に呼べない。時間をおいて送り直す"},
}


@cache
def get_assistant() -> Assistant:
    """どちらの中身を使うかを、環境変数で決める。テストではこの関数ごと差し替える。"""
    return MinatoAssistant() if os.environ.get("MINATO_BACKEND") == "minato" else FakeAssistant()


AssistantDep = Annotated[Assistant, Depends(get_assistant)]

app = FastAPI(title="ミナトホーム オペレーター補助 API", version="1.0.0")


@app.middleware("http")
async def request_id_and_timing(request: Request, call_next: Callable[[Request], Awaitable[Response]]) -> Response:
    """リクエストごとに ID を付け、かかった時間をログに残す。ID は応答のヘッダーでも返し、問い合わせのときに使う。"""
    request_id = request.headers.get("X-Request-ID") or uuid.uuid4().hex[:12]
    request.state.request_id = request_id
    started = time.monotonic()
    try:
        response = await call_next(request)
    except Exception:
        # 想定外の例外。中身（例外の文、スタックトレース、プロンプト）は応答に出さず、ログに request_id と一緒に残す
        log.exception("request_id=%s unexpected error", request_id)
        response = error(request, 500, "internal_error", "予期しないエラーが起きました。")
    response.headers["X-Request-ID"] = request_id
    # 問い合わせの本文（個人情報を含みうる）はログに残さない。残すのは経路・結果・時間だけ
    log.info("request_id=%s method=%s path=%s status=%d ms=%d", request_id, request.method, request.url.path, response.status_code, (time.monotonic() - started) * 1000)
    return response


def error(request: Request, status: int, code: ErrorCode, message: str) -> JSONResponse:
    body = ErrorResponse(code=code, message=message, request_id=request.state.request_id)
    return JSONResponse(status_code=status, content=body.model_dump())


@app.exception_handler(RequestValidationError)
async def invalid_request(request: Request, exc: RequestValidationError) -> JSONResponse:
    # どの項目がなぜ違うかは伝えるが、送られてきた値そのもの（問い合わせの本文）は返さない
    problems = "; ".join(f"{'.'.join(str(p) for p in e['loc'][1:])}: {e['msg']}" for e in exc.errors())
    return error(request, 422, "invalid_request", f"入力の形が違います（{problems}）")


@app.exception_handler(CannotAnswer)
async def cannot_answer(request: Request, exc: CannotAnswer) -> JSONResponse:
    return error(request, 422, "cannot_answer", "この問い合わせには AI の補助を出せません。通常どおり対応してください。")


@app.exception_handler(AssistantUnavailable)
async def unavailable(request: Request, exc: AssistantUnavailable) -> JSONResponse:
    response = error(request, 503, "upstream_unavailable", "AI の補助を一時的に使えません。通常どおり対応してください。")
    response.headers["Retry-After"] = "30"
    return response



@app.get("/health")
def health() -> dict[str, str]:
    """ロードバランサーが、この API が生きているかを確かめるのに使う（B-4）。"""
    return {"status": "ok"}


# AI の処理は時間がかかり、中で同期の（待つ）呼び出しをする。async def ではなく def にすると、
# FastAPI が別のスレッドで動かし、ほかのリクエストを止めない（理論 §6）
@app.post("/v1/classify", response_model=ClassifyResponse, responses=ERRORS)
def classify(body: InquiryRequest, assistant: AssistantDep) -> ClassifyResponse:
    return assistant.classify(body.text)


@app.post("/v1/repair-intake", response_model=RepairIntakeResponse, responses=ERRORS)
def repair_intake(body: InquiryRequest, assistant: AssistantDep) -> RepairIntakeResponse:
    return assistant.repair_intake(body.text)


@app.post("/v1/draft-answer", response_model=DraftAnswerResponse, responses=ERRORS)
def draft_answer(body: InquiryRequest, assistant: AssistantDep) -> DraftAnswerResponse:
    return assistant.draft_answer(body.text)
```

作りのポイント（理論との対応）:

- `get_assistant` で中身を決め、`Depends` で各エンドポイントに渡す。テストでは `app.dependency_overrides` で差し替える（理論 §5）
- ミドルウェアで、リクエストごとに ID を付け、応答のヘッダーに返し、経路・状態コード・時間をログに残す。本文はログに残さない（理論 §8）
- 想定外の例外もミドルウェアの中で受け止める。外に任せると、応答にリクエスト ID が付かず、アクセスのログも残らない
- エラーは 4 種類の `code` に分け、状態コードを使い分ける（理論 §7）。入力の形の誤りも、FastAPI の既定の形ではなく、そろえた形で返す
- AI の処理を呼ぶエンドポイントは `def` で書く。中で同期の SDK を呼ぶため（理論 §6、手順 8 で確かめる）

## 手順 6: 動かして呼ぶ

偽物で動かす。

```sh
uv run uvicorn foundations.b1.app:app --reload
```

ブラウザで http://127.0.0.1:8000/docs を開く。手順 3 の型から作られた仕様書が表示され、その場で API を試せる。

別のターミナルで、`curl` でも呼ぶ。

```sh
curl -s localhost:8000/health

curl -s -i -X POST localhost:8000/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": "GX-2410 でエラー E11 が出てお湯が出ない"}'

curl -s -X POST localhost:8000/v1/repair-intake \
  -H 'Content-Type: application/json' \
  -d '{"text": "gx2410 で E11 が出ます"}'

curl -s -X POST localhost:8000/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": ""}'
```

確かめること（`notes.md` に書く）:

- 応答のヘッダーの `X-Request-ID` と、サーバーのログの `request_id` が同じか
- 空の本文を送ったときのエラーの形と状態コード
- `-H 'X-Request-ID: my-test-1'` を付けて送ると、その ID がそのまま返るか
- サーバーのログに、問い合わせの本文が出ていないか

## 手順 7: テスト

`practice/foundations/b1/tests/test_app.py`:

```python
"""API のテスト。AI の中身は偽物に差し替えるので、API の費用はかからない。"""

from collections.abc import Iterator

import pytest
from fastapi.testclient import TestClient

from foundations.b1.app import app, get_assistant
from foundations.b1.backend import AssistantUnavailable, CannotAnswer, FakeAssistant
from foundations.b1.schemas import ClassifyResponse


class FailingAssistant(FakeAssistant):
    """分類だけ、指定した例外を投げる。"""

    def __init__(self, exc: Exception) -> None:
        self.exc = exc

    def classify(self, text: str) -> ClassifyResponse:
        raise self.exc


@pytest.fixture
def client() -> Iterator[TestClient]:
    app.dependency_overrides[get_assistant] = FakeAssistant
    yield TestClient(app)
    app.dependency_overrides.clear()


def use(assistant: FakeAssistant) -> TestClient:
    app.dependency_overrides[get_assistant] = lambda: assistant
    return TestClient(app)


def test_health(client: TestClient) -> None:
    assert client.get("/health").json() == {"status": "ok"}


def test_classify(client: TestClient) -> None:
    response = client.post("/v1/classify", json={"text": "GX-2410 でエラーが出てお湯が出ない"})
    assert response.status_code == 200
    assert response.json()["category"] == "故障・修理"


def test_repair_intake_normalizes_model_number(client: TestClient) -> None:
    body = client.post("/v1/repair-intake", json={"text": "gx2410 で E11 が出ます"}).json()
    assert (body["model_number"], body["error_code"]) == ("GX-2410", "E11")
    assert "型番" not in body["missing"]


def test_request_id_is_returned_and_reused(client: TestClient) -> None:
    assert len(client.get("/health").headers["X-Request-ID"]) == 12
    assert client.get("/health", headers={"X-Request-ID": "abc123"}).headers["X-Request-ID"] == "abc123"


@pytest.mark.parametrize("payload", [{}, {"text": ""}, {"text": "あ" * 4001}, {"txt": "typo"}])
def test_invalid_request_has_common_error_shape(client: TestClient, payload: dict[str, str]) -> None:
    response = client.post("/v1/classify", json=payload)
    assert response.status_code == 422
    body = response.json()
    assert body["code"] == "invalid_request"
    assert body["request_id"] == response.headers["X-Request-ID"]
    assert "あああ" not in body["message"]  # 送られてきた本文をそのまま返さない


def test_cannot_answer_is_422() -> None:
    response = use(FailingAssistant(CannotAnswer("refusal"))).post("/v1/classify", json={"text": "x"})
    assert (response.status_code, response.json()["code"]) == (422, "cannot_answer")
    app.dependency_overrides.clear()


def test_upstream_unavailable_is_503_with_retry_after() -> None:
    response = use(FailingAssistant(AssistantUnavailable("APITimeoutError"))).post("/v1/classify", json={"text": "x"})
    assert (response.status_code, response.json()["code"]) == (503, "upstream_unavailable")
    assert response.headers["Retry-After"] == "30"
    app.dependency_overrides.clear()


def test_unexpected_error_does_not_leak_details() -> None:
    response = use(FailingAssistant(RuntimeError("system prompt: 秘密の指示"))).post("/v1/classify", json={"text": "x"})
    assert response.status_code == 500
    assert "秘密" not in response.text
    assert response.json()["request_id"] == response.headers["X-Request-ID"]
    app.dependency_overrides.clear()


def test_openapi_lists_endpoints(client: TestClient) -> None:
    paths = client.get("/openapi.json").json()["paths"]
    assert {"/health", "/v1/classify", "/v1/repair-intake", "/v1/draft-answer"} <= set(paths)
```

作りのポイント:

- `app.dependency_overrides[get_assistant]` で、中身を偽物や、決まった例外を投げる版に差し替える
- 成功だけでなく、**失敗の 4 種類** がそれぞれ決めた状態コードと `code` になるかを確かめる
- 入力の誤りのメッセージに、送られた本文が含まれないこと、想定外の例外の文が応答に漏れないことを確かめる（理論 §7）

```sh
uv run pytest foundations/b1 -v
uv run mypy foundations/b1
```

本編のコード（`minato`）が無い環境では、mypy が `minato` を見つけられないので、`backend.py` の読み込みの行に型の検査の除外（`# type: ignore[import-not-found]`）を付けてある。

## 手順 8: 同期と非同期を確かめる

`practice/foundations/b1/blocking_demo.py`:

```python
"""同期と非同期の違いを確かめる実験。どの道も、中で 1 秒待つ（LLM の呼び出しの代わり）。

    uv run uvicorn foundations.b1.blocking_demo:app --port 8001
    uv run python -m foundations.b1.blocking_demo                  # 別のターミナルで。5 件ずつ同時に送る
"""

import asyncio
import time

import httpx
from fastapi import FastAPI

app = FastAPI()


@app.get("/async-blocking")
async def async_blocking() -> dict[str, str]:
    time.sleep(1)  # async def の中で、同期の（待つ）処理を呼ぶ
    return {"kind": "async def + time.sleep"}


@app.get("/sync")
def sync() -> dict[str, str]:
    time.sleep(1)  # def なので、FastAPI が別のスレッドで動かす
    return {"kind": "def + time.sleep"}


@app.get("/async-await")
async def async_await() -> dict[str, str]:
    await asyncio.sleep(1)  # 非同期で待つ
    return {"kind": "async def + await asyncio.sleep"}


async def measure(path: str, n: int = 5) -> float:
    async with httpx.AsyncClient(base_url="http://127.0.0.1:8001", timeout=30) as client:
        started = time.monotonic()
        await asyncio.gather(*(client.get(path) for _ in range(n)))
        return time.monotonic() - started


async def main() -> None:
    for path in ("/async-blocking", "/sync", "/async-await"):
        print(f"{path:16s} 5 件を同時に送って {await measure(path):.1f} 秒")


if __name__ == "__main__":
    asyncio.run(main())
```

3 つの道は、どれも中で 1 秒待つ（LLM の呼び出しの代わり）。**実行する前に**、それぞれ 5 件を同時に送ると何秒かかるかを予想して `notes.md` に書く。

```sh
uv run uvicorn foundations.b1.blocking_demo:app --port 8001
```

別のターミナルで:

```sh
uv run python -m foundations.b1.blocking_demo
```

`/async-blocking` だけが約 5 秒、ほかの 2 つは約 1 秒になるはず。予想と比べ、理論 §6 の表と結びつけて理由を書く。

続けて、`app.py` の `classify` を `async def` に変え、`FakeAssistant.classify` の中に `time.sleep(1)` を足して、同じことが API でも起きるかを確かめる。確かめたら元に戻す。

## 手順 9: 本物につなぐ（任意・費用あり）

本編のステージ 6 まで進めていて、`practice/minato/` がある場合だけ。Claude API の費用がかかる（1 回の呼び出しで数円〜十数円）。

```sh
MINATO_BACKEND=minato uv run uvicorn foundations.b1.app:app
```

`/docs` から 3 つのエンドポイントを 1 回ずつ試し、次を確かめて `notes.md` に書く。

- 偽物と本物で、出力の形が同じか（画面の側を変えずに差し替えられるか）
- かかった時間（サーバーのログの `ms`）。通話中に使う修理受付は、画面の側の時間切れに収まるか（理論 §6）
- 問い合わせに名前を入れて送り、本編の `logs/llm.jsonl` にマスキング後の文だけが残っているか

## 手順 10: 自分で足す

次の 3 つを足し、それぞれテストを書く。

1. **まとめて処理するエンドポイント**: `POST /v1/assist` を足す。分類したうえで、故障・修理なら修理受付の補助、使い方・部品なら回答の下書きを返す（本編の `assist.py` と同じ流れ）。出力の形を設計し、`api-design.md` に足す
2. **製品の情報を返すエンドポイント**: `GET /v1/products/{model_number}` を足す。型番の表記ゆれ（`gx2410`）を受け付け、無ければ 404 を、そろえたエラーの形で返す。`code` に `not_found` を足す
3. **偽物の改善**: `FakeAssistant.repair_intake` を、エラーコードの一覧（ハードコードでよい）を引いて「案内で直る見込み」も返せるようにする。画面の開発者が、3 つの見立てすべての表示を試せるようにするため

## 終わったら

- [ ] API の設計を、コードより先に書き、写したコードと比べた
- [ ] `/docs` と `curl` で呼び、リクエスト ID・エラーの形・ログに本文が出ないことを確かめた
- [ ] `uv run pytest foundations/b1` と `uv run mypy foundations/b1` が通る
- [ ] 同期と非同期の実験で、予想と結果を比べ、理由を書いた
- [ ] （任意）本物につなぎ、形が同じこと・時間・マスキングを確かめた
- [ ] 自分で足した 3 つに、テストがある

次: [B-2 理論: コンテナ](../02-container/theory.md)
