# A-4 実践: 毎月の取り込みを、検証付きで何度でもやり直せる形にする

[理論](theory.md) を読み、確認問題に答えてから始める。

A-2 で作った「整える処理」を、毎月届く CRM の書き出しを取り込む流れ（パイプライン）に仕上げる。
11 月分を取り込んだあと、12 月分が届く。12 月分には、現場でよく起きる事故が仕込まれている。パイプラインがそれに気づいて止まる・知らせることを確かめ、一つずつ対応を決める。API は使わないので費用はかからない。

この章の成果物（`practice/foundations/a4/`）:

| ファイル | 中身 |
|---|---|
| `contract.md` | ミナトホームとの「データの約束」 |
| `config.toml` | 取り込みの設定（しきい値・列の読み替え・出力から外す列） |
| `checks.py` | 検証 |
| `make_drops.py` | 毎月届くデータの模擬 |
| `pipeline.py` | 取り込みの流れ |
| `tests/` | 検証と、取り込みの流れのテスト |
| `data/` | 届いたデータと取り込みの結果（リポジトリに入れない） |
| `notes.md` | 12 月分の事故への対応と、その理由 |

## 手順 1: 準備

A-2 を終えていること（`foundations/a2/clean.py` を使う）。

```sh
cd practice
mkdir -p foundations/a4/tests
touch foundations/a4/__init__.py foundations/a4/tests/__init__.py
```

`.gitignore` に足す。

```gitignore
practice/foundations/a4/data/
```

## 手順 2: データの約束を書く

コードを書く前に、ミナトホームとの「データの約束」（理論 §4）を `practice/foundations/a4/contract.md` に書く。A-2 でデータを見て分かったことが材料になる。

```markdown
# データの約束: CRM の問い合わせ記録

## 届け方
- 場所:
- 頻度・期日: 毎月 5 営業日目までに前月分
- ファイル: crm_export.csv（問い合わせ記録）、operators.xlsx（担当者の一覧）、products.csv（製品マスタ）

## 中身
| 列 | 意味 | 型・形 | 必須 | 備考 |
|---|---|---|---|---|

- 文字コード:
- 1 行が表すもの:

## 品質
- 問い合わせ ID は一意（ただし、あとで直した行は同じ ID で届く。最終更新日時が新しいものを正とする）
- （A-2 で決めた、欠損・範囲・表記ゆれの扱い）

## 変更のときは
- 列の追加・名前の変更・意味の変更は、届ける 2 週間前までに連絡する
- 連絡先:

## 変更の記録
| 日付 | 変更 | 連絡を受けた / 気づいた | 対応 |
|---|---|---|---|
```

## 手順 3: 設定

`practice/foundations/a4/config.toml`:

```toml
# 取り込みの設定。業務の判断（しきい値・列の名前の読み替え）はコードではなくここに置き、顧客と確かめる

[input]
encoding = "cp932"
required_columns = ["問い合わせID", "受付日時", "経路", "担当者", "分類", "型番", "対応時間", "備考", "最終更新日時"]

[input.column_aliases]
# CRM の書き出しの仕様が変わって列の名前が変わったら、ここで元の名前に読み替える（例: "新しい名前" = "元の名前"）

[output]
# 自由記述の備考には個人情報が混ざりうるので、取り込んだ結果に残さない
drop_columns = ["note"]

[checks]
max_duplicate_rate = 0.05
max_row_change = 0.30

[checks.max_missing_rate]
category = 0.05
minutes = 0.05
model_number = 0.40
```

- しきい値・列の読み替え・出力から外す列を、コードではなく設定に置く（理論 §6）
- `[input.column_aliases]` は今は空。手順 8 で使う
- 設定のファイルも Git に入れる。しきい値を変えたら、なぜ変えたかをコミットのメッセージに書く

## 手順 4: 検証

`practice/foundations/a4/checks.py`:

```python
"""データの検証。1 つの検証は、問題が無ければ空の list を、あれば Finding を返す。

- error: 取り込みを止める（このまま使うと数字が壊れる）
- warn: 取り込むが、報告に載せて人が判断する
"""

from collections.abc import Iterable
from dataclasses import dataclass
from typing import Literal

import pandas as pd


@dataclass(frozen=True)
class Finding:
    severity: Literal["error", "warn"]
    check: str
    message: str
    count: int = 0
    examples: tuple[str, ...] = ()


def _examples(values: Iterable[object], limit: int = 5) -> tuple[str, ...]:
    return tuple(str(v) for v in list(dict.fromkeys(values))[:limit])


def required_columns(columns: Iterable[str], required: list[str]) -> list[Finding]:
    missing = [c for c in required if c not in set(columns)]
    if not missing:
        return []
    return [Finding("error", "必須の列", f"必須の列が無い: {', '.join(missing)}", len(missing), tuple(missing))]


def unique(df: pd.DataFrame, column: str) -> list[Finding]:
    duplicated = df[column][df[column].duplicated(keep=False)]
    if duplicated.empty:
        return []
    return [Finding("error", "一意", f"{column} が重複している", len(duplicated), _examples(duplicated))]


def not_empty(df: pd.DataFrame) -> list[Finding]:
    return [] if len(df) else [Finding("error", "件数", "取り込める行が 1 行も無い")]


def unknown_values(values: pd.Series, known: Iterable[str], name: str) -> list[Finding]:
    """対応表に無い値。表記ゆれの対応表に足すか、業務として新しい値なのかを、顧客に確かめる。"""
    present = values[values != ""]
    unknown = present[~present.isin(set(known))]
    if unknown.empty:
        return []
    counts = unknown.value_counts()
    return [Finding("warn", "対応表に無い値", f"{name} に対応表に無い値がある（欠損として扱った）", int(counts.sum()), _examples(f"{v}（{n} 行）" for v, n in counts.items()))]


def missing_rates(df: pd.DataFrame, limits: dict[str, float]) -> list[Finding]:
    findings = []
    for column, limit in limits.items():
        rate = float(df[column].isna().mean())
        if rate > limit:
            findings.append(Finding("warn", "欠損率", f"{column} の欠損率 {rate:.1%} が上限 {limit:.0%} を超えた", int(df[column].isna().sum())))
    return findings


def in_period(df: pd.DataFrame, column: str, start: pd.Timestamp, end: pd.Timestamp) -> list[Finding]:
    outside = df[(df[column] < start) | (df[column] >= end)]
    if outside.empty:
        return []
    return [Finding("warn", "期間", f"{column} が {start:%Y-%m-%d}〜{end:%Y-%m-%d} の外にある", len(outside), _examples(outside[column].dt.strftime("%Y-%m-%d")))]


def unmatched(df: pd.DataFrame, key: str, matched_column: str, master_name: str) -> list[Finding]:
    """マスタと結合して情報が付かなかった行。"""
    rows = df[df[key].notna() & df[matched_column].isna()]
    if rows.empty:
        return []
    return [Finding("warn", "マスタに無い", f"{master_name}に無い {key} がある", len(rows), _examples(rows[key]))]


def duplicate_rate(raw: pd.DataFrame, limit: float) -> list[Finding]:
    rate = float(raw.duplicated().mean())
    if rate <= limit:
        return []
    return [Finding("warn", "重複", f"まったく同じ行の割合 {rate:.1%} が上限 {limit:.0%} を超えた。書き出しのやり直しなどを疑う", int(raw.duplicated().sum()))]


def row_change(current: int, previous: int | None, limit: float) -> list[Finding]:
    if not previous:
        return []
    change = current / previous - 1
    if abs(change) <= limit:
        return []
    return [Finding("warn", "件数の変化", f"前回の {previous} 行から {current} 行へ {change:+.0%} 変わった", current - previous)]


def forbidden_columns(columns: Iterable[str], forbidden: list[str]) -> list[Finding]:
    present = [c for c in forbidden if c in set(columns)]
    if not present:
        return []
    return [Finding("error", "出してはいけない列", f"出力に残してはいけない列がある: {', '.join(present)}", len(present), tuple(present))]
```

作りのポイント:

- 1 つの検証は 1 つの関数。問題が無ければ空の list、あれば `Finding` を返す。検証を足すのも外すのも、関数を足し引きするだけ
- `Finding` は、重さ（`error` / `warn`）・検証の名前・内容・件数・例を持つ。報告を読んだ人が、どの行を見ればよいか分かるように例を付ける
- 重さの付け方は理論 §3。必須の列が無い・キーが重複している・出してはいけない列が残っている、は止める。それ以外は知らせる

## 手順 5: 毎月届くデータの模擬

`practice/foundations/a4/make_drops.py`:

```python
"""毎月届くデータを模擬で作る。A-2 の模擬データ（11 月分）をもとに、12 月分には事故を仕込む。

    uv run python -m foundations.a2.make_data      # 先に A-2 のデータを作っておく
    uv run python -m foundations.a4.make_drops

作るもの（foundations/a4/data/incoming/）:
- 2026-11/   A-2 のデータそのまま
- 2026-12/   日付を 12 月にずらし、いくつかの事故を仕込んだもの（中身は手順 6 まで読まない）
"""

import shutil
import sys
from pathlib import Path

import pandas as pd

from ..a2.make_data import DATA_DIR as A2_DATA_DIR

DATA_DIR = Path(__file__).resolve().parent / "data"
FILES = ("crm_export.csv", "operators.xlsx", "products.csv")


def make_november(incoming: Path) -> None:
    target = incoming / "2026-11"
    target.mkdir(parents=True, exist_ok=True)
    for name in FILES:
        shutil.copy2(A2_DATA_DIR / name, target / name)


def make_december(incoming: Path) -> None:
    target = incoming / "2026-12"
    target.mkdir(parents=True, exist_ok=True)
    for name in FILES[1:]:
        shutil.copy2(A2_DATA_DIR / name, target / name)

    df = pd.read_csv(A2_DATA_DIR / "crm_export.csv", encoding="cp932", dtype=str, keep_default_na=False)
    for column in ("受付日時", "最終更新日時"):
        df[column] = df[column].str.replace("2026/11/", "2026/12/").str.replace("2026-11-", "2026-12-")
    df["問い合わせID"] = df["問い合わせID"].str.replace("Q0", "Q1", n=1)

    # ここから下が仕込んだ事故
    df.loc[df.index[:3], "受付日時"] = "2027/01/04 10:00"
    df.loc[df.index[10:25], "分類"] = "クレーム"
    df.loc[df.index[30:50], "担当者"] = "OP22"
    df = pd.concat([df, df.iloc[100:140]], ignore_index=True)
    df = df.rename(columns={"対応時間": "対応時間（分）"})

    df.to_csv(target / "crm_export.csv", index=False, encoding="cp932")


def main() -> None:
    if not (A2_DATA_DIR / "crm_export.csv").exists():
        sys.exit("先に uv run python -m foundations.a2.make_data で A-2 のデータを作る")
    incoming = DATA_DIR / "incoming"
    make_november(incoming)
    make_december(incoming)
    print(f"{incoming} に 2026-11 と 2026-12 を作った")


if __name__ == "__main__":
    main()
```

**`make_december` の「ここから下が仕込んだ事故」より下は、手順 8 を終えるまで読まない**。写すときも、その部分は見ないようにする。

```sh
uv run python -m foundations.a2.make_data     # A-2 のデータが無ければ
uv run python -m foundations.a4.make_drops
```

## 手順 6: 取り込みの流れ

`practice/foundations/a4/pipeline.py`:

```python
"""毎月の CRM の書き出しを、検証付きで取り込む。同じ入力からは、何度実行しても同じ出力になる。

    uv run python -m foundations.a4.pipeline foundations/a4/data/incoming/2026-11

結果（foundations/a4/data/runs/<月>/）:
- inquiries.csv   取り込んだ問い合わせ（検証で error が無いときだけ）
- report.md       人が読む報告（段階ごとの行数、検証の結果）
- summary.json    次回の比較に使う要約
- manifest.json   入力・設定・出力のハッシュと、使った道具の版（同じ結果を再現できるかの確認に使う）
"""

import hashlib
import json
import platform
import shutil
import sys
import tempfile
import tomllib
from dataclasses import asdict
from pathlib import Path
from typing import Any

import pandas as pd

from ..a2.clean import CATEGORY_MAP, CHANNEL_MAP, COLUMNS, clean_crm, join, normalize_text, read_operators, read_products
from . import checks
from .checks import Finding

HERE = Path(__file__).resolve().parent
CONFIG_PATH = HERE / "config.toml"
RUNS_DIR = HERE / "data" / "runs"


def sha256(path: Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()


def previous_rows(runs_dir: Path, month: str) -> int | None:
    """この月より前で、成功した一番新しい取り込みの行数。"""
    for summary_path in sorted(runs_dir.glob("*/summary.json"), reverse=True):
        summary = json.loads(summary_path.read_text(encoding="utf-8"))
        if summary["month"] < month and summary["status"] != "error":
            return int(summary["rows"]["output"])
    return None


def run(drop_dir: Path, config_path: Path = CONFIG_PATH, runs_dir: Path = RUNS_DIR) -> dict[str, Any]:
    config = tomllib.loads(config_path.read_text(encoding="utf-8"))
    month = drop_dir.name  # 例: 2026-11
    findings: list[Finding] = []
    log: list[str] = []
    rows: dict[str, int] = {}
    output: pd.DataFrame | None = None

    raw = pd.read_csv(drop_dir / "crm_export.csv", encoding=config["input"]["encoding"], dtype=str, keep_default_na=False)
    raw = raw.rename(columns=config["input"].get("column_aliases", {}))
    rows["input"] = len(raw)
    findings += checks.required_columns(raw.columns, config["input"]["required_columns"])

    if not findings:
        raw = raw.rename(columns=COLUMNS)
        findings += checks.duplicate_rate(raw, config["checks"]["max_duplicate_rate"])
        findings += checks.unknown_values(normalize_text(raw["category"]), CATEGORY_MAP, "分類")
        findings += checks.unknown_values(normalize_text(raw["channel"]).str.upper(), CHANNEL_MAP, "経路")

        cleaned, clean_log = clean_crm(raw)
        log += clean_log
        try:
            merged, join_log = join(cleaned, read_operators(drop_dir / "operators.xlsx"), read_products(drop_dir / "products.csv"))
            log += join_log
        except pd.errors.MergeError as e:
            findings.append(Finding("error", "マスタの重複", f"マスタに同じキーが複数ある: {e}"))
        else:
            start = pd.Timestamp(f"{month}-01")
            findings += checks.not_empty(merged)
            findings += checks.unique(merged, "inquiry_id")
            findings += checks.missing_rates(merged, config["checks"]["max_missing_rate"])
            findings += checks.in_period(merged, "received_at", start, start + pd.DateOffset(months=1))
            findings += checks.unmatched(merged, "operator_id", "team", "担当者の一覧")
            output = merged.drop(columns=config["output"]["drop_columns"])
            findings += checks.forbidden_columns(output.columns, config["output"]["drop_columns"])
            rows["output"] = len(output)
            findings += checks.row_change(len(output), previous_rows(runs_dir, month), config["checks"]["max_row_change"])

    status = "error" if any(f.severity == "error" for f in findings) else ("warn" if findings else "ok")
    summary = {"month": month, "status": status, "rows": rows, "findings": [asdict(f) for f in findings]}

    # 一時ディレクトリに書いてから入れ替える。途中で失敗しても、中途半端な結果が残らない
    with tempfile.TemporaryDirectory(dir=runs_dir.parent if runs_dir.parent.exists() else None) as tmp:
        out = Path(tmp)
        manifest: dict[str, Any] = {
            "inputs": {p.name: sha256(p) for p in sorted(drop_dir.iterdir()) if p.is_file()},
            "config": sha256(config_path),
            "versions": {"python": platform.python_version(), "pandas": pd.__version__},
            "outputs": {},
        }
        if status != "error" and output is not None:
            output.to_csv(out / "inquiries.csv", index=False, encoding="utf-8-sig")
            manifest["outputs"]["inquiries.csv"] = sha256(out / "inquiries.csv")
        (out / "summary.json").write_text(json.dumps(summary, ensure_ascii=False, indent=2), encoding="utf-8")
        (out / "manifest.json").write_text(json.dumps(manifest, ensure_ascii=False, indent=2), encoding="utf-8")
        (out / "report.md").write_text(render_report(summary, log), encoding="utf-8")
        target = runs_dir / month
        if target.exists():
            shutil.rmtree(target)
        runs_dir.mkdir(parents=True, exist_ok=True)
        shutil.copytree(out, target)
    return summary


def render_report(summary: dict[str, Any], log: list[str]) -> str:
    label = {"ok": "成功", "warn": "成功（確認が要る点あり）", "error": "失敗（取り込んでいない）"}[summary["status"]]
    steps = log or [f"読み込み: {summary['rows']['input']} 行（列の確認で止まったため、整える処理は行っていない）"]
    lines = [f"# 取り込みの報告: {summary['month']}", "", f"結果: **{label}**", "", "## 段階ごとの行数", "", "```", *steps, "```", ""]
    lines += ["## 検証の結果", ""]
    if not summary["findings"]:
        lines.append("問題なし")
    else:
        lines += ["| 重さ | 検証 | 内容 | 件数 | 例 |", "|---|---|---|---|---|"]
        for f in summary["findings"]:
            lines.append(f"| {f['severity']} | {f['check']} | {f['message']} | {f['count']} | {', '.join(f['examples'])} |")
    return "\n".join(lines) + "\n"


def main() -> None:
    if len(sys.argv) != 2:
        sys.exit("使い方: python -m foundations.a4.pipeline <取り込むディレクトリ（例: foundations/a4/data/incoming/2026-11）>")
    summary = run(Path(sys.argv[1]))
    print((RUNS_DIR / summary["month"] / "report.md").read_text(encoding="utf-8"))
    sys.exit(1 if summary["status"] == "error" else 0)


if __name__ == "__main__":
    main()
```

