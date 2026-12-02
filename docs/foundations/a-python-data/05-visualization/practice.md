# A-5 実践: センター長向けの週次レポートを作る

[理論](theory.md) を読み、確認問題に答えてから始める。

A-3 の問い合わせ・修理受付・出張のデータから、CS センター長が毎週月曜の朝に読む週次レポートを、スクリプトで作る。
あわせて、わざと悪く作ったグラフを 3 つ直す。API は使わないので費用はかからない。

この章の成果物（`practice/foundations/a5/`）:

| ファイル | 中身 |
|---|---|
| `report-plan.md` | 読み手・決めること・見せる中身の計画 |
| `style.py` | 色・文字・フォントの共通設定 |
| `metrics.py` | 週次の数字（SQL） |
| `charts.py` | 3 枚のグラフ |
| `report.py` | レポートを組み立てる |
| `bad_charts.py` | わざと悪いグラフ |
| `fixed_charts.py` | 悪いグラフを直したもの（自分で書く） |
| `tests/test_metrics.py` | テスト |
| `data/report/` | 出来上がったレポートと画像（リポジトリに入れない） |
| `notes.md` | 見て直したこと、悪いグラフの何が悪かったか |

## 手順 1: 準備

A-3 を終えていること（`foundations/a3/kpi.py` とデータを使う）。

```sh
cd practice
uv add matplotlib
mkdir -p foundations/a5/tests
touch foundations/a5/__init__.py foundations/a5/tests/__init__.py
uv run python -m foundations.a3.make_data     # A-3 のデータが無ければ
```

`.gitignore` に足す。

```gitignore
practice/foundations/a5/data/
```

## 手順 2: 計画を書く

コードを書く前に、`practice/foundations/a5/report-plan.md` に計画を書く（理論 §1）。

```markdown
# 週次レポートの計画

- 読み手:
- 読み手が決めること:
- 読む場面と時間:

## 毎週知りたいこと（3 つまで）
| # | 知りたいこと | なぜ（決めることとのつながり） | 指標 | 形（理論 §2） |
|---|---|---|---|---|

## 見せないもの
（知りたいことから外したものと、その理由）
```

本編のステージ 2〜3 で見つけた課題（修理受付の情報不足、修理の要らない出張）と、センター長の立場（`docs/case/hidden.md`）を思い出して書く。
このあと写すコードの 3 枚の図と、自分の計画を比べる。違っていたら、どちらが良いかを `notes.md` に書く。

## 手順 3: 色と文字の設定

`practice/foundations/a5/style.py`:

```python
"""グラフの見た目の共通設定。色と文字の決まりはここだけに置く。"""

import warnings

import matplotlib

matplotlib.use("Agg")  # 画面を開かず、ファイルに書き出す

import matplotlib.pyplot as plt  # noqa: E402
from matplotlib import font_manager  # noqa: E402

# 日本語のフォントの候補（macOS・Windows・Linux の順）。どれも無ければ、日本語が □ になる
JAPANESE_FONTS = ["Hiragino Sans", "Hiragino Kaku Gothic ProN", "BIZ UDGothic", "Yu Gothic", "Meiryo", "Noto Sans CJK JP", "Noto Sans JP", "IPAexGothic"]

# 色は役割で決める。系列の区別（チームなど）は決まった順番で使い、灰色は比べる対象（前週・基準線）に使う
SERIES = ["#257de0", "#f47230", "#00b894", "#f2a600"]  # 1: 青、2: 橙、3: 青緑、4: 黄
REFERENCE = "#9c9c9c"
TEXT = "#191919"
TEXT_SECONDARY = "#666666"
GRID = "#e5e5e5"


def japanese_font() -> str | None:
    available = {f.name for f in font_manager.fontManager.ttflist}
    return next((name for name in JAPANESE_FONTS if name in available), None)


def apply() -> None:
    font = japanese_font()
    if font is None:
        warnings.warn("日本語のフォントが見つからない。グラフの日本語が □ になる。JAPANESE_FONTS に、手元にあるフォントを足す", stacklevel=2)
    else:
        plt.rcParams["font.family"] = font
    plt.rcParams.update({
        "figure.figsize": (8, 4.2),
        "figure.dpi": 150,
        "axes.edgecolor": GRID,
        "axes.labelcolor": TEXT_SECONDARY,
        "axes.titlesize": 13,
        "axes.titleweight": "bold",
        "axes.titlelocation": "left",
        "axes.titlecolor": TEXT,
        "axes.spines.top": False,
        "axes.spines.right": False,
        "axes.grid": True,
        "axes.grid.axis": "y",
        "grid.color": GRID,
        "grid.linewidth": 0.8,
        "xtick.color": TEXT_SECONDARY,
        "ytick.color": TEXT_SECONDARY,
        "lines.linewidth": 2,
        "legend.frameon": False,
    })
```

