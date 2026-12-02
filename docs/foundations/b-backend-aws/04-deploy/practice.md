# B-4 実践: API を ECS にデプロイし、Bedrock を呼ぶ

[理論](theory.md) を読み、確認問題に答えてから始める。

> **この章の AWS の操作は、執筆のときに実際の AWS では確かめていない**。
> コマンドとオプションの名前、JSON の形と項目の名前は確かめてあるが、結果や画面は AWS の更新で変わることがある。
> 違ったら、AWS の公式文書で確かめ、違いを `notes.md` に書く。

> **この章で作るものには、動かしている間ずっと費用がかかる**（ロードバランサーと Fargate のタスク）。
> 1 日で手順 11 の片付けまで終える。途中でやめるときも、その日のうちに片付ける。始める前に、B-3 で作った予算のアラートが有効なことを確かめる。

B-2 のイメージを ECR に置き、ECS（Fargate）でロードバランサーの後ろに動かす。まず偽物の中身で動かし、次に B-3 のロールの権限で Bedrock を呼ぶ本物に切り替える。最後に、わざと壊れた版を出して、自動で戻ることを確かめる。

この章の成果物（`practice/foundations/b4/`）:

| ファイル | 中身 |
|---|---|
| `env.sh` | この章で使う値（アカウント ID、作ったものの ID） |
| `ecr-lifecycle.json` | イメージを残す数のルール |
| `task-definition.json` | タスク定義 |
| `service.json` | サービスの定義 |
| `deploy.md` | 入れ替えと戻し方の手順（顧客の運用担当向け） |
| `notes.md` | やったこと、確かめた結果、手順の違い |

## 手順 1: 準備

前提:

- B-2 の `practice/Dockerfile` で、イメージを作れる（本物に切り替えるには、`minato/` と `data/knowledge/` を含めた版）
- B-3 で、CLI のプロファイル（`practice`）と、タスクロール `assist-api-task` を作ってある
- B-3 の手順 5 で、使うモデル ID と、要る権限の名前・ARN の形を確かめてある

```sh
export AWS_PROFILE=practice
aws sso login
colima start            # Colima の場合
cd practice
mkdir -p foundations/b4
```

この章では、作ったものの ID を何度も使う。`foundations/b4/env.sh` に書いておき、ターミナルを開き直したら `source foundations/b4/env.sh` で読み直す。

```sh
cat > foundations/b4/env.sh <<'EOF'
export AWS_PROFILE=practice
export AWS_REGION=ap-northeast-1
export ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
export REGISTRY=$ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
EOF
source foundations/b4/env.sh
```

以降の手順で ID が出てきたら、`env.sh` に `export 名前=値` を足していく。

## 手順 2: ロググループとタスク実行ロール

タスクの標準出力の流れ込み先を作る。保存期間を決める（本編ステージ 6 の「残さない」）。

```sh
aws logs create-log-group --log-group-name /minato/assist-api --tags Project=minato
aws logs put-retention-policy --log-group-name /minato/assist-api --retention-in-days 14
```

タスク実行ロール（ECS がタスクを起動するのに使う。理論 §4）を作る。信頼ポリシーは、B-3 の `trust-ecs-tasks.json` をそのまま使う。

```sh
aws iam create-role \
  --role-name assist-api-execution \
  --assume-role-policy-document file://foundations/b3/trust-ecs-tasks.json \
  --tags Key=Project,Value=minato

aws iam attach-role-policy \
  --role-name assist-api-execution \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
```

`AmazonECSTaskExecutionRolePolicy` の中身（何を許しているか）を、IAM の画面で読んで `notes.md` に書く。

B-3 でタスクロールに付けた「ログを書く権限」は、ログを `awslogs`（タスク実行ロールが送る）で送る限り、タスクロールには要らない。最小権限の考え方（B-3 理論 §4）で、残すか外すかを決め、理由を `notes.md` に書く。

## 手順 3: イメージを ECR に置く

`practice/foundations/b4/ecr-lifecycle.json`:

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "直近の 10 個のイメージだけを残す",
      "selection": { "tagStatus": "any", "countType": "imageCountMoreThan", "countNumber": 10 },
      "action": { "type": "expire" }
    }
  ]
}
```

```sh
aws ecr create-repository \
  --repository-name assist-api \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true \
  --tags Key=Project,Value=minato

