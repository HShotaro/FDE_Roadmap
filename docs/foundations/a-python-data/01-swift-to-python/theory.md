# A-1 理論: Swift から Python へ

この章で分かるようになること:

- Python が FDE の仕事でなぜ使われるか、Swift と何が違うかを言える
- Swift の書き方を、Python の書き方に置き換えられる
- 型ヒント・データクラス・検証の役割分担を説明できる
- 例外の扱い方、よく使う標準ライブラリ、pytest の書き方が分かる
- Swift の感覚で書くとはまる落とし穴を知っている

## 1. なぜ Python か

FDE の仕事でコードを書く場面は、だいたい次の 3 つ。

| 場面 | 例 |
|---|---|
| データを読んで整える | 顧客の CSV・Excel・データベースを読み、集計する |
| LLM やクラウドを呼ぶ | Claude API、AWS の SDK |
| 小さなサーバーやツールを作る | 業務の API、バッチ処理、社内向けの CLI |

この 3 つの道具（データ処理のライブラリ、各社の SDK、Web の枠組み）が一番そろっているのが Python。顧客側のエンジニアやデータ担当も Python を読めることが多く、引き継ぎやすい。

Swift との大きな違いは 3 つ。

| | Swift | Python |
|---|---|---|
| 型 | コンパイル時に検査され、合わなければビルドできない | 実行時まで検査されない。型ヒントは書けるが、守らなくても動く |
| 実行 | ビルドしてから実行 | ファイルをそのまま実行する（インタプリタ） |
| 値と参照 | struct・Array・Dictionary は値型（コピーされる） | ほとんどすべてが参照。list も dict も代入でコピーされない |

型の検査が無いぶん、**テストと型の検査ツールで補う** のが Python の基本の作法になる（§4・§7）。

## 2. 環境

| Swift | Python（このロードマップ） | 役割 |
|---|---|---|
| Swift Package Manager | uv | 依存の管理、仮想環境、実行 |
| `Package.swift` | `pyproject.toml` | 依存と設定を書くファイル |
| `Package.resolved` | `uv.lock` | 依存の版を固定する |
| `swift run` | `uv run python ...` | 実行 |
| `swift test` | `uv run pytest` | テスト |

Python では、プロジェクトごとに **仮想環境**（`.venv/`）を作り、そこに依存を入れる。マシン全体の Python に入れると、プロジェクト同士で版がぶつかる。uv は仮想環境を自動で作り、`uv run` でその中で実行する。

```sh
uv add pydantic        # 依存を足す（pyproject.toml と uv.lock が更新される）
uv add --dev pytest    # 開発のときだけ使う依存
uv run python -m mypkg # 仮想環境の中で実行する
```

### モジュールとパッケージ

- `.py` のファイル 1 つが **モジュール**、`__init__.py` を置いたディレクトリが **パッケージ**
- `from .records import Inquiry` のように、`.` で同じパッケージの中を指す（相対 import）
- `python -m foundations.a1.cli` のように、パッケージの中のモジュールを実行する。ファイルのパスを直接渡す（`python foundations/a1/cli.py`）と、相対 import が使えない

Swift と違い、`public` や `internal` のようなアクセス制御は無い。名前の先頭に `_` を付けて「内部用」と示すのが慣習。

## 3. 文法の対応

### 変数と定数

```swift
let name = "ミナトホーム"
var count = 0
```

```python
name = "ミナトホーム"   # let と var の区別は無い
count = 0
MAX_TURNS = 20         # 定数は大文字で書く慣習（書き換えは防げない）
```

### Optional

```swift
let modelNumber: String? = nil
if let number = modelNumber { print(number) }
guard let number = modelNumber else { return }
let display = modelNumber ?? "未確認"
```

```python
model_number: str | None = None
if model_number is not None:
    print(model_number)
if model_number is None:
    return
display = model_number or "未確認"   # 空文字も「未確認」になる点に注意（§8）
```

Python に Optional という型は無く、`None` を入れられる型を `str | None` と書く。**None かどうかは `is None` で比べる**（`== None` ではない）。

### 構造体とクラス

```swift
struct Inquiry {
    let id: String
    let minutes: Double
}
```

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Inquiry:
    id: str
    minutes: float
```

`@dataclass` を付けると、初期化（`init`）・比較（`==`）・表示が自動で作られる。`frozen=True` で、作ったあとに書き換えられなくなり、Swift の `let` だけの struct に近づく。
ただし **値型ではない**。代入しても同じオブジェクトを指す（§8）。不変にしておけば、共有しても困らない。

### 列挙型

```swift
enum Category: String {
    case usage = "使い方"
    case repair = "故障・修理"
}
let c = Category(rawValue: "使い方")  // Optional
```

```python
from enum import Enum

class Category(Enum):
    USAGE = "使い方"
    REPAIR = "故障・修理"

