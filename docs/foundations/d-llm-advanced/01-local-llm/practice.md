# D-1 実践: Gemma を手元で動かし、Claude と同じ物差しで比べる

[理論](theory.md) を読み、確認問題に答えてから始める。

> **この章は、執筆のときに Ollama と Gemma を実際には動かしていない**。
> 確かめたのは、Python のコード（テストと mypy）と、Ollama と Claude API の代わりに決まった応答を返す偽のサーバーで、比べる仕組みが最後まで動くことだけ。Ollama の API の項目の名前は、Ollama の公式の文書で確かめた。
> モデルの名前（`gemma4:12b` など）、大きさ、利用条件は、執筆の時点（2026 年 12 月）のもの。始める前に、Ollama のモデルの一覧と提供元の文書で確かめる。違っていたら読み替えて、`notes.md` に書く。

Google の Gemma 4 を手元の PC で動かし、本編の問い合わせの分類を、Claude と **同じ評価セット・同じ指示・同じ採点** で比べる。
最後に、「ミナトホームに手元の LLM を勧めるか」を判断のメモにまとめる。

費用: 手元のモデルには、呼び出しごとの費用はかからない。Claude と比べる手順 7 で、Claude API の費用がかかる（分類は 1 件 1 円ほど。確認用の 50 件ほどを 2 回で百円ほど）。

この章の成果物（`practice/foundations/d1/`）:

| ファイル | 中身 |
|---|---|
| `local_llm.py` | Ollama を呼び、決めた形の JSON で答えさせる。本編と同じ指示で分類する |
| `tests/test_local_llm.py` | その確認（偽の Ollama で） |
| `compare.py` | 同じ評価セットで、Claude と手元のモデルを比べる |
| `results/` | 比べた結果（1 件ずつ）。リポジトリに入れない |
| `notes.md` | 確かめたこと、測った数字 |
| `decision.md` | ミナトホームへの勧め（判断のメモ） |

## 手順 1: 準備

- 本編のステージ 5 まで進め、分類の評価セット（`practice/data/raw/eval/classify.jsonl`）を作ってあること
- メモリが 16GB 以上の PC。32GB 以上あると、大きめのモデルも比べられる

**別の PC で進める場合**: リポジトリを取り込み、`uv sync` で環境を作る。評価セットと問い合わせのデータ（`practice/data/raw/`）はリポジトリに入れていないので、元の PC からコピーする。

```sh
# 元の PC で
cd practice
tar czf raw.tgz data/raw
# raw.tgz を、USB メモリなど手元の方法で別の PC に移し、practice/ で展開する
tar xzf raw.tgz && rm raw.tgz
```

ここで使うのは架空のデータなので移してよい。**本物の案件では、評価セットにも顧客の情報が入る**。PC の間で移すときは、顧客との約束（保存してよい場所、持ち出しの可否）に従う。

使う PC の大きさを `notes.md` に書く（CPU、メモリ、GPU とそのメモリ）。

## 手順 2: Ollama を入れ、モデルを取り込む

Ollama の公式のサイト（ollama.com）の手順で入れる。Mac なら Homebrew でも入れられる。

```sh
brew install ollama        # Mac の場合。Windows・Linux は公式のサイトの手順で
ollama serve               # 別のターミナルで動かしたままにする（アプリで入れた場合は、アプリを起動すれば動く）
ollama --version
```

Gemma 4 を取り込む。まず 12B と、比べるために小さい E4B を入れる。

```sh
ollama pull gemma4:12b
ollama pull gemma4:e4b
ollama list
```

32GB 以上のメモリがあれば、26B（MoE）も比べられる（`ollama pull gemma4:26b`）。

取り込んだモデルの中身を見る。

```sh
ollama show gemma4:12b
```

`notes.md` に、モデルごとに次を書く。

| モデル | パラメータ数 | 量子化 | 文脈の長さ | ディスクの大きさ（`ollama list`） | 理論 §4 の目安で見積もった重み |
|---|---|---|---|---|---|

見積もりと実際の大きさが、どのくらい合っているかを確かめる（理論 §4）。

## 手順 3: 利用条件を読む

```sh
ollama show --license gemma4:12b
```

