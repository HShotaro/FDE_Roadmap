# A-1 実践: 問い合わせ記録を読んで集計する

[理論](theory.md) を読み、確認問題に答えてから始める。

ミナトホームの CRM から書き出した問い合わせ記録（CSV）を読み、種類ごとの件数・平均処理時間・型番が分からない割合を出す小さなツールを、テスト付きで作る。
不備のある行が混ざったデータを、止まらずに読み切るのがこの章の中心。API は使わないので費用はかからない。

この章の成果物（`practice/foundations/a1/`）:

| ファイル | 中身 |
|---|---|
| `sample.csv` | 問い合わせ記録のサンプル（不備のある行を含む） |
| `records.py` | 問い合わせ記録の型と、CSV からの読み込み |
| `report.py` | 集計 |
| `cli.py` | コマンドラインから使う入口 |
| `tests/` | テスト（読み込み・集計・落とし穴） |
| `notes.md` | Swift と比べて気づいたこと |

## 手順 1: 準備

本編のステージ 1 の実践で、`practice/` に uv のプロジェクトを作っていれば、そのまま使う。まだなら、ステージ 1 の実践の手順 3 の前半（`uv init practice` まで）を先にやる。

テストと型の検査の道具を、開発用の依存として足す。

```sh
cd practice
uv add --dev pytest mypy
mkdir -p foundations/a1/tests
touch foundations/__init__.py foundations/a1/__init__.py foundations/a1/tests/__init__.py
```

`__init__.py` を置くと、そのディレクトリがパッケージになる（理論 §2）。テストのディレクトリにも置くと、pytest が `practice/` を起点に `foundations.a1...` を読み込めるようになる。

## 手順 2: サンプルのデータ

`practice/foundations/a1/sample.csv`:

```csv
id,received_on,channel,category,model_number,handling_minutes
Q001,2026-12-01,電話,故障・修理,GX-2410,16.5
Q002,2026-12-01,メール,使い方,,6.0
Q003,2026-12-01,電話,故障・修理,,18.0
Q004,2026/12/02,電話,使い方,BD-3100,5.5
Q005,2026-12-02,電話,修理,GX-2020,14.0
Q006,2026-12-02,電話,部品・消耗品,RH-9010,4.0
Q007,2026-12-02,メール,故障・修理, GX-1610 ,-3
Q008,2026-12-03,電話,その他,,7.5
Q009,2026-12-03,電話,故障・修理,EH-4600,15.0
Q010,2026-12-03,電話,使い方,IH-3050,約5
```

書き写したら、不備のある行を自分で探しておく。何行目に、どんな不備があるか。手順 4 のテストで答え合わせをする。

## 手順 3: 型と読み込み

`practice/foundations/a1/records.py`:

```python
"""問い合わせ記録の型と、CSV からの読み込み。"""

import csv
from dataclasses import dataclass
from datetime import date
from enum import Enum
from pathlib import Path


class Category(Enum):
    """Swift の `enum Category: String` に当たる。値（rawValue）から作れる。"""

    USAGE = "使い方"
    REPAIR = "故障・修理"
    PARTS = "部品・消耗品"
    OTHER = "その他"


class Channel(Enum):
    PHONE = "電話"
    MAIL = "メール"


@dataclass(frozen=True)
class Inquiry:
    """Swift の struct（不変の値）に当たる。frozen=True で、作ったあとに書き換えられない。"""

    id: str
    received_on: date
    channel: Channel
    category: Category
    model_number: str | None  # Swift の String?
    handling_minutes: float


class ParseError(Exception):
    """1 行を読めなかった。何行目の、何が悪いかを持つ。"""

    def __init__(self, line_no: int, reason: str) -> None:
        super().__init__(f"{line_no} 行目: {reason}")
        self.line_no = line_no
        self.reason = reason


def parse_row(line_no: int, row: dict[str, str]) -> Inquiry:
    """CSV の 1 行を Inquiry にする。読めなければ ParseError を投げる（Swift の throws）。"""
    try:
        received_on = date.fromisoformat(row["received_on"].strip())
    except ValueError:
        raise ParseError(line_no, f"日付が読めない: {row['received_on']!r}") from None
    try:
        channel = Channel(row["channel"].strip())
    except ValueError:
        raise ParseError(line_no, f"経路が分からない: {row['channel']!r}") from None
    try:
        category = Category(row["category"].strip())
    except ValueError:
        raise ParseError(line_no, f"種類が分からない: {row['category']!r}") from None
    try:
        minutes = float(row["handling_minutes"])
    except ValueError:
        raise ParseError(line_no, f"処理時間が数でない: {row['handling_minutes']!r}") from None
    if minutes < 0:
        raise ParseError(line_no, f"処理時間が負: {minutes}")

    return Inquiry(
        id=row["id"].strip(),
        received_on=received_on,
        channel=channel,
        category=category,
        model_number=row["model_number"].strip() or None,  # 空文字は「無い」として扱う
        handling_minutes=minutes,
    )


def load(path: Path) -> tuple[list[Inquiry], list[ParseError]]:
    """読めた行と、読めなかった行の理由を両方返す。1 行の不備で全体を止めない。"""
    inquiries: list[Inquiry] = []
    errors: list[ParseError] = []
    with path.open(encoding="utf-8", newline="") as f:
        for line_no, row in enumerate(csv.DictReader(f), start=2):  # 1 行目は見出し
            try:
                inquiries.append(parse_row(line_no, row))
            except ParseError as e:
                errors.append(e)
    return inquiries, errors
```

Swift と比べたポイント:

- `Category` と `Channel` は、Swift の `enum X: String`。`Category("使い方")` で値から作り、無い値なら `ValueError` になる（Swift のように nil にはならない）
- `Inquiry` は `@dataclass(frozen=True)`。初期化と比較が自動で作られ、作ったあとは書き換えられない
- `model_number: str | None` が Swift の `String?`。CSV の空欄は空文字で来るので、`or None` で「無い」にそろえる
- `parse_row` は、Swift なら `throws` の付いた関数。Python では投げうることが型に書かれないので、docstring に書く
- `raise ParseError(...) from None` で、元の `ValueError` を隠し、「何行目の何が悪いか」だけを伝える
- `load` は、読めた行と読めなかった行の両方を返す。Swift なら `(inquiries: [Inquiry], errors: [ParseError])` のタプル

## 手順 4: 読み込みのテスト

`practice/foundations/a1/tests/test_records.py`:

```python
from datetime import date
from pathlib import Path

import pytest

from foundations.a1.records import Category, Channel, ParseError, load, parse_row

VALID = {
    "id": "Q001",
    "received_on": "2026-12-01",
    "channel": "電話",
    "category": "故障・修理",
    "model_number": "GX-2410",
    "handling_minutes": "16.5",
}


def test_parse_row_reads_a_valid_row() -> None:
    inquiry = parse_row(2, VALID)
    assert inquiry.received_on == date(2026, 12, 1)
    assert inquiry.channel is Channel.PHONE
    assert inquiry.category is Category.REPAIR
    assert inquiry.handling_minutes == 16.5


def test_empty_model_number_becomes_none() -> None:
    assert parse_row(2, {**VALID, "model_number": "  "}).model_number is None


@pytest.mark.parametrize(
    ("field", "value", "reason"),
    [
        ("received_on", "2026/12/02", "日付"),
        ("channel", "FAX", "経路"),
        ("category", "修理", "種類"),
        ("handling_minutes", "約5", "数でない"),
        ("handling_minutes", "-3", "負"),
    ],
)
def test_parse_row_rejects_bad_values(field: str, value: str, reason: str) -> None:
    with pytest.raises(ParseError) as caught:
        parse_row(7, {**VALID, field: value})
    assert caught.value.line_no == 7
    assert reason in caught.value.reason


def test_load_keeps_going_after_bad_rows() -> None:
    inquiries, errors = load(Path(__file__).parents[1] / "sample.csv")
    assert len(inquiries) == 6
    assert sorted(e.line_no for e in errors) == [5, 6, 8, 11]
```

