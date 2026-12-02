# A-3 実践: 問い合わせ・修理受付・出張を SQL で結ぶ

[理論](theory.md) を読み、確認問題に答えてから始める。

ミナトホームの問い合わせ・修理受付・出張のデータ（A-2 で整えたあとのきれいな状態）を、DuckDB に SQL で問い合わせる。
目標は、本編のステージ 2 で聞いた「修理受付の約 25% は修理が要らない」「型番や製造番号が足りず聞き直しや手配のやり直しが起きる」を、**データで確かめる** こと。API は使わないので費用はかからない。

この章の成果物（`practice/foundations/a3/`）:

| ファイル | 中身 |
|---|---|
| `make_data.py` | 模擬データを作るスクリプト |
| `data/` | 模擬データ（リポジトリに入れない） |
| `kpi.py` | CSV を表としてつなぎ、SQL を実行する |
| `queries/*.sql` | SQL（1 ファイル 1 クエリ） |
| `tests/test_queries.py` | SQL のテスト |
| `notes.md` | 粒度の確認、試したこと、結果から読めたこと |

## 手順 1: 準備

```sh
cd practice
uv add duckdb
mkdir -p foundations/a3/queries foundations/a3/tests
touch foundations/a3/__init__.py foundations/a3/tests/__init__.py
```

`.gitignore` に足す。

```gitignore
practice/foundations/a3/data/
```

## 手順 2: 模擬データを作る

`practice/foundations/a3/make_data.py`:

```python
"""問い合わせ・修理受付・出張のデータを模擬で作る（架空）。A-2 で整えたあとの、きれいな状態を想定する。

    uv run python -m foundations.a3.make_data

作るもの（foundations/a3/data/、UTF-8 の CSV）:
- operators.csv       オペレーター（担当者 ID・チーム・雇用形態）
- products.csv        製品マスタ
- inquiries.csv       問い合わせ（1 行 = 1 件の問い合わせ）
- repair_orders.csv   修理受付（故障・修理の問い合わせのうち、出張修理を受け付けたもの）
- visits.csv          出張（1 行 = 1 回の訪問。部品待ちや不在で、1 つの修理受付に複数回の訪問がある）
"""

import csv
import random
from datetime import date, datetime, timedelta
from pathlib import Path
from typing import Any

DATA_DIR = Path(__file__).resolve().parent / "data"

PRODUCTS = [
    ("GX-2410", "給湯器", 2), ("GX-2020", "給湯器", 2), ("GX-1610", "給湯器", 2), ("EH-4600", "給湯器", 3),
    ("BD-3100", "浴室暖房乾燥機", 2), ("BD-3200", "浴室暖房乾燥機", 2), ("GC-6020", "コンロ", 1),
    ("IH-3050", "コンロ", 1), ("RH-9010", "レンジフード", 1), ("WC-5100", "トイレ", 1),
]
VISIT_FEE = 8_000


def next_weekday(d: date, days: int) -> date:
    d += timedelta(days=days)
    while d.weekday() >= 5:
        d += timedelta(days=1)
    return d


def write(name: str, rows: list[dict[str, Any]]) -> None:
    with (DATA_DIR / name).open("w", encoding="utf-8", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=list(rows[0]))
        writer.writeheader()
        writer.writerows(rows)


def main() -> None:
    rng = random.Random(3)
    DATA_DIR.mkdir(exist_ok=True)

    operators = [
        {"operator_id": f"OP{i:02d}", "team": "A" if i <= 10 else "B", "employment": "正社員" if i in (1, 2, 3, 11, 12, 13, 14) else "派遣"}
        for i in range(1, 21)
    ]
    products = [{"model_number": m, "kind": k, "warranty_years": w} for m, k, w in PRODUCTS]

    inquiries: list[dict[str, Any]] = []
    orders: list[dict[str, Any]] = []
    visits: list[dict[str, Any]] = []
    day = date(2026, 10, 1)
    while day <= date(2026, 11, 30):
        if day.weekday() < 5:
            for _ in range(rng.randint(14, 22)):
                inquiry_id = f"Q{len(inquiries) + 1:05d}"
                category = rng.choices(["使い方", "故障・修理", "部品・消耗品", "その他"], [35, 40, 10, 15])[0]
                operator = rng.choice(operators)
                base = {"使い方": 6, "故障・修理": 15, "部品・消耗品": 5, "その他": 7}[category]
                received_at = datetime(day.year, day.month, day.day, rng.randint(9, 17), rng.randint(0, 59))
                model = rng.choice(PRODUCTS)[0] if category != "その他" else None
                inquiries.append({
                    "inquiry_id": inquiry_id,
                    "received_at": received_at.isoformat(sep=" "),
                    "channel": rng.choices(["電話", "メール"], [6, 4])[0],
                    "operator_id": operator["operator_id"],
                    "category": category,
                    "model_number": model if rng.random() > 0.15 else None,
                    "minutes": round(max(rng.gauss(base, base * 0.3), 1), 1),
                })
                # 故障・修理の 85% が出張修理の受付に進む。残りは電話で解決した
                if category != "故障・修理" or rng.random() > 0.85:
                    continue
                order_id = f"R{len(orders) + 1:05d}"
                has_serial = rng.random() < 0.4
                cancelled = rng.random() < 0.05
                orders.append({
                    "order_id": order_id,
                    "inquiry_id": inquiry_id,
                    "ordered_at": (received_at + timedelta(minutes=rng.randint(5, 40))).isoformat(sep=" "),
                    "model_number": model,
                    "serial_number": f"{rng.randint(10000000, 99999999)}" if has_serial else None,
                    "under_warranty": rng.random() < 0.6,
                    "status": "取消" if cancelled else "手配済み",
                })
                if cancelled:
                    continue
                # 出張。修理が要らない故障が 25%。製造番号が無いと部品違いで部品待ちになりやすい
                visit_day = next_weekday(day, rng.randint(1, 5))
                fixable = rng.random() < 0.25
                while True:
                    if rng.random() < 0.05:
                        result = "不在"
                    elif fixable:
                        result = "修理不要"
                    elif rng.random() < (0.35 if not has_serial else 0.10) and not any(v["order_id"] == order_id and v["result"] == "部品待ち" for v in visits):
                        result = "部品待ち"
                    else:
                        result = "修理完了"
                    parts = rng.choice([0, 3_000, 6_500, 12_000, 18_000]) if result == "修理完了" else 0
                    visits.append({
                        "visit_id": f"V{len(visits) + 1:05d}",
                        "order_id": order_id,
                        "visited_on": visit_day.isoformat(),
                        "result": result,
                        "cost_yen": VISIT_FEE + parts,
                    })
                    if result in ("修理完了", "修理不要"):
                        break
                    visit_day = next_weekday(visit_day, rng.randint(2, 7))
        day += timedelta(days=1)

    write("operators.csv", operators)
    write("products.csv", products)
    write("inquiries.csv", inquiries)
    write("repair_orders.csv", orders)
    write("visits.csv", visits)
    print(f"inquiries {len(inquiries)} / repair_orders {len(orders)} / visits {len(visits)}")


if __name__ == "__main__":
    main()
```