c = Category("使い方")      # 値から作る。無い値なら ValueError（Optional ではない）
c.value                     # "使い方"（rawValue）
```

決まった文字列のどれかであればよいだけなら、`Literal["使い方", "故障・修理"]` という型ヒントでも書ける（本編ステージ 4 の構造化出力はこちら）。

### プロトコル

```swift
protocol Grader { func grade(_ output: String) -> Bool }
```

```python
from typing import Protocol

class Grader(Protocol):
    def grade(self, output: str) -> bool: ...
```

Python の `Protocol` は、明示的に「準拠します」と書かなくても、同じ形のメソッドを持っていれば準拠したとみなされる（構造的部分型）。型の検査ツールが確かめる。
実際には、プロトコルを作るより **関数を引数で渡す** 方が Python らしいことが多い（`Callable[[str], bool]`）。

### 関数とクロージャ

```swift
func average(_ values: [Double]) -> Double { values.reduce(0, +) / Double(values.count) }
let double = { (x: Int) in x * 2 }
```

```python
def average(values: list[float]) -> float:
    return sum(values) / len(values)

double = lambda x: x * 2   # 1 行の式だけ。複数行なら def で関数を作る
```

引数は、位置でも名前でも渡せる（`average(values=[1.0, 2.0])`）。`*` の後ろの引数は名前でしか渡せない（Swift の引数ラベルに近い使い方）。

### 制御構文

| Swift | Python |
|---|---|
| `for i in 0..<3` | `for i in range(3):` |
| `for (i, x) in xs.enumerated()` | `for i, x in enumerate(xs):` |
| `switch` | `match`（3.10 以降）。単純な分岐は `if` / `elif` で書くことが多い |
| `xs.map { $0 * 2 }` | `[x * 2 for x in xs]`（内包表記） |
| `xs.filter { $0 > 0 }` | `[x for x in xs if x > 0]` |
| `Dictionary(grouping:by:)` | `collections.defaultdict(list)` に追加していく |
| `"\(name) さん"` | `f"{name} さん"`（f 文字列） |

ブロックは `{}` ではなく **インデント** で表す。インデントがずれると、意味が変わるか、エラーになる。

## 4. 型ヒントと検証

Python の型ヒントは、**書いても実行時には検査されない**。

```python
def total(minutes: list[float]) -> float: ...
total("abc")  # 動いてしまい、中でエラーになる
```

型ヒントの役割は 2 つ。

- **読む人とエディタのため**: 補完が効き、関数の使い方が分かる
- **型の検査ツールのため**: mypy などで、実行せずに型の食い違いを見つける。Swift のコンパイラの型検査を、別のツールで後から行うイメージ

外から来るデータ（CSV、API の応答、LLM の出力）は、型ヒントでは守れない。**境界で検証する**。

| 場所 | 道具 | Swift で言うと |
|---|---|---|
| 内部のデータの形 | `dataclass` + 型ヒント + mypy | struct とコンパイラ |
| 外から来るデータの検証 | 自分で検証するか、Pydantic | `Codable` のデコード（失敗したら throw） |

本編のステージ 4 で LLM の出力を Pydantic で受けたのは、この「境界での検証」にあたる。

## 5. 例外

Swift の `throws` / `do-catch` に当たるのが、Python の例外（`raise` / `try-except`）。違いは、**どの関数が例外を投げうるかが型に書かれない** こと。`try` を付け忘れても、コンパイルエラーにはならない。

```python
class ParseError(Exception):
    def __init__(self, line_no: int, reason: str) -> None:
        super().__init__(f"{line_no} 行目: {reason}")
        self.line_no = line_no

try:
    value = float(text)
except ValueError:
    raise ParseError(3, f"数でない: {text!r}") from None
```

作法:

- **捕まえる例外を絞る**。`except Exception:` で何でも捕まえると、バグまで握りつぶす
- **意味のある例外に包み直す**。`ValueError` のままより、「何行目の何が悪いか」を持つ自前の例外にすると、呼び出し側が扱いやすい
- **データの処理では、1 件の不備で全体を止めない**。読めなかった行を集めて報告し、読めた行で先に進む（実践の `load`）。顧客のデータは必ず汚い
- Python では、事前に確かめるより、やってみて失敗を捕まえる書き方（`try` で囲む）が好まれることが多い

## 6. よく使う標準ライブラリ

| モジュール | 用途 | Swift の近いもの |
|---|---|---|
| `pathlib` | ファイルのパス、読み書き | `URL`、`FileManager` |
| `json` | JSON の読み書き | `JSONEncoder` / `JSONDecoder` |
| `csv` | CSV の読み書き | （なし） |
| `datetime` | 日付と時刻 | `Date`、`Calendar` |
| `collections` | `Counter`（数える）、`defaultdict`（既定値付きの辞書） | （なし） |
| `statistics` | 平均、分散など | （なし） |
| `re` | 正規表現 | `Regex` |
| `logging` | ログ | `Logger`（OSLog） |
| `argparse` | コマンドラインの引数 | `swift-argument-parser` |

`print` は結果の表示に、`logging` は経過や警告の記録に使い分ける。ログの出す量は、実行時に変えられる（`-v` で詳しく）。

## 7. テスト

Python のテストは **pytest** が標準的。XCTest と比べると、書くことが少ない。

| XCTest | pytest |
|---|---|
| `class FooTests: XCTestCase` | 関数を `test_` で始めるだけ。クラスは要らない |
| `XCTAssertEqual(a, b)` | `assert a == b`（失敗すると、値の違いを詳しく表示する） |
| `XCTAssertThrowsError` | `with pytest.raises(ParseError):` |
| `setUp()` | `@pytest.fixture`（テストの引数に名前で受け取る） |
| 同じテストを値を変えて回す | `@pytest.mark.parametrize` |
| 小数の比較 `accuracy:` | `pytest.approx(0.3)` |

```python
@pytest.mark.parametrize(("text", "expected"), [("1.5", 1.5), ("0", 0.0)])
def test_parse_minutes(text: str, expected: float) -> None:
    assert parse_minutes(text) == expected
