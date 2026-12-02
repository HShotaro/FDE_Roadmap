# B-3 実践: 練習用のアカウントを整え、API のための権限を作る

[理論](theory.md) を読み、確認問題に答えてから始める。

> **この章の AWS の操作は、執筆のときに実際の AWS では確かめていない**。
> コマンドとオプションの名前、JSON の形は確かめてあるが、画面の名前や手順は AWS の更新で変わることがある。
> 画面や結果が違ったら、AWS の公式文書で確かめ、違いを `notes.md` に書く（このロードマップを直す材料になる）。

自分の練習用の AWS アカウントを、安全に使える状態に整える（root を守る、予算のアラート、作業用のユーザー、CLI）。
そのうえで、B-4 でコンテナに付ける権限（ロール）を、最小権限で作り、模擬試験で確かめる。

この章の成果物（`practice/foundations/b3/`）:

| ファイル | 中身 |
|---|---|
| `trust-ecs-tasks.json` | ロールの信頼ポリシー（誰が引き受けてよいか） |
| `task-permissions.json` | ロールの権限ポリシー（何をしてよいか） |
| `deny-outside-tokyo.json` | 東京以外を拒む権限ポリシー |
| `budget.json`、`notifications.json` | 予算と通知（自分で足す課題で使う） |
| `access-request.md` | 顧客のアカウントに入るときの、権限の依頼文 |
| `notes.md` | やったこと、確かめた結果、手順の違い |

費用: この章で作るもの（予算、ユーザー、ロール、ポリシー）には、ふつう費用はかからない。ただし、料金は AWS の料金表で確かめる。費用のかかるもの（コンテナ、ロードバランサー）は B-4 で作る。

## 手順 1: 練習用のアカウントを作る

**会社や顧客のアカウントは使わない**（理論 §2）。自分の練習用のアカウントを作る。

1. AWS のサイトからアカウントを作る（メールアドレスとクレジットカードが要る）
2. ルートユーザー（作ったときのメールアドレス）でログインし、**多要素認証（MFA）** を付ける
3. ルートユーザーの **アクセスキーは作らない**

ルートユーザーでの作業は、この手順 1 と手順 2、手順 3 の最初の設定だけにする。

## 手順 2: 予算のアラートを作る

何かを作る前に、予算のアラートを作る（理論 §6）。

AWS の画面の「Billing and Cost Management」→「Budgets」で、月の費用の予算を作る。

- 予算: 月 10 USD など、練習に使ってよい金額
- 通知: 実際の費用が予算の 80% を超えたとき、予測が 100% を超えたときに、メールで届く

作ったら `notes.md` に、予算の金額と通知の条件を書く。

## 手順 3: 作業用のユーザーを作る

人の作業には、IAM Identity Center で一時的な権限を受け取るユーザーを使う（理論 §4）。

1. IAM Identity Center を有効にする（リージョンは東京にする）
2. 自分のユーザーを作り、MFA を付ける
3. 権限のセット（ユーザーに渡す権限のまとまり）を作る。**練習用のアカウントの自分だけ** なので、ここでは管理者の権限（`AdministratorAccess`）を使ってよい。顧客のアカウントでは、こうはいかない（手順 10）
4. 自分のユーザーに、練習用のアカウントへの権限のセットを割り当てる
5. 案内のメールの URL（AWS アクセスポータル）を控えておく

ここから先は、ルートユーザーではなく、このユーザーで作業する。

## 手順 4: AWS CLI でログインする

```sh
brew install awscli
aws --version            # aws-cli/2. で始まること
aws configure sso
```

`aws configure sso` で聞かれることには、次のように答える。

| 聞かれること | 答え |
|---|---|
| SSO session name | `practice` |
| SSO start URL | 手順 3 で控えた AWS アクセスポータルの URL |
| SSO region | `ap-northeast-1` |
| アカウントとロール | ブラウザで許可したあと、練習用のアカウントと手順 3 の権限のセットを選ぶ |
| Default client Region | `ap-northeast-1` |
| Profile name | `practice` |

