# ステージ 7 実践: 効果測定と引き継ぎ

[理論](theory.md) を読み、確認問題に答えてから始める。

ステージ 6 で本番に出せる形にしたオペレーター補助を、ミナトホームの業務に定着させ、顧客に引き継ぐ。
パイロットの計画と業務手順・教育資料を作り、模擬の導入後データで効果を測り、報告書と引き継ぎ資料を書く。

このステージの成果物:

| ファイル | 中身 |
|---|---|
| `practice/07/rollout-plan.md` | 展開計画（パイロット・判定・全体、比較のチーム、撤退の基準） |
| `practice/07/to-be.md` | 導入後の業務手順と役割 |
| `practice/07/concerns.md` | 現場の不安と手当て |
| `practice/07/training.md` | オペレーター向けの説明資料 |
| `practice/rollout/` | 導入後データの模擬と分析のコード |
| `practice/07/impact-analysis.md` | 効果測定の分析 |
| `practice/07/impact-report.md` | CS 部長向けの報告（1 枚 + 根拠） |
| `practice/07/handover.md` | 引き継ぎ資料 |
| `practice/07/handover-plan.md` | 引き継ぎの段階と完了条件 |
| `practice/07/review-log.md` | 顧客役から受けた意見と対応 |

## 手順 1: 展開計画

`practice/07/rollout-plan.md` に、理論 §3 の段階で計画を書く。

```markdown
# 展開計画: ミナトホーム オペレーター補助

## 前提
- ステージ 6 の審査で残った条件:
- 対象の業務: 修理受付の補助（と、回答の下書き）

## パイロット
| 項目 | 内容 |
|---|---|
| 期間 | 8 週間（うち最初の 2 週は慣れの期間） |
| 使うチーム | チーム A（オペレーター 10 名、推進役: SV ○○） |
| 比較のチーム | チーム B（オペレーター 10 名。期間中は使わない） |
| 測る指標 | 修理受付の 1 件あたりの時間、出張の割合、利用率、修正率、重い間違い |
| 測り方 | 差の差（理論 §6） |

## 判定
| 結果 | 判断 | 決める人 |
|---|---|---|
| 成功基準をすべて満たす | 全体に広げる | |
| 一部を満たす | 直して続ける（何を、どれだけの期間） | |
| 満たさない | やめる | |

## 撤退の基準と戻し方

## 全体展開
| 順番 | チーム | 時期 | 教育 |
|---|---|---|---|
```

ポイント:

- 成功基準は、ステージ 3 の `poc-plan.md` とステージ 5 の `metrics.md` から引く。PoC の基準と食い違っていないかを確かめる
- 冬は問い合わせが増える（`hidden.md` と季節の事情）。パイロットと全体展開の時期が、繁忙期とどう重なるかを書き、重なるなら手当てを書く
- 撤退の基準には、重い間違い（`unsafe_judgement` に当たる出来事）を必ず入れる

## 手順 2: 導入後の業務手順と、現場の不安

### 2-1. To-Be の業務手順

ステージ 2 の As-Is の業務フロー（`practice/02/as-is-flow.md`）をもとに、導入後の業務フロー（To-Be）を `practice/07/to-be.md` に Mermaid で描く。

- AI の表示（見立て・聞くこと・案内・下書き・チェック）を、手順のどこで見て、何をするか
- 「判断できない」「チェック」が出たときの流れ（SV への相談）
- AI の補助が止まったときの流れ（ステージ 6 の運用手順）
- 浮いた時間の行き先（理論 §2）。センター長と決めることとして、案を書く

続けて、役割の変更を表にする。

| 役割 | 今まで | 導入後 |
|---|---|---|
| オペレーター | | |
| SV | | |
| センター長 | | |
| 運用担当（情シス） | | |

### 2-2. 現場の不安を聞く

ステージ 2 の `roleplay.py` で、オペレーターと SV に、導入後の手順について聞く。
今回はヒアリングと違い、相手は To-Be の手順を見ていない。最初に手順を短く説明してから、不安を聞く。

