# ステージ 3 実践: 提案書と PoC 計画

[理論](theory.md) を読み、確認問題に答えてから始める。

ステージ 2 の課題一覧から PoC の対象を選び、効果を試算し、PoC 計画と 1 枚の提案書を作る。
最後に、顧客役の Claude（CS 部長・センター長・情シス・法務）に提案を読ませて反論を受け、直す。

ステージ 2 の答え合わせで `hidden.md` を読んだので、ここからは `hidden.md` の数字や事情も前提に使ってよい。
ただし実際の案件なら、ヒアリングで聞けなかったことは「知らないこと」。
**聞けなかった事情を使うときは、「追加のヒアリングで確かめた」ことにして、どの関係者に確かめたかを書く**。

このステージの成果物:

| ファイル | 中身 |
|---|---|
| `practice/03/value-estimate.md` | 価値仮説、効果と費用の試算（3 本、前提つき）、感度 |
| `practice/03/poc-plan.md` | PoC 計画（問い・成功基準・範囲・進め方・体制・リスク・本番化の条件） |
| `practice/03/estimate.md` | FDE の稼働の見積り（作業分解） |
| `practice/03/proposal.md` | 1 枚の提案書 |
| `practice/03/review.py` | 顧客役の Claude に提案書を読ませるスクリプト |
| `practice/03/reviews/` | 顧客役とのやりとりの記録（スクリプトが書き出す） |
| `practice/03/review-log.md` | 受けた反論と、どう直したか |

## 手順 1: PoC の対象を選ぶ

`practice/02/issues.md` の上位の課題から、PoC の対象を 1〜2 つ選ぶ。選び方（理論 §4、ステージ 2 理論 §7）:

- 1 つは **効果が一番大きい** もの
- 1 つは **早く見せられて、現場が「使える」と言いやすい** もの（同じものなら 1 つでよい）
- 3 か月・FDE 1 名（稼働 80%）で確かめられる大きさか
- 発注者の事情（予算申請の締め、経営への報告）に間に合う形で結果を出せるか

`practice/03/value-estimate.md` の冒頭に、選んだ対象と、選ばなかった上位の課題をどう扱うか（次の段階・別の手段・やらない）を書く。

## 手順 2: 価値仮説と試算

選んだ対象ごとに、`practice/03/value-estimate.md` に次を書く。

### 2-1. 価値仮説

理論 §2 の型で 1 文にする。

> **誰の**（ ）・**どの作業が**（ ）・**どれだけ減り**（ ）・**それが何に使えるか**（ ）

「何に使えるか」には、浮いた時間の行き先を具体的に書く（例: 電話の応答に回る → 応答率が何ポイント上がる）。

### 2-2. 前提の表

試算に使う数字を、すべて出どころつきで表にする。

| 前提 | 悲観 | 標準 | 楽観 | 出どころ |
|---|---|---|---|---|
| 対象の件数（月） | | | | spec.md / ヒアリング（誰） / 推定 |
| 1 件あたりの削減時間 | | | | |
| 使われる割合 | | | | |
| 時間単価 | | | | |

時間単価はケースに無いので、自分で置く（例: 派遣オペレーターの請求単価を時給 2,500 円と仮定）。仮定したことを書く。
削減「時間」以外の効果（出張修理の費用、転記ミスのやり直しなど）がある対象は、それも行を足して試算する。

### 2-3. 効果・費用・回収

| | 悲観 | 標準 | 楽観 |
|---|---|---|---|
| 効果（時間 / 月） | | | |
| 効果（金額 / 月） | | | |
| 動かす費用（API・クラウド / 月） | | | |
| 運用する費用（顧客側の人の時間 / 月） | | | |
| 作る費用（PoC + 本番化） | | | |
| 回収期間（月） | | | |

- API 費用は、1 件あたりの入出力トークンを概算して出す（理論 §3 の例）。ここでは日本語 1 文字を 1〜1.5 トークンとして概算し、ステージ 4 で実際の `usage` を見て直す
- 作る費用は、手順 4 の見積りと本番化の概算（PoC の 2〜3 倍）から出す。自社の単価は仮定でよい

### 2-4. 感度

前提を 1 つずつ悲観 ↔ 楽観に動かし、効果（金額 / 月）がどれだけ変わるかを表にする。

| 動かした前提 | 悲観にしたとき | 楽観にしたとき | 振れ幅 |
|---|---|---|---|

振れ幅が一番大きい前提に印を付ける。これが PoC で一番確かめるべきこと。

## 手順 3: PoC 計画

`practice/03/poc-plan.md` を次の形で作る。