ポイント:

- `{**VALID, field: value}` は、辞書をコピーして 1 項目だけ変える書き方。Swift の struct をコピーして 1 つだけ変えるのに近い
- `@pytest.mark.parametrize` で、1 つのテストを 5 通りの不備で回す
- 最後のテストの `[5, 6, 8, 11]` が、手順 2 で探した不備の行番号と合っているか確かめる

```sh
uv run pytest foundations/a1 -v
```

## 手順 5: 集計とそのテスト

`practice/foundations/a1/report.py`:

```python
"""問い合わせ記録の集計。"""

from collections import Counter, defaultdict
from statistics import mean

from .records import Category, Inquiry


def count_by_category(inquiries: list[Inquiry]) -> Counter[Category]:
    """種類ごとの件数。Counter は「数える dict」。"""
    return Counter(i.category for i in inquiries)


def average_minutes_by_category(inquiries: list[Inquiry]) -> dict[Category, float]:
    """種類ごとの平均処理時間（分）。"""
    groups: defaultdict[Category, list[float]] = defaultdict(list)
    for i in inquiries:
        groups[i.category].append(i.handling_minutes)
    return {category: mean(values) for category, values in groups.items()}


def missing_model_rate(inquiries: list[Inquiry], category: Category = Category.REPAIR) -> float:
    """指定した種類のうち、型番が分からない問い合わせの割合。対象が 0 件なら 0。"""
    target = [i for i in inquiries if i.category is category]
    if not target:
        return 0.0
    return sum(i.model_number is None for i in target) / len(target)


def total_hours(inquiries: list[Inquiry]) -> float:
    return sum(i.handling_minutes for i in inquiries) / 60
```

ポイント:

- `Counter(i.category for i in inquiries)` は、括弧の中で内包表記（ジェネレータ式）を使い、数えた結果を辞書として受け取る
- `defaultdict(list)` は、無いキーを読むと空の list を作ってくれる辞書。Swift の `Dictionary(grouping:by:)` の代わりに使う
- `sum(i.model_number is None for i in target)` は、`True` を 1、`False` を 0 として足している
- 対象が 0 件のときに 0 で割らないよう、先に確かめる

`practice/foundations/a1/tests/test_report.py`:

```python
from datetime import date

import pytest

from foundations.a1.records import Category, Channel, Inquiry
from foundations.a1.report import average_minutes_by_category, count_by_category, missing_model_rate, total_hours


def make(category: Category, minutes: float, model_number: str | None = "GX-2410") -> Inquiry:
    return Inquiry("Q", date(2026, 12, 1), Channel.PHONE, category, model_number, minutes)


@pytest.fixture
def inquiries() -> list[Inquiry]:
    """テストごとに新しく作られる（XCTest の setUp に当たる）。"""
    return [
        make(Category.REPAIR, 15.0),
        make(Category.REPAIR, 17.0, model_number=None),
        make(Category.USAGE, 6.0),
    ]


def test_count_by_category(inquiries: list[Inquiry]) -> None:
    assert count_by_category(inquiries) == {Category.REPAIR: 2, Category.USAGE: 1}


def test_average_minutes_by_category(inquiries: list[Inquiry]) -> None:
    assert average_minutes_by_category(inquiries)[Category.REPAIR] == 16.0


def test_missing_model_rate(inquiries: list[Inquiry]) -> None:
    assert missing_model_rate(inquiries) == 0.5


def test_missing_model_rate_is_zero_when_no_target() -> None:
    assert missing_model_rate([make(Category.USAGE, 5.0)]) == 0.0


def test_total_hours(inquiries: list[Inquiry]) -> None:
    assert total_hours(inquiries) == pytest.approx(38 / 60)
```