```sh
aws sso login --profile practice
aws sts get-caller-identity --profile practice
```

自分のアカウント ID と、ロールの名前が出れば完了。

毎回 `--profile` を書かずに済むよう、この章の作業の間だけ環境変数で指定する。

```sh
export AWS_PROFILE=practice
```

**顧客のアカウントのプロファイルと名前を分ける**（理論 §8）。間違ったアカウントで操作する事故は、プロファイルの取り違えで起きる。

## 手順 5: リージョンを確かめる

```sh
aws ec2 describe-availability-zones --region ap-northeast-1 --query 'AvailabilityZones[].ZoneName'
```

東京の AZ の名前が並ぶ。`notes.md` に書く。

続けて、Bedrock の画面（東京リージョン）で、使いたい Claude のモデルが東京で使えるかを確かめる。

- 使えるモデルと、その **モデル ID**（`anthropic.` で始まる）
- モデルを使うための手続き（利用の申請など）が要るか
- 推論が東京の中で行われるか、ほかの地域にまたがる設定（地域をまたぐ推論）か

ここで確かめたモデル ID を、手順 6 の権限ポリシーで使う。**どの操作名（`bedrock:InvokeModel` など）と、どの形の ARN が要るかは、呼び出し方によって違うことがある**。B-4 で使う呼び出し方（本編ステージ 6 の `AnthropicBedrockMantle`）に必要な権限を、Bedrock の公式文書で確かめて `notes.md` に書く。

## 手順 6: API のためのロールを作る

B-4 で、API のコンテナに付けるロール（タスクロール）を作る。このロールにできることは、**東京の Bedrock で決めたモデルを呼ぶことと、自分のログを書くことだけ** にする。

```sh
mkdir -p foundations/b3
cd foundations/b3
```

`trust-ecs-tasks.json`（誰が引き受けてよいか）:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEcsTasksInThisAccount",
      "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": { "StringEquals": { "aws:SourceAccount": "<ACCOUNT_ID>" } }
    }
  ]
}
```

- ECS のコンテナ（`ecs-tasks.amazonaws.com`）だけが引き受けられる
- `aws:SourceAccount` の条件で、自分のアカウントの ECS からの引き受けに限る。ほかのアカウントの ECS が、このロールを悪用できないようにする

`task-permissions.json`（何をしてよいか）:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "InvokeClaudeModelsInTokyo",
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": [
        "arn:aws:bedrock:ap-northeast-1::foundation-model/<MAIN_MODEL_ID>",
        "arn:aws:bedrock:ap-northeast-1::foundation-model/<FALLBACK_MODEL_ID>"
      ]
    },
    {
      "Sid": "WriteOwnLogs",
      "Effect": "Allow",
      "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:ap-northeast-1:<ACCOUNT_ID>:log-group:/minato/assist-api:*"
    }
  ]
}
```

- Bedrock は、モデルを呼ぶ 2 つの操作だけを、決めたモデルにだけ許す。本編ステージ 6 の、断られたときに切り替えるモデルも入れる
- ログは、自分のロググループ（`/minato/assist-api`）にだけ書ける（B-6 で使う）
- API キーを読む権限は無い。Bedrock 経由なら API キーは要らない（理論 §4）

`<ACCOUNT_ID>`・`<MAIN_MODEL_ID>`・`<FALLBACK_MODEL_ID>` を置き換える。モデル ID は手順 5 で確かめたもの。手順 5 で、操作名や ARN の形が違うと分かったら、それに合わせて直す。

```sh
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
sed -i '' "s/<ACCOUNT_ID>/$ACCOUNT_ID/g" trust-ecs-tasks.json task-permissions.json
# モデル ID は手で書き換える
```

作る前に、IAM Access Analyzer でポリシーを点検する。

```sh
aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY --policy-document file://task-permissions.json
aws accessanalyzer validate-policy --policy-type RESOURCE_POLICY \
  --validate-policy-resource-type AWS::IAM::AssumeRolePolicyDocument \
  --policy-document file://trust-ecs-tasks.json
```

