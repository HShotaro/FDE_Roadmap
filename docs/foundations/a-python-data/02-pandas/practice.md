# A-2 実践: CRM の書き出しを整えて集計する

[理論](theory.md) を読み、確認問題に答えてから始める。

ミナトホームの CRM から書き出した問い合わせ記録（Shift_JIS の CSV）と、オペレーターの一覧（Excel）、製品マスタを受け取ったという設定で、データを整え、集計し、顧客に確かめることを一覧にする。
**コードを写す前に、まず自分でデータの汚れを探す** のがこの章の中心。API は使わないので費用はかからない。

この章の成果物（`practice/foundations/a2/`）:

| ファイル | 中身 |
|---|---|
| `make_data.py` | 模擬データを作るスクリプト |
| `data/` | 模擬データと、整えた結果（リポジトリに入れない） |
| `clean.py` | 読み込み・整える・結合 |
| `analyze.py` | 集計 |
| `tests/test_clean.py` | 整える処理のテスト |
| `notes.md` | 自分で見つけた汚れ、集計から読めたこと |
| `questions-to-client.md` | 顧客に確かめること |

## 手順 1: 準備

```sh
cd practice
uv add pandas openpyxl
uv add --dev pandas-stubs types-openpyxl
mkdir -p foundations/a2/tests
touch foundations/a2/__init__.py foundations/a2/tests/__init__.py
```

- `openpyxl` は、pandas が Excel を読み書きするのに使う
- `pandas-stubs` と `types-openpyxl` は、mypy が pandas と openpyxl の型を知るための定義（実行には使わない）

模擬データの置き場所をリポジトリから外す。`.gitignore` に足す。

```gitignore
practice/foundations/a2/data/
```

## 手順 2: 模擬データを作る

`practice/foundations/a2/make_data.py`:

```python
"""CRM から書き出した「汚い」データを模擬で作る（架空）。本物の案件では顧客から受け取る。

    uv run python -m foundations.a2.make_data

作るもの（foundations/a2/data/）:
- crm_export.csv   問い合わせ記録。Shift_JIS（CP932）、表記ゆれ・重複・入力ミスあり
- operators.xlsx   オペレーターの一覧。表題の行があり、見出しは 3 行目
- products.csv     製品マスタ（UTF-8）
"""

import csv
import random
from datetime import date, datetime, timedelta
from pathlib import Path

from openpyxl import Workbook

DATA_DIR = Path(__file__).resolve().parent / "data"

PRODUCTS = [
    ("GX-2410", "給湯器", 2), ("GX-2020", "給湯器", 2), ("GX-1610", "給湯器", 2), ("EH-4600", "給湯器", 3),
    ("BD-3100", "浴室暖房乾燥機", 2), ("BD-3200", "浴室暖房乾燥機", 2), ("GC-6020", "コンロ", 1),
    ("IH-3050", "コンロ", 1), ("RH-9010", "レンジフード", 1), ("WC-5100", "トイレ", 1),
]
FAMILY = ["佐藤", "鈴木", "高橋", "田中", "伊藤", "渡辺", "山本", "中村", "小林", "加藤"]
GIVEN = ["花子", "太郎", "美咲", "健一", "陽子", "大輔", "恵", "誠", "由美", "翔"]


def make_operators(rng: random.Random) -> list[dict]:
    operators = []
    for i in range(1, 21):
        operators.append({
            "社員番号": f"OP{i:02d}",
            "氏名": f"{FAMILY[(i - 1) % 10]} {GIVEN[(i * 3) % 10]}",
            "チーム": "A" if i <= 10 else "B",
            "雇用形態": "正社員" if i in (1, 2, 3, 11, 12, 13, 14) else "派遣",
            "入社日": date(2019, 4, 1) + timedelta(days=rng.randint(0, 2400)),
        })
    return operators


def write_operators(operators: list[dict]) -> None:
    wb = Workbook()
    del wb["Sheet"]  # 最初からある空のシートを消し、名前を付けたシートを作る
    ws = wb.create_sheet("オペレーター一覧")
    ws.append(["オペレーター一覧（2026 年 11 月 30 日時点）"])
    ws.append([])
    ws.append(list(operators[0]))
    for op in operators:
        ws.append(list(op.values()))
    wb.save(DATA_DIR / "operators.xlsx")


def messy_datetime(rng: random.Random, at: datetime) -> str:
    return rng.choice([
        at.strftime("%Y/%m/%d %H:%M"),
        at.strftime("%Y-%m-%d %H:%M:%S"),
        f"{at.year}/{at.month}/{at.day} {at.hour}:{at.minute:02d}",
    ])


def messy_operator(rng: random.Random, op_id: str) -> str:
    return rng.choices([op_id, op_id.lower(), f" {op_id}", op_id.translate(str.maketrans("OP0123456789", "ＯＰ０１２３４５６７８９"))], [80, 8, 7, 5])[0]


def messy_category(rng: random.Random, category: str) -> str:
    variants = {
        "使い方": ["使い方"],
        "故障・修理": ["故障・修理", "故障・修理", "故障", "修理依頼"],
        "部品・消耗品": ["部品・消耗品", "部品"],
        "その他": ["その他"],
    }[category]
    return "" if rng.random() < 0.03 else rng.choice(variants)


def messy_model(rng: random.Random, number: str) -> str:
    roll = rng.random()
    if roll < 0.20:
        return rng.choice(["", "不明", "-"])
    if roll < 0.30:
        return number.translate(str.maketrans("ABCDEFGHIJKLMNOPQRSTUVWXYZ-0123456789", "ＡＢＣＤＥＦＧＨＩＪＫＬＭＮＯＰＱＲＳＴＵＶＷＸＹＺ－０１２３４５６７８９"))
    if roll < 0.38:
        return number.replace("-", "").lower()
    return number


def messy_minutes(rng: random.Random, minutes: float) -> str:
    roll = rng.random()
    if roll < 0.02:
        return ""
    if roll < 0.03:
        return "999"  # 入力ミス
    if minutes >= 60 and roll < 0.5:
        return f"1時間{int(minutes) - 60}分"
    if roll < 0.25:
        return f"{int(minutes)}分"
    return f"{minutes:.1f}" if rng.random() < 0.3 else f"{int(minutes)}"


def make_crm(rng: random.Random, operators: list[dict]) -> list[dict]:
    rows = []
    day = date(2026, 11, 2)
    n = 0
    while day <= date(2026, 11, 27):
        if day.weekday() < 5:
            for _ in range(rng.randint(15, 21)):
                n += 1
                op = rng.choice(operators)["社員番号"] if rng.random() > 0.02 else "OP21"  # OP21 は一覧に無い（退職した人）
                category = rng.choices(["使い方", "故障・修理", "部品・消耗品", "その他"], [35, 40, 10, 15])[0]
                base = {"使い方": 6, "故障・修理": 15, "部品・消耗品": 5, "その他": 7}[category]
                minutes = max(rng.gauss(base + (1.5 if op in ("OP11", "OP12") else 0), base * 0.3), 1)
                received = datetime(day.year, day.month, day.day, rng.randint(9, 17), rng.randint(0, 59))
                rows.append({
                    "問い合わせID": f"Q{n:05d}",
                    "受付日時": messy_datetime(rng, received),
                    "経路": rng.choices(["電話", "TEL", "メール", "mail"], [50, 10, 32, 8])[0],
                    "担当者": messy_operator(rng, op),
                    "分類": messy_category(rng, category),
                    "型番": messy_model(rng, rng.choice(PRODUCTS)[0]) if category != "その他" else "",
                    "対応時間": messy_minutes(rng, minutes),
                    "備考": rng.choice(["", "", "折り返し済み", "SV に相談, 再度連絡", "説明書を案内"]),
                    "最終更新日時": (received + timedelta(minutes=30)).strftime("%Y/%m/%d %H:%M"),
                })
        day += timedelta(days=1)

    # 書き出しをやり直したときの重複（同じ行がそのまま 2 回）
    rows += [dict(r) for r in rng.sample(rows, 12)]
    # あとで分類を直した行（同じ問い合わせ ID で、最終更新日時が新しい）
    for r in rng.sample(rows[:-12], 6):
        fixed = dict(r, 分類="故障・修理", 最終更新日時=(datetime.strptime(r["最終更新日時"], "%Y/%m/%d %H:%M") + timedelta(days=1)).strftime("%Y/%m/%d %H:%M"))
        rows.append(fixed)
    rng.shuffle(rows)
    return rows


def main() -> None:
    rng = random.Random(42)
    DATA_DIR.mkdir(exist_ok=True)
    operators = make_operators(rng)
    write_operators(operators)
    crm = make_crm(rng, operators)
    with (DATA_DIR / "crm_export.csv").open("w", encoding="cp932", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=list(crm[0]))
        writer.writeheader()
        writer.writerows(crm)
    with (DATA_DIR / "products.csv").open("w", encoding="utf-8", newline="") as f:
        product_writer = csv.writer(f)
        product_writer.writerow(["型番", "種類", "保証年数"])
        product_writer.writerows(PRODUCTS)
    print(f"crm_export.csv {len(crm)} 行 / operators.xlsx {len(operators)} 人 / products.csv {len(PRODUCTS)} 製品")


if __name__ == "__main__":
    main()
```