作りのポイント:

- `matplotlib.use("Agg")` で、画面を開かずにファイルに書き出す。スクリプトで自動に作るため
- 日本語のフォントを、候補の中から手元にあるもので選ぶ。無ければ警告を出す（理論 §7）
- 色は役割で決める（理論 §3）。系列の区別に使う色を決まった順番で並べ、比べる対象（基準の線、比べる相手）には灰色を使う。ここで使う色の並びは、色覚の多様性を考えても隣どうしが区別しやすいことを、色の差の計算で確かめたもの
- ただし、橙・青緑・黄は白い背景とのコントラストが低い。そのため、色だけに頼らず、線の端の名前・棒の数字・数字の表を必ず添える（理論 §3「色だけに頼らない」）
- 枠線や目盛りは薄くし、データより目立たないようにする

フォントが見つかるかを確かめる。

```sh
uv run python -c "from foundations.a5.style import japanese_font; print(japanese_font())"
```

`None` と出たら、手元の日本語フォントの名前を調べて `JAPANESE_FONTS` に足す。

```sh
uv run python -c "from matplotlib import font_manager; print(sorted({f.name for f in font_manager.fontManager.ttflist}))"
```

## 手順 4: 週次の数字

`practice/foundations/a5/metrics.py`:

```python
"""週次レポートに使う数字を、A-3 の表から SQL で出す。週は月曜始まり。"""

import duckdb
import pandas as pd

WEEKLY_INQUIRIES = """
SELECT DATE_TRUNC('week', received_at) AS week, category, COUNT(*) AS inquiries
FROM inquiries
GROUP BY 1, 2
ORDER BY 1, 2
"""

WEEKLY_REPAIR = """
WITH last_visits AS (
    SELECT order_id, result
    FROM (
        SELECT order_id, result,
               ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY visited_on DESC, visit_id DESC) AS rn
        FROM visits
    ) AS numbered
    WHERE rn = 1
),
parts_wait AS (
    SELECT order_id, MAX(CASE WHEN result = '部品待ち' THEN 1 ELSE 0 END) AS had_parts_wait
    FROM visits
    GROUP BY order_id
)
SELECT
    DATE_TRUNC('week', o.ordered_at) AS week,
    COUNT(*) AS orders,
    COUNT(o.serial_number) AS with_serial,
    COUNT(lv.order_id) AS finished,
    COUNT(CASE WHEN lv.result = '修理不要' THEN 1 END) AS not_needed,
    COUNT(CASE WHEN o.serial_number IS NULL AND pw.had_parts_wait = 1 THEN 1 END) AS parts_wait_without_serial,
    COUNT(CASE WHEN o.serial_number IS NULL AND pw.order_id IS NOT NULL THEN 1 END) AS visited_without_serial,
    COUNT(CASE WHEN o.serial_number IS NOT NULL AND pw.had_parts_wait = 1 THEN 1 END) AS parts_wait_with_serial,
    COUNT(CASE WHEN o.serial_number IS NOT NULL AND pw.order_id IS NOT NULL THEN 1 END) AS visited_with_serial
FROM repair_orders AS o
LEFT JOIN last_visits AS lv ON lv.order_id = o.order_id
LEFT JOIN parts_wait AS pw ON pw.order_id = o.order_id
WHERE o.status = '手配済み'
GROUP BY 1
ORDER BY 1
"""


def weekly_inquiries(con: duckdb.DuckDBPyConnection) -> pd.DataFrame:
    """週 × 種類の件数を、週を行・種類を列にした表で返す。"""
    long = con.execute(WEEKLY_INQUIRIES).df()
    return long.pivot(index="week", columns="category", values="inquiries").fillna(0).astype(int)


def weekly_repair(con: duckdb.DuckDBPyConnection) -> pd.DataFrame:
    df = con.execute(WEEKLY_REPAIR).df().set_index("week")
    df["serial_rate"] = df["with_serial"] / df["orders"]
    df["not_needed_rate"] = df["not_needed"] / df["finished"]
    return df


def complete_weeks(weekly: pd.DataFrame, first_day: pd.Timestamp, last_day: pd.Timestamp) -> pd.DataFrame:
    """最初と最後の週が途中までしか無ければ除く。途中の週は、件数が少なく見えて比べられないため。"""
    if first_day.normalize() > weekly.index.min():  # 最初の週が月曜より後から始まっている
        weekly = weekly.iloc[1:]
    if last_day.normalize() < weekly.index.max() + pd.Timedelta(days=4):  # 最後の週が金曜まで無い
        weekly = weekly.iloc[:-1]
    return weekly


def summary(inquiries: pd.DataFrame, repair: pd.DataFrame, week: pd.Timestamp) -> pd.DataFrame:
    """今週・前週・直前 4 週の平均を並べた表。"""
    total = inquiries.sum(axis=1)
    rows = {
        "問い合わせ（件）": total,
        "故障・修理の問い合わせ（件）": inquiries["故障・修理"],
        "修理受付（件）": repair["orders"],
        "修理受付で製造番号を聞けた割合": repair["serial_rate"],
        "修理が要らなかった割合": repair["not_needed_rate"],
    }
    previous = week - pd.Timedelta(weeks=1)
    window = [week - pd.Timedelta(weeks=k) for k in range(1, 5)]
    table = pd.DataFrame(
        {
            "今週": {name: s.get(week) for name, s in rows.items()},
            "前週": {name: s.get(previous) for name, s in rows.items()},
            "直前 4 週の平均": {name: s.reindex(window).mean() for name, s in rows.items()},
        }
    )
    return table
```

