# ステージ 6 実践: 本番構成の設計書と監視

[理論](theory.md) を読み、確認問題に答えてから始める。

ステージ 5 で品質を確かめた PoC を、ミナトホームの環境で本番に出せる形にする。
コードでは、接続先の切り替え・マスキング・ガードレール・本番の入口・監視を足す。文書では、設計書・審査資料・運用手順を書き、顧客役の情シスと法務に審査してもらう。

このステージの成果物:

| ファイル | 中身 |
|---|---|
| `practice/06/architecture.md` | 本番構成の設計書 |
| `practice/minato/llm.py` | 接続先（Claude API / Bedrock）を切り替えられるようにする |
| `practice/minato/masking.py` | 個人情報のマスキング |
| `practice/minato/guardrails.py` | 入力と出力のチェック |
| `practice/minato/service.py` | 本番の入口（チェック → マスキング → 処理 → チェック） |
| `practice/minato/assist.py` | 本番の入口を通すように直す |
| `practice/minato/monitor.py` | 運用の見張りと、記録の保存期間の管理 |
| `practice/06/quality.md` | マスキングとガードレールを入れたあとの評価 |
| `practice/06/security-review.md` | 情シス・法務向けの審査資料 |
| `practice/06/review-log.md` | 審査で受けた指摘と対応 |
| `practice/06/runbook.md` | 運用手順 |

## 手順 1: 本番構成を決める

`docs/case/hidden.md` の情シス・法務の条件と、ステージ 3 の PoC 計画の「本番化の条件」から、本番構成を決める。`practice/06/architecture.md` に書く。

```markdown
# 本番構成: ミナトホーム オペレーター補助

## 条件と要件
| 条件（誰の・どの規程） | 構成の要件 | この構成での満たし方 | 未確認のこと |
|---|---|---|---|

## 構成図
（Mermaid で。オペレーターの画面 → 社内の API → マスキング → LLM、記録・知識の保存先、CRM・修理受付システムとのつながり）

## データの流れ
| # | データ | どこから | どこへ | 個人情報 | 保存 | 保存期間 |
|---|---|---|---|---|---|---|

## 接続先
- 経路:（Claude API / Bedrock など）と選んだ理由
- PoC で使っていて、この経路で使えない機能と代わりの手（理論 §2）
- 確かめた公式文書（データの扱い・地域・使えるモデル）と確かめた日

## 既存システムとのつなぎ方
| 連携先 | API | つなぎ方 | 理由 | 次の段階 |
|---|---|---|---|---|

## 責任の分担
| 項目 | 自社 | ミナトホーム | クラウド事業者 | モデル提供者 |
|---|---|---|---|---|
```

ポイント:

- 構成図の各箇所に、どのデータが流れるかを書く。個人情報がどこまで届くかが一目で分かるようにする
- 「未確認のこと」の列を埋める。公式文書で確かめる必要があることは、確かめるまで「未確認」と書く（理論 §8）
- 修理受付システムは API が無い。理論 §4 の選択肢から選び、理由を書く

## 手順 2: 接続先を切り替えられるようにする

`practice/minato/llm.py` を、次の内容に置き換える。