提供元の公式の文書（Google の Gemma のページ）でも、使う版の利用条件を開く。理論 §3 の表の 5 つについて、それぞれ何と書いてあるかを `notes.md` に書く。
Gemma 3 の条件（Gemma Terms of Use）と Gemma 4 の条件を見比べ、違いを 1 つ以上書く。

## 手順 4: 話しかけてみる

```sh
ollama run gemma4:12b
```

日本語で、いくつか試す（`/bye` で終わる）。

- 「給湯器に E11 と表示されてお湯が出ません。どうすればいいですか」
- 「次の問い合わせを、使い方・故障・修理・部品・消耗品・その他のどれかに分けて: 床暖房の温度の設定のしかたを知りたい」
- 「ミナトホームという会社について教えて」（知らないはずのことを、どう答えるか）

答えの日本語の自然さと、知らないことを知らないと言うかを `notes.md` に書く。終わったら、もう一度 `ollama run gemma4:e4b` で同じことを試し、違いを書く。

## 手順 5: API を直接呼ぶ

コードを書く前に、`curl` で API の形を見る。`format` に JSON スキーマを渡すと、答えがその形の JSON に縛られる（理論 §8）。

```sh
curl -s http://localhost:11434/api/chat -d '{
  "model": "gemma4:12b",
  "stream": false,
  "options": {"temperature": 0},
  "format": {
    "type": "object",
    "properties": {"category": {"type": "string", "enum": ["使い方", "故障・修理", "部品・消耗品", "その他"]}},
    "required": ["category"]
  },
  "messages": [{"role": "user", "content": "次の問い合わせの種類を答えて: 給湯器に E11 と表示されます"}]
}'
```

応答の項目を読む。

| 項目 | 中身 |
|---|---|
| `message.content` | 答え（JSON の文字列） |
| `done_reason` | 終わった理由。`length` なら出力の上限で切れた |
| `total_duration`、`load_duration` | 全体の時間と、そのうちモデルの読み込みの時間（ナノ秒） |
| `prompt_eval_count`、`eval_count` | 入力と出力のトークン数 |

同じ `curl` を、すぐにもう一度実行する。`load_duration` が小さくなることを確かめる（理論 §5。2 回目はモデルがメモリに載っている）。

## 手順 6: 手元のモデルで分類する

```sh
cd practice
mkdir -p foundations/d1/tests
touch foundations/d1/__init__.py foundations/d1/tests/__init__.py
```

`.gitignore` に足す。

```gitignore
practice/foundations/d1/results/
```

`practice/foundations/d1/local_llm.py`:

```python
"""手元で動かす LLM（Ollama）を呼ぶ。

Ollama は、手元のモデルを HTTP の API で呼べるようにする道具。既定では http://localhost:11434 で待ち受ける。
別の PC の Ollama を呼ぶときは、環境変数 OLLAMA_URL でその PC を指す（例: http://192.168.1.20:11434）。
"""

import json
import os
import time
from dataclasses import dataclass
from typing import Generic, TypeVar

import httpx
from pydantic import BaseModel, ValidationError

from minato.classify import SYSTEM, Classification

OLLAMA_URL = os.environ.get("OLLAMA_URL", "http://localhost:11434")

T = TypeVar("T", bound=BaseModel)


class LocalNoAnswer(Exception):
    """使える答えが返らなかった（上限で切れた、決めた形の JSON でない）。本編の NoAnswerError と同じ扱いにする。"""


@dataclass
class LocalResult(Generic[T]):
    output: T
    seconds: float  # 呼んでから答えが返るまで（手元で測る）
    load_seconds: float  # そのうち、モデルを読み込むのにかかった時間（初回や、しばらく使わなかったあと）
    input_tokens: int
    output_tokens: int


def chat_json(model: str, system: str, user: str, schema: type[T], *, client: httpx.Client | None = None) -> LocalResult[T]:
    """決めた形（Pydantic のモデル）の JSON で答えさせる。"""
    json_schema = schema.model_json_schema()
    payload = {
        "model": model,
        "messages": [
            # 形は format で縛るが、指示の中にもスキーマを書く（Ollama の文書の勧め）。項目の意味が伝わる
            {"role": "system", "content": f"{system}\n\n答えは、次の JSON スキーマに合う JSON だけで返してください。\n{json.dumps(json_schema, ensure_ascii=False)}"},
            {"role": "user", "content": user},
        ],
        "format": json_schema,  # 出力をこのスキーマに合う JSON に縛る（構造化出力）
        "stream": False,
        "options": {
            "temperature": 0,  # 分類なので、毎回なるべく同じ答えにする
            "num_ctx": 8192,  # 一度に扱う長さ（トークン）。大きくするほどメモリを使う
            "num_predict": 1024,  # 出力の上限（トークン）
        },
        "keep_alive": "30m",  # 呼び終わってもモデルをメモリに置いておく時間。次の呼び出しで読み込みを待たない
    }
    started = time.monotonic()
    http = client or httpx.Client(base_url=OLLAMA_URL)
    response = http.post("/api/chat", json=payload, timeout=300)
    response.raise_for_status()
    body = response.json()
    seconds = time.monotonic() - started

    if body.get("done_reason") == "length":
        raise LocalNoAnswer(f"{model}: 出力の上限で切れた")
    try:
        output = schema.model_validate_json(body["message"]["content"])
    except ValidationError as e:
        raise LocalNoAnswer(f"{model}: 決めた形の JSON でない（{e.error_count()} 件の食い違い）") from e
    return LocalResult(
        output=output,
        seconds=seconds,
        load_seconds=body.get("load_duration", 0) / 1e9,  # Ollama の時間はナノ秒
        input_tokens=body.get("prompt_eval_count", 0),
        output_tokens=body.get("eval_count", 0),
    )


def classify_local(text: str, model: str, *, client: httpx.Client | None = None) -> LocalResult[Classification]:
    """本編の分類（minato.classify）と同じ指示・同じ形で、手元の LLM に分類させる。"""
    return chat_json(model, SYSTEM, f"<inquiry>\n{text}\n</inquiry>", Classification, client=client)
```

- 指示（`SYSTEM`）と答えの形（`Classification`）は、本編の `minato/classify.py` のものをそのまま使う（理論 §7「同じ指示で」）
- `format` に、`Classification` から作った JSON スキーマを渡す。指示の中にもスキーマを書く（Ollama の文書の勧め）
- `temperature` を 0 にする。それでも毎回同じとは限らない（理論 §7）
- `keep_alive` で、呼び終わってもモデルをメモリに置いておく。比べている間に読み込みの待ちが入らないように
- 上限で切れた（`length`）ときと、決めた形に合わない（選択肢に無い値など）ときは、`LocalNoAnswer` にする。本編の「答えなし」と同じ扱いで数える（本編ステージ 5 §5）
- 呼び出しの記録（本編の `logs/llm.jsonl`）には書かない。比べる仕組み（手順 7）で、1 件ずつ結果を残す

`practice/foundations/d1/tests/test_local_llm.py`:

```python
import json

import httpx
import pytest

from foundations.d1.local_llm import LocalNoAnswer, classify_local


def fake_ollama(content: str, done_reason: str = "stop", seen: list[dict] | None = None) -> httpx.Client:
    """Ollama の代わりに、決まった応答を返す。送られた中身は seen に残す。"""

    def handle(request: httpx.Request) -> httpx.Response:
        if seen is not None:
            seen.append(json.loads(request.content))
        return httpx.Response(
            200,
            json={
                "model": "gemma4:12b",
                "message": {"role": "assistant", "content": content},
                "done": True,
                "done_reason": done_reason,
                "load_duration": 1_500_000_000,
                "prompt_eval_count": 900,
                "eval_count": 60,
            },
        )

    return httpx.Client(base_url="http://ollama.test", transport=httpx.MockTransport(handle))


ANSWER = json.dumps({"reason": "エラーの表示がある", "category": "故障・修理", "summary": "給湯器にエラーが出る"}, ensure_ascii=False)


def test_parses_answer_and_counts() -> None:
    r = classify_local("GX-2410 で E11 が出ます", "gemma4:12b", client=fake_ollama(ANSWER))
    assert r.output.category == "故障・修理"
    assert (r.input_tokens, r.output_tokens, r.load_seconds) == (900, 60, 1.5)


def test_sends_schema_and_fixed_temperature() -> None:
    seen: list[dict] = []
    classify_local("お湯が出ません", "gemma4:12b", client=fake_ollama(ANSWER, seen=seen))
    [payload] = seen
    assert payload["format"]["properties"]["category"]["enum"][1] == "故障・修理"
    assert payload["options"]["temperature"] == 0
    assert payload["stream"] is False
    assert "<inquiry>\nお湯が出ません\n</inquiry>" == payload["messages"][1]["content"]


@pytest.mark.parametrize(
    ("content", "done_reason"),
    [
        ('{"reason": "途中で', "length"),  # 上限で切れた
        (json.dumps({"reason": "", "category": "不明", "summary": ""}), "stop"),  # 決めた選択肢に無い
    ],
)
def test_unusable_answer_is_no_answer(content: str, done_reason: str) -> None:
    with pytest.raises(LocalNoAnswer):
        classify_local("……", "gemma4:12b", client=fake_ollama(content, done_reason))
```