作りのポイント（理論との対応）:

- 段に分ける（理論 §2）: 読み込み → 列の読み替えと確認 → A-2 の整える処理 → 結合 → 検証 → 出力。必須の列が無ければ、その先に進まない
- 対象の期間は、ディレクトリの名前（`2026-11`）から決める。処理の中で現在の日時を使わない（理論 §5）
- 出力から `note`（備考）を外し、外せていることを検証で確かめる（理論 §10）
- 前回（前の月）の成功した取り込みの行数と比べる
- 結果は一時ディレクトリにすべて書いてから、月のディレクトリをまるごと置き換える。失敗したときは `inquiries.csv` を出さない（理論 §5）
- `manifest.json` に、入力・設定・出力のハッシュと、Python・pandas の版を残す
- 失敗したら終了コード 1 で終わる（理論 §9）

11 月分を取り込む。

```sh
uv run python -m foundations.a4.pipeline foundations/a4/data/incoming/2026-11
echo $?
```

報告を読み、A-2 の結果と同じ行数（369 行）になっていることと、検証で何が知らされたかを確かめる。

もう一度同じコマンドを実行し、出力が同じかを確かめる。

```sh
cat foundations/a4/data/runs/2026-11/manifest.json
uv run python -m foundations.a4.pipeline foundations/a4/data/incoming/2026-11 > /dev/null
cat foundations/a4/data/runs/2026-11/manifest.json
```

`outputs` のハッシュが同じなら、同じ入力から同じ出力が出ている（理論 §5）。

## 手順 7: テスト

`practice/foundations/a4/tests/test_checks.py`:

```python
import pandas as pd

from foundations.a4 import checks


def test_required_columns_reports_missing_as_error() -> None:
    [finding] = checks.required_columns(["a", "c"], ["a", "b", "c"])
    assert finding.severity == "error"
    assert finding.examples == ("b",)


def test_unique_passes_and_fails() -> None:
    assert checks.unique(pd.DataFrame({"id": ["Q1", "Q2"]}), "id") == []
    [finding] = checks.unique(pd.DataFrame({"id": ["Q1", "Q1", "Q2"]}), "id")
    assert finding.count == 2


def test_unknown_values_ignores_blank_and_counts_each_value() -> None:
    values = pd.Series(["使い方", "", "クレーム", "クレーム", "要望"])
    [finding] = checks.unknown_values(values, ["使い方"], "分類")
    assert finding.severity == "warn"
    assert finding.count == 3
    assert finding.examples == ("クレーム（2 行）", "要望（1 行）")


def test_missing_rates_only_reports_columns_over_limit() -> None:
    df = pd.DataFrame({"a": [None, 1, 1, 1], "b": [None, None, 1, 1]})
    findings = checks.missing_rates(df, {"a": 0.3, "b": 0.3})
    assert [f.message.split(" ")[0] for f in findings] == ["b"]


def test_in_period() -> None:
    df = pd.DataFrame({"at": pd.to_datetime(["2026-12-01 00:00", "2026-12-31 23:59", "2027-01-01 00:00"])})
    [finding] = checks.in_period(df, "at", pd.Timestamp("2026-12-01"), pd.Timestamp("2027-01-01"))
    assert finding.count == 1


def test_row_change_needs_previous_run() -> None:
    assert checks.row_change(100, None, 0.3) == []
    assert checks.row_change(120, 100, 0.3) == []
    [finding] = checks.row_change(140, 100, 0.3)
    assert "+40%" in finding.message


def test_forbidden_columns() -> None:
    assert checks.forbidden_columns(["inquiry_id"], ["note"]) == []
    assert checks.forbidden_columns(["inquiry_id", "note"], ["note"])[0].severity == "error"
```

`practice/foundations/a4/tests/test_pipeline.py`:

```python
"""取り込みの流れを、一時ディレクトリの中で端から端まで動かすテスト。"""

import json
from pathlib import Path

import pytest

from foundations.a2 import make_data as a2_make_data
from foundations.a4.make_drops import make_december, make_november
from foundations.a4.pipeline import CONFIG_PATH, run


@pytest.fixture(scope="module")
def incoming(tmp_path_factory: pytest.TempPathFactory) -> Path:
    a2_make_data.main()  # A-2 の模擬データ（乱数の種が固定なので、毎回同じ）
    path = tmp_path_factory.mktemp("incoming")
    make_november(path)
    make_december(path)
    return path


def config_with_alias(tmp_path: Path) -> Path:
    text = CONFIG_PATH.read_text(encoding="utf-8").replace(
        "[input.column_aliases]\n", '[input.column_aliases]\n"対応時間（分）" = "対応時間"\n'
    )
    path = tmp_path / "config.toml"
    path.write_text(text, encoding="utf-8")
    return path


def test_november_is_imported(incoming: Path, tmp_path: Path) -> None:
    summary = run(incoming / "2026-11", runs_dir=tmp_path / "runs")
    assert summary["status"] == "warn"  # 一覧に無い担当者がいる
    assert summary["rows"]["output"] == 369
    output = (tmp_path / "runs" / "2026-11" / "inquiries.csv").read_text(encoding="utf-8-sig")
    assert "note" not in output.splitlines()[0]  # 備考の列は出力に残らない


def test_same_input_gives_same_output(incoming: Path, tmp_path: Path) -> None:
    runs = tmp_path / "runs"
    run(incoming / "2026-11", runs_dir=runs)
    first = json.loads((runs / "2026-11" / "manifest.json").read_text(encoding="utf-8"))
    run(incoming / "2026-11", runs_dir=runs)
    second = json.loads((runs / "2026-11" / "manifest.json").read_text(encoding="utf-8"))
    assert first["outputs"] == second["outputs"]
    assert first["inputs"] == second["inputs"]


def test_december_stops_on_renamed_column(incoming: Path, tmp_path: Path) -> None:
    summary = run(incoming / "2026-12", runs_dir=tmp_path / "runs")
    assert summary["status"] == "error"
    assert not (tmp_path / "runs" / "2026-12" / "inquiries.csv").exists()


def test_december_with_alias_reports_each_accident(incoming: Path, tmp_path: Path) -> None:
    summary = run(incoming / "2026-12", config_path=config_with_alias(tmp_path), runs_dir=tmp_path / "runs")
    assert summary["status"] == "warn"
    found = {f["check"] for f in summary["findings"]}
    assert {"重複", "対応表に無い値", "期間", "マスタに無い"} <= found
```