このスクリプトの中身（どんな汚れを入れたか）は、**手順 3 を終えるまで読まない**。写すときも、`messy_` で始まる関数の中身は見ないようにする。

```sh
uv run python -m foundations.a2.make_data
```

`crm_export.csv 387 行 / operators.xlsx 20 人 / products.csv 10 製品` と出れば完了。乱数の種を固定しているので、誰が作っても同じデータになる。

## 手順 3: まず見る

整える前に、データを見て汚れを探す。Python の対話モードで、1 行ずつ試す。

```sh
uv run python
```

```python
import pandas as pd
p = "foundations/a2/data/crm_export.csv"

pd.read_csv(p)                       # 何が起きるか
df = pd.read_csv(p, encoding="cp932")
df.head(10)
df.info()                            # 列の型と、欠損でない行数
df["型番"].isna().sum()

raw = pd.read_csv(p, encoding="cp932", dtype=str, keep_default_na=False)
raw["分類"].value_counts()
raw["経路"].value_counts()
raw["担当者"].value_counts()
raw["型番"].value_counts().head(30)
raw["対応時間"].value_counts().head(30)
raw["問い合わせID"].duplicated().sum()
raw[raw["問い合わせID"].duplicated(keep=False)].sort_values("問い合わせID").head(10)

pd.read_excel("foundations/a2/data/operators.xlsx")   # 見出しはどうなっているか
```

`practice/foundations/a2/notes.md` に、見つけた汚れを **10 個以上** 書く。

| # | 列 | 汚れ | 例 | 件数 | どう整えるか（案） | 顧客に確かめるか |
|---|---|---|---|---|---|---|

書き終えたら、`make_data.py` の `messy_` で始まる関数と `make_crm` を読み、入れた汚れと自分のリストを突き合わせる。見つけられなかった汚れがあれば、どうすれば見つけられたかを書く。

## 手順 4: 整える

`practice/foundations/a2/clean.py`:

```python
"""CRM の書き出しを整える。どの段階で何件を直し・落としたかを記録し、顧客に説明できるようにする。

    uv run python -m foundations.a2.clean
"""

import re

import pandas as pd

from .make_data import DATA_DIR

CLEAN_PATH = DATA_DIR / "inquiries_clean.csv"

COLUMNS = {
    "問い合わせID": "inquiry_id",
    "受付日時": "received_at",
    "経路": "channel",
    "担当者": "operator_id",
    "分類": "category",
    "型番": "model_number",
    "対応時間": "minutes",
    "備考": "note",
    "最終更新日時": "updated_at",
}
# 表記ゆれの対応表。業務の言葉なので、コードに埋め込まず、顧客（SV）に確かめてもらえる形で持つ
CHANNEL_MAP = {"電話": "電話", "TEL": "電話", "メール": "メール", "MAIL": "メール"}
CATEGORY_MAP = {
    "使い方": "使い方",
    "故障・修理": "故障・修理",
    "故障": "故障・修理",
    "修理依頼": "故障・修理",
    "部品・消耗品": "部品・消耗品",
    "部品": "部品・消耗品",
    "その他": "その他",
}
MISSING_TOKENS = {"", "不明", "-"}
MAX_MINUTES = 180  # これを超える対応時間は入力ミスとみなす（SV と決めた値）


def normalize_text(s: pd.Series) -> pd.Series:
    """全角・半角をそろえ（NFKC）、前後の空白を取る。"""
    return s.str.normalize("NFKC").str.strip()


def parse_minutes(s: pd.Series) -> pd.Series:
    """「15」「15分」「15.5」「1時間5分」を分の数にする。読めないもの・範囲外は欠損にする。"""
    s = normalize_text(s)
    hours = s.str.extract(r"^(\d+)時間(\d+)分$").astype(float)
    from_hours = hours[0] * 60 + hours[1]
    plain = pd.to_numeric(s.str.removesuffix("分"), errors="coerce")
    minutes = from_hours.fillna(plain)
    return minutes.where(minutes.between(0, MAX_MINUTES))


def normalize_model_number(s: pd.Series) -> pd.Series:
    """「ＧＸ－２４１０」「gx2410」を「GX-2410」にそろえる。「不明」「-」や空欄は欠損にする。"""
    s = normalize_text(s).str.upper()
    s = s.where(~s.isin(MISSING_TOKENS))
    return s.str.replace(r"^([A-Z]{2})-?(\d{4})$", r"\1-\2", regex=True)


def read_crm(path=DATA_DIR / "crm_export.csv") -> pd.DataFrame:
    # 文字コードを指定し、すべて文字列として読む。型の変換は自分で行い、変換できなかった件数を数える
    df = pd.read_csv(path, encoding="cp932", dtype=str, keep_default_na=False)
    return df.rename(columns=COLUMNS)


def clean_crm(raw: pd.DataFrame) -> tuple[pd.DataFrame, list[str]]:
    log = [f"読み込み: {len(raw)} 行"]
    df = raw.assign(
        received_at=pd.to_datetime(raw["received_at"], format="mixed", errors="coerce"),
        updated_at=pd.to_datetime(raw["updated_at"], format="mixed", errors="coerce"),
        channel=normalize_text(raw["channel"]).str.upper().map(CHANNEL_MAP),
        operator_id=normalize_text(raw["operator_id"]).str.upper(),
        category=normalize_text(raw["category"]).map(CATEGORY_MAP),
        model_number=normalize_model_number(raw["model_number"]),
        minutes=parse_minutes(raw["minutes"]),
    )
    for column in ("received_at", "channel", "category", "model_number", "minutes"):
        log.append(f"  {column}: 欠損 {df[column].isna().sum()} 行（元が空欄 {(raw[column].str.strip() == '').sum()} 行）")

    exact = df.duplicated()
    df = df[~exact]
    log.append(f"まったく同じ行を除く: {exact.sum()} 行を除いて {len(df)} 行")

    # 同じ問い合わせが複数あるときは、最後に更新されたものを残す
    before = len(df)
    df = df.sort_values("updated_at").drop_duplicates("inquiry_id", keep="last")
    log.append(f"同じ問い合わせ ID の古い版を除く: {before - len(df)} 行を除いて {len(df)} 行")
    return df.sort_values("inquiry_id").reset_index(drop=True), log


def read_operators(path=DATA_DIR / "operators.xlsx") -> pd.DataFrame:
    # 1 行目は表題、2 行目は空行なので、見出しは 3 行目（header=2）
    df = pd.read_excel(path, sheet_name="オペレーター一覧", header=2, dtype={"社員番号": str})
    return df.rename(columns={"社員番号": "operator_id", "氏名": "name", "チーム": "team", "雇用形態": "employment", "入社日": "joined_on"})


def read_products(path=DATA_DIR / "products.csv") -> pd.DataFrame:
    df = pd.read_csv(path, encoding="utf-8")
    return df.rename(columns={"型番": "model_number", "種類": "product_kind", "保証年数": "warranty_years"})


def join(inquiries: pd.DataFrame, operators: pd.DataFrame, products: pd.DataFrame) -> tuple[pd.DataFrame, list[str]]:
    log = []
    # validate で「担当者は一覧に 1 回しか出てこない」ことを確かめる。崩れていれば例外になり、行が勝手に増えない
    merged = inquiries.merge(
        operators[["operator_id", "team", "employment"]], on="operator_id", how="left", validate="many_to_one", indicator=True
    )
    missing = merged.loc[merged["_merge"] == "left_only", "operator_id"].value_counts()
    log.append(f"担当者の一覧に無い担当者: {missing.sum()} 行 {missing.to_dict()}")
    merged = merged.drop(columns="_merge").merge(products, on="model_number", how="left", validate="many_to_one")
    unknown = merged["model_number"].notna() & merged["product_kind"].isna()
    log.append(f"製品マスタに無い型番: {unknown.sum()} 行 {merged.loc[unknown, 'model_number'].unique().tolist()}")
    return merged, log


def build() -> tuple[pd.DataFrame, list[str]]:
    inquiries, log = clean_crm(read_crm())
    merged, join_log = join(inquiries, read_operators(), read_products())
    return merged, log + join_log


def main() -> None:
    df, log = build()
    print("\n".join(log))
    # 顧客に返すファイルは、Excel で開いても文字化けしないよう、BOM 付きの UTF-8 にする
    df.to_csv(CLEAN_PATH, index=False, encoding="utf-8-sig")
    print(f"\n{CLEAN_PATH.name} に {len(df)} 行を書き出した")
    print(df.dtypes)


if __name__ == "__main__":
    main()
```