```markdown
# PoC 計画: <対象>

## 確かめる問い
| # | 問い | 種類（技術 / 現場 / 業務） | 確かめ方 |
|---|---|---|---|

## 成功基準
| 種類 | 基準 | 測り方 |
|---|---|---|
| 品質 | | |
| 現場 | | |
| 業務 | | |
| 本番化の条件 | | |

基準に届かなかったときの判断: 止める / 範囲を変えて続ける の分かれ目

## 範囲
- やること:
- やらないこと（行き先つき）:
- 前提:
- 顧客にお願いすること（誰に・どれだけの時間）:

## 進め方（12 週）
| 週 | やること | 現場に見せるもの | 顧客の判断・作業 |
|---|---|---|---|

## 本番化の条件の確かめ方（並行作業）
| 条件 | 相手 | いつまでに |
|---|---|---|

## リスク
| リスク | 兆候 | 早く確かめる手 | 手を打つのは（自社 / 顧客） |
|---|---|---|---|
```

ポイント:

- 成功基準の数字は、手順 2 の標準値と矛盾しないようにする（基準が標準より甘いなら、標準値が楽観に寄っている）
- 進め方には、最初の版を現場に見せる週（3 週以内）と、2 週ごとのデモを入れる
- 発注者の事情（予算申請の締め）に合わせて、中間報告の週を置く
- 情シスの審査の期間と、法務の条件（`hidden.md`）を、データの受け取りと構成の前提に反映する
- ステージ 4〜6 でこの計画に沿って作るので、ここで書いた「やること」がそのままステージ 4 の作業になる

## 手順 4: 稼働の見積り

`practice/03/estimate.md` に、FDE（自分）の 12 週分の稼働を見積もる（理論 §6）。

使える稼働: 週 40 時間 × 80% × 12 週 ≒ 384 時間

| 作業 | 時間 | 根拠・不確かさ |
|---|---|---|
| データの受け取りと整形 | | |
| ... | | |
| 打ち合わせ・報告・資料 | | 全体の 2〜3 割 |
| バッファ | | |
| **合計** | | |

合計が 384 時間を超えたら、PoC 計画の範囲を削る。削ったものは「やらないこと」に行き先つきで移す。
削る判断と理由を表の下に書く。

## 手順 5: 1 枚の提案書

`practice/03/proposal.md` に、理論 §9 の順番で 1 枚の提案書を書く。試算と計画は別紙（手順 2〜4 のファイル）として参照する。

- 読み手は CS 部長。経営会議に持っていける形にする
- 依頼（チャットボットで 3 割減）との違いと、その理由を正面から書く
- 発注者が「AI 活用の成果」として報告できる形になっているかを確かめる
- 専門用語を使わない。使うなら、業務の言葉で言い換える
- 最後の「決めてほしいこと」は 1〜3 項目。誰が・いつまでに決めるかも書く

書けたら、1 枚目だけを読んで「何をするか・なぜか・いくらかかり何が得られるか・何を決めればよいか」が分かるか、自分で読み直す。

## 手順 6: 顧客役に提案書を読ませる

`practice/03/review.py` を作る。ステージ 2 の `roleplay.py` の役と設定を使い、提案書を読んだ反応を返させる。

```python
"""顧客役の Claude に提案書を読ませ、意見を聞く。

使い方（practice/ で実行）:
    uv run 03/review.py bucho 03/proposal.md
    uv run 03/review.py it 03/poc-plan.md

最初に資料への意見が返り、そのあと質疑ができる。/end で終了。
記録は practice/03/reviews/ に保存される。
"""

import sys
from datetime import datetime
from pathlib import Path

import anthropic

sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "02"))
from roleplay import MODEL, REPO_ROOT, ROLES, build_system_prompt  # noqa: E402

REVIEW_DIR = Path(__file__).resolve().parent / "reviews"
MAX_TURNS = 10

REVIEW_SITUATION = """
今日はヒアリングではなく、FDE から提案資料の説明を受ける場です。
これまでのヒアリングは終わっており、あなたは自分の立場の事情（internal_setting のあなたの節）を、資料への意見として率直に使ってかまいません。
資料を読んだら、次の順で、あなたの立場から意見を述べてください。
1. 良いと思う点（短く）
2. あなたの立場の事情と食い違う点、抜けている点、納得できない数字や前提（具体的に）
3. この資料のまま進めることに、賛成・条件付きで賛成・反対のどれか。条件付きなら、その条件
最初の意見は 10〜15 文程度にまとめてください。そのあとの質疑では、普段どおり 3〜6 文程度で答えてください。"""


def ask(client: anthropic.Anthropic, system: str, messages: list) -> str | None:
    response = client.beta.messages.create(
        model=MODEL,
        max_tokens=8000,
        system=system,
        messages=messages,
        output_config={"effort": "medium"},
        cache_control={"type": "ephemeral"},
        betas=["server-side-fallback-2026-07-01"],
        fallbacks="default",
    )
    if response.stop_reason == "refusal":
        return None
    messages.append({"role": "assistant", "content": response.content})
    return "".join(block.text for block in response.content if block.type == "text")


def main() -> None:
    if len(sys.argv) != 3 or sys.argv[1] not in ROLES:
        print(f"使い方: uv run 03/review.py <{'|'.join(ROLES)}> <資料のパス>")
        sys.exit(1)

    role_key, doc_path = sys.argv[1], Path(sys.argv[2])
    role = ROLES[role_key]
    document = doc_path.read_text(encoding="utf-8")
    client = anthropic.Anthropic()
    system = build_system_prompt(role) + "\n" + REVIEW_SITUATION

    messages = [
        {
            "role": "user",
            "content": f"本日はご提案の資料をお持ちしました。お読みいただき、率直なご意見をお聞かせください。\n\n<document>\n{document}\n</document>",
        }
    ]

    REVIEW_DIR.mkdir(exist_ok=True)
    path = REVIEW_DIR / f"{datetime.now():%Y%m%d-%H%M}-{role_key}-{doc_path.stem}.md"
    with path.open("w", encoding="utf-8") as log:
        log.write(f"# 資料レビュー: {role} / {doc_path.name}\n\n")

        opinion = ask(client, system, messages)
        if opinion is None:
            print("（応答が返りませんでした。資料を見直してください）")
            return
        print(f"{role}> {opinion}")
        log.write(f"## 最初の意見\n\n{opinion}\n\n## 質疑\n\n")
        log.flush()

        turn = 0
        while turn < MAX_TURNS:
            try:
                reply = input(f"\n[{turn + 1}/{MAX_TURNS}] あなた> ").strip()
            except EOFError:
                break
            if reply == "/end":
                break
            if not reply:
                continue

            messages.append({"role": "user", "content": reply})
            answer = ask(client, system, messages)
            if answer is None:
                messages.pop()
                print("（応答が返りませんでした。言い方を変えてください）")
                continue
            turn += 1
            print(f"\n{role}> {answer}")
            log.write(f"**Q{turn}**: {reply}\n\n**A{turn}**: {answer}\n\n")
            log.flush()

    print(f"\n記録: {path.relative_to(REPO_ROOT)}")


if __name__ == "__main__":
    main()
```