ポイント:

- `@pytest.fixture` の関数名（`inquiries`）を、テストの引数の名前にすると、テストごとに新しく作られて渡される
- 小数の合計の比較は `pytest.approx` を使う

```sh
uv run pytest foundations/a1 -v
```

## 手順 6: コマンドラインの入口

`practice/foundations/a1/cli.py`:

```python
"""問い合わせ記録の CSV を読み、集計を表示する。

    uv run python -m foundations.a1.cli foundations/a1/sample.csv
"""

import argparse
import logging
from pathlib import Path

from .records import load
from .report import average_minutes_by_category, count_by_category, missing_model_rate, total_hours

log = logging.getLogger(__name__)


def main() -> None:
    parser = argparse.ArgumentParser(description="問い合わせ記録の集計")
    parser.add_argument("path", type=Path, help="問い合わせ記録の CSV")
    parser.add_argument("-v", "--verbose", action="store_true", help="読めなかった行を表示する")
    args = parser.parse_args()
    logging.basicConfig(level=logging.INFO if args.verbose else logging.WARNING, format="%(levelname)s %(message)s")

    inquiries, errors = load(args.path)
    if errors:
        log.warning("%d 行を読めなかった", len(errors))
        for error in errors:
            log.info("  %s", error)

    counts = count_by_category(inquiries)
    averages = average_minutes_by_category(inquiries)
    print(f"読めた件数: {len(inquiries)} / 合計処理時間: {total_hours(inquiries):.1f} 時間")
    for category, count in counts.most_common():
        print(f"  {category.value:8s} {count:3d} 件  平均 {averages[category]:.1f} 分")
    print(f"故障・修理で型番が分からない割合: {missing_model_rate(inquiries):.0%}")


if __name__ == "__main__":
    main()
```

ポイント:

- 結果は `print` で、経過や警告は `logging` で出す（理論 §6）。`-v` を付けると、読めなかった行の理由が出る
- `parser.add_argument("path", type=Path)` で、引数を受け取ると同時に `Path` に変換する

```sh
uv run python -m foundations.a1.cli foundations/a1/sample.csv
uv run python -m foundations.a1.cli foundations/a1/sample.csv -v
```

読めた件数が 6、読めなかった行が 4 になることを確かめる。

## 手順 7: 落とし穴を踏む

`practice/foundations/a1/tests/test_pitfalls.py`:

```python
"""Swift の感覚で書くとはまる、Python の落とし穴を、テストで確かめる。"""

import copy


def add_tag_bad(tag: str, tags: list[str] = []) -> list[str]:  # noqa: B006（わざと悪い例）
    tags.append(tag)
    return tags


def add_tag_good(tag: str, tags: list[str] | None = None) -> list[str]:
    tags = [] if tags is None else tags
    tags.append(tag)
    return tags


def test_mutable_default_argument_is_shared() -> None:
    # 既定値の [] は、関数を定義したときに 1 回だけ作られ、呼び出しをまたいで使い回される
    assert add_tag_bad("a") == ["a"]
    assert add_tag_bad("b") == ["a", "b"]  # 前の呼び出しの "a" が残っている
    assert add_tag_good("a") == ["a"]
    assert add_tag_good("b") == ["b"]


def test_list_is_a_reference_not_a_value() -> None:
    # Swift の Array は値型だが、Python の list は参照。代入してもコピーされない
    original = [1, 2]
    alias = original
    alias.append(3)
    assert original == [1, 2, 3]
    nested = [[1], [2]]
    shallow = copy.copy(nested)
    shallow[0].append(9)  # 浅いコピーは、中の list を共有する
    assert nested == [[1, 9], [2]]
    deep = copy.deepcopy(nested)
    deep[0].append(8)
    assert nested == [[1, 9], [2]]


def test_closures_capture_variables_late() -> None:
    # ループ変数は最後の値で読まれる。値を固定するには既定引数で受け取る
    late = [lambda: i for i in range(3)]
    assert [f() for f in late] == [2, 2, 2]
    fixed = [lambda i=i: i for i in range(3)]
    assert [f() for f in fixed] == [0, 1, 2]


def test_truthiness_treats_empty_and_zero_as_false() -> None:
    # Swift と違い、if に Bool 以外を書ける。0 や空文字も「偽」になるので、None かどうかは is None で見る
    minutes = 0.0
    assert not minutes  # 0 分は「偽」
    assert minutes is not None  # でも値はある


def test_integer_division_and_float_comparison() -> None:
    assert 7 / 2 == 3.5  # / は常に小数
    assert 7 // 2 == 3  # 切り捨ての割り算は //
    assert 0.1 + 0.2 != 0.3  # 小数の比較は誤差に注意（テストでは pytest.approx を使う）
```