作りのポイント:

- 数字は SQL で週ごとに集計する（A-3）。修理不要の割合は「最後の訪問の結果」、部品待ちは「一度でも部品待ちがあったか」で数える
- `complete_weeks` で、最初と最後の週が途中までしか無ければ除く。A-3 のデータは 10 月 1 日（木）に始まり 11 月 30 日（月）に終わるので、両端の週は途中まで（理論 §5）
- `summary` で、今週・前週・直前 4 週の平均を並べる。比べる基準を必ず添える（理論 §5）

## 手順 5: グラフ

`practice/foundations/a5/charts.py`:

```python
"""週次レポートのグラフ。題名には「何が言えるか」を書き、副題に「何を描いたか」を書く。"""

import matplotlib.dates as mdates
import matplotlib.pyplot as plt
import pandas as pd
from matplotlib.figure import Figure

from .style import REFERENCE, SERIES, TEXT, TEXT_SECONDARY

CATEGORY_ORDER = ["故障・修理", "使い方", "その他", "部品・消耗品"]  # 色の順番を、週や件数で入れ替えない


def _subtitle(ax: plt.Axes, text: str) -> None:
    ax.text(0, 1.02, text, transform=ax.transAxes, color=TEXT_SECONDARY, fontsize=9, va="bottom")


def _weekly_axis(ax: plt.Axes, weeks: pd.Index) -> None:
    """目盛りを、データのある週の月曜日に合わせる。"""
    ax.set_xticks(list(weeks))
    ax.xaxis.set_major_formatter(mdates.DateFormatter("%m/%d"))


def inquiries_by_category(weekly: pd.DataFrame, week: pd.Timestamp) -> Figure:
    """種類ごとの週の件数の推移（折れ線）。系列は 4 つまでなので、線の端に名前も書く。"""
    data = weekly.loc[:week]
    change = int(data["故障・修理"].iloc[-1] - data["故障・修理"].iloc[-2])
    fig, ax = plt.subplots()
    for color, category in zip(SERIES, CATEGORY_ORDER, strict=True):
        ax.plot(data.index, data[category], color=color, label=category, marker="o", markersize=4)
        ax.annotate(category, (data.index[-1], data[category].iloc[-1]), xytext=(6, 0), textcoords="offset points", va="center", fontsize=9, color=TEXT_SECONDARY)
    ax.set_title(f"故障・修理の問い合わせは、前週から {change:+d} 件", pad=22)
    _subtitle(ax, "種類ごとの、週の問い合わせ件数（週は月曜始まり）")
    ax.set_ylim(bottom=0)
    ax.set_ylabel("件")
    ax.legend(loc="upper center", bbox_to_anchor=(0.5, -0.1), ncols=4, fontsize=9)  # 線に重ならないよう、グラフの下に置く
    ax.margins(x=0.12)
    _weekly_axis(ax, data.index)
    fig.tight_layout()
    return fig


def not_needed_rate(repair: pd.DataFrame, week: pd.Timestamp) -> Figure:
    """修理が要らなかった割合の推移。週の件数が少なく揺れるので、全期間の平均を灰色の基準線で示す。"""
    data = repair.loc[:week]
    overall = data["not_needed"].sum() / data["finished"].sum()
    latest = data.iloc[-1]
    fig, ax = plt.subplots()
    ax.axhline(overall, color=REFERENCE, linestyle="--", linewidth=1)
    ax.annotate(f"期間の平均 {overall:.0%}", (data.index[0], overall), xytext=(0, 4), textcoords="offset points", fontsize=9, color=TEXT_SECONDARY)
    ax.plot(data.index, data["not_needed_rate"], color=SERIES[0], marker="o", markersize=4)
    for x, n in zip(data.index, data["finished"], strict=True):
        # 件数は線に重ならないよう、グラフの下端に 1 列で並べる
        ax.annotate(f"{n} 件", (x, 0), xytext=(0, 4), textcoords="offset points", ha="center", fontsize=8, color=TEXT_SECONDARY)
    ax.set_title(f"今週は修理受付 {int(latest['finished'])} 件のうち {int(latest['not_needed'])} 件（{latest['not_needed_rate']:.0%}）が修理不要", pad=22)
    _subtitle(ax, "訪問を終えた修理受付のうち、修理が要らなかった割合（下端の数は、その週の件数）")
    ax.set_ylim(0, max(0.5, float(data["not_needed_rate"].max()) + 0.05))
    ax.yaxis.set_major_formatter(lambda v, _: f"{v:.0%}")
    _weekly_axis(ax, data.index)
    fig.tight_layout()
    return fig


def parts_wait_by_serial(repair: pd.DataFrame, week: pd.Timestamp) -> Figure:
    """製造番号の有無で、部品待ちになった割合を比べる（横棒）。値は 2 つだけなので、両方に数を書く。"""
    data = repair.loc[:week]
    without = data["parts_wait_without_serial"].sum() / data["visited_without_serial"].sum()
    with_serial = data["parts_wait_with_serial"].sum() / data["visited_with_serial"].sum()
    labels = ["製造番号あり", "製造番号なし"]
    values = [with_serial, without]
    fig, ax = plt.subplots(figsize=(8, 2.6))
    bars = ax.barh(labels, values, color=[REFERENCE, SERIES[1]], height=0.55)
    ax.bar_label(bars, labels=[f"{v:.0%}" for v in values], padding=4, fontsize=10, color=TEXT)
    ratio = without / with_serial if with_serial else float("nan")
    ax.set_title(f"製造番号が無いと、部品待ちが約 {ratio:.0f} 倍起きている", pad=22)
    _subtitle(ax, "修理受付のうち、部品待ちで再訪問になった割合（期間の合計）")
    ax.set_xlim(0, max(values) * 1.25)
    ax.xaxis.set_major_formatter(lambda v, _: f"{v:.0%}")
    ax.grid(axis="y", visible=False)
    ax.grid(axis="x", visible=True)
    fig.tight_layout()
    return fig
```