```sh
uv run 02/roleplay.py operator
uv run 02/roleplay.py sv
```

聞き方の例:

- 「この手順で修理受付をすると、どこで困りそうですか」
- 「AI の見立てとご自分の判断が違ったら、どうしますか」
- 「最初の 2 週間、処理時間が少し延びるかもしれません。どう感じますか」

`practice/07/concerns.md` に、出た不安と手当てを理論 §2 の表の形でまとめる。手当てのうち、センター長が決めること（評価の扱い、目標値の一時的な緩和）は、決めてほしいこととして分けて書く。

## 手順 3: 教育資料

`practice/07/training.md` に、オペレーター向けの説明資料を書く。読み手はオペレーター（派遣の人も含む）。30 分以内で説明できる量にする。

```markdown
# AI の補助の使い方

## これは何か（3 行）

## 表示ごとの扱い
| 表示 | どこまで信じてよいか | あなたがすること |
|---|---|---|

## よくある間違いの例
（ステージ 5 の評価で見つけた、AI が間違えやすい例を 3 つ。どう気づくか）

## 困ったとき
- 「判断できない」が出た:
- 自分の判断と違う:
- AI の補助が表示されない:

## 約束
- 最終的な判断はあなたがする
- AI の誤りに気づいて直したことは、評価で不利にならない（センター長の決定）
- 意見の送り先:
```

ポイント:

- 「よくある間違いの例」は、ステージ 5 の評価結果（`evals/results/`）の学習用の間違いから選ぶ。うまくいく例だけ見せない（理論 §4）
- 専門用語を使わない（「ガードレール」ではなく「チェック」、「引用」ではなく「根拠」）

オペレーター役に読ませて、分かりにくいところを聞く。

```sh
uv run 03/review.py operator 07/training.md
```

## 手順 4: 導入後データを模擬で作る

本物の案件では、パイロットの 8 週間が終わるのを待って、CRM と電話の集計システムから数字を受け取る。
このロードマップでは、模擬のデータで効果測定の練習をする。API は使わないので費用はかからない。

```sh
mkdir -p rollout
touch rollout/__init__.py
```

`practice/rollout/simulate.py`:

```python
"""導入前後の業務データを模擬で作る（架空）。本物の案件では、CRM と電話の集計システムから受け取る。

    uv run python -m rollout.simulate

data/raw/rollout.csv に、チームごと・営業日ごとの数字を書き出す。
- チーム A（オペレーター 10 名）: 導入後の 8 週間、修理受付で AI の補助を使う（パイロット）
- チーム B（オペレーター 10 名）: 使わない（比較のために残す）

本当の効果（利用率の推移、1 件あたりの短縮など）は truth.py にある。分析を終えるまで開かない。
"""

import csv
import random
from datetime import date, timedelta
from pathlib import Path

from .truth import ADOPTION, BASE_CATCH, TRUE_FIXABLE_RECALL, TRUE_LEARNING_PENALTY_MIN, TRUE_SAVING_MIN

PRACTICE_DIR = Path(__file__).resolve().parents[1]
OUT_PATH = PRACTICE_DIR / "data" / "raw" / "rollout.csv"

START = date(2026, 10, 5)  # 月曜日
WEEKS_BEFORE = 8
WEEKS_AFTER = 8
ROLLOUT = START + timedelta(weeks=WEEKS_BEFORE)


def season(day: date) -> float:
    """冬が近づくと給湯器の故障が増える。11 月半ばから 2 か月かけて 1.0 → 1.35。"""
    progress = min(max((day - date(2026, 11, 15)).days, 0) / 60, 1.0)
    return 1.0 + 0.35 * progress


def simulate_day(rng: random.Random, day: date, team: str) -> dict:
    s = season(day)
    winter = (s - 1.0) / 0.35  # 0（秋）〜 1（真冬）
    week = (day - ROLLOUT).days // 7  # 導入からの週。導入前は負
    using_ai = team == "A" and week >= 0
    adoption = ADOPTION[week] if using_ai else 0.0

    calls = max(round(rng.gauss(70 * s, 6)), 30)
    repair_calls = min(max(round(calls * (0.40 + 0.10 * winter) + rng.gauss(0, 3)), 0), calls)
    other_calls = calls - repair_calls

    # 修理受付の 1 件あたりの時間（分）。冬は症状が複雑になり長くなる。チーム B はベテランが少し多い
    repair_aht = 15.0 + 0.8 * winter - (0.3 if team == "B" else 0.0)
    if using_ai:
        repair_aht -= adoption * TRUE_SAVING_MIN
        if week < 2:
            repair_aht += adoption * TRUE_LEARNING_PENALTY_MIN
    repair_aht += rng.gauss(0, 0.6)
    other_aht = 7.0 + rng.gauss(0, 0.3)

    # 出張修理の手配。修理受付の 25% は案内で直る故障で、そのうち見抜けた分は出張しない
    fixable = repair_calls * 0.25
    caught = BASE_CATCH + (1 - BASE_CATCH) * TRUE_FIXABLE_RECALL * adoption
    visits = min(max(round(repair_calls - fixable * caught + rng.gauss(0, 1.5)), 0), repair_calls)

    ai_used = round(repair_calls * adoption)
    edit_rate = 0.40 - 0.20 * min(max(week, 0) / 7, 1.0)  # 慣れるにつれ直す割合が下がる
    ai_edited = round(ai_used * edit_rate + rng.gauss(0, 1)) if ai_used else 0

    return {
        "date": day.isoformat(),
        "team": team,
        "week": week,
        "calls": calls,
        "repair_calls": repair_calls,
        "repair_aht_min": round(repair_aht, 2),
        "other_aht_min": round(other_aht, 2),
        "visits": visits,
        "ai_used": ai_used,
        "ai_edited": max(min(ai_edited, ai_used), 0),
    }


def main() -> None:
    rng = random.Random(7)
    rows = []
    day = START
    while day < ROLLOUT + timedelta(weeks=WEEKS_AFTER):
        if day.weekday() < 5:
            rows += [simulate_day(rng, day, team) for team in ("A", "B")]
        day += timedelta(days=1)
    OUT_PATH.parent.mkdir(parents=True, exist_ok=True)
    with OUT_PATH.open("w", encoding="utf-8", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=list(rows[0]))
        writer.writeheader()
        writer.writerows(rows)
    print(f"{len(rows)} 行を {OUT_PATH.relative_to(PRACTICE_DIR)} に書き出した（導入日 {ROLLOUT}）")


if __name__ == "__main__":
    main()
```

`simulate.py` は、本当の効果（利用率の推移、1 件あたりの短縮など）を `practice/rollout/truth.py` から読む。
`truth.py` は下に折りたたんである。**手順 5 の分析を終えるまで、数字を読まない**。ファイルを作るときは、開いてそのままコピーし、中身は見ないようにする。

<details>
<summary>practice/rollout/truth.py（分析を終えるまで開かない）</summary>

```python
"""答え合わせ用の「本当の効果」。rollout.analyze の分析を終えるまで開かない。"""

ADOPTION = [0.30, 0.50, 0.65, 0.75, 0.80, 0.80, 0.80, 0.80]  # 導入後の週ごとの、修理受付で AI を使った割合
TRUE_SAVING_MIN = 2.5  # AI を使った修理受付 1 件あたりの短縮（分）
TRUE_LEARNING_PENALTY_MIN = 1.0  # 導入から 2 週間、慣れないために延びる分（使った件あたり）
BASE_CATCH = 0.10  # AI が無くても、案内で直る故障を見抜けている割合
TRUE_FIXABLE_RECALL = 0.60  # 残りの案内で直る故障のうち、AI で見抜けた割合（使った件あたり）
```

</details>

作りのポイント:

- 2 チームが、導入前 8 週・導入後 8 週、営業日ごとの数字を持つ。チーム A だけが導入後に AI を使う
- 冬が近づくと、問い合わせが増え、修理受付の割合が上がり、修理受付の 1 件が長くなる。これは両チームに同じように効く（理論 §6「季節」）
- 本物のデータと同じく、日々の数字は揺れる