指摘（`findings`）が出たら、内容を読んで直す。何も出なければ、ロールを作る。

```sh
aws iam create-role \
  --role-name assist-api-task \
  --assume-role-policy-document file://trust-ecs-tasks.json \
  --description "ミナトホーム オペレーター補助 API のタスクロール（練習）" \
  --tags Key=Project,Value=minato Key=Owner,Value=$(whoami)

aws iam put-role-policy \
  --role-name assist-api-task \
  --policy-name invoke-bedrock-and-write-logs \
  --policy-document file://task-permissions.json

aws iam get-role --role-name assist-api-task --query 'Role.Arn'
aws iam list-role-policies --role-name assist-api-task
```

## 手順 7: 権限を模擬試験で確かめる

ロールを実際に使わずに、「この操作は許されるか」を確かめられる。

```sh
ROLE_ARN=$(aws iam get-role --role-name assist-api-task --query 'Role.Arn' --output text)

# 許すはずの操作
aws iam simulate-principal-policy --policy-source-arn "$ROLE_ARN" \
  --action-names bedrock:InvokeModel \
  --resource-arns "arn:aws:bedrock:ap-northeast-1::foundation-model/（MAIN_MODEL_ID）" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]'

# 拒むはずの操作（別のモデル、別のサービス、ロールの削除）
aws iam simulate-principal-policy --policy-source-arn "$ROLE_ARN" \
  --action-names bedrock:InvokeModel s3:ListAllMyBuckets iam:DeleteRole \
  --resource-arns "*" \
  --query 'EvaluationResults[].[EvalActionName,EvalDecision]'
```

1 つ目は `allowed`、2 つ目はすべて `implicitDeny`（何も許されていないので拒否）になるはず。結果を `notes.md` に書く。

次に、明示的な `Deny` が `Allow` に勝つことを確かめる（理論 §4）。

`deny-outside-tokyo.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyOutsideTokyo",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": "ap-northeast-1" } }
    }
  ]
}
```

```sh
aws iam put-role-policy \
  --role-name assist-api-task \
  --policy-name deny-outside-tokyo \
  --policy-document file://deny-outside-tokyo.json

for region in ap-northeast-1 us-east-1; do
  aws iam simulate-principal-policy --policy-source-arn "$ROLE_ARN" \
    --action-names bedrock:InvokeModel \
    --resource-arns "arn:aws:bedrock:ap-northeast-1::foundation-model/（MAIN_MODEL_ID）" \
    --context-entries "ContextKeyName=aws:RequestedRegion,ContextKeyValues=$region,ContextKeyType=string" \
    --query 'EvaluationResults[].[EvalActionName,EvalDecision]'
done
```

東京では `allowed`、`us-east-1` では `explicitDeny` になるはず。

このポリシーは、東京でしか動かないコンテナのロールだから付けられる。**人のロールに付けると、IAM のような地域を持たないサービスの操作まで拒まれる** ので、人に付けるときは除外の書き方が要る。理由を `notes.md` に書く。

## 手順 8: 操作の記録を見る

CloudTrail に、手順 6 の操作が記録されているかを見る（反映まで数分かかることがある）。

```sh
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=CreateRole \
  --max-results 5 \
  --query 'Events[].[EventTime,Username,EventName]'
```

誰が・いつ作ったかが出る。顧客の審査で「操作の記録が残るか」を聞かれたら、これを見せる（理論 §7）。

## 手順 9: 片付ける（B-4 に進まない場合）

B-4 に続けて進むなら、ロールは残しておく（`deny-outside-tokyo` も残してよい）。進まないなら、作った順の逆に消す。

```sh
aws iam delete-role-policy --role-name assist-api-task --policy-name deny-outside-tokyo
aws iam delete-role-policy --role-name assist-api-task --policy-name invoke-bedrock-and-write-logs
aws iam delete-role --role-name assist-api-task
```