作りのポイント（理論との対応）:

- 3 枚とも、**題名に結論、副題に何を描いたか** を書く。題名はデータから組み立てる（理論 §4）
- 図 1（折れ線）: 時間による変化。種類の色の順番を `CATEGORY_ORDER` で固定する。系列が 4 つなので、凡例に加えて線の端に名前を書く（理論 §3）。凡例は線に重ならないよう、グラフの下に置く
- 図 2（折れ線）: 週の件数が少なく割合が揺れるので、期間の平均を灰色の基準線で示し、週ごとの件数を下端に並べる（理論 §5）
- 図 3（横棒）: 量の比較。値が 2 つだけなので、両方の棒に数を書く。比べる相手（製造番号あり）を灰色、伝えたい方を色にする（理論 §3「強調は 1 つだけ」）
- 目盛りは、データのある週の月曜日に合わせる

## 手順 6: レポートを組み立てる

`practice/foundations/a5/report.py`:

```python
"""センター長向けの週次レポートを作る。数字・グラフ・文章をまとめて Markdown に書き出す。

    uv run python -m foundations.a5.report              # データのある最後の完全な週
    uv run python -m foundations.a5.report 2026-11-16   # 週の月曜日を指定する
"""

import sys
from pathlib import Path

import pandas as pd

from ..a3.kpi import connect
from . import charts, style
from .metrics import complete_weeks, summary, weekly_inquiries, weekly_repair

OUT_DIR = Path(__file__).resolve().parent / "data" / "report"


def format_value(name: str, value: float | None) -> str:
    if value is None or pd.isna(value):
        return "-"
    return f"{value:.0%}" if "割合" in name else f"{value:.0f}"


def build(week: pd.Timestamp | None = None, out_dir: Path = OUT_DIR) -> Path:
    style.apply()
    con = connect()
    first_day, last_day = (pd.Timestamp(v) for v in con.execute("SELECT MIN(received_at), MAX(received_at) FROM inquiries").fetchall()[0])
    inquiries = complete_weeks(weekly_inquiries(con), first_day, last_day)
    repair = weekly_repair(con).reindex(inquiries.index)
    week = week if week is not None else inquiries.index.max()
    if week not in inquiries.index:
        raise SystemExit(f"{week:%Y-%m-%d} の週のデータが無い（月曜日を指定する）")

    out_dir.mkdir(parents=True, exist_ok=True)
    figures = {
        "inquiries.png": charts.inquiries_by_category(inquiries, week),
        "not_needed.png": charts.not_needed_rate(repair, week),
        "parts_wait.png": charts.parts_wait_by_serial(repair, week),
    }
    for name, fig in figures.items():
        fig.savefig(out_dir / name)

    table = summary(inquiries, repair, week)
    rows = ["| 指標 | 今週 | 前週 | 直前 4 週の平均 |", "|---|---|---|---|"]
    for metric, values in table.iterrows():
        rows.append(f"| {metric} | " + " | ".join(format_value(str(metric), values[c]) for c in table.columns) + " |")

    this = repair.loc[week].to_dict()  # 今週の行を、列の名前 → 値の辞書にする
    orders, finished, not_needed = (int(this[c]) for c in ("orders", "finished", "not_needed"))
    serial_rate = float(this["serial_rate"])
    text = [
        f"# 週次レポート: {week:%Y年%m月%d日} の週",
        "",
        "## 今週の要点",
        "",
        f"- 修理受付は {orders} 件。製造番号を聞けたのは {serial_rate:.0%}。製造番号が無いと、部品待ちによる再訪問が大きく増える（図 3）",
        f"- 訪問を終えた修理受付 {finished} 件のうち、{not_needed} 件は修理が要らなかった（図 2）",
        "- （ここに、今週センター長に伝えたいことと、お願いしたいことを 1〜2 行で書く）",
        "",
        "## 数字",
        "",
        *rows,
        "",
        "## 図 1 問い合わせの件数",
        "",
        "![種類ごとの週の問い合わせ件数](inquiries.png)",
        "",
        "## 図 2 修理が要らなかった割合",
        "",
        "![修理が要らなかった割合の推移](not_needed.png)",
        "",
        "## 図 3 製造番号と部品待ち",
        "",
        "![製造番号の有無と部品待ちの割合](parts_wait.png)",
        "",
        "## 注記",
        "",
        f"- データ: CRM の問い合わせ記録と、修理サービス会社の訪問記録（{inquiries.index.min():%Y-%m-%d} の週〜{week:%Y-%m-%d} の週）",
        "- 週は月曜始まり。データが途中からしか無い週・途中までしか無い週は含めていない",
        "- 修理受付は、受け付けた週で数える。訪問がまだ終わっていない修理受付は、修理不要の割合に含めていない",
        "- 1 週の修理受付は 20〜30 件と少ないため、週ごとの割合は大きく揺れる。傾向は数週で見る",
    ]
    report = out_dir / "weekly_report.md"
    report.write_text("\n".join(text) + "\n", encoding="utf-8")
    return report


def main() -> None:
    week = pd.Timestamp(sys.argv[1]) if len(sys.argv) > 1 else None
    path = build(week)
    print(f"{path} を書き出した")


if __name__ == "__main__":
    main()
```