```

型の検査（mypy）とテストを、両方とも回す習慣をつける。型の検査はテストを書いていない場所の食い違いを、テストは型では分からない中身の間違いを見つける。

## 8. 落とし穴

Swift の感覚で書くと、はまりやすいもの。実践の `test_pitfalls.py` で、実際に動かして確かめる。

| 落とし穴 | 何が起きるか | 避け方 |
|---|---|---|
| 可変の既定引数（`def f(xs=[])`） | 既定値の list が呼び出しをまたいで使い回され、前の呼び出しの値が残る | 既定値は `None` にして、中で `[]` を作る |
| list・dict は参照 | 代入した先で書き換えると、元も変わる。浅いコピーは中身を共有する | 書き換えない作りにする（不変のデータクラス）。要るなら `copy.deepcopy` |
| ループの中のクロージャ | ループ変数は、呼び出した時点の値（最後の値）で読まれる | 既定引数で値を固定する（`lambda i=i: i`） |
| 真偽値の扱い | `0`、`0.0`、`""`、`[]`、`None` がすべて「偽」になる。`if minutes:` は 0 分を「無い」と見なす | 「無いか」は `is None` で見る。`x or 既定値` は空文字や 0 も置き換える |
| `is` と `==` | `is` は同じオブジェクトか、`==` は値が等しいか | `None` と列挙型の比較だけ `is`。ほかは `==` |
| 割り算 | `/` は常に小数（`7 / 2 == 3.5`）。切り捨ては `//` | 意図した方を使う |
| 小数の比較 | `0.1 + 0.2 != 0.3` | テストでは `pytest.approx` |
| 日時のタイムゾーン | `datetime.now()` はタイムゾーンを持たない | 時刻を保存・比較するなら、タイムゾーン付きにする |

## 確認問題

1. Python で型ヒントを書いても、実行時に型の食い違いが防げないのはなぜか。それをどう補うか
2. Swift の `let modelNumber: String?` を Python で書くと。None かどうかは何で比べるか
3. `@dataclass(frozen=True)` は、Swift の struct とどこが同じで、どこが違うか
4. `Category("修理")` のように、列挙型に無い値を渡すと何が起きるか。Swift の `Category(rawValue:)` との違いは
5. CSV の読み込みで、1 行の不備で全体を止めずに続けるのはなぜか
6. `except Exception:` で例外をすべて捕まえるのが良くないのはなぜか
7. `def add(tag, tags=[])` の何が問題か。どう直すか
8. `display = model_number or "未確認"` が意図どおりに動かないのは、どんなときか
9. XCTest の `setUp` と `XCTAssertThrowsError` は、pytest では何に当たるか

<details>
<summary>答えの手がかり</summary>

1. 型ヒントは実行時に検査されないから。型の検査ツール（mypy）とテストで補う。外から来るデータは境界で検証する（§1・§4）
2. `model_number: str | None = None`。`is None` で比べる（§3）
3. 同じ: 不変で、初期化・比較が自動で作られる。違う: 値型ではなく参照で、代入してもコピーされない（§3・§8）
4. `ValueError` が投げられる。Swift の `rawValue` 初期化は nil を返す（§3）
5. 顧客のデータは必ず汚く、1 件の不備で全体が止まると何も分からない。読めなかった行を集めて報告し、読めた行で先に進む（§5）
6. バグまで握りつぶし、原因が分からなくなる（§5）
7. 既定値の list が呼び出しをまたいで使い回される。既定値を `None` にして、中で `[]` を作る（§8）
8. `model_number` が空文字のとき（`None` でなくても「未確認」になる）。`0` も同じ（§8）
9. `@pytest.fixture` と `pytest.raises`（§7）

</details>

次: [A-1 実践](practice.md)
