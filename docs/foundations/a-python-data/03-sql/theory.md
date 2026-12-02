# A-3 理論: SQL

この章で分かるようになること:

- 顧客のデータに SQL で当たる場面と、pandas との使い分けを言える
- SELECT の実行順と、NULL の扱いを踏まえて、意図どおりのクエリを書ける
- 表の結合で行が増える・消える事故を、粒度を意識して防げる
- 条件付きの集計、段階に分けた書き方（WITH）、ウィンドウ関数を使える
- Python から安全に SQL を実行し、SQL にもテストを書ける
- 顧客のデータベースに触るときの作法を守れる

## 1. なぜ SQL か

顧客のデータは、CSV で渡されるより、**データベースに入ったまま** のことが多い。

| 置き場所 | 例 | FDE が触る場面 |
|---|---|---|
| 業務システムのデータベース | PostgreSQL、MySQL、Oracle、SQL Server | CRM・受発注システムのデータを調べる |
| データウェアハウス（DWH） | Amazon Redshift、BigQuery、Snowflake | 分析用にまとめられた大量のデータを集計する |
| 手元 | DuckDB、SQLite | CSV を SQL で調べる。練習する |

SQL を使う理由:

- **データを動かさずに集計できる**。何千万行を手元に持ってこず、データベースの側で集計して、結果だけを受け取る
- **共通の言葉になる**。顧客のデータ担当、情シス、分析者の多くが SQL を読める。クエリを見せれば、何を数えたかが伝わる
- **データベースの権限の中で済む**。ファイルを外に書き出さないので、個人情報の持ち出しを減らせる

| 道具 | 向いている場面 |
|---|---|
| SQL | データベースにあるデータの絞り込み・結合・集計。大量のデータ |
| pandas | 手元に持ってきたデータの整形、複雑な文字列の処理、グラフの準備 |

よくある流れは、**SQL で必要な粒度まで集計して、結果を pandas で受け取り、整えて見せる**。

この章では、CSV をそのまま SQL で扱える **DuckDB** を使う。インストールするだけで動き、サーバーが要らない。

## 2. 方言

SQL には標準があるが、データベースごとに書き方の違い（方言）がある。

| 項目 | 違いの例 |
|---|---|
| 日付の差 | DuckDB: `DATE_DIFF('day', a, b)`、PostgreSQL: `b - a`、BigQuery: `DATE_DIFF(b, a, DAY)` |
| 月に丸める | DuckDB・PostgreSQL・Redshift: `DATE_TRUNC('month', d)`、BigQuery: `DATE_TRUNC(d, MONTH)` |
| 最新の 1 件だけ残す | DuckDB・BigQuery・Snowflake には `QUALIFY` があるが、PostgreSQL には無い |
| パラメータの書き方 | `?`、`$1`、`$name`、`%s` などドライバによって違う |

顧客のデータベースに持っていく前提なら、**なるべく多くのデータベースで動く書き方** を選ぶ。この章のクエリもそうしている（`QUALIFY` を使わず、`ROW_NUMBER` を内側で付けて外側で絞る、など）。方言の関数は、使う前に顧客のデータベースの文書で確かめる。

## 3. SELECT の基本と実行の順番

```sql
SELECT category, COUNT(*) AS inquiries, AVG(minutes) AS avg_minutes
FROM inquiries
WHERE channel = '電話'
GROUP BY category
HAVING COUNT(*) >= 10
ORDER BY inquiries DESC
LIMIT 5;
```

書く順番と、実際に評価される順番は違う。

| 評価の順番 | 句 | やること |
|---|---|---|
| 1 | `FROM`（`JOIN`） | どの表から取るか |
| 2 | `WHERE` | 行を絞る（集計の前） |
| 3 | `GROUP BY` | グループにまとめる |
| 4 | `HAVING` | グループを絞る（集計の後） |
| 5 | `SELECT` | 列を計算する。別名（`AS`）がここで付く |
| 6 | `ORDER BY` | 並べる |
| 7 | `LIMIT` | 件数を絞る |