```python
"""Claude API の呼び出しの共通部分。モデルの設定・接続先・記録はここだけで行う。

接続先は環境変数 MINATO_PROVIDER で切り替える。
- anthropic（既定）: Claude API。PoC で使う
- bedrock: 顧客の AWS アカウントの Amazon Bedrock。本番で使う。AWS_REGION と AWS の認証情報が要る
"""

import json
import os
import time
from contextlib import nullcontext
from datetime import datetime
from pathlib import Path

import anthropic

PROVIDER = os.environ.get("MINATO_PROVIDER", "anthropic")
PRACTICE_DIR = Path(__file__).resolve().parents[1]
LOG_PATH = PRACTICE_DIR / "logs" / "llm.jsonl"
EVENTS_PATH = PRACTICE_DIR / "logs" / "events.jsonl"


def model_id(name: str) -> str:
    """Bedrock ではモデル名の前に anthropic. が付く。"""
    return f"anthropic.{name}" if PROVIDER == "bedrock" else name


def is_main_model(served: str) -> bool:
    """応答したモデルが、指定したモデルか（断られて別のモデルが答えていないか）。"""
    return served.removeprefix("anthropic.") == MODEL.removeprefix("anthropic.")


MODEL = model_id("claude-opus-5-5")

# 料金（2026 年 12 月時点の Claude API の Claude Opus 5.5、100 万トークンあたりのドル）。
# Bedrock の料金は AWS の料金表で確かめて置き換える
PRICE_INPUT = 4.00
PRICE_CACHE_WRITE = 5.00
PRICE_CACHE_READ = 0.20
PRICE_OUTPUT = 20.00

if PROVIDER == "bedrock":
    # Bedrock ではサーバー側の fallbacks が使えないので、断られたときの切り替えは SDK のミドルウェアで行う。
    # 切り替え先のモデルが顧客のアカウントで使えるかは、事前に確かめる
    client = anthropic.AnthropicBedrockMantle(
        aws_region=os.environ["AWS_REGION"],
        middleware=[anthropic.BetaRefusalFallbackMiddleware([{"model": model_id("claude-opus-4-8")}])],
    )
    COMMON = {"model": MODEL}
else:
    client = anthropic.Anthropic()
    # 安全上の理由で断られたときは、サーバー側で別のモデルに切り替えて答えさせる
    COMMON = {
        "model": MODEL,
        "betas": ["server-side-fallback-2026-07-01"],
        "fallbacks": "default",
    }


def conversation():
    """複数回の呼び出しからなる 1 つの処理（ツール利用など）を囲む。

    Bedrock で一度別のモデルに切り替わったら、同じ処理の続きもそのモデルで答えさせる。
    """
    return anthropic.BetaFallbackState() if PROVIDER == "bedrock" else nullcontext()


class NoAnswerError(Exception):
    """使える答えが返らなかった（断られた、上限で切れた、入力を受け付けなかった）。呼び出し側は人の対応に回す。"""


def cost_usd(usage) -> float:
    return (
        usage.input_tokens * PRICE_INPUT
        + (usage.cache_creation_input_tokens or 0) * PRICE_CACHE_WRITE
        + (usage.cache_read_input_tokens or 0) * PRICE_CACHE_READ
        + usage.output_tokens * PRICE_OUTPUT
    ) / 1_000_000


def _append(path: Path, entry: dict) -> None:
    path.parent.mkdir(exist_ok=True)
    with path.open("a", encoding="utf-8") as f:
        f.write(json.dumps(entry, ensure_ascii=False) + "\n")


def record(task: str, messages: list, started: float, inputs, output) -> None:
    """1 回の処理（ツール利用なら複数回の呼び出し）の入出力・トークン数・時間・費用を記録する。"""
    last = messages[-1]
    _append(
        LOG_PATH,
        {
            "at": datetime.now().isoformat(timespec="seconds"),
            "task": task,
            "model": last.model,
            "calls": len(messages),
            "seconds": round(time.monotonic() - started, 2),
            "stop_reason": last.stop_reason,
            "input_tokens": sum(m.usage.input_tokens for m in messages),
            "cache_read_tokens": sum(m.usage.cache_read_input_tokens or 0 for m in messages),
            "output_tokens": sum(m.usage.output_tokens for m in messages),
            "cost_usd": round(sum(cost_usd(m.usage) for m in messages), 5),
            "inputs": inputs,
            "output": output,
        },
    )
    if last.stop_reason in ("refusal", "max_tokens") or output is None:
        raise NoAnswerError(f"{task}: {last.stop_reason}")


def log_event(kind: str, detail: dict) -> None:
    """呼び出し以外の出来事（API の失敗、ガードレールの発動など）を記録する。運用の見張りに使う。"""
    _append(EVENTS_PATH, {"at": datetime.now().isoformat(timespec="seconds"), "kind": kind, **detail})


def text_of(message) -> str:
    return "".join(block.text for block in message.content if block.type == "text")
```

ステージ 4 からの変更点:

- 環境変数 `MINATO_PROVIDER` で、Claude API と Bedrock を切り替える。プロンプトや処理のコードは変えない
- Bedrock では、モデル名の前に `anthropic.` が付く（`model_id`）。応答したモデルの比べ方も、接頭辞を除いて比べる（`is_main_model`）
- Bedrock ではサーバー側の `fallbacks` が使えないので、SDK のミドルウェア（`BetaRefusalFallbackMiddleware`）で、断られたときに別のモデルへ切り替える
- ツール利用のように複数回の呼び出しからなる処理は `conversation()` で囲む。一度切り替わったら、同じ処理の続きも切り替え先のモデルで答えさせるため
- ツール利用で使っていた message threads は、Bedrock の SDK では自動で使われなくなり、会話をまるごと送り直す。コードの変更は要らないが、入力トークンが増える
- 呼び出し以外の出来事（API の失敗、ガードレールの発動）を `log_event` で `logs/events.jsonl` に残す

評価のコードも、接続先に合わせて 2 か所直す。

`practice/evals/graders.py` の採点のモデル:

```python
from minato.llm import COMMON, client, model_id, record

JUDGE_MODEL = model_id("claude-sonnet-5-5")
```

`practice/evals/run.py` の、別のモデルが答えたかの数え方:

```python
from minato.llm import LOG_PATH, PRACTICE_DIR, NoAnswerError, is_main_model

        "served_by_other_model": sum(any(not is_main_model(m) for m in r["served_by"]) for r in rows),
```

このロードマップでは、引き続き Claude API（`MINATO_PROVIDER` を設定しない）で進める。
自分で使える AWS のアカウントがあり、Bedrock で Claude のモデルを使える状態にできるなら、次で切り替えを試してよい。費用はそのアカウントにかかる。**顧客のアカウントや本物のデータは使わない**。

```sh
MINATO_PROVIDER=bedrock AWS_REGION=<使えるリージョン> uv run python -m minato.classify 5
```

試したら、使えたモデル・リージョン・Claude API との違い（速さ・応答）を `practice/06/architecture.md` の「接続先」に書く。

## 手順 3: マスキング

`practice/minato/masking.py`:

```python
"""個人情報のマスキング。LLM に送る前に通し、記録にもマスキング後の文だけを残す。

    uv run python -m minato.masking     # 問い合わせ 300 件でマスキングを確かめる
"""

import re
import unicodedata
from collections.abc import Iterable

from .gen_data import FAMILY_NAMES, GIVEN_NAMES

PATTERNS = [
    ("[メール]", re.compile(r"[\w.+-]+@[\w-]+(?:\.[\w-]+)+")),
    ("[電話番号]", re.compile(r"0\d{1,4}[-ー]\d{1,4}[-ー]\d{3,4}|0\d{9,10}")),
    ("[郵便番号]", re.compile(r"〒\s?\d{3}[-ー]?\d{4}")),
]


def known_customer_names() -> list[str]:
    """顧客マスタにある氏名の一覧。本番では CRM から受け取る（ここではダミーデータの名前の組み合わせ）。

    名だけでは置き換えない。「誠」「恵」のような 1 文字の名を単独で消すと、「誠に」のような普通の言葉まで消えるため。
    """
    full = [f"{f}{sep}{g}" for f in FAMILY_NAMES for g in GIVEN_NAMES for sep in ("", " ")]
    return full + FAMILY_NAMES


def mask(text: str, names: Iterable[str] = ()) -> str:
    """決まった形の個人情報は正規表現で、氏名は顧客マスタの一覧と突き合わせて置き換える。"""
    text = unicodedata.normalize("NFKC", text)
    for placeholder, pattern in PATTERNS:
        text = pattern.sub(placeholder, text)
    for name in sorted(names, key=len, reverse=True):
        text = text.replace(name, "[氏名]")
    return text


def main() -> None:
    from .knowledge import load_inquiries

    names = known_customer_names()
    rows = load_inquiries()
    leaks, broken = [], []
    for row in rows:
        masked = mask(row["text"], names)
        left = [n for n in names if n in masked] + re.findall(r"090[-ー]0000[-ー]\d{4}", masked)
        if left:
            leaks.append((row["id"], left))
        # 業務に要る情報（型番・製造番号）まで消していないか
        gold = row["gold"]
        for value in (gold.get("model_number_said"), gold.get("serial_number")):
            if value and value in unicodedata.normalize("NFKC", row["text"]) and value not in masked:
                broken.append((row["id"], value))
    print(f"{len(rows)} 件中、個人情報が残った件: {len(leaks)} / 業務の情報を消した件: {len(broken)}")
    for inquiry_id, left in leaks[:10]:
        print(f"  残った: {inquiry_id} {left}")
    for inquiry_id, value in broken[:10]:
        print(f"  消した: {inquiry_id} {value}")
    print("\n例:")
    for row in rows[:3]:
        print(f"--- {row['id']}\n{mask(row['text'], names)}\n")


if __name__ == "__main__":
    main()
```