```sh
uv run python -m rollout.simulate
```

## 手順 5: 効果を測る

`practice/rollout/analyze.py`:

```python
"""導入の効果を測る。導入前後の単純な比較と、比較チームを使った差の差を並べる。

    uv run python -m rollout.analyze                 # 週ごとの推移と効果の推定
    uv run python -m rollout.analyze --skip-weeks 2  # 導入直後の慣れの期間を除いて推定する
"""

import argparse
import csv
import math
import statistics
from collections import defaultdict

from .simulate import OUT_PATH

# 全体に広げたときの換算に使う前提（spec.md・hidden.md・ステージ 3 の試算から）
CENTER_CALLS_PER_MONTH = 30_000
REPAIR_SHARE = 0.40
VISIT_COST_YEN = 8_000


def load() -> list[dict]:
    with OUT_PATH.open(encoding="utf-8") as f:
        rows = list(csv.DictReader(f))
    for r in rows:
        for key in ("week", "calls", "repair_calls", "visits", "ai_used", "ai_edited"):
            r[key] = int(r[key])
        for key in ("repair_aht_min", "other_aht_min"):
            r[key] = float(r[key])
        r["visit_rate"] = r["visits"] / r["repair_calls"] if r["repair_calls"] else 0.0
    return rows


def weekly(rows: list[dict]) -> None:
    print("週ごとの推移（修理受付の 1 件あたりの分 / 修理受付 1 件あたりの出張の割合 / AI の利用率 / AI の出力を直した割合）")
    print(f"  {'週':>4s} {'A 分':>6s} {'B 分':>6s} {'A 出張':>7s} {'B 出張':>7s} {'利用率':>6s} {'修正率':>6s}")
    by_week = defaultdict(lambda: defaultdict(list))
    for r in rows:
        by_week[r["week"]][r["team"]].append(r)
    for week in sorted(by_week):
        a, b = by_week[week]["A"], by_week[week]["B"]
        used = sum(r["ai_used"] for r in a)
        print(
            f"  {week:>4d} {statistics.mean(r['repair_aht_min'] for r in a):6.2f} {statistics.mean(r['repair_aht_min'] for r in b):6.2f}"
            f" {statistics.mean(r['visit_rate'] for r in a):7.1%} {statistics.mean(r['visit_rate'] for r in b):7.1%}"
            f" {used / sum(r['repair_calls'] for r in a):6.1%} {(sum(r['ai_edited'] for r in a) / used if used else 0):6.1%}"
        )


def estimate(rows: list[dict], metric: str, skip_weeks: int) -> dict:
    """導入前後の単純な差（チーム A だけ）と、差の差（A の変化 − B の変化）を、95% の揺れ幅つきで出す。"""
    days = defaultdict(dict)
    for r in rows:
        if 0 <= r["week"] < skip_weeks:
            continue
        days[r["date"]][r["team"]] = r
    before = [d for d in days.values() if d["A"]["week"] < 0]
    after = [d for d in days.values() if d["A"]["week"] >= 0]

    def diff_of_means(xs: list[float], ys: list[float]) -> tuple[float, float]:
        value = statistics.mean(ys) - statistics.mean(xs)
        se = math.sqrt(statistics.variance(xs) / len(xs) + statistics.variance(ys) / len(ys))
        return value, 1.96 * se

    naive = diff_of_means([d["A"][metric] for d in before], [d["A"][metric] for d in after])
    control = diff_of_means([d["B"][metric] for d in before], [d["B"][metric] for d in after])
    did = diff_of_means([d["A"][metric] - d["B"][metric] for d in before], [d["A"][metric] - d["B"][metric] for d in after])
    adoption = sum(d["A"]["ai_used"] for d in after) / sum(d["A"]["repair_calls"] for d in after)
    return {"naive": naive, "control": control, "did": did, "adoption": adoption}


def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--skip-weeks", type=int, default=0, help="導入直後の何週を推定から除くか")
    args = parser.parse_args()
    rows = load()
    weekly(rows)

    print(f"\n効果の推定（導入後の最初の {args.skip_weeks} 週を除く）")
    aht = estimate(rows, "repair_aht_min", args.skip_weeks)
    visit = estimate(rows, "visit_rate", args.skip_weeks)
    for name, e, fmt in (("修理受付の分", aht, "{:+.2f} 分"), ("出張の割合", visit, "{:+.1%}")):
        print(f"  {name}")
        print(f"    チーム A の前後の差（単純な比較）: {fmt.format(e['naive'][0])} ±{fmt.format(e['naive'][1])[1:]}")
        print(f"    チーム B の前後の差（使っていない）: {fmt.format(e['control'][0])} ±{fmt.format(e['control'][1])[1:]}")
        print(f"    差の差（A の変化 − B の変化）     : {fmt.format(e['did'][0])} ±{fmt.format(e['did'][1])[1:]}")
    print(f"  導入後のチーム A の利用率: {aht['adoption']:.1%}")
    print(f"  AI を使った 1 件あたりの短縮の推定: {-aht['did'][0] / aht['adoption']:.2f} 分")

    # センター全体に広げたときの換算（利用率は導入後のチーム A と同じと置く）
    repair_per_month = CENTER_CALLS_PER_MONTH * REPAIR_SHARE
    hours = -aht["did"][0] * repair_per_month / 60
    visits_avoided = -visit["did"][0] * repair_per_month
    print("\nセンター全体に広げたときの月あたりの換算（差の差の推定値から。揺れ幅も同じ割合で付く）")
    print(f"  修理受付の時間: {hours:,.0f} 時間 / 月")
    print(f"  出張修理: {visits_avoided:,.0f} 件 / 月 × {VISIT_COST_YEN:,} 円 = {visits_avoided * VISIT_COST_YEN:,.0f} 円 / 月")


if __name__ == "__main__":
    main()
```