この順番が分かると、よくあるエラーの理由が分かる。

- `WHERE` で `SELECT` の別名が使えない（まだ付いていない）
- 集計した値で絞るなら `WHERE` ではなく `HAVING`（`WHERE` の時点ではまだ集計されていない）

DuckDB は便利のために、集計でない別名なら `WHERE` で使えるようにしている（`SELECT x * 2 AS y FROM t WHERE y > 2` が動く）。
顧客のデータベースでは動かないことが多いので、手元で動いても使わない。

## 4. NULL

SQL の `NULL` は「値が無い・分からない」を表す。Swift の `nil` に近いが、**比べると結果も「分からない」になる** 点が違う。

| 書き方 | 結果 |
|---|---|
| `serial_number = NULL` | 常に「分からない」。どの行も選ばれない |
| `serial_number IS NULL` | 値が無い行が選ばれる |
| `NULL + 1` | `NULL` |
| `COUNT(*)` | 行の数（NULL も数える） |
| `COUNT(serial_number)` | NULL でない値の数 |
| `AVG(minutes)` | NULL を飛ばした平均 |
| `COALESCE(serial_number, '不明')` | NULL なら `'不明'` |

`COUNT` が NULL を数えない性質は、条件付きで数えるのに使える（§5）。

落とし穴: `WHERE x NOT IN (SELECT y FROM t)` は、`t.y` に NULL が 1 つでもあると、何も返さない。「無いもの」を探すときは `NOT EXISTS` か、`LEFT JOIN ... WHERE t.y IS NULL` を使う。

## 5. 集計

### 条件付きで数える

「故障・修理のうち、取消は何件か」のように、条件を満たす行だけを数えるには、`CASE` で条件に合う行だけ値を作り、`COUNT` で数える。

```sql
SELECT
    COUNT(*) AS orders,
    COUNT(CASE WHEN status = '取消' THEN 1 END) AS cancelled,               -- 条件に合わない行は NULL になり、数えられない
    AVG(CASE WHEN status = '取消' THEN 1.0 ELSE 0.0 END) AS cancel_rate    -- 割合は 1 と 0 の平均
FROM repair_orders;
```

1 回のクエリで、複数の条件の件数と割合を横に並べられる。

### WHERE と HAVING

- `WHERE`: 集計する前に、対象の行を絞る（「故障・修理だけを対象に」）
- `HAVING`: 集計したあとで、グループを絞る（「10 件以上ある担当者だけ」）

## 6. 結合

### 粒度を意識する

表ごとに、**1 行が何を表すか（粒度）** を最初に確かめる。

| 表 | 1 行が表すもの |
|---|---|
| `inquiries` | 1 件の問い合わせ |
| `repair_orders` | 1 件の修理受付（問い合わせ 1 件につき 0 か 1 件） |
| `visits` | 1 回の訪問（修理受付 1 件につき 0 回以上。部品待ちや不在で複数回） |

1 対多の表を結合すると、**結果の行は多い側の粒度になる**。修理受付と訪問を結合すると、1 行は「1 回の訪問」になる。

### 行が増える事故

```sql
-- 間違い: 問い合わせの対応時間の合計を、訪問と結合してから足している
SELECT SUM(i.minutes)
FROM inquiries AS i
JOIN repair_orders AS o ON o.inquiry_id = i.inquiry_id
JOIN visits AS v ON v.order_id = o.order_id;
```

訪問が 2 回あった修理受付は、問い合わせの対応時間が 2 回足される。しかも内部結合（`JOIN`）なので、修理受付の無い問い合わせは消える。数字はもっともらしく見えるので、気づきにくい。

防ぎ方:

- **集計してから結合する**。訪問を修理受付ごとに集計（訪問回数、費用の合計）してから、修理受付に結合する
- **結合の前後で行数を確かめる**
- 結果の粒度を、クエリの最初のコメントに書く

### LEFT JOIN

`LEFT JOIN` は、左の表の行を全部残し、右の表に相手が無ければ NULL で埋める。「修理受付に進まなかった問い合わせ」も数えたいときに使う。

落とし穴: `LEFT JOIN` した右の表の条件を `WHERE` に書くと、NULL の行が落ち、内部結合と同じになる。

```sql
-- 意図: すべての故障の問い合わせと、取消でない修理受付
FROM inquiries AS i
LEFT JOIN repair_orders AS o ON o.inquiry_id = i.inquiry_id AND o.status <> '取消'   -- 右の表の条件は ON に書く
WHERE i.category = '故障・修理'                                                       -- 左の表の条件は WHERE に書く
```

## 7. WITH で段階に分ける

長いクエリは、`WITH` で段階に名前を付けて分ける（共通テーブル式、CTE）。

```sql
WITH last_visits AS (
    -- 修理受付ごとの最後の訪問
    ...
),
order_costs AS (
    -- 修理受付ごとの費用の合計
    ...
)
SELECT ...
FROM repair_orders AS o
JOIN last_visits AS lv ON ...
JOIN order_costs AS c ON ...
```

- 段階ごとに粒度を 1 つにそろえる（「修理受付ごと」の段階と「月ごと」の段階を混ぜない）
- 段階に名前とコメントを付けると、顧客が読んでも何を数えたかが分かる
- 途中の段階だけを `SELECT * FROM last_visits` で確かめられる

## 8. ウィンドウ関数

`GROUP BY` は行をまとめて減らす。**ウィンドウ関数は、行を減らさずに、グループの中での位置や前後の値を付ける**。

```sql
SELECT
    order_id,
    visited_on,
    ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY visited_on) AS visit_no,       -- 修理受付の中で何回目か
    LAG(visited_on) OVER (PARTITION BY order_id ORDER BY visited_on) AS previous_visit -- 前の訪問の日
FROM visits;
```

| 部分 | 意味 |
|---|---|
| `PARTITION BY order_id` | 修理受付ごとに区切る（`GROUP BY` に似ているが、行はまとめない） |
| `ORDER BY visited_on` | 区切りの中の順番 |
| `ROW_NUMBER()` | 1, 2, 3, …（同じ値でも別の番号） |
| `RANK()` | 同じ値は同じ順位、次は飛ぶ（1, 1, 3） |
| `LAG(x)` / `LEAD(x)` | 前の行・次の行の値 |
| `SUM(x) OVER (...)` | 累計など |

**最新の 1 件を残す** のは、ウィンドウ関数の定番の使い方。

```sql
SELECT order_id, result
FROM (
    SELECT order_id, result,
           ROW_NUMBER() OVER (PARTITION BY order_id ORDER BY visited_on DESC, visit_id DESC) AS rn
    FROM visits
) AS numbered
WHERE rn = 1;
```

`ORDER BY` に、同じ日の訪問を区別する列（`visit_id`）も入れる。入れないと、同じ日に 2 回の訪問があったとき、どちらが選ばれるかが実行のたびに変わりうる。

## 9. Python から使う

### 値はパラメータで渡す

```python
# 良い: 値はパラメータで渡す
con.execute("SELECT * FROM inquiries WHERE operator_id = ?", [operator_id])

# 悪い: 値を文字列に埋め込む
con.execute(f"SELECT * FROM inquiries WHERE operator_id = '{operator_id}'")
```

文字列に埋め込むと、値に `'` が入っていたときに SQL が壊れ、悪意のある値なら別の SQL を実行されてしまう（SQL インジェクション、C トラックで詳しく扱う）。
表や列の名前はパラメータにできないので、**コードが決めた名前だけを使い、外から来た文字列を表や列の名前に使わない**。