```sh
uv run python -m foundations.a3.make_data
```

`inquiries 768 / repair_orders 253 / visits 297` と出れば完了。

## 手順 3: 表をつなぐ

`practice/foundations/a3/kpi.py`:

```python
"""CSV を DuckDB の表として読み、queries/ の SQL を実行する。

    uv run python -m foundations.a3.kpi                 # すべての SQL を実行する
    uv run python -m foundations.a3.kpi q04             # 名前が q04 で始まる SQL だけ
"""

import sys
from pathlib import Path

import duckdb
import pandas as pd

from .make_data import DATA_DIR

QUERY_DIR = Path(__file__).resolve().parent / "queries"

# 表ごとの列と型。推測させずに決めて読む（A-2 と同じ考え方）
SCHEMA: dict[str, dict[str, str]] = {
    "operators": {"operator_id": "VARCHAR", "team": "VARCHAR", "employment": "VARCHAR"},
    "products": {"model_number": "VARCHAR", "kind": "VARCHAR", "warranty_years": "INTEGER"},
    "inquiries": {
        "inquiry_id": "VARCHAR",
        "received_at": "TIMESTAMP",
        "channel": "VARCHAR",
        "operator_id": "VARCHAR",
        "category": "VARCHAR",
        "model_number": "VARCHAR",
        "minutes": "DOUBLE",
    },
    "repair_orders": {
        "order_id": "VARCHAR",
        "inquiry_id": "VARCHAR",
        "ordered_at": "TIMESTAMP",
        "model_number": "VARCHAR",
        "serial_number": "VARCHAR",
        "under_warranty": "BOOLEAN",
        "status": "VARCHAR",
    },
    "visits": {"visit_id": "VARCHAR", "order_id": "VARCHAR", "visited_on": "DATE", "result": "VARCHAR", "cost_yen": "INTEGER"},
}
PARAMS: dict[str, dict[str, object]] = {"q06_operator_ranking": {"min_count": 10}}


def connect(data_dir: Path = DATA_DIR) -> duckdb.DuckDBPyConnection:
    """メモリ上の DuckDB に、CSV を表（ビュー）としてつなぐ。"""
    con = duckdb.connect()
    for table, columns in SCHEMA.items():
        # 表の名前とパスは、このコードが決めた値だけを使う（外から来た文字列を SQL に埋め込まない）
        path = data_dir / f"{table}.csv"
        con.execute(f"CREATE VIEW {table} AS SELECT * FROM read_csv('{path}', header = true, columns = {columns!r})")
    return con


def run(con: duckdb.DuckDBPyConnection, name: str) -> pd.DataFrame:
    """queries/<name>.sql を実行する。値は SQL に埋め込まず、パラメータ（$min_count など）で渡す。"""
    sql = (QUERY_DIR / f"{name}.sql").read_text(encoding="utf-8")
    return con.execute(sql, PARAMS.get(name, {})).df()


def main() -> None:
    prefix = sys.argv[1] if len(sys.argv) > 1 else ""
    con = connect()
    for path in sorted(QUERY_DIR.glob(f"{prefix}*.sql")):
        title = path.read_text(encoding="utf-8").splitlines()[0].removeprefix("-- ")
        print(f"\n## {path.stem}: {title}\n{run(con, path.stem).to_string(index=False)}")


if __name__ == "__main__":
    main()
```