作りのポイント:

- 要点・数字の表・図・注記の順に、毎週同じ形で書き出す（理論 §6）
- 要点の 3 行目は、人が書く場所として空けておく
- 週を指定しなければ、データのある最後の完全な週を使う

```sh
uv run python -m foundations.a5.report
```

`foundations/a5/data/report/weekly_report.md` を、VS Code のプレビュー（`Cmd + Shift + V`）で開く。画像も表示される。

**出来上がりを目で見る**（理論 §7）。次の点を確かめ、気になったところを `notes.md` に書く。

- 文字どうし、文字と線が重なっていないか
- 凡例・線の端の名前・注記が、どの線のことか分かるか
- 題名だけ読んで、要点が分かるか
- 縦軸は 0 から始まっているか。単位が分かるか
- 白黒で印刷しても、図 1 の 4 本の線を見分けられるか（線の端の名前で分かるか）

## 手順 7: テスト

`practice/foundations/a5/tests/test_metrics.py`:

```python
import pandas as pd
import pytest
from matplotlib.figure import Figure

from foundations.a5 import charts, style
from foundations.a5.metrics import complete_weeks, summary

WEEKS = pd.to_datetime(["2026-09-28", "2026-10-05", "2026-10-12", "2026-10-19", "2026-10-26", "2026-11-02"])


def weekly_frame(values: list[int]) -> pd.DataFrame:
    return pd.DataFrame({c: values for c in charts.CATEGORY_ORDER}, index=pd.Index(WEEKS[: len(values)], name="week"))


def repair_frame() -> pd.DataFrame:
    df = pd.DataFrame(
        {
            "orders": [20, 20, 30, 20, 25, 10],
            "with_serial": [10, 10, 12, 8, 10, 5],
            "finished": [20, 20, 30, 20, 25, 10],
            "not_needed": [5, 4, 9, 4, 5, 2],
            "parts_wait_without_serial": [3, 3, 5, 4, 4, 1],
            "visited_without_serial": [10, 10, 18, 12, 15, 5],
            "parts_wait_with_serial": [0, 1, 0, 0, 1, 0],
            "visited_with_serial": [10, 10, 12, 8, 10, 5],
        },
        index=pd.Index(WEEKS, name="week"),
    )
    df["serial_rate"] = df["with_serial"] / df["orders"]
    df["not_needed_rate"] = df["not_needed"] / df["finished"]
    return df


def test_complete_weeks_drops_partial_first_and_last_weeks() -> None:
    weekly = weekly_frame([1, 2, 3, 4, 5, 6])
    # 10/1（木）から始まり、11/2（月）で終わる: 最初と最後の週は途中まで
    result = complete_weeks(weekly, pd.Timestamp("2026-10-01 09:00"), pd.Timestamp("2026-11-02 17:00"))
    assert list(result.index) == list(WEEKS[1:5])


def test_complete_weeks_keeps_full_weeks() -> None:
    weekly = weekly_frame([1, 2])
    result = complete_weeks(weekly, pd.Timestamp("2026-09-28 09:00"), pd.Timestamp("2026-10-09 17:00"))
    assert len(result) == 2


def test_summary_compares_this_week_with_previous_and_average() -> None:
    inquiries = weekly_frame([10, 20, 30, 40, 50, 60])
    table = summary(inquiries, repair_frame(), WEEKS[5])
    row = table.loc["故障・修理の問い合わせ（件）"]
    assert row["今週"] == 60
    assert row["前週"] == 50
    assert row["直前 4 週の平均"] == pytest.approx((20 + 30 + 40 + 50) / 4)


@pytest.mark.parametrize("draw", [charts.inquiries_by_category, charts.not_needed_rate, charts.parts_wait_by_serial])
def test_charts_draw_without_error(draw) -> None:  # type: ignore[no-untyped-def]
    style.apply()
    data = weekly_frame([10, 20, 30, 40, 50, 60]) if draw is charts.inquiries_by_category else repair_frame()
    assert isinstance(draw(data, WEEKS[5]), Figure)
```