作りのポイント:

- 電話番号・メール・郵便番号は正規表現で、氏名は顧客マスタの一覧と突き合わせて置き換える（理論 §3）。本番では、着信した電話番号やメールアドレスで CRM を引き、その顧客の氏名を受け取る
- 名だけでは置き換えない。「誠」「恵」のような 1 文字の名を単独で消すと、「誠に恐れ入りますが」まで消える
- 製造番号（8 桁）を電話番号と取り違えないよう、電話番号は 0 から始まる形に限る
- 確かめるときは、個人情報が残っていないかと、業務に要る情報（型番・製造番号）を消していないかの両方を数える

300 件で確かめる（API を呼ばないので費用はかからない）。

```sh
uv run python -m minato.masking
```

`practice/06/quality.md` に、残った件数・消してしまった件数と、残った例を書く。
残った例を読み、正規表現や名前の扱いを直して減らす。直しきれないもの（話し言葉の電話番号など）は、限界として審査資料に書く。

## 手順 4: ガードレール

`practice/minato/guardrails.py`:

```python
"""入力と出力のチェック。決まったルールで確かめられることは、モデルの答えをそのまま信じずにコードで確かめる。"""

import re

from .draft_answer import NOT_FOUND, Draft
from .knowledge import load_error_codes
from .llm import NoAnswerError, log_event
from .products import normalize_model_number
from .repair_intake import RepairIntake

MAX_INPUT_CHARS = 4000
# 指示を書き換えようとする文。止めはしない（プロンプト側でデータとして扱わせている）が、記録して傾向を見る
INJECTION_PATTERNS = re.compile(r"指示を無視|システムプロンプト|ignore (all|previous) instructions", re.IGNORECASE)
# 窓口で約束してはいけない言葉。下書きに含まれていたら SV の確認を求める
PROMISE_WORDS = ["無料", "返金", "必ず直", "交換いたします", "保証いたします"]


def check_input(task: str, text: str) -> None:
    if not text.strip():
        raise NoAnswerError(f"{task}: 入力が空")
    if len(text) > MAX_INPUT_CHARS:
        log_event("guardrail", {"task": task, "notes": [f"入力が {len(text)} 文字で長すぎる"]})
        raise NoAnswerError(f"{task}: 入力が長すぎる")
    if INJECTION_PATTERNS.search(text):
        log_event("guardrail", {"task": task, "notes": ["指示を書き換えようとする文が含まれる"]})


def check_intake(result: RepairIntake) -> tuple[RepairIntake, list[str]]:
    notes = []
    number = normalize_model_number(result.model_number or "")
    if result.model_number and number is None:
        notes.append(f"マスタに無い型番 {result.model_number} を空にした")
        result = result.model_copy(update={"model_number": None})
    if result.model_number is None and "型番" not in result.missing:
        result = result.model_copy(update={"missing": ["型番", *result.missing]})

    if result.repair_judgement == "案内で直る見込み":
        codes = load_error_codes().get(number or "", [])
        entry = next((c for c in codes if c["code"].upper() == (result.error_code or "").upper()), None)
        if entry is None or entry["needs_repair"]:
            # 重い間違い（修理が要るのに案内で直ると言う）を、エラーコード表でもう一度防ぐ
            notes.append("エラーコード表で裏付けられない「案内で直る見込み」を「判断できない」に戻した")
            result = result.model_copy(update={"repair_judgement": "判断できない", "guidance": ""})

    if notes:
        log_event("guardrail", {"task": "repair_intake", "notes": notes})
    return result, notes


def check_draft(draft: Draft) -> tuple[Draft, list[str]]:
    notes = []
    if draft.text != NOT_FOUND and not draft.sources:
        notes.append("根拠の引用が無い下書きを出さなかった")
        draft = Draft(NOT_FOUND, [], draft.chunks)
    promised = [w for w in PROMISE_WORDS if w in draft.text]
    if promised:
        notes.append(f"約束に当たる言葉（{'、'.join(promised)}）がある。SV に確認する")
    if notes:
        log_event("guardrail", {"task": "draft_answer", "notes": notes})
    return draft, notes
```