作りのポイント:

- `SCHEMA` で、表ごとに列と型を決めて読む。製造番号のような数字だけの文字列が、数として読まれて先頭の 0 を失わないようにする（A-2 と同じ考え方）
- CSV を `CREATE VIEW` で表としてつなぐ。データはメモリに読み込まず、クエリのたびに CSV を読む
- `run` は `queries/<名前>.sql` を読み、パラメータ（`$min_count` など）を辞書で渡して実行する。値を SQL の文字列に埋め込まない（理論 §9）
- 表の名前とパスを f 文字列で組み立てているのは、どちらもこのコードが決めた値だから。外から来た文字列を、表や列の名前に使わない

## 手順 4: 対話で試す

まず、表ごとの粒度（1 行が何を表すか）を確かめる。

```sh
uv run python
```

```python
from foundations.a3.kpi import connect
con = connect()

con.sql("SELECT * FROM visits LIMIT 5").show()
con.sql("SELECT COUNT(*), COUNT(DISTINCT order_id) FROM visits").show()
con.sql("SELECT COUNT(*), COUNT(DISTINCT inquiry_id) FROM repair_orders").show()
```

`practice/foundations/a3/notes.md` に、5 つの表それぞれの粒度と、表どうしの関係（1 対 0〜1、1 対多）を書く。

続けて、理論で読んだ落とし穴を自分で踏む。

**NULL の比較**（理論 §4）:

```python
con.sql("""
    SELECT
        COUNT(*) AS all_orders,
        COUNT(serial_number) AS with_serial,
        COUNT(CASE WHEN serial_number = NULL THEN 1 END) AS eq_null,
        COUNT(CASE WHEN serial_number IS NULL THEN 1 END) AS is_null
    FROM repair_orders
""").show()
```

**行が増える事故**（理論 §6）:

```python
# 正しい: 故障・修理の問い合わせの対応時間の合計
con.sql("SELECT SUM(minutes), COUNT(*) FROM inquiries WHERE category = '故障・修理'").show()

# 間違い: 修理受付と訪問を結合してから足す
con.sql("""
    SELECT SUM(i.minutes), COUNT(*)
    FROM inquiries AS i
    JOIN repair_orders AS o ON o.inquiry_id = i.inquiry_id
    JOIN visits AS v ON v.order_id = o.order_id
    WHERE i.category = '故障・修理'
""").show()
```

2 つの合計は近いが、行数は違う。**合計が近いのは偶然** であることを確かめる。

- 間違いのクエリで **消えた** 問い合わせ（修理受付が無い・取消で訪問が無い）は何件か
- **2 回以上数えられた** 問い合わせ（訪問が複数回ある）は何件か