- 数字の計算（途中の週を除く、今週・前週・平均の並べ方）は、小さな表で確かめる
- グラフは、見た目のテストは難しいので、エラーなく描けることだけを確かめる。見た目は手順 6 のように目で見る

```sh
uv run pytest foundations/a5 -v
uv run mypy foundations/a5
```

## 手順 8: 悪いグラフを直す

`practice/foundations/a5/bad_charts.py`:

```python
"""わざと悪いグラフを 3 つ作る。何が悪いかを考え、直す練習に使う。

    uv run python -m foundations.a5.bad_charts
"""

import matplotlib.pyplot as plt

from ..a3.kpi import connect
from . import style
from .report import OUT_DIR


def main() -> None:
    style.apply()
    con = connect()
    out = OUT_DIR / "bad"
    out.mkdir(parents=True, exist_ok=True)

    # 1. 件数と平均対応時間を、2 つの縦軸で 1 枚に
    weekly = con.execute("""
        SELECT DATE_TRUNC('week', received_at) AS week, COUNT(*) AS repairs, AVG(minutes) AS avg_minutes
        FROM inquiries WHERE category = '故障・修理'
        GROUP BY 1 ORDER BY 1
    """).df()
    fig, ax = plt.subplots()
    ax.bar(weekly["week"], weekly["repairs"], width=5, color=style.SERIES[0])
    twin = ax.twinx()
    twin.plot(weekly["week"], weekly["avg_minutes"], color=style.SERIES[1], marker="o")
    twin.set_ylim(13.5, 16)
    ax.set_title("故障・修理の件数と平均対応時間")
    fig.savefig(out / "1_dual_axis.png")

    # 2. 担当者ごとの件数の内訳を、円グラフで
    by_operator = con.execute("SELECT operator_id, COUNT(*) AS n FROM inquiries GROUP BY 1 ORDER BY 1").df()
    fig, ax = plt.subplots(figsize=(6, 6))
    rainbow = plt.get_cmap("rainbow")
    ax.pie(by_operator["n"], labels=by_operator["operator_id"].tolist(), colors=[rainbow(i / len(by_operator)) for i in range(len(by_operator))])
    ax.set_title("担当者ごとの問い合わせ件数")
    fig.savefig(out / "2_pie.png")

    # 3. チームごとの、故障・修理の平均対応時間
    by_team = con.execute("""
        SELECT op.team, AVG(i.minutes) AS avg_minutes
        FROM inquiries AS i JOIN operators AS op ON op.operator_id = i.operator_id
        WHERE i.category = '故障・修理' GROUP BY 1 ORDER BY 1
    """).df()
    fig, ax = plt.subplots()
    ax.bar(by_team["team"], by_team["avg_minutes"], color=[style.SERIES[0], style.SERIES[1]])
    ax.set_ylim(14.8, 15.1)
    ax.set_title("チーム A は対応が遅い")
    fig.savefig(out / "3_truncated.png")

    print(f"{out} に 3 つのグラフを書き出した")


if __name__ == "__main__":
    main()
```