作りのポイント:

- 週ごとの推移を両チームで並べる。導入前の推移が似ているかを、差の差の前提として確かめる（理論 §6）
- 効果を 3 つ並べる: チーム A の前後の差（単純な比較）、チーム B の前後の差（使っていないチームの変化）、差の差
- 日ごとの A と B の差を使って差の差を出し、揺れ幅を付ける
- 差の差を利用率で割って、「AI を使った 1 件あたり」の効果も出す
- 全体への換算は、ステージ 3 の試算と同じ前提（月 30,000 件、修理受付 40%、出張 1 回 8,000 円）を使う

慣れの期間を含めた場合と除いた場合の両方を出す。

```sh
uv run python -m rollout.analyze
uv run python -m rollout.analyze --skip-weeks 2
```

`practice/07/impact-analysis.md` に、次をまとめる。

1. 導入前の推移は、両チームで似ているか（差の差の前提）
2. 単純な比較と差の差は、どれだけ違うか。違う理由は何か
3. 慣れの期間は、週ごとの推移のどこに見えるか。含めた推定と除いた推定はどう違うか
4. 利用率と修正率は、どう推移したか。修正率が下がっていれば、何が起きていると考えられるか
5. 全体に広げたときの月あたりの効果（時間・出張・金額）。揺れ幅と前提も書く
6. ステージ 3 の試算（`value-estimate.md`）と比べ、当たった前提・外れた前提

書き終えたら、手順 4 の `truth.py` を読む。

- 自分の推定（AI を使った 1 件あたりの短縮）は、本当の値（`TRUE_SAVING_MIN`）にどれだけ近かったか。揺れ幅の中に入っていたか
- 単純な比較だけで判断していたら、どう見誤っていたか
- 答え合わせの結果を、`impact-analysis.md` の最後に書く

## 手順 6: 効果測定の報告

`practice/07/impact-report.md` に、CS 部長向けの報告を書く（理論 §7）。1 枚目だけで判断できるようにし、根拠は `impact-analysis.md` を別紙として参照する。

- 結論は「広げる / 直して続ける / やめる」のどれか
- 効果は業務の数字で、揺れ幅と前提を付ける。単純な比較と差の差を並べ、差の差を使う理由を 1 文で書く
- 修正率の高さ、慣れの期間の遅れなど、都合の悪い数字も書く
- 費用は、ステージ 4 の実測とステージ 6 の接続先（Bedrock の料金は確かめた値）で見込む
- 全体展開に要る費用・期間・体制と、決めてほしいこと