作りのポイント:

- 役と設定はステージ 2 の `roleplay.py` から読み込む。設定を 2 か所に書かない
- 場面（ヒアリングではなく提案の説明）は、system プロンプトの最後に足す。前半（設定）は `roleplay.py` と同じなので、使い回しても考え方は変わらない
- 資料は最初の user メッセージに `<document>` で囲んで渡す。指示と資料を分けて渡すと、モデルが資料の中の文を指示と取り違えにくい
- API を呼ぶ部分を `ask` にまとめた。最初の意見と質疑で同じ呼び方をするため

次の 4 回のレビューをする。

| 順番 | 相手 | 資料 | 見てもらうこと |
|---|---|---|---|
| 1 | センター長（`center`） | `03/proposal.md` | 現場の数字と合っているか、現場が使える範囲か |
| 2 | 情シス課長（`it`） | `03/poc-plan.md` | 構成・データ・審査の前提が通るか |
| 3 | 法務担当（`legal`） | `03/poc-plan.md` | データの扱いが通るか |
| 4 | CS 部長（`bucho`） | `03/proposal.md` | 決められるか、経営会議に持っていけるか |

1〜3 の反論で資料を直してから、最後に CS 部長に見せる。発注者には、関係者の懸念を潰した版を持っていく。

質疑では、反論にその場で言い返すのではなく、**懸念の中身を聞き出す** ことを優先する（「その数字はどのくらいだとお考えですか」「どんな条件なら進められますか」）。

## 手順 7: 直す

`practice/03/review-log.md` に、レビューで受けた意見と対応を記録する。

| # | 相手 | 意見 | 対応（直した / 直さない） | 直した場所・直さない理由 |
|---|---|---|---|---|

- 直さない意見にも理由を書く。全部の意見に応えると、範囲が膨らむ
- 直した結果、試算・計画・見積り・提案書の間で数字が食い違っていないかを確かめる
- CS 部長のレビューで「条件付きで賛成」以上が出なければ、何が足りないかを書き、もう一度直してレビューする（CS 部長へのレビューは 2 回まで）

## 終わったら

- [ ] 価値仮説が「誰の・どの作業が・どれだけ・何に使えるか」の形で書けている
- [ ] 試算が 3 本あり、すべての前提に出どころがある。感度で一番効く前提が分かっている
- [ ] PoC 計画に、先に合意する成功基準と、止める / 続けるの分かれ目がある
- [ ] やらないことに行き先がある。顧客にお願いすることに、誰が・どれだけの時間かが書いてある
- [ ] 稼働の見積りが 384 時間に収まっている（収めるために削ったものが記録されている）
- [ ] 提案書が 1 枚で、依頼との違いと決めてほしいことが書いてある
- [ ] 4 回のレビューの記録と対応がある。CS 部長から「条件付きで賛成」以上が得られた

次: [ステージ 4 理論: LLM アプリを作る](../04-build/theory.md)