それぞれを数えるクエリを自分で書き、`notes.md` に、件数と「なぜ合計が近くなったか」を書く。

## 手順 5: SQL を読む・書く

`queries/` に 6 つのクエリを置く。**q03 と q04 は、説明だけを読んで先に自分で書いてみてから**、下のクエリと比べる。

| ファイル | 何を出すか |
|---|---|
| `q01_category_summary.sql` | 種類ごとの件数と対応時間 |
| `q02_repair_funnel.sql` | 故障・修理の問い合わせ → 修理受付 → 出張 → 修理の完了の各段階の件数 |
| `q03_unnecessary_visits.sql` | 修理が要らなかった修理受付の件数・割合・出張費（月ごと、保証期間内かどうか別） |
| `q04_serial_and_parts_wait.sql` | 製造番号を聞けていたかどうかで、部品待ち（再訪問）の割合と訪問回数がどう違うか |
| `q05_days_between_visits.sql` | 何回目の訪問か別に、前の訪問から何日かかったか |
| `q06_operator_ranking.sql` | 担当者ごとの故障・修理の平均対応時間と、チームの中での順位（件数の少ない人を除く） |

`practice/foundations/a3/queries/q01_category_summary.sql`:

```sql
-- 種類ごとの、問い合わせの件数と対応時間
SELECT
    category,
    COUNT(*) AS inquiries,
    ROUND(AVG(minutes), 1) AS avg_minutes,
    ROUND(MEDIAN(minutes), 1) AS median_minutes
FROM inquiries
GROUP BY category
ORDER BY inquiries DESC;
```

`practice/foundations/a3/queries/q02_repair_funnel.sql`:

```sql
-- 故障・修理の問い合わせが、修理受付 → 出張 → 修理の完了まで、どれだけ進んだか
WITH repair_inquiries AS (
    SELECT inquiry_id
    FROM inquiries
    WHERE category = '故障・修理'
),
last_visits AS (
    -- 修理受付ごとに、最後の訪問だけを残す
    SELECT order_id, result
    FROM (
        SELECT
            order_id,
            result,
            ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY visited_on DESC, visit_id DESC) AS rn
        FROM visits
    ) AS numbered
    WHERE rn = 1
)
SELECT
    COUNT(*) AS repair_inquiries,
    COUNT(o.order_id) AS orders,
    COUNT(CASE WHEN o.status = '取消' THEN 1 END) AS cancelled,
    COUNT(lv.order_id) AS visited,
    COUNT(CASE WHEN lv.result = '修理完了' THEN 1 END) AS repaired,
    COUNT(CASE WHEN lv.result = '修理不要' THEN 1 END) AS not_needed
FROM repair_inquiries AS i
LEFT JOIN repair_orders AS o ON o.inquiry_id = i.inquiry_id
LEFT JOIN last_visits AS lv ON lv.order_id = o.order_id;
```

- 段階の件数を横に並べるため、問い合わせを左に置いて `LEFT JOIN` でつなぐ。`COUNT(o.order_id)` は修理受付のあった問い合わせだけを数える（NULL を数えない）
- 「最後の訪問」は、ウィンドウ関数で番号を付けて 1 番目だけを残す（理論 §8）

`practice/foundations/a3/queries/q03_unnecessary_visits.sql`:

```sql
-- 修理が要らなかった修理受付の件数・割合・出張費（月ごと、保証期間内かどうか別）
WITH last_visits AS (
    SELECT order_id, result
    FROM (
        SELECT
            order_id,
            result,
            ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY visited_on DESC, visit_id DESC) AS rn
        FROM visits
    ) AS numbered
    WHERE rn = 1
),
order_costs AS (
    SELECT order_id, SUM(cost_yen) AS cost_yen
    FROM visits
    GROUP BY order_id
)
SELECT
    DATE_TRUNC('month', o.ordered_at) AS month,
    o.under_warranty,
    COUNT(*) AS orders,
    COUNT(CASE WHEN lv.result = '修理不要' THEN 1 END) AS not_needed,
    ROUND(AVG(CASE WHEN lv.result = '修理不要' THEN 1.0 ELSE 0.0 END), 3) AS not_needed_rate,
    CAST(SUM(CASE WHEN lv.result = '修理不要' THEN c.cost_yen ELSE 0 END) AS BIGINT) AS not_needed_cost_yen
FROM repair_orders AS o
JOIN last_visits AS lv ON lv.order_id = o.order_id
JOIN order_costs AS c ON c.order_id = o.order_id
WHERE o.status = '手配済み'
GROUP BY DATE_TRUNC('month', o.ordered_at), o.under_warranty
ORDER BY month, o.under_warranty;
```