予算と作業用のユーザーは残してよい。

## 手順 10: 顧客のアカウントに入るための依頼文

`access-request.md` に、ミナトホームの情シス課長に宛てた、AWS のアカウントへの権限の依頼文を書く（理論 §8）。

```markdown
# AWS アカウントへの権限の依頼

## 目的
（何のために、どの作業をするか）

## 依頼する権限
| 対象 | 操作 | 理由 |
|---|---|---|

## 期間
（いつからいつまで。延長が要るときの手続き）

## 守ること
- ログインの方法（IAM Identity Center。長く有効なアクセスキーは使わない）
- 本番の環境では、変更はコードとレビューを通して行う
- 作ったものに付けるタグ
- 費用がかかる操作は、事前に伝える

## 作業が終わったら
（権限を返す、作ったものの扱い）
```

- 「管理者の権限をください」と書かない。手順 6 のように、作業ごとに要る操作を挙げる
- 本編ステージ 6 の審査資料と矛盾しないようにする

本編ステージ 3 の `review.py` で、情シス課長役に読ませる。

```sh
cd ../..
uv run 03/review.py it foundations/b3/access-request.md
```

「この依頼なら通せますか」「何が足りませんか」を聞き、直す。

## 手順 11: 自分で足す

1. **予算を CLI で作る**: `budget.json` と `notifications.json` で、手順 2 と同じ予算を CLI で作る（名前を変える）。画面で作った予算と並んで見えることを確かめ、1 つ消す

   `budget.json`:

   ```json
   {
     "BudgetName": "monthly-practice",
     "BudgetLimit": { "Amount": "10", "Unit": "USD" },
     "TimeUnit": "MONTHLY",
     "BudgetType": "COST"
   }
   ```

   `notifications.json`（`<YOUR_EMAIL>` を置き換える）:

   ```json
   [
     {
       "Notification": { "NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN", "Threshold": 80, "ThresholdType": "PERCENTAGE" },
       "Subscribers": [{ "SubscriptionType": "EMAIL", "Address": "<YOUR_EMAIL>" }]
     },
     {
       "Notification": { "NotificationType": "FORECASTED", "ComparisonOperator": "GREATER_THAN", "Threshold": 100, "ThresholdType": "PERCENTAGE" },
       "Subscribers": [{ "SubscriptionType": "EMAIL", "Address": "<YOUR_EMAIL>" }]
     }
   ]
   ```

   ```sh
   aws budgets create-budget --account-id "$ACCOUNT_ID" \
     --budget file://budget.json \
     --notifications-with-subscribers file://notifications.json
   aws budgets describe-budgets --account-id "$ACCOUNT_ID" --query 'Budgets[].BudgetName'
   ```

2. **権限が足りないときを体験する**: IAM Identity Center で、読み取りだけの権限のセット（`ReadOnlyAccess`）を作って自分に割り当て、別のプロファイル（`practice-readonly`）でログインする。手順 6 の `create-role` を実行し、どんなエラーになるか、CloudTrail にどう記録されるかを確かめる
3. **タグで費用を分ける**: Cost Explorer で、`Project` のタグで費用を絞り込めるようにする設定（コスト配分タグ）を調べ、B-4 で作るものの費用を見分けられるようにする

## 終わったら

- [ ] 練習用のアカウントのルートユーザーに MFA を付け、アクセスキーを作っていない
- [ ] 予算のアラートを、何かを作る前に作った
- [ ] IAM Identity Center のユーザーで、CLI からログインできる
- [ ] 使いたいモデルが東京で使えるか、要る権限の名前と ARN の形を、公式文書で確かめた
- [ ] 最小権限のロールを作り、模擬試験で許可・暗黙の拒否・明示的な拒否を確かめた
- [ ] CloudTrail で、自分の操作の記録を見た
- [ ] 顧客への権限の依頼文を書き、情シス課長役の意見で直した

次: [B-4 理論: デプロイ](../04-deploy/theory.md)