```sh
uv run python -m foundations.a5.bad_charts
```

`data/report/bad/` の 3 枚を開き、それぞれ **何が悪いかを、できるだけ多く** `notes.md` に書く（1 枚に 3 つ以上ある）。理論 §2〜§5 を見ながら探す。

そのうえで、`practice/foundations/a5/fixed_charts.py` に、直した版を自分で書く。

1. **件数と平均対応時間**: 2 枚に分け、横軸をそろえて上下に並べる（`plt.subplots(2, 1, sharex=True)`）。途中までしか無い週を除く
2. **担当者ごとの件数**: 並べ替えた横棒にする。この図で読み手が何を決めるのかも考え、そもそもこの図が要るかを `notes.md` に書く
3. **チームの平均対応時間**: 0.2 分の差は、件数（A 167 件、B 139 件）と担当者ごとのばらつきを考えると意味のある差か。意味が無いなら、グラフではなく「差はほとんど無い」と 1 行で書くのが正解のこともある。図にするなら、棒を 0 から始め、題名を事実に合わせる

## 手順 9: 読み手に見せる

本編のステージ 3 の `review.py` で、センター長役にレポートを読ませる。

```sh
uv run 03/review.py center foundations/a5/data/report/weekly_report.md
```

センター長役には画像は見えず、Markdown の文章（要点・表・図の説明・注記）だけが届く。
**題名と要点だけで、伝えたいことが伝わるか** を確かめる練習になる。「月曜の朝にこれを読んで、何をしますか」と聞き、返ってきた答えが、計画（手順 2）の「読み手が決めること」と合っているかを見る。