aws ecr put-lifecycle-policy \
  --repository-name assist-api \
  --lifecycle-policy-text file://foundations/b4/ecr-lifecycle.json
```

- `IMMUTABLE`: 同じタグを付け直せない（理論 §8）
- `scanOnPush`: 置いたときに、既知の脆弱性を調べる

イメージを作って置く。タグは Git のコミットの短い ID にする。Fargate は ARM64 で動かすので（`task-definition.json` の `runtimePlatform`）、Apple シリコンの Mac で作ったイメージをそのまま使える（B-2 理論 §3）。

```sh
export IMAGE_TAG=$(git rev-parse --short HEAD)
echo "export IMAGE_TAG=$IMAGE_TAG" >> foundations/b4/env.sh

aws ecr get-login-password | docker login --username AWS --password-stdin $REGISTRY
docker build -t $REGISTRY/assist-api:$IMAGE_TAG .
docker push $REGISTRY/assist-api:$IMAGE_TAG

aws ecr describe-images --repository-name assist-api \
  --query 'imageDetails[].[imageTags[0],imageSizeInBytes,imageScanStatus.status]'
```

コミットしていない変更があると、タグと中身が一致しなくなる。`git status` がきれいな状態で作る。
脆弱性の調べの結果を、ECR の画面で見て `notes.md` に書く（重さごとの件数）。

## 手順 4: ネットワーク

練習では、既定の VPC のパブリックのサブネットを使う（理論 §6）。違う AZ のサブネットを 2 つ選ぶ。

```sh
export VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID \
  --query 'Subnets[].[SubnetId,AvailabilityZone]' --output table