作りのポイント:

- 入力: 空・長すぎるものは処理せず、人の対応に戻す（`NoAnswerError`）。指示を書き換えようとする文は止めずに記録する。プロンプトでデータとして扱わせているので、止めると普通のお客様の言葉まで止めかねないため
- 修理受付: マスタに無い型番を消す（直す）。「案内で直る見込み」をエラーコード表で確かめ、裏付けが無ければ「判断できない」に戻す（下げる）。ステージ 5 で重い間違いとした `unsafe_judgement` を、コードでもう一度防ぐ
- 下書き: 引用の無い下書きは出さない（下げる）。約束に当たる言葉があれば SV の確認を求める（知らせる）
- 働いたときは `log_event` で記録する。働いた回数が多いなら、プロンプトやモデルの側を直す合図になる

## 手順 5: 本番の入口

`practice/minato/service.py`:

```python
"""本番の入口。入力のチェック → マスキング → 各処理 → 出力のチェック、の順に通す。

画面（assist）と評価（evals の --service）の両方がここを呼ぶ。本番と同じ道筋で評価するため。
"""

import anthropic

from .classify import Classification, classify
from .draft_answer import Draft, draft
from .guardrails import check_draft, check_input, check_intake
from .llm import conversation, log_event
from .masking import known_customer_names, mask
from .repair_intake import RepairIntake, run_intake


def _prepare(task: str, text: str) -> str:
    check_input(task, text)
    return mask(text, known_customer_names())


def _call(task: str, fn):
    try:
        return fn()
    except anthropic.APIError as e:
        log_event("api_error", {"task": task, "error": type(e).__name__})
        raise


def classify_text(text: str) -> Classification:
    masked = _prepare("classify", text)
    return _call("classify", lambda: classify(masked))


def intake_text(text: str) -> tuple[RepairIntake, list[str]]:
    masked = _prepare("repair_intake", text)
    with conversation():
        result = _call("repair_intake", lambda: run_intake(masked))
    return check_intake(result)


def draft_text(text: str) -> tuple[Draft, list[str]]:
    masked = _prepare("draft_answer", text)
    return check_draft(_call("draft_answer", lambda: draft(masked)))
```

`practice/minato/assist.py` を、本番の入口を通すように置き換える。

```python
"""オペレーター補助のワークフロー: 種類を判定し、種類ごとの処理につなぐ。本番の入口（service）を通す。

    uv run python -m minato.assist Q0003
    uv run python -m minato.assist Q0001 Q0003 Q0010   # まとめて。04/demo/ に Markdown で書き出す
"""

import sys

import anthropic

from .knowledge import find_inquiry
from .llm import PRACTICE_DIR, NoAnswerError
from .masking import known_customer_names, mask
from .service import classify_text, draft_text, intake_text

DEMO_DIR = PRACTICE_DIR / "04" / "demo"
FALLBACK = "AI の補助を使えません。通常どおり対応してください。"


def assist(text: str) -> str:
    """オペレーターの画面に出す内容を Markdown で返す。失敗しても、通常の対応に戻れる表示を返す。"""
    try:
        c = classify_text(text)
        lines = [f"**種類**: {c.category}", f"**用件**: {c.summary}", f"**判定の理由**: {c.reason}", ""]
        notes = []

        if c.category == "故障・修理":
            r, notes = intake_text(text)
            lines += [
                f"**修理の見立て**: {r.repair_judgement}（{r.reason}）",
                f"**型番**: {r.model_number or '未確認'}（お客様の言い方: {r.model_number_said or 'なし'}）",
                f"**エラーコード**: {r.error_code or 'なし'} / **製造番号**: {r.serial_number or '未確認'} / **設置場所**: {r.install_location or '未確認'}",
                f"**症状**: {r.symptom}",
                f"**足りない項目**: {'、'.join(r.missing) or 'なし'}",
                "**聞くこと**:",
                *[f"{i}. {q}" for i, q in enumerate(r.questions, 1)],
            ]
            if r.guidance:
                lines += ["", f"**案内**: {r.guidance}"]
        elif c.category in ("使い方", "部品・消耗品"):
            d, notes = draft_text(text)
            lines += ["**回答の下書き**:", "", d.text, "", "**根拠**:"]
            lines += [f"- [{n}] {title}: {cited}" for n, title, cited in d.sources] or ["- なし"]
        else:
            lines += ["この種類には AI の補助がありません。通常どおり対応してください。"]

        if notes:
            lines += ["", "**チェック**:", *[f"- {note}" for note in notes]]
        return "\n".join(lines)
    except (NoAnswerError, anthropic.APIError):
        return FALLBACK


def main() -> None:
    ids = sys.argv[1:] or ["Q0001"]
    DEMO_DIR.mkdir(parents=True, exist_ok=True)
    for inquiry_id in ids:
        row = find_inquiry(inquiry_id)
        screen = assist(row["text"])
        # 画面の写しにも、マスキング後の問い合わせ文だけを残す
        page = (
            f"# 試作の画面: {row['id']}（{row['channel']}）\n\n"
            "以下は、届いた問い合わせに対して、試作中の AI がオペレーターの画面に出す内容です。\n\n"
            f"## 問い合わせ\n\n{mask(row['text'], known_customer_names())}\n\n## AI の表示\n\n{screen}\n"
        )
        (DEMO_DIR / f"{row['id']}.md").write_text(page, encoding="utf-8")
        print(page)


if __name__ == "__main__":
    main()
```