要点の 3 行目（人が書く場所）を、センター長役の反応も踏まえて自分で書く。

## 手順 10: 自分で足す

1. **別の週で出す**: `uv run python -m foundations.a5.report 2026-11-09` で別の週のレポートを出し、題名と要点がデータに合わせて変わることを確かめる。変わらない文言が、事実と合わなくなっていないかを確かめる
2. **時間帯 × 曜日のヒートマップ**: 問い合わせの件数を、時間帯（9〜17 時）× 曜日で、1 つの色の濃淡で描く（理論 §3「量」）。電話の応答率（本編）に効きそうな時間帯を、題名に書く
3. **大きく変わった指標を知らせる**: 数字の表のうち、前週から大きく変わった指標を、要点に 1 行足す。「大きく」の基準（何ポイント、何件）は自分で決め、その理由を書く。変化の理由までは書かない（人が書く）

## 終わったら

- [ ] 計画（読み手・決めること・知りたいこと 3 つ）を、コードより先に書いた
- [ ] レポートを出し、目で見て気になったところを書いた
- [ ] `uv run pytest foundations/a5` と `uv run mypy foundations/a5` が通る
- [ ] 悪いグラフ 3 枚の悪いところを、それぞれ 3 つ以上書き、直した版を作った
- [ ] センター長役に文章だけで読ませ、伝わったかを確かめ、要点の 3 行目を書いた
- [ ] 自分で足した 3 つがある

次: A トラックはここまで。[基礎トラックの一覧](../../README.md) に戻り、本編と並行して次のトラックを選ぶ