- 本物の Ollama は使わない。`httpx.MockTransport` で、決まった応答を返す偽物にする。テストは Ollama が無い PC（B-6 の CI など）でも通る
- 送った中身（スキーマ・温度・問い合わせの囲み方）も確かめる

`practice/pyproject.toml` に、型の検査の設定を足す（B-6 の手順 3 で足してあれば、そのままでよい）。

```toml
# 本編のコード（minato、evals）は読み込むが、その中の指摘は出さない
[[tool.mypy.overrides]]
module = ["minato.*", "evals.*"]
follow_imports = "silent"
```

本編のコード（`minato`、`evals`）は、型を細かく書いていない。この設定が無いと、`foundations` を検査したときに、読み込んだ本編のコードの指摘まで出る。この設定で、本編のコードは読むが、指摘は出さない。

```sh
uv run pytest foundations/d1
uv run mypy foundations/d1
```

本物で 1 件試す。

```sh
uv run python -c "
from foundations.d1.local_llm import classify_local
r = classify_local('タイマーの設定をしたのに、朝になってもお湯が出ません', 'gemma4:12b')
print(r.output)
print(f'{r.seconds:.1f} 秒（読み込み {r.load_seconds:.1f} 秒）、入力 {r.input_tokens}、出力 {r.output_tokens} トークン')
"
```

本編の分類の指示では、この問い合わせは「故障・修理」になるはず（「迷ったとき」の 1 つ目）。

## 手順 7: 同じ物差しで比べる

`practice/foundations/d1/compare.py`:

```python
"""同じ評価セットで、Claude と手元の LLM の分類を比べる。

    uv run python -m foundations.d1.compare --models gemma4:12b --limit 5            # まず数件で動くかを見る
    uv run python -m foundations.d1.compare --models claude gemma4:12b gemma4:e4b --label first

claude は本編の分類（minato.classify）をそのまま呼ぶ（費用あり）。それ以外は Ollama のモデル名として呼ぶ。
"""

import argparse
import json
import math
import statistics

from evals.graders import grade_classify
from evals.sets import load_cases
from minato.classify import classify
from minato.llm import LOG_PATH, PRACTICE_DIR, NoAnswerError

from .local_llm import LocalNoAnswer, classify_local

RESULTS_DIR = PRACTICE_DIR / "foundations" / "d1" / "results"


def run_claude(text: str) -> dict:
    offset = LOG_PATH.stat().st_size if LOG_PATH.exists() else 0
    result = classify(text)
    # 時間・トークン・費用は、本編の記録（logs/llm.jsonl）から、この呼び出しの分を読む
    with LOG_PATH.open("rb") as f:
        f.seek(offset)
        entries = [json.loads(line) for line in f.read().decode("utf-8").splitlines() if line]
    return {
        "output": result.model_dump(),
        "seconds": sum(e["seconds"] for e in entries),
        "input_tokens": sum(e["input_tokens"] for e in entries),
        "output_tokens": sum(e["output_tokens"] for e in entries),
        "cost_usd": sum(e["cost_usd"] for e in entries),
    }


def run_local(model: str, text: str) -> dict:
    r = classify_local(text, model)
    return {
        "output": r.output.model_dump(),
        "seconds": r.seconds,
        "load_seconds": r.load_seconds,
        "input_tokens": r.input_tokens,
        "output_tokens": r.output_tokens,
        "cost_usd": 0.0,  # 呼び出しごとの料金は無い。機械の費用は別に見積もる（理論 §6）
    }


def warm_up(model: str) -> None:
    """最初の 1 回はモデルの読み込みを待つので、測る前に 1 回呼んでおく。"""
    r = classify_local("お湯が出ません", model)
    print(f"{model}: 読み込み {r.load_seconds:.1f} 秒、最初の呼び出し {r.seconds:.1f} 秒")


def percentile(values: list[float], p: float) -> float:
    ordered = sorted(values)
    return ordered[max(0, math.ceil(len(ordered) * p) - 1)]


def summarize(model: str, rows: list[dict]) -> str:
    ok = [r for r in rows if r["status"] == "ok"]
    correct = sum(r["grade"]["correct"] for r in ok)
    seconds = [r["seconds"] for r in ok]
    no_answer = sum(r["status"] == "no_answer" for r in rows)
    errors = sum(r["status"] == "error" for r in rows)
    if not ok:
        return f"| {model} | 0/{len(rows)} | {no_answer} | {errors} | - | - | - | - |"
    return (
        f"| {model} | {correct}/{len(rows)}（{correct / len(rows):.0%}） | {no_answer} | {errors} "
        f"| {statistics.median(seconds):.1f} | {percentile(seconds, 0.95):.1f} "
        f"| {statistics.mean(r['output_tokens'] for r in ok):.0f} | {sum(r['cost_usd'] for r in ok):.4f} |"
    )


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--models", nargs="+", required=True, help="claude、または Ollama のモデル名（gemma4:12b など）")
    parser.add_argument("--split", default="test", choices=["train", "test", "all"])
    parser.add_argument("--limit", type=int, default=0, help="先頭から何件だけ使うか（0 なら全部）")
    parser.add_argument("--label", default="run")
    args = parser.parse_args()

    cases = load_cases("classify", args.split)
    if args.limit:
        cases = cases[: args.limit]

    RESULTS_DIR.mkdir(parents=True, exist_ok=True)
    table = ["| モデル | 正解 | 答えなし | 失敗 | 時間の中央値（秒） | 時間の 95% 点（秒） | 出力トークン（平均） | 費用（ドル） |", "|---|---|---|---|---|---|---|---|"]
    for model in args.models:
        if model != "claude":
            try:
                warm_up(model)
            except Exception as e:  # Ollama が動いていない、モデルを取り込んでいない（ollama pull）など
                print(f"{model}: 呼べないので飛ばす（{type(e).__name__}: {e}）")
                table.append(f"| {model} | 呼べない | - | - | - | - | - | - |")
                continue
        rows = []
        for case in cases:
            row: dict = {"model": model, "id": case["id"], "gold": case["gold"]["category"]}
            try:
                row.update(run_claude(case["text"]) if model == "claude" else run_local(model, case["text"]))
                row["status"] = "ok"
                row["grade"] = grade_classify(case["gold"], row["output"])
            except (NoAnswerError, LocalNoAnswer) as e:
                row.update(status="no_answer", error=str(e))
            except Exception as e:  # つながらない、時間切れ、モデルが無いなど。モデルの間違いとは分けて数える
                row.update(status="error", error=f"{type(e).__name__}: {e}")
            rows.append(row)
            mark = "  " if row.get("grade", {}).get("correct") else "✗ "
            print(f"{mark}{model} {case['id']} 正解={row['gold']} 判定={row.get('output', {}).get('category', row['status'])}")

        path = RESULTS_DIR / f"{args.label}-{model.replace(':', '_')}.jsonl"
        path.write_text("".join(json.dumps(r, ensure_ascii=False) + "\n" for r in rows), encoding="utf-8")
        table.append(summarize(model, rows))

    print(f"\n{args.split} の {len(cases)} 件\n")
    print("\n".join(table))


if __name__ == "__main__":
    main()
```