### SQL をファイルに分ける

クエリを Python の文字列に埋めず、`.sql` ファイルに分けると:

- エディタで SQL として色が付き、読みやすい
- 顧客のデータ担当に、そのまま見せられる・渡せる
- 同じクエリを、手元のテストと顧客の DWH の両方で使える

### SQL にもテストを書く

数行の小さな表を作り、手で計算できる結果と比べる。特に、**粒度が変わる場所**（結合、最新の 1 件、条件付きの集計）を確かめる。
本物のデータで「それらしい数字が出た」だけでは、行の増減の事故に気づけない。

## 10. 顧客のデータベースに触るときの作法

| 作法 | 理由 |
|---|---|
| 読み取り専用のアカウントを使う | 間違って書き換えない。審査でも聞かれる |
| 業務システムの本番のデータベースに重いクエリを投げない | 業務の画面が遅くなる。分析用の複製や DWH を使う。使えなければ、空いている時間に、担当者に断ってから |
| まず `LIMIT` で小さく試す | 結合の間違いで巨大な結果になる事故を防ぐ。DWH では、読んだ量で課金されることもある |
| `SELECT *` で個人情報の列まで取らない | 要る列だけを取る（本編ステージ 6 の「送らない・残さない」） |
| 書いたクエリを残す | 何を数えたかを、あとで説明できる。数字の出どころになる |

## 確認問題

1. 顧客の DWH に 5,000 万行の問い合わせがある。担当者ごとの件数を出したい。全行を手元に持ってきて pandas で数えるのと、SQL で数えるのと、どちらが良いか
2. `SELECT category, COUNT(*) AS n FROM inquiries WHERE n > 10 GROUP BY category` がエラーになる理由を、実行の順番から説明し、直す
3. `WHERE serial_number = NULL` が何も返さないのはなぜか
4. 取消の件数と割合を、1 回のクエリで出す書き方を言う
5. 修理受付と訪問を結合してから、問い合わせの対応時間を合計した。何が起きるか。どう直すか
6. `LEFT JOIN` した右の表の条件を `WHERE` に書くと、何が起きるか
7. 修理受付ごとの最後の訪問を選ぶクエリで、`ORDER BY visited_on DESC` だけでは足りないのはなぜか
8. 担当者 ID を受け取って絞り込む関数で、ID を f 文字列で SQL に埋め込んではいけないのはなぜか
9. 顧客の業務システムのデータベースで、重い集計を試したい。何に気をつけるか

<details>
<summary>答えの手がかり</summary>

1. SQL。データを動かさずにデータベースの側で集計し、結果だけを受け取る（§1）
2. `WHERE` は `SELECT` の前に評価されるので、別名 `n` も集計の結果もまだ無い。`HAVING COUNT(*) > 10` にする（§3・§5）
3. NULL との比較は常に「分からない」になる。`IS NULL` を使う（§4）
4. `COUNT(CASE WHEN status = '取消' THEN 1 END)` と `AVG(CASE WHEN status = '取消' THEN 1.0 ELSE 0.0 END)`（§5）
5. 訪問が複数回ある分だけ対応時間が重複して足され、修理受付の無い問い合わせは消える。訪問は修理受付ごとに集計してから結合するか、問い合わせの合計は結合せずに出す（§6）
6. 右の表が NULL の行が落ち、内部結合と同じになる。右の表の条件は `ON` に書く（§6）
7. 同じ日に複数の訪問があると、どちらが選ばれるかが決まらない。区別する列（`visit_id`）も並べ替えに入れる（§8）
8. 値に `'` が入ると SQL が壊れ、悪意のある値なら別の SQL を実行される。パラメータで渡す（§9）
9. 分析用の複製や DWH を使う。無理なら空いている時間に担当者に断ってから。読み取り専用のアカウント、`LIMIT` で小さく試す（§10）

</details>

次: [A-3 実践](practice.md)