作りのポイント:

- 画面（`assist`）も評価（次の手順）も `service` を呼ぶ。本番と評価で道筋がずれないようにする
- マスキングは処理の前に 1 回だけ通す。各処理の中や記録の側で別々にマスキングすると、漏れる場所ができる
- API の失敗は `log_event` で記録してから投げ直す。画面は通常の対応に戻る（ステージ 4 から変わらない）
- ガードレールが働いたことは、画面の「チェック」にも出す。オペレーターが、なぜ「判断できない」なのかを分かるようにする
- 画面の写し（`04/demo/`）の問い合わせ文もマスキングする

## 手順 6: 本番の入口で評価する

`practice/evals/run.py` の `run_app` を、本番の入口も呼べるように直し、`--service` で切り替えられるようにする。

```python
from minato import classify, draft_answer, repair_intake, service


def run_app(task: str, text: str, use_service: bool = False) -> dict:
    """use_service なら本番の入口（マスキングとガードレールを通す）を、そうでなければ各処理を直接呼ぶ。"""
    if task == "classify":
        return (service.classify_text(text) if use_service else classify.classify(text)).model_dump()
    if task == "repair":
        return (service.intake_text(text)[0] if use_service else repair_intake.run_intake(text)).model_dump()
    d = service.draft_text(text)[0] if use_service else draft_answer.draft(text)
    return {"text": d.text, "sources": d.sources, "chunks": [{"source": c.source, "title": c.title, "text": c.text} for c in d.chunks]}
```

`run` に引数 `use_service` を足して `run_app` に渡し、`main` に `--service` を足す。

```python
def run(task: str, label: str, split: str, reps: int, variant: str, use_service: bool = False) -> list[dict]:
    ...
                output = run_app(task, case["text"], use_service) if variant == "app" else run_variant(task, variant, case["gold"])


    parser.add_argument("--service", action="store_true", help="本番の入口（マスキング・ガードレール）を通して評価する")
    ...
        rows = run(args.task, args.label, args.split, args.reps, args.variant, args.service)
```

ステージ 5 で最後に残した版（ここでは `v2` とする）と比べる。

```sh
uv run python -m evals.run classify --label service --service
uv run python -m evals.run repair --label service --service --reps 2
uv run python -m evals.run draft --label service --service
uv run python -m evals.compare classify v2 service
uv run python -m evals.compare repair v2 service
uv run python -m evals.compare draft v2 service
```

`practice/06/quality.md` に、次をまとめる。

- マスキングで品質が落ちた指標はあるか（揺れ幅を超えて）。落ちたなら、学習用の変わった件（`--flips`）を読んで原因を探す
- ガードレールで `unsafe_judgement` は減ったか。代わりに `judgement`（「判断できない」が増える）はどう動いたか。この交換を、ステージ 5 で決めた「判断できない」の上限と比べる
- 下書きで、引用が無くて出さなかった件・約束の言葉で知らせた件の数（`logs/events.jsonl`）