**実行する前に**、各 `assert` が通るかを予想して、`notes.md` に書く。Swift の感覚なら、どう動くと思うか。

```sh
uv run pytest foundations/a1/tests/test_pitfalls.py -v
```

全部通るはず。予想が外れたものについて、理論 §8 のどの落とし穴かと、Swift ではなぜ起きないかを `notes.md` に書く。

## 手順 8: 型の検査

```sh
uv run mypy foundations/a1
```

`Success: no issues found` になることを確かめる。そのあと、わざと型を間違えてみる。

1. `test_report.py` の fixture の 1 件目を `make(Category.REPAIR, 15.0, model_number=2410)` にする（型番に文字列ではなく数を渡す）
2. `report.py` の `missing_model_rate` で、対象が 0 件のときの `return 0.0` を `return None` にする

それぞれ `uv run pytest` と `uv run mypy` を実行し、どちらが間違いを見つけたかを `notes.md` に書く。
1 はテストが通ってしまい、mypy だけが見つける。2 は両方が見つける。確かめたら元に戻す。
型ヒントは実行時には効かず、型の検査ツールで初めて意味を持つ（理論 §4）ことを、手で確かめるための手順。

## 手順 9: 自分で足す

ここまでのコードに、次の 3 つを自分で足す。それぞれ、先にテストを書いてから実装する。

1. **期間で絞る**: `cli.py` に `--since 2026-12-02` を足し、その日以降の問い合わせだけを集計する。日付の形が不正なら、分かりやすいエラーで止める
2. **経路ごとの集計**: 電話とメールそれぞれの、件数と平均処理時間を出す
3. **読めなかった行を書き出す**: `--errors errors.csv` を指定したら、読めなかった行の行番号と理由を CSV に書き出す（データの持ち主に、直してほしい行を渡すため）

全部終わったら、テストと型の検査を通す。

```sh
uv run pytest foundations/a1
uv run mypy foundations/a1
```

## 手順 10: ふりかえり

`practice/foundations/a1/notes.md` に、次を書く。

- 同じツールを Swift で書いたら、どこが楽で、どこが大変か
- Python で一番戸惑ったこと
- 次の章（pandas）で、このツールのどこが楽になりそうか（予想でよい）

## 終わったら

- [ ] `uv run pytest foundations/a1` がすべて通る
- [ ] `uv run mypy foundations/a1` で指摘が無い
- [ ] サンプルの不備の 4 行を、テストより先に自分で見つけられた
- [ ] 落とし穴のテストの結果を予想し、外れたものの理由を書いた
- [ ] 型を間違えたとき、pytest と mypy がそれぞれどう振る舞うかを確かめた
- [ ] 自分で足した 3 つの機能に、テストがある

次: [A-2 理論: 表のデータを扱う（pandas）](../02-pandas/theory.md)