- 粒度は「修理受付」。最後の訪問の結果と、訪問の費用の合計を、それぞれ修理受付ごとにまとめてから結合する（集計してから結合する。理論 §6）
- 費用は最後の訪問だけでなく、不在だった訪問の分も含めた合計

`practice/foundations/a3/queries/q04_serial_and_parts_wait.sql`:

```sql
-- 製造番号を聞けていたかどうかで、部品待ち（再訪問）がどれだけ違うか
WITH per_order AS (
    SELECT
        o.order_id,
        o.serial_number IS NOT NULL AS has_serial,
        COUNT(v.visit_id) AS visit_count,
        MAX(CASE WHEN v.result = '部品待ち' THEN 1 ELSE 0 END) AS had_parts_wait
    FROM repair_orders AS o
    JOIN visits AS v ON v.order_id = o.order_id
    WHERE o.status = '手配済み'
    GROUP BY o.order_id, o.serial_number
)
SELECT
    has_serial,
    COUNT(*) AS orders,
    ROUND(AVG(had_parts_wait), 3) AS parts_wait_rate,
    ROUND(AVG(visit_count), 2) AS avg_visits
FROM per_order
GROUP BY has_serial
ORDER BY has_serial;
```

- 内側で修理受付ごとに「訪問回数」「部品待ちがあったか（0 か 1）」を作り、外側で製造番号の有無ごとに平均する。0 と 1 の平均が割合になる

`practice/foundations/a3/queries/q05_days_between_visits.sql`:

```sql
-- 何回目の訪問か別に、前の訪問（1 回目は修理受付）から何日かかったか
WITH numbered AS (
    SELECT
        order_id,
        visited_on,
        ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY visited_on, visit_id) AS visit_no,
        LAG(visited_on) OVER (PARTITION BY order_id ORDER BY visited_on, visit_id) AS previous_visit
    FROM visits
)
SELECT
    n.visit_no,
    COUNT(*) AS visits,
    ROUND(AVG(DATE_DIFF('day', COALESCE(n.previous_visit, CAST(o.ordered_at AS DATE)), n.visited_on)), 1) AS avg_days
FROM numbered AS n
JOIN repair_orders AS o ON o.order_id = n.order_id
GROUP BY n.visit_no
ORDER BY n.visit_no;
```

- `LAG` で前の訪問の日を取り、1 回目（前が無い）は `COALESCE` で修理受付の日に置き換える
- `DATE_DIFF('day', a, b)` は DuckDB の書き方。顧客のデータベースでは方言が違う（理論 §2）

`practice/foundations/a3/queries/q06_operator_ranking.sql`:

```sql
-- 担当者ごとの、故障・修理の平均対応時間と、チームの中での順位。件数が $min_count 件未満の人は除く
SELECT
    i.operator_id,
    op.team,
    op.employment,
    COUNT(*) AS inquiries,
    ROUND(AVG(i.minutes), 1) AS avg_minutes,
    RANK() OVER (PARTITION BY op.team ORDER BY AVG(i.minutes)) AS rank_in_team
FROM inquiries AS i
JOIN operators AS op ON op.operator_id = i.operator_id
WHERE i.category = '故障・修理'
GROUP BY i.operator_id, op.team, op.employment
HAVING COUNT(*) >= $min_count
ORDER BY op.team, rank_in_team;
```

- `GROUP BY` で担当者ごとにまとめたあと、`RANK() OVER (PARTITION BY team ...)` でチームの中の順位を付ける。ウィンドウ関数は集計のあとに評価されるので、`AVG(i.minutes)` を並べ替えに使える
- 件数の下限は `$min_count` のパラメータで受け取る（`kpi.py` の `PARAMS`）

全部実行する。

```sh
uv run python -m foundations.a3.kpi
```

## 手順 6: SQL のテスト

`practice/foundations/a3/tests/test_queries.py`:

```python
"""SQL のテスト。数行の小さな表を作り、手で計算できる結果と比べる。"""

from typing import Any

import duckdb
import pytest

from foundations.a3.kpi import SCHEMA, run

INQUIRY = {
    "inquiry_id": "Q1", "received_at": "2026-10-01 10:00:00", "channel": "電話",
    "operator_id": "OP01", "category": "故障・修理", "model_number": "GX-2410", "minutes": 15.0,
}
ORDER = {
    "order_id": "R1", "inquiry_id": "Q1", "ordered_at": "2026-10-01 10:10:00", "model_number": "GX-2410",
    "serial_number": None, "under_warranty": True, "status": "手配済み",
}
VISIT = {"visit_id": "V1", "order_id": "R1", "visited_on": "2026-10-03", "result": "修理完了", "cost_yen": 8000}


def make_db(**rows: list[dict[str, Any]]) -> duckdb.DuckDBPyConnection:
    """SCHEMA と同じ列・型の表を作り、渡された行を入れる。渡されなかった表は空にする。"""
    con = duckdb.connect()
    for table, columns in SCHEMA.items():
        con.execute(f"CREATE TABLE {table} ({', '.join(f'{c} {t}' for c, t in columns.items())})")
        for row in rows.get(table, []):
            placeholders = ", ".join("?" for _ in columns)
            con.execute(f"INSERT INTO {table} VALUES ({placeholders})", [row[c] for c in columns])
    return con


def test_funnel_counts_each_stage() -> None:
    con = make_db(
        inquiries=[
            INQUIRY,
            {**INQUIRY, "inquiry_id": "Q2"},  # 電話で解決（修理受付なし）
            {**INQUIRY, "inquiry_id": "Q3"},  # 取消
            {**INQUIRY, "inquiry_id": "Q4", "category": "使い方"},  # 対象外
        ],
        repair_orders=[ORDER, {**ORDER, "order_id": "R3", "inquiry_id": "Q3", "status": "取消"}],
        visits=[
            {**VISIT, "result": "部品待ち"},
            {**VISIT, "visit_id": "V2", "visited_on": "2026-10-08", "result": "修理完了"},  # 最後の訪問が数えられる
        ],
    )
    row = run(con, "q02_repair_funnel").iloc[0]
    assert (row["repair_inquiries"], row["orders"], row["cancelled"], row["visited"], row["repaired"]) == (3, 2, 1, 1, 1)


def test_unnecessary_visits_excludes_cancelled_and_sums_all_visit_costs() -> None:
    con = make_db(
        repair_orders=[ORDER, {**ORDER, "order_id": "R2"}, {**ORDER, "order_id": "R3", "status": "取消"}],
        visits=[
            {**VISIT, "result": "不在"},
            {**VISIT, "visit_id": "V2", "visited_on": "2026-10-06", "result": "修理不要"},
            {**VISIT, "visit_id": "V3", "order_id": "R2", "cost_yen": 20000},
        ],
    )
    row = run(con, "q03_unnecessary_visits").iloc[0]
    assert (row["orders"], row["not_needed"], row["not_needed_cost_yen"]) == (2, 1, 16000)  # 不在の分も含めた出張費


def test_parts_wait_rate_by_serial() -> None:
    con = make_db(
        repair_orders=[ORDER, {**ORDER, "order_id": "R2", "serial_number": "12345678"}],
        visits=[
            {**VISIT, "result": "部品待ち"},
            {**VISIT, "visit_id": "V2", "visited_on": "2026-10-08"},
            {**VISIT, "visit_id": "V3", "order_id": "R2"},
        ],
    )
    result = run(con, "q04_serial_and_parts_wait").set_index("has_serial")
    assert result.loc[False, "parts_wait_rate"] == 1.0
    assert result.loc[False, "avg_visits"] == 2.0
    assert result.loc[True, "parts_wait_rate"] == 0.0


def test_operator_ranking_excludes_small_counts() -> None:
    inquiries = [{**INQUIRY, "inquiry_id": f"Q{i}", "minutes": 10.0} for i in range(10)]
    inquiries += [{**INQUIRY, "inquiry_id": f"Q2{i}", "operator_id": "OP02", "minutes": 5.0} for i in range(3)]
    con = make_db(inquiries=inquiries, operators=[{"operator_id": "OP01", "team": "A", "employment": "派遣"}, {"operator_id": "OP02", "team": "A", "employment": "派遣"}])
    result = run(con, "q06_operator_ranking")
    assert result["operator_id"].tolist() == ["OP01"]  # OP02 は 3 件しかないので除かれる


@pytest.mark.parametrize("name", ["q01_category_summary", "q05_days_between_visits"])
def test_queries_run_on_empty_tables(name: str) -> None:
    assert run(make_db(), name).empty
```