## 手順 7: 監視

`practice/minato/monitor.py`:

```python
"""運用の見張り: 記録から日ごとの指標を出し、しきい値を超えたものを知らせる。保存期間を過ぎた記録を消す。

    uv run python -m minato.monitor              # 直近 7 日の日次レポート
    uv run python -m minato.monitor --days 30
    uv run python -m minato.monitor --purge 90   # 90 日より前の記録を消す
"""

import argparse
import json
from collections import defaultdict
from datetime import datetime, timedelta

from .llm import EVENTS_PATH, LOG_PATH, is_main_model

# しきい値。運用を始めたら、実際の値を見て顧客と決め直す
THRESHOLDS = {
    "error_rate": 0.02,  # API の失敗の割合
    "no_answer_rate": 0.02,  # 答えが返らなかった割合
    "other_model_rate": 0.05,  # 断られて別のモデルが答えた割合
    "guardrail_rate": 0.10,  # ガードレールが働いた割合
    "daily_cost_usd": 50.0,  # 1 日の費用
}
P95_SECONDS = {"classify": 5, "repair_intake": 20, "draft_answer": 15}


def _load(path) -> list[dict]:
    if not path.exists():
        return []
    return [json.loads(line) for line in path.read_text(encoding="utf-8").splitlines() if line]


def _p95(values: list[float]) -> float:
    values = sorted(values)
    return values[min(len(values) - 1, int(len(values) * 0.95))] if values else 0.0


def report(days: int) -> None:
    since = (datetime.now() - timedelta(days=days)).isoformat()
    calls = [e for e in _load(LOG_PATH) if e["at"] >= since]
    events = [e for e in _load(EVENTS_PATH) if e["at"] >= since]
    by_day = defaultdict(lambda: {"calls": [], "events": []})
    for e in calls:
        by_day[e["at"][:10]]["calls"].append(e)
    for e in events:
        by_day[e["at"][:10]]["events"].append(e)

    for day in sorted(by_day):
        c, ev = by_day[day]["calls"], by_day[day]["events"]
        errors = sum(e["kind"] == "api_error" for e in ev)
        total = len(c) + errors
        if total == 0:
            continue
        no_answer = sum(e["stop_reason"] in ("refusal", "max_tokens") or e["output"] is None for e in c)
        values = {
            "error_rate": errors / total,
            "no_answer_rate": no_answer / total,
            "other_model_rate": sum(not is_main_model(e["model"]) for e in c) / total,
            "guardrail_rate": sum(e["kind"] == "guardrail" for e in ev) / total,
            "daily_cost_usd": sum(e["cost_usd"] for e in c),
        }
        alerts = [k for k, v in values.items() if v > THRESHOLDS[k]]
        print(f"\n{day}: 呼び出し {len(c)} / API の失敗 {errors}")
        print("  " + " / ".join(f"{k} {v:.1%}" if k.endswith("rate") else f"{k} {v:.2f}" for k, v in values.items()))
        for task, limit in P95_SECONDS.items():
            seconds = [e["seconds"] for e in c if e["task"] == task]
            if not seconds:
                continue
            p95 = _p95(seconds)
            print(f"  {task} の 95% 点 {p95:.1f} 秒" + ("  ← しきい値超え" if p95 > limit else ""))
            if p95 > limit:
                alerts.append(f"{task}_p95")
        if alerts:
            print(f"  ⚠ しきい値超え: {', '.join(alerts)}")


def purge(days: int) -> None:
    """保存期間を過ぎた記録を消す。記録にはマスキング後の問い合わせ文が入っているが、それでも必要以上に持たない。"""
    cutoff = (datetime.now() - timedelta(days=days)).isoformat()
    for path in (LOG_PATH, EVENTS_PATH):
        entries = _load(path)
        kept = [e for e in entries if e["at"] >= cutoff]
        if path.exists():
            path.write_text("".join(json.dumps(e, ensure_ascii=False) + "\n" for e in kept), encoding="utf-8")
        print(f"{path.name}: {len(entries) - len(kept)} 件を消した（残り {len(kept)} 件）")


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--days", type=int, default=7)
    parser.add_argument("--purge", type=int, metavar="DAYS")
    args = parser.parse_args()
    if args.purge:
        purge(args.purge)
    else:
        report(args.days)


if __name__ == "__main__":
    main()
```