```

表から、AZ の違う 2 つのサブネットを選び、`env.sh` に `SUBNET_1`・`SUBNET_2` として足す。

セキュリティグループを 2 つ作る（理論 §5「セキュリティグループの鎖」）。ALB には、自分の IP アドレスからだけ届くようにする。

```sh
export MY_IP=$(curl -s https://checkip.amazonaws.com)/32

export ALB_SG=$(aws ec2 create-security-group --group-name assist-api-alb \
  --description "ALB for assist-api" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr $MY_IP

export TASK_SG=$(aws ec2 create-security-group --group-name assist-api-task \
  --description "Tasks for assist-api" --vpc-id $VPC_ID --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $TASK_SG --protocol tcp --port 8000 --source-group $ALB_SG
```

`VPC_ID`・`ALB_SG`・`TASK_SG` を `env.sh` に足す。

## 手順 5: ロードバランサー

```sh
export ALB_ARN=$(aws elbv2 create-load-balancer --name assist-api \
  --type application --scheme internet-facing \
  --subnets $SUBNET_1 $SUBNET_2 --security-groups $ALB_SG \
  --tags Key=Project,Value=minato \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

export TG_ARN=$(aws elbv2 create-target-group --name assist-api \
  --protocol HTTP --port 8000 --vpc-id $VPC_ID --target-type ip \
  --health-check-path /health --health-check-interval-seconds 15 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

aws elbv2 create-listener --load-balancer-arn $ALB_ARN \
  --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG_ARN

# B-1 §6: 中の処理（Claude の呼び出し）より長く待つ
aws elbv2 modify-load-balancer-attributes --load-balancer-arn $ALB_ARN \
  --attributes Key=idle_timeout.timeout_seconds,Value=120

export ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB_ARN \
  --query 'LoadBalancers[0].DNSName' --output text)
```

- ターゲットの種類は `ip`。Fargate のタスクは、それぞれ自分の IP アドレスを持つため
- ヘルスチェックは B-1 の `/health` を、ALB が外側から呼ぶ（理論 §5）

`ALB_ARN`・`TG_ARN`・`ALB_DNS` を `env.sh` に足す。

## 手順 6: タスク定義とサービス

`practice/foundations/b4/task-definition.json`:

```json
{
  "family": "assist-api",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "runtimePlatform": { "cpuArchitecture": "ARM64", "operatingSystemFamily": "LINUX" },
  "executionRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/assist-api-execution",
  "taskRoleArn": "arn:aws:iam::<ACCOUNT_ID>:role/assist-api-task",
  "containerDefinitions": [
    {
      "name": "api",
      "image": "<ACCOUNT_ID>.dkr.ecr.ap-northeast-1.amazonaws.com/assist-api:<IMAGE_TAG>",
      "essential": true,
      "portMappings": [{ "containerPort": 8000, "protocol": "tcp" }],
      "environment": [
        { "name": "MINATO_BACKEND", "value": "fake" },
        { "name": "MINATO_PROVIDER", "value": "bedrock" },
        { "name": "AWS_REGION", "value": "ap-northeast-1" }
      ],
      "stopTimeout": 30,
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/minato/assist-api",
          "awslogs-region": "ap-northeast-1",
          "awslogs-stream-prefix": "api"
        }
      },
      "healthCheck": {
        "command": ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 10
      }
    }
  ],
  "tags": [{ "key": "Project", "value": "minato" }]
}
```

作りのポイント:

- `runtimePlatform` を ARM64 にする（手順 3）
- 2 つのロールを分けて書く（理論 §4）
- まずは `MINATO_BACKEND=fake`（偽物）で動かす。`MINATO_PROVIDER=bedrock` と `AWS_REGION` は、手順 8 で本物に切り替えたときに、本編の `minato` が Bedrock を東京で呼ぶための設定
- 秘密が 1 つも無い（理論 §7）。API キーを渡していない
- ログは `awslogs` で、手順 2 のロググループに送る
- ヘルスチェックをタスク定義に書く。ECS は Dockerfile の `HEALTHCHECK` を使わない（理論 §3）
- `stopTimeout` で、停止の合図から強制終了までの猶予を決める（B-2 理論 §5）

`practice/foundations/b4/service.json`:

```json
{
  "cluster": "minato",
  "serviceName": "assist-api",
  "taskDefinition": "assist-api",
  "desiredCount": 1,
  "launchType": "FARGATE",
  "networkConfiguration": {
    "awsvpcConfiguration": {
      "subnets": ["<SUBNET_1>", "<SUBNET_2>"],
      "securityGroups": ["<TASK_SG>"],
      "assignPublicIp": "ENABLED"
    }
  },
  "loadBalancers": [{ "targetGroupArn": "<TARGET_GROUP_ARN>", "containerName": "api", "containerPort": 8000 }],
  "healthCheckGracePeriodSeconds": 30,
  "deploymentConfiguration": {
    "maximumPercent": 200,
    "minimumHealthyPercent": 100,
    "deploymentCircuitBreaker": { "enable": true, "rollback": true }
  },
  "propagateTags": "SERVICE",
  "tags": [{ "key": "Project", "value": "minato" }]
}
```

作りのポイント:

- 2 つの AZ のサブネットに置く。タスクを 2 つにすれば、AZ が 1 つ止まっても動き続ける（手順 12）
- 練習なので、パブリック IP を付ける（`assignPublicIp`）。ECR からイメージを取り出すため（理論 §6）
- 入れ替えの設定（理論 §8）: 入れ替え中も 1 つは動かし続け、新しい版が起動に失敗し続けたら前の版に戻す

置き換えて、登録・作成する。

```sh
cd foundations/b4
sed -e "s/<ACCOUNT_ID>/$ACCOUNT_ID/g" -e "s/<IMAGE_TAG>/$IMAGE_TAG/g" task-definition.json > /tmp/td.json
sed -e "s/<SUBNET_1>/$SUBNET_1/" -e "s/<SUBNET_2>/$SUBNET_2/" -e "s/<TASK_SG>/$TASK_SG/" \
    -e "s|<TARGET_GROUP_ARN>|$TG_ARN|" service.json > /tmp/svc.json
cd ../..

aws ecs create-cluster --cluster-name minato --tags key=Project,value=minato
aws ecs register-task-definition --cli-input-json file:///tmp/td.json --query 'taskDefinition.revision'
aws ecs create-service --cli-input-json file:///tmp/svc.json --query 'service.status'

aws ecs wait services-stable --cluster minato --services assist-api
aws elbv2 describe-target-health --target-group-arn $TG_ARN \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State]'
```

`healthy` になったら、ALB を通して呼ぶ。

```sh
curl -s http://$ALB_DNS/health
curl -s -X POST http://$ALB_DNS/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": "GX-2410 でエラーが出ます"}'
```

確かめること（`notes.md` に書く）:

- 自分の IP 以外から届かないこと（スマートフォンのモバイル回線など、別の回線から開いてみる）
- タスクの IP アドレスに直接 `:8000` で届かないこと（タスクのパブリック IP は ECS の画面で見られる）
- CloudWatch Logs に、B-1 のリクエスト ID 付きのログが出ていること（`aws logs tail /minato/assist-api --since 10m`）

## 手順 7: Bedrock の準備を確かめる

本物に切り替える前に、B-3 の手順 5 で確かめたことを、もう一度見直す。

- 使うモデルが東京で使えるようになっている（利用の申請が要るなら済んでいる）
- 本編の `minato/llm.py` の `model_id()` が作るモデル ID（`anthropic.claude-...`）が、Bedrock で使う ID と一致している。地域をまたぐ推論のプロファイルを使う場合などで ID の形が違えば、`llm.py` を直してイメージを作り直す
- タスクロール `assist-api-task` の権限が、そのモデルの ARN と操作名に合っている

## 手順 8: 本物に切り替える（費用あり）

`task-definition.json` の `MINATO_BACKEND` を `minato` にして、新しい版を登録し、サービスを更新する。

```sh
sed -e "s/<ACCOUNT_ID>/$ACCOUNT_ID/g" -e "s/<IMAGE_TAG>/$IMAGE_TAG/g" \
    -e 's/"value": "fake"/"value": "minato"/' foundations/b4/task-definition.json > /tmp/td.json
REVISION=$(aws ecs register-task-definition --cli-input-json file:///tmp/td.json --query 'taskDefinition.revision' --output text)
aws ecs update-service --cluster minato --service assist-api --task-definition assist-api:$REVISION --query 'service.taskDefinition'
aws ecs wait services-stable --cluster minato --services assist-api

curl -s -X POST http://$ALB_DNS/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": "佐藤花子です。GX-2410 で E11 が出ます"}'
```

- 分類の結果が返れば、タスクロールの権限で Bedrock を呼べている。**API キーはどこにも無い**
- `AccessDenied` などのエラーなら、B-1 の決めた形の応答（`upstream_unavailable` か `internal_error`）が返り、CloudWatch Logs に原因が出る。リクエスト ID でログを探し、B-3 の手順 5〜6 に戻って権限を直す
- 入れ替えの間に `curl` を繰り返し、止まらずに答え続けるかを見る（理論 §8）

入れ替えの経過を見る。

```sh
aws ecs describe-services --cluster minato --services assist-api \
  --query 'services[0].events[:8].[createdAt,message]' --output table
```

## 手順 9: 壊れた版を出して、戻ることを確かめる

わざと起動しない版を出す。起動のコマンドを、存在しないモジュールに変える。

```sh
sed -e "s/<ACCOUNT_ID>/$ACCOUNT_ID/g" -e "s/<IMAGE_TAG>/$IMAGE_TAG/g" \
    -e 's/"value": "fake"/"value": "minato"/' foundations/b4/task-definition.json \
  | python3 -c '
import json, sys
td = json.load(sys.stdin)
td["containerDefinitions"][0]["command"] = ["uvicorn", "foundations.b1.no_such_module:app", "--host", "0.0.0.0", "--port", "8000"]
print(json.dumps(td))' > /tmp/td-broken.json
BROKEN=$(aws ecs register-task-definition --cli-input-json file:///tmp/td-broken.json --query 'taskDefinition.revision' --output text)
aws ecs update-service --cluster minato --service assist-api --task-definition assist-api:$BROKEN --query 'service.taskDefinition'
```

数分おきに次を見る。

```sh
aws ecs describe-services --cluster minato --services assist-api \
  --query 'services[0].[taskDefinition,deployments[].[status,rolloutState,taskDefinition]]'
curl -s http://$ALB_DNS/health
```

- 入れ替えの間も、前の版のタスクが答え続けるか（`minimumHealthyPercent: 100`）
- しばらくすると、入れ替えが失敗と判定され、前の版に戻るか（`deploymentCircuitBreaker`）
- 戻るまでにかかった時間

結果を `notes.md` に書く。戻らない場合は、自分で前の版を指定して戻す（`aws ecs update-service ... --task-definition assist-api:$REVISION`）。

## 手順 10: 入れ替えと戻し方の手順を書く

`practice/foundations/b4/deploy.md` に、ミナトホームの運用担当が自分でできる、入れ替えと戻し方の手順を書く。本編ステージ 6 の `runbook.md` の「変更」の節から参照する。

- イメージを作って ECR に置く（タグの付け方）
- 新しいタスク定義の版を登録し、サービスを更新する
- うまくいったかを確かめる（どこを見るか）
- 戻す（前の版の番号の調べ方と、指定の仕方）
- 入れ替えてよい時間帯と、承認する人（本編ステージ 6）

コマンドまで書く。手順 8・9 で実際に打ったコマンドがもとになる。

## 手順 11: 片付ける（その日のうちに）

作った順の逆に消す（理論 §9）。

```sh
source foundations/b4/env.sh

# サービス（タスクを 0 にしてから消す）
aws ecs update-service --cluster minato --service assist-api --desired-count 0 >/dev/null
aws ecs delete-service --cluster minato --service assist-api --force >/dev/null
aws ecs wait services-inactive --cluster minato --services assist-api

# タスク定義の版をすべて登録解除し、クラスターを消す
for td in $(aws ecs list-task-definitions --family-prefix assist-api --query 'taskDefinitionArns[]' --output text); do
  aws ecs deregister-task-definition --task-definition $td >/dev/null
done
aws ecs delete-cluster --cluster minato >/dev/null

# ロードバランサー（リスナーも一緒に消える）とターゲットグループ
aws elbv2 delete-load-balancer --load-balancer-arn $ALB_ARN
aws elbv2 wait load-balancers-deleted --load-balancer-arns $ALB_ARN
aws elbv2 delete-target-group --target-group-arn $TG_ARN

# セキュリティグループ（タスク → ALB の順。ネットワークの部品が外れるまで数分かかることがある）
aws ec2 delete-security-group --group-id $TASK_SG
aws ec2 delete-security-group --group-id $ALB_SG

# イメージとリポジトリ、ロググループ
aws ecr delete-repository --repository-name assist-api --force >/dev/null
aws logs delete-log-group --log-group-name /minato/assist-api

# タスク実行ロール（タスクロールは B-3 の手順 9 で消す）
aws iam detach-role-policy --role-name assist-api-execution \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam delete-role --role-name assist-api-execution

colima stop    # Colima の場合
```

最後に、AWS の画面の「Billing and Cost Management」で、翌日に費用を確かめる。`Project=minato` のタグで絞り込めるようにしてあれば（B-3 の手順 11）、この章の費用だけを見られる。

B-5 に続けて進む場合も、いったん片付ける。B-5 では、同じ構成を Terraform で作り直す。

## 手順 12: 自分で足す

1. **2 つの AZ で動かす**: `desiredCount` を 2 にし、タスクが 2 つの AZ に分かれて置かれることを確かめる。片方のタスクを手で止め（`aws ecs stop-task`）、その間も ALB が答え続けることと、サービスが新しいタスクを起動し直すことを確かめる
2. **本番の形の費用を見積もる**: プライベートのサブネットに置く 2 つの形（NAT ゲートウェイ、VPC エンドポイント）について、AWS の料金の計算ツールで、月の費用を見積もる。つなぐ先（ECR、CloudWatch Logs、Bedrock）ごとに、要るエンドポイントを調べる
3. **HTTPS で受ける**: 自分のドメインを持っていれば、AWS Certificate Manager で証明書を発行し、443 のリスナーを足して、80 は 443 に転送する。持っていなければ、手順だけを `notes.md` に書く

## 終わったら

- [ ] 2 つのロールを分け、タスク実行ロールの権限の中身を読んだ
- [ ] タグの上書きを禁止した ECR に、コミットの ID のタグでイメージを置き、脆弱性の調べの結果を見た
- [ ] セキュリティグループの鎖で、自分の IP から ALB へ、ALB からタスクへだけ届くことを確かめた
- [ ] 偽物で動かしてから本物に切り替え、API キー無しで Bedrock を呼べた
- [ ] 壊れた版を出して、前の版に戻ることを確かめた
- [ ] 入れ替えと戻し方の手順を、運用担当向けに書いた
- [ ] その日のうちに片付け、翌日に費用を確かめた

次: [B-5 理論: インフラをコードにする（Terraform）](../05-terraform/theory.md)