作りのポイント:

- `make_db` は、`SCHEMA` と同じ列・型の表をメモリ上に作り、テストごとに数行だけ入れる。本物のデータと同じ SQL ファイルを、小さな表に対して実行する
- 各テストは、**粒度が変わる場所** を狙う（理論 §9）
  - ファネル: 電話で解決・取消・対象外が正しく数えられ、2 回訪問した修理受付では最後の訪問が使われるか
  - 修理不要: 取消が除かれ、不在の訪問の費用も合計に入るか
  - 製造番号: 修理受付ごとに 1 行にまとめてから平均しているか（訪問の行数で割っていないか）
- 空の表でもエラーにならないことも確かめる

```sh
uv run pytest foundations/a3 -v
uv run mypy foundations/a3
```

テストが通ったら、わざとクエリを壊して、テストが落ちることを確かめる。例えば `q03` の `order_costs` の段階を消し、訪問をそのまま結合して `SUM(v.cost_yen)` にする。どのテストが、どう落ちるか。

## 手順 7: 結果から読む

`uv run python -m foundations.a3.kpi` の結果から、次の問いに答えて `notes.md` に書く。

1. 故障・修理の問い合わせのうち、修理受付に進んだのは何割か。進まなかった問い合わせは、何で解決したと考えられるか（データからは分からないなら、誰に聞くか）
2. 修理が要らなかった修理受付は何割か。本編の `hidden.md` の「約 25%」と合っているか。保証期間内のものの出張費は、2 か月でいくらか。センター全体（本編の `spec.md`）に広げると、年間でいくらになりそうか。そう見積もるときの前提は何か
3. 製造番号を聞けていないと、部品待ちの割合と訪問回数はどれだけ変わるか。本編のステージ 2 の課題（情報が足りず手配がやり直しになる）と、ステージ 4 の修理受付の補助（足りない項目を聞く）にどうつながるか
4. 2 回目の訪問は、1 回目からさらに何日かかっているか。お客様の待ち時間として、合わせて何日になるか
5. 担当者の順位で、上位と下位の差は何分か。件数（10〜20 件）を考えると、この差は信じてよいか。顧客に見せるなら、どう見せるか

## 手順 8: 自分で書く

次の 3 つのクエリを `queries/` に足し、それぞれ `test_queries.py` にテストを足す。

1. **q07 製品の種類ごとの修理不要の割合**: `products` を結合し、製品の種類（給湯器、コンロなど）ごとに、修理が要らなかった修理受付の割合を出す。どの製品の案内を手厚くすると効きそうか
2. **q08 経路ごとの製造番号の聞き取り**: 問い合わせの経路（電話・メール）ごとに、修理受付で製造番号を聞けていた割合を出す
3. **q09 週ごとの修理受付の件数と前週比**: 週ごとの修理受付の件数と、前の週からの増減を `LAG` で出す

テストは、粒度が変わる場所（結合・ウィンドウ関数）を狙って書く。

## 手順 9: 値をパラメータで渡す

型番を受け取って、その型番の修理受付の件数を返す関数を `kpi.py` に足す。

```python
def count_orders_for_model(con: duckdb.DuckDBPyConnection, model_number: str) -> int:
    ...
```

- 型番は `?` のパラメータで渡す
- テストで、`"GX-2410"` で件数が返ることと、`"GX-2410' OR '1'='1"` で 0 件になることを確かめる
- 比べるために、わざと f 文字列で埋め込む版も作り、同じ値で何が起きるかを確かめる（確かめたら消す）。何が起きたかを `notes.md` に書く

## 終わったら

- [ ] 5 つの表の粒度と関係を書いた
- [ ] NULL の比較と、行が増える事故を自分で踏み、合計が近かった理由を件数で説明できる
- [ ] q03 と q04 を、読む前に自分で書いてみた
- [ ] `uv run pytest foundations/a3` と `uv run mypy foundations/a3` が通る。わざと壊すと落ちることを確かめた
- [ ] 結果から読めることを 5 つの問いに答えて書いた
- [ ] q07〜q09 と、そのテストを足した
- [ ] パラメータで渡す版と埋め込む版の違いを、自分で確かめた

次: [A-4 理論: データの品質と再現性](../04-quality/theory.md)