作りのポイント（理論との対応）:

- `read_crm`: 文字コードを指定し、すべて文字列で読む（理論 §2）
- `CHANNEL_MAP`・`CATEGORY_MAP`: 表記ゆれの対応表を、コードの上の方に業務の言葉で置く（理論 §5）。対応表に無い値は欠損になり、件数で気づける
- `parse_minutes`: 「15」「15分」「15.5」「1時間5分」を分の数にし、読めないもの・180 分を超えるものは欠損にする。180 分という上限は業務の判断（理論 §10）
- `normalize_model_number`: NFKC で全角をそろえ、「不明」「-」「空欄」を欠損にし、ハイフンの無い型番に補う
- `clean_crm`: 列ごとに変換したあと、欠損の件数を、元が空欄だった件数と並べて記録する。差が「変換できなかった件数」になる
- 重複は 2 段階で除く。まったく同じ行を除き、次に同じ問い合わせ ID の古い版を除く（理論 §6）
- `read_operators`: Excel の見出しは 3 行目（`header=2`）。社員番号は文字列で読む
- `join`: `validate="many_to_one"` で行が増えないことを確かめ、`indicator=True` で一覧に無い担当者を数える（理論 §8）
- `main`: 整えた結果を、Excel で開いても文字化けしない BOM 付き UTF-8 で書き出す

```sh
uv run python -m foundations.a2.clean
```

記録の各行が何を意味するかを、`notes.md` の汚れのリストと突き合わせる。

- 「元が空欄」と「欠損」の差は何の件数か（`model_number` と `minutes` で差がある）
- `warranty_years` が `float64` になっているのはなぜか（理論 §3）

## 手順 5: テスト

`practice/foundations/a2/tests/test_clean.py`:

```python
import pandas as pd
import pytest

from foundations.a2.clean import clean_crm, join, normalize_model_number, parse_minutes


def test_parse_minutes_reads_each_style() -> None:
    s = pd.Series(["15", "15分", "15.5", "1時間5分", "１２", "", "約10", "999"])
    result = parse_minutes(s).tolist()
    assert result[:5] == [15.0, 15.0, 15.5, 65.0, 12.0]
    assert all(pd.isna(v) for v in result[5:])  # 空欄・読めない・範囲外は欠損


def test_normalize_model_number() -> None:
    s = pd.Series(["GX-2410", "ＧＸ－２４１０", "gx2410", " BD-3100 ", "不明", "-", ""])
    result = normalize_model_number(s).tolist()
    assert result[:4] == ["GX-2410", "GX-2410", "GX-2410", "BD-3100"]
    assert all(pd.isna(v) for v in result[4:])


def raw_row(**overrides: str) -> dict[str, str]:
    row = {
        "inquiry_id": "Q00001",
        "received_at": "2026/11/02 09:00",
        "channel": "電話",
        "operator_id": "OP01",
        "category": "使い方",
        "model_number": "GX-2410",
        "minutes": "5",
        "note": "",
        "updated_at": "2026/11/02 09:30",
    }
    return {**row, **overrides}


def test_clean_keeps_latest_version_and_drops_exact_duplicates() -> None:
    raw = pd.DataFrame([
        raw_row(),
        raw_row(),  # まったく同じ行
        raw_row(category="故障", updated_at="2026/11/03 10:00"),  # あとで直した版
        raw_row(inquiry_id="Q00002", channel="mail", operator_id="ｏｐ０２"),
    ])
    df, log = clean_crm(raw)
    assert df["inquiry_id"].tolist() == ["Q00001", "Q00002"]
    assert df.loc[0, "category"] == "故障・修理"  # 新しい版が残り、表記ゆれもそろう
    assert df.loc[1, "channel"] == "メール"
    assert df.loc[1, "operator_id"] == "OP02"
    assert any("まったく同じ行を除く: 1 行" in line for line in log)


def test_unknown_category_becomes_missing() -> None:
    df, _ = clean_crm(pd.DataFrame([raw_row(category="クレーム")]))
    assert df["category"].isna().tolist() == [True]


def test_join_refuses_duplicated_master() -> None:
    inquiries, _ = clean_crm(pd.DataFrame([raw_row()]))
    operators = pd.DataFrame({"operator_id": ["OP01", "OP01"], "team": ["A", "B"], "employment": ["派遣", "派遣"]})
    products = pd.DataFrame({"model_number": ["GX-2410"], "product_kind": ["給湯器"], "warranty_years": [2]})
    with pytest.raises(pd.errors.MergeError):
        join(inquiries, operators, products)
```

ポイント:

- 整える関数は、小さな `Series` や `DataFrame` を作って試す。実データ全体で試すより、何を確かめているかが明確になる
- 重複のテストでは、「まったく同じ行」「あとで直した版」「表記ゆれ」を 1 つの小さな表に入れて、残る行と値を確かめる
- 最後のテストは、マスタに同じ社員番号が 2 行あると、結合が例外で止まることを確かめる。行が黙って増えないための安全装置が効いているか

```sh
uv run pytest foundations/a2 -v
uv run mypy foundations/a2
```

## 手順 6: 集計

`practice/foundations/a2/analyze.py`:

```python
"""整えたデータを集計する。

    uv run python -m foundations.a2.analyze
"""

import pandas as pd

from .clean import build


def by_category(df: pd.DataFrame) -> pd.DataFrame:
    """種類ごとの件数と対応時間。種類が欠損の行も「(未分類)」として残す。"""
    return (
        df.assign(category=df["category"].fillna("(未分類)"))
        .groupby("category")
        .agg(件数=("inquiry_id", "size"), 平均分=("minutes", "mean"), 中央値分=("minutes", "median"), 時間欠損=("minutes", lambda s: s.isna().sum()))
        .sort_values("件数", ascending=False)
        .round(1)
    )


def team_by_category(df: pd.DataFrame) -> pd.DataFrame:
    """チーム × 種類の件数。チームが分からない行（一覧に無い担当者）は「(不明)」とする。"""
    return pd.crosstab(df["team"].fillna("(不明)"), df["category"].fillna("(未分類)"), margins=True, margins_name="計")


def weekly_repair_minutes(df: pd.DataFrame) -> pd.DataFrame:
    """故障・修理の 1 件あたりの対応時間を、週 × チームで。"""
    repair = df[df["category"] == "故障・修理"]
    return repair.pivot_table(
        index=repair["received_at"].dt.to_period("W-SUN").dt.start_time.dt.date,
        columns="team",
        values="minutes",
        aggfunc="mean",
    ).round(1)


def missing_model_rate(df: pd.DataFrame) -> pd.DataFrame:
    """故障・修理で型番が分からない割合を、経路ごとに。"""
    repair = df[df["category"] == "故障・修理"]
    return repair.groupby("channel").agg(件数=("inquiry_id", "size"), 型番が分からない割合=("model_number", lambda s: s.isna().mean())).round(3)


def by_employment(df: pd.DataFrame) -> pd.DataFrame:
    """雇用形態ごとの、故障・修理の対応時間。"""
    repair = df[df["category"] == "故障・修理"]
    return repair.groupby("employment", dropna=False)["minutes"].describe()[["count", "mean", "50%", "max"]].round(1)


def main() -> None:
    df, _ = build()
    for title, table in [
        ("種類ごと", by_category(df)),
        ("チーム × 種類", team_by_category(df)),
        ("故障・修理の対応時間（週 × チーム、分）", weekly_repair_minutes(df)),
        ("故障・修理で型番が分からない割合（経路ごと）", missing_model_rate(df)),
        ("故障・修理の対応時間（雇用形態ごと、分）", by_employment(df)),
    ]:
        print(f"\n## {title}\n{table}")


if __name__ == "__main__":
    main()
```