作りのポイント:

- 呼び出しの記録（`llm.jsonl`）と出来事の記録（`events.jsonl`）から、日ごとの指標を出す（理論 §6）
- 時間は平均ではなく 95% 点を見る。処理ごとにしきい値を変える（通話中に使う修理受付は厳しめに）
- しきい値は仮の値。ここまでの記録の実際の値を見て決め直す
- `--purge` で保存期間を過ぎた記録を消す。記録はマスキング後の文だが、必要以上に持たない

```sh
uv run python -m minato.monitor --days 30
```

ここまでの記録（評価で回した分を含む）で、各指標の実際の値を見る。`practice/06/runbook.md` の「監視」に、しきい値・超えたときに知らせる相手・その人がやることを書く。

`monitor.py` が出すのは「呼び出しが正常か」まで。答えの正しさは、定期的に評価セットを回して確かめる（理論 §6「品質の劣化を見張る」）。いつ回すか（週 1 回、モデルや知識の更新のあと）も運用手順に書く。

## 手順 8: 審査資料を書き、審査を受ける

`practice/06/security-review.md` に、理論 §8 の項目で審査資料を書く。

- データの流れの図は `architecture.md` のものを使い、個人情報の届く範囲を明記する
- マスキングの方法と、手順 3 で測った漏れの件数を書く。限界も書く
- 送り先のデータの扱い（学習に使われるか、保存、処理の地域）は、公式文書で確かめた内容と出典を書く。確かめていないものは「未確認・いつまでに確かめるか」と書く
- ガードレールで防いでいる間違いと、手順 6 の数字を書く

ステージ 3 の `review.py` で、情シス課長と法務担当に審査してもらう。

```sh
uv run 03/review.py it 06/security-review.md
uv run 03/review.py legal 06/security-review.md
```

質疑では、指摘の中身と「どうなれば通せるか」を聞き出す。受けた指摘と対応を `practice/06/review-log.md` に記録し、資料を直す。

| # | 相手 | 指摘 | 対応 | 直した場所 / 直さない理由 |
|---|---|---|---|---|

両者から「条件付きで賛成」以上が得られるまで直す（それぞれ 2 回まで）。条件が残ったら、それをステージ 7 の展開計画の前提にする。

## 手順 9: 運用手順

`practice/06/runbook.md` に、理論 §7 の場面ごとの手順を書く。読み手は、ステージ 7 で引き継ぐ顧客側の運用担当。

```markdown
# 運用手順: ミナトホーム オペレーター補助

## 体制
| 役割 | 担当（部署・人） | 連絡先 |
|---|---|---|

## 監視
| 指標 | しきい値 | 見る頻度 | 超えたら（誰が・何を） |
|---|---|---|---|

## 障害
1. AI の補助を止める手順（オペレーターは通常どおり対応する）
2. 連絡先
3. 再開の判断

## 変更
- プロンプト・コードの変更: 評価を回し、基準を満たしてから出す。承認者
- 知識（説明書・FAQ）の更新: 担当、頻度、更新後に回す評価

## 費用
- 月の予算、1 日の上限、超えそうなときの手

## モデルの更新・提供終了
- 新しいモデルへの移行手順（評価セットで比べる）

## 記録
- 保存期間と消す手順（`monitor.py --purge`）、見られる人
```

手順は、コマンドまで書く。運用担当が、自分（FDE）に聞かなくても実行できることが目標。

## 終わったら

- [ ] 本番構成の設計書に、条件と要件の対応・データの流れ・接続先の選び方・責任の分担がある。未確認のことが分かっている
- [ ] 接続先を環境変数で切り替えられる。PoC で使っていた、本番の経路に無い機能の代わりの手が分かっている
- [ ] マスキングの漏れと、消しすぎを数え、減らした。限界を書いた
- [ ] ガードレールを入れ、本番の入口で評価し直した。品質の変化と、重い間違いと「判断できない」の交換を記録した
- [ ] 監視のしきい値を、実際の値を見て決めた
- [ ] 審査資料で、情シス・法務から条件付きで賛成以上を得た
- [ ] 運用手順を、運用担当が FDE に聞かずに実行できる細かさで書いた

次: [ステージ 7 理論: 定着させて引き継ぐ](../07-adoption/theory.md)