CS 部長役に読ませる。

```sh
uv run 03/review.py bucho 07/impact-report.md
```

「経営会議でこの報告を使えるか」「何が足りないか」を聞き、直す。受けた意見と対応は `practice/07/review-log.md` に記録する。

## 手順 7: 引き継ぎ資料

`practice/07/handover.md` に、理論 §8 の「何を渡すか」をまとめる。読み手は、ミナトホームの運用担当（情シス）と、改善を担う推進役（SV）。

```markdown
# 引き継ぎ資料: ミナトホーム オペレーター補助

## 全体の地図
（構成・コード・データ・文書がどこにあるか。リポジトリの構成と、各ファイルの役割）

## 毎日・毎週・毎月やること
| 頻度 | やること | 手順 | 担当 |
|---|---|---|---|

## 変えるときの手順
- プロンプト・コードを変える（評価を回して、基準を満たしてから）
- 知識（説明書・FAQ）を更新する
- モデルを新しいものに移す

## 判断の経緯
| 決めたこと | 理由 | 却下した案と理由 | 決めた時期・人 |
|---|---|---|---|

## 残っている課題

## 自分がいなくなったあとに困ること
| 困ること | 対応 | 済 |
|---|---|---|
```

ポイント:

- 手順は、ステージ 5 の評価のコマンド、ステージ 6 の `runbook.md` を参照し、重複して書かない。どの文書をいつ見るかを示す地図にする
- 「判断の経緯」には、少なくとも次を入れる: 型番が確かめられないときは「判断できない」にする理由、ガードレールで「案内で直る」を格下げする理由、マスキングで名だけでは置き換えない理由、本番の接続先の選び方
- 「自分がいなくなったあとに困ること」は、ここまでの作業を振り返って洗い出す。自分の個人の API キーで動いているもの、自分しか知らない設定、自分の頭の中だけにある判断基準

運用担当と推進役に読ませる。

```sh
uv run 03/review.py it 07/handover.md
uv run 03/review.py sv 07/handover.md
```

「これで、私（FDE）がいなくても運用・改善できますか」「どこで手が止まりそうですか」を聞き、足りないものを足す。

## 手順 8: 引き継ぎの段階と完了条件

`practice/07/handover-plan.md` に、引き継ぎの段階（理論 §8「どう渡すか」）を週ごとに書く。

| 週 | 段階 | やること | FDE | 運用担当 | 推進役 |
|---|---|---|---|---|---|

完了条件を、「顧客側が FDE 抜きで 1 周回せた」ことで書く。

- [ ] 運用担当が、週次の監視を行い、しきい値を超えたときの対応を 1 回やった
- [ ] 推進役が、FAQ を 1 件更新し、評価を回して結果を判断した
- [ ] 推進役が、改善を 1 つ試し、残すか戻すかを判断した
- [ ] 運用担当が、記録の保存期間の削除を行った
- [ ] 「自分がいなくなったあとに困ること」がすべて済になった

## 終わったら

- [ ] 展開計画に、比較のチーム・判定の基準・撤退の基準と戻し方がある
- [ ] To-Be の業務手順に、浮いた時間の行き先と役割の変更がある
- [ ] 現場の不安を聞き、手当てと、センター長に決めてほしいことを分けた
- [ ] 教育資料に「どこまで信じてよいか」と間違いの例がある
- [ ] 効果を差の差で測り、単純な比較との違いと、答え合わせの結果を書いた
- [ ] 報告で、CS 部長から「経営会議で使える」という反応を得た
- [ ] 引き継ぎ資料に判断の経緯と「いなくなったあとに困ること」があり、運用担当・推進役の意見で直した
- [ ] 引き継ぎの完了条件が、顧客側が 1 周回せたことで書けている

次: [ステージ 8 理論: 振り返りと次の案件へ](../08-retrospective/theory.md)