- 評価セット・採点は、本編ステージ 5 の `evals.sets.load_cases` と `evals.graders.grade_classify` をそのまま使う
- `claude` は、本編の分類（`minato.classify.classify`）をそのまま呼ぶ。時間・トークン・費用は、本編の記録（`logs/llm.jsonl`）から読む
- 手元のモデルは、測る前に 1 回呼んで、読み込みを済ませる（`warm_up`。理論 §5）
- 呼べないモデル（取り込んでいない、Ollama が動いていない）は飛ばし、表に「呼べない」と出す
- 「答えなし」と「失敗」を、間違いと分けて数える（本編ステージ 5 §5）

まず、手元のモデルを数件だけで動かす。

```sh
uv run python -m foundations.d1.compare --models gemma4:12b --limit 5
```

次のような表が出る（執筆のときに偽のサーバーで動かした結果。数字に意味は無い）。

```
gemma4:12b: 読み込み 2.0 秒、最初の呼び出し 0.1 秒
  gemma4:12b q002 正解=使い方 判定=使い方
  gemma4:12b q003 正解=部品・消耗品 判定=部品・消耗品
✗ gemma4:12b q005 正解=故障・修理 判定=使い方
  gemma4:12b q006 正解=使い方 判定=使い方
  gemma4:12b q007 正解=故障・修理 判定=故障・修理

test の 5 件

| モデル | 正解 | 答えなし | 失敗 | 時間の中央値（秒） | 時間の 95% 点（秒） | 出力トークン（平均） | 費用（ドル） |
|---|---|---|---|---|---|---|---|
| gemma4:12b | 4/5（80%） | 0 | 0 | 0.1 | 0.1 | 70 | 0.0000 |
```

動いたら、確認用の評価セット全部で、Claude と 2 つの大きさの Gemma を比べる（Claude の分は費用あり）。

```sh
uv run python -m foundations.d1.compare --models claude gemma4:12b gemma4:e4b --label first
```

同じコマンドを `--label second` でもう一度実行し、2 回の差（ぶれ）を見る（理論 §7）。

`notes.md` に、2 回分の表と、次を書く。

- 正解率の差は、2 回のぶれより大きいか
- 手元のモデルが間違えた件を全部読み、種類ごとに分ける（どの種類とどの種類を取り違えたか。Claude も間違えた件か）。`results/first-gemma4_12b.jsonl` の `grade.correct` が `false` の行
- 「答えなし」が出たら、その理由（`error`）
- 時間の中央値と 95% 点。Claude と比べて、通話中のオペレーターが待てる長さか（本編ステージ 6 の分類のしきい値は 5 秒）

## 手順 8: 指示を直したら良くなるか

本編の指示は、Claude に合わせて書いた（理論 §7）。手元のモデルの間違いを読んで、指示を 1 か所だけ直し、**学習用** の評価セット（`--split train`）で効くかを確かめる。効いたら、確認用で測り直す（本編ステージ 5 §4 の、学習用と確認用の使い分け）。

指示を直すには、`local_llm.py` の `classify_local` で、`SYSTEM` の後ろに文を足す。

```python
LOCAL_HINTS = """
補足:
- 「設定」「やり方」という言葉があっても、お湯が出ない・動かないなどの不具合を訴えていれば「故障・修理」にする"""


def classify_local(text: str, model: str, *, client: httpx.Client | None = None) -> LocalResult[Classification]:
    return chat_json(model, SYSTEM + LOCAL_HINTS, f"<inquiry>\n{text}\n</inquiry>", Classification, client=client)
```

（上は例。実際に足す文は、手順 7 で読んだ間違いから決める）

```sh
uv run python -m foundations.d1.compare --models gemma4:12b --split train --label hint-train
uv run python -m foundations.d1.compare --models gemma4:12b --label hint
```

`notes.md` に、「同じ指示で」と「直したら」の結果を分けて書く。直した指示を Claude に使うとどうなるかも、考えて書く（本番で 2 つの指示を持つと、保守の手間が増える）。

## 手順 9: 速さと資源を見る

比べている間に、別のターミナルで見る。

```sh
ollama ps
```

- `SIZE`: モデルが実際に使っているメモリ。手順 2 の見積もりと比べる
- `PROCESSOR`: GPU と CPU のどちらで計算しているか。CPU の割合が大きいと遅い（理論 §4）