作りのポイント:

- `test_checks.py` はコードのテスト。検証の関数を、小さな表で 1 つずつ確かめる
- `test_pipeline.py` は、取り込みの流れを一時ディレクトリの中で端から端まで動かす。本物の出力（`data/runs/`）を汚さない
- 同じ入力を 2 回取り込んで、出力のハッシュが同じかを確かめる（再現性のテスト）
- 12 月分を、設定を変えずに取り込むと止まること、列の読み替えを足すと取り込めて、事故がそれぞれ知らされることを確かめる。**事故を仕込んだデータで、検証が効くかを試す**（理論 §8）

```sh
uv run pytest foundations/a4 -v
uv run mypy foundations/a4
```

## 手順 8: 12 月分が届いた

12 月分を取り込む。

```sh
uv run python -m foundations.a4.pipeline foundations/a4/data/incoming/2026-12
echo $?
```

止まったはず。報告を読み、何が起きたかを確かめる。ここで **黙って設定を直して先に進まない**。

1. 何が起きたかを、顧客に確かめる文面にして `notes.md` に書く（列の名前が変わったのは、CRM の仕様の変更か。いつからか。意味は同じか）
2. 顧客から「CRM の更新で列の名前が変わった。中身は同じ」と返事が来たことにする。`contract.md` の「変更の記録」に書く
3. `config.toml` の `[input.column_aliases]` に読み替えを足す

   ```toml
   [input.column_aliases]
   "対応時間（分）" = "対応時間"
   ```

4. もう一度取り込む

取り込めたが、確認が要る点がいくつか知らされたはず。報告の検証の結果を 1 行ずつ読み、`notes.md` に次の表を書く。

| 知らされたこと | 考えられる原因 | 数字への影響 | 対応 | 誰に確かめるか |
|---|---|---|---|---|

対応の例: 対応表に足す（顧客と確かめてから）、マスタの更新を頼む、届け直しを頼む、そのまま受け入れて報告に書く、しきい値を見直す。
しきい値を見直す場合は、**事故を見逃すために上げていないか** を自分に問う。

書き終えたら、`make_drops.py` の「ここから下が仕込んだ事故」を読み、仕込まれた事故と、知らされたことを突き合わせる。知らされなかった事故があれば、どの検証を足せば気づけたかを書く。

## 手順 9: 自分で足す

次の 3 つを足し、それぞれテストを書く。

1. **ファイルの欠け**: 届いたディレクトリに 3 つのファイル（`crm_export.csv`・`operators.xlsx`・`products.csv`）が揃っていなければ、読み込む前に error で止める
2. **分布の変化**: `summary.json` に、種類ごとの平均対応時間を残す。前回から 20% 以上変わった種類があれば warn で知らせる
3. **前回との比較の表**: `report.md` に、前回と今回の行数・欠損率・種類ごとの件数を並べた表を足す。センター長が毎月読む報告として、何が分かれば十分かを考えて作る

## 終わったら

- [ ] データの約束を書き、12 月分の列の名前の変更を「変更の記録」に残した
- [ ] 11 月分を 2 回取り込み、出力のハッシュが同じことを確かめた
- [ ] `uv run pytest foundations/a4` と `uv run mypy foundations/a4` が通る
- [ ] 12 月分が止まったとき、設定を直す前に、顧客に確かめる文面を書いた
- [ ] 知らされたことの一つ一つに、原因・影響・対応・確かめる相手を書いた
- [ ] 仕込まれた事故と突き合わせ、見逃したものへの検証を考えた
- [ ] 自分で足した 3 つに、テストがある

次: [A-5 理論: 可視化と伝え方](../05-visualization/theory.md)