ポイント:

- 欠損のキー（分類が無い、チームが分からない）は「(未分類)」「(不明)」の印で埋めて、集計から落とさない（理論 §4）
- 平均と中央値、件数を並べる。件数が少ない行の平均は信じない（理論 §9）
- `dt.to_period("W-SUN")` で、日時を月曜始まりの週に丸める

```sh
uv run python -m foundations.a2.analyze
```

## 手順 7: 集計から読む

集計の結果から、次の問いに答えて `notes.md` に書く。答えるために、必要なら整えた表（`clean.build()` の結果）の中身を見る。

1. 「(未分類)」の 8 件の平均対応時間は、どの種類に近いか。そこから、分類の付け忘れについて何が言えそうか。確かめるには何を見ればよいか
2. 担当者の一覧に無い `OP21` は誰か。データからは分からないことと、顧客に聞くべきことを分ける
3. 故障・修理の対応時間の週ごとの推移で、目立つ週はあるか。それは本当の変化か、件数が少ないことによる揺れか。確かめるには何を見るか
4. 型番が分からない割合は、電話とメールでどう違うか。本編のステージ 2 の課題（型番の聞き直し）とどうつながるか
5. 雇用形態で対応時間に差はあるか。差があったとして、それを顧客に伝えるときに気をつけることは何か

## 手順 8: 顧客に確かめることをまとめる

整える途中で自分が決めたことは、業務の判断を含む（理論 §10）。`practice/foundations/a2/questions-to-client.md` に、顧客に確かめることを一覧にする。

| # | 確かめること | 自分の仮の判断 | 判断で変わる数字 | 聞く相手 |
|---|---|---|---|---|

少なくとも次を入れる。

- 表記ゆれの対応表（`CATEGORY_MAP` と `CHANNEL_MAP`）で合っているか。特に「修理依頼」を「故障・修理」に含めてよいか
- 対応時間の上限 180 分。それを超える値は入力ミスか
- 型番の「不明」と「空欄」は、入力のルール上、意味が違うか
- 同じ問い合わせ ID の行が複数あるとき、最終更新日時が新しいものを正としてよいか
- `OP21` は誰か。一覧に無い理由
- 分類が空欄の 9 件は、どう扱うべきか

「判断で変わる数字」の列には、その判断を変えると、どの集計がどれくらい動くかを書く（例: 「修理依頼」を含めないと、故障・修理の件数が 145 から約 100 に減る）。数字が大きく動くものから聞く。

## 手順 9: 自分で足す

次の 3 つを `analyze.py` に足し、必要ならテストも足す。

1. **時間帯ごとの件数**: 受付日時の時（`dt.hour`）ごとの件数。電話の応答率の改善（本編）に、どの時間帯が効きそうか
2. **担当者ごとの集計**: 担当者ごとの件数と、故障・修理の平均対応時間。件数が 5 件未満の人は平均を表示しない
3. **Excel に書き出す**: ここまでの集計表を、1 つの Excel ファイルの複数のシートに書き出す（`pd.ExcelWriter`）。顧客にそのまま渡せる形にする

## 終わったら

- [ ] データの汚れを、コードを読む前に自分で 10 個以上見つけ、入れた汚れと突き合わせた
- [ ] `uv run python -m foundations.a2.clean` の記録の各行の意味を説明できる
- [ ] `uv run pytest foundations/a2` と `uv run mypy foundations/a2` が通る
- [ ] 集計から読めることを 5 つの問いに答えて書いた
- [ ] 顧客に確かめることを、数字が大きく動く順に一覧にした
- [ ] 自分で足した 3 つの集計がある

次: [A-3 理論: SQL](../03-sql/theory.md)