Mac ならアクティビティモニタ、Windows ならタスクマネージャーで、メモリと GPU の使い方も見る。

同時に使われたときの待ちを見る。2 つのターミナルで、同時に `compare.py --models gemma4:12b --limit 10` を実行し、1 つだけのときの時間と比べる（理論 §5「同時に何件か」）。オペレーター 40 人が使ったらどうなるかを、`notes.md` に見積もって書く。

## 手順 10: 費用を見積もる

`notes.md` に、理論 §6 の式で、月の費用を比べる。

| | Claude（API） | 手元（自分たちの機械） |
|---|---|---|
| 1 件あたりの費用 | 手順 7 の費用 ÷ 件数 | — |
| 月 30,000 件の費用 | | 機械の月の費用（クラウドの GPU の機械の料金表、または購入費 ÷ 使う月数） |
| 運用の人手 | ほぼ無し | 月に何時間か、見積もる |
| 品質の差の費用 | — | 正解率の差 × 30,000 件 × 1 件を直す時間（本編ステージ 5 の手順 8） |

GPU の機械の料金は、クラウドの料金表で確かめる。オペレーター 40 人の同時の使い方（手順 9）を受けられる大きさで見積もる。

## 手順 11: 判断のメモを書く

`practice/foundations/d1/decision.md` に、ミナトホームの情シス部長に向けて、理論 §10 の 7 項目で書く。1〜2 ページ。

- 条件は `docs/case/spec.md` と、本編で分かったこと（AWS を使っている、Bedrock なら審査が早い）から書く
- 品質・速さ・費用は、手順 7〜10 の数字を使う
- 勧めを 1 つに絞り、理由を数字で言う。「件数が 10 倍になったら」「インターネットにつながらない工場の窓口を作るなら」など、条件が変わったときの勧めも書く

## 手順 12: 片付ける

ディスクを空けたいときは、取り込んだモデルを消す。

```sh
ollama list
ollama rm gemma4:e4b
ollama rm gemma4:12b
```

使い続けるなら残してよい。`ollama serve` を止めれば、メモリも空く。

## 手順 13: 自分で足す

1. **修理受付でも比べる**: 本編の修理受付（項目の抜き出しと、修理が要るかの見立て）を、同じように手元のモデルで動かし、評価セット（`repair`）で比べる。分類との差を見て、理論 §7「比べたタスクの結果を広げない」を確かめる
2. **Anthropic の形の API で呼ぶ**: Ollama の Anthropic の Messages API の形（理論 §8）に、Anthropic の SDK の接続先（`base_url`）を向けて、本編の分類をそのまま呼んでみる。何が動き、何が動かないかを、Ollama の文書の「使えない機能」の一覧と照らして書く
3. **マスキングを手元で**: 本編ステージ 6 のマスキングのあとに、残った個人情報を手元の小さいモデル（E4B など）で見つける処理を足し、評価する。個人情報を見つける処理だけを手元に置く、組み合わせの形（理論 §2）
4. **別の PC から呼ぶ**: Ollama を動かす PC で `OLLAMA_HOST=0.0.0.0:11434 ollama serve` として、同じ家のネットワークの別の PC から `OLLAMA_URL=http://<その PC の IP>:11434` で呼ぶ。終わったら元に戻す。認証が無いので、信頼できないネットワーク（公衆の Wi-Fi など）ではしない（理論 §9）

## 終わったら

- [ ] モデルの大きさを理論 §4 の目安で見積もり、実際と比べた
- [ ] 使うモデルの利用条件を読み、理論 §3 の 5 つを書いた
- [ ] API を `curl` で呼び、応答の項目と、2 回目に読み込みが短くなることを確かめた
- [ ] 手元のモデルで分類し、テストと mypy を通した
- [ ] Claude と 2 つの大きさの Gemma を、同じ評価セットで 2 回ずつ比べ、ぶれと差を見た
- [ ] 間違いを読んで種類ごとに分け、指示を直した結果を「同じ指示で」と分けて書いた
- [ ] メモリの使い方と、同時に使われたときの待ちを見た
- [ ] 月 30,000 件での費用を、運用の人手と品質の差を含めて比べた
- [ ] 判断のメモを書いた

次の章（D-2 以降）は未執筆。
