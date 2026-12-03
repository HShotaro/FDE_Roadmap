# B-5 実践: B-4 の構成を Terraform で作り直す

[理論](theory.md) を読み、確認問題に答えてから始める。

> **この章は、執筆のときに `plan`・`apply` を実行しておらず、実際の AWS でも確かめていない**。
> 確かめたのは、この本文のコード（手順 11 の `backend "s3"` を足した形も）が `terraform init -backend=false`・`fmt -check`・`validate` を通ること（Terraform 1.17.3、AWS プロバイダー 6.74.0。2026 年 12 月）と、使う AWS CLI のコマンドとオプションの名前だけ。
> `validate` は AWS につながずに、書き方・参照・項目の名前と型を確かめる。権限の不足や AWS の側の制約は、`plan`・`apply` で初めて分かる。エラーや想定と違う結果が出たら、エラーの文と Terraform の AWS プロバイダーの文書で直し、直したことを `notes.md` に書く。

> **作った構成には、動かしている間ずっと費用がかかる**（B-4 と同じ）。1 日で手順 12 の片付けまで終える。

B-4 で CLI のコマンドを 1 つずつ打って作った構成（ECR、ロール、セキュリティグループ、ロードバランサー、ECS）を、Terraform のコードで作り直す。
`plan` を読んでから `apply` する流れ、手作業での変更（ドリフト）、状態ファイルの扱いを体験し、最後に 1 つのコマンドで片付ける。

この章の成果物（`practice/foundations/b5/`）:

| ファイル | 中身 |
|---|---|
| `versions.tf` | Terraform とプロバイダーの版、共通のタグ |
| `variables.tf` | 外から渡す値 |
| `iam.tf` | 2 つのロール |
| `network.tf` | セキュリティグループとロードバランサー |
| `ecs.tf` | ログ、ECR、ECS |
| `outputs.tf` | 作ったあとに知りたい値 |
| `terraform.tfvars.example` | 値の見本（`terraform.tfvars` にコピーして使う） |
| `.terraform.lock.hcl` | プロバイダーの版の固定（`init` で作られる。リポジトリに入れる） |
| `README.md` | 顧客の運用担当向けの、構成の説明 |
| `notes.md` | `plan` で読んだこと、確かめた結果 |

## 手順 1: 準備

- B-4 の構成を片付けてある（名前は違うので重なりはしないが、費用を二重に払わないため）
- B-3 で CLI で作ったタスクロール `assist-api-task` は、この章では使わない（Terraform で作り直す）。B-3 の手順 9 で消してよい
- B-3 の手順 5 で、使うモデルの ARN を確かめてある

```sh
export AWS_PROFILE=practice
aws sso login
colima start            # Colima の場合
```

Terraform を入れる。利用条件（ライセンス）を確かめ、会社の方針に合う方を選ぶ（理論 §10）。

```sh
brew install hashicorp/tap/terraform     # Terraform
terraform version
```

OpenTofu を使う場合は `brew install opentofu` で入れ、以下の `terraform` を `tofu` に読み替える。

## 手順 2: コードを置く

```sh
cd practice
mkdir -p foundations/b5
```

`.gitignore` に足す（理論 §4）。`.terraform.lock.hcl` は入れる（除外しない）。

```gitignore
practice/foundations/b5/.terraform/
practice/foundations/b5/*.tfstate
practice/foundations/b5/*.tfstate.*
practice/foundations/b5/terraform.tfvars
practice/foundations/b5/plan.bin
```

`practice/foundations/b5/versions.tf`:

```hcl
terraform {
  required_version = ">= 1.10"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }

  # 練習の最初は、状態ファイルを手元に置く（terraform.tfstate）。
  # 手順 11 で、S3 に置く形（チームで使う形）に移す。
}

provider "aws" {
  region = var.region

  # ここで作るすべての資源に、同じタグを付ける
  default_tags {
    tags = {
      Project   = var.project
      ManagedBy = "terraform"
    }
  }
}
```

- Terraform とプロバイダーの版を固定する（理論 §9）。`required_version` の 1.10 は、手順 11 で S3 だけで鍵をかけるのに要る版
- `default_tags` で、作るものすべてに `Project` と `ManagedBy` のタグを付ける（理論 §7）

`practice/foundations/b5/variables.tf`:

```hcl
variable "region" {
  description = "使うリージョン"
  type        = string
  default     = "ap-northeast-1"
}

variable "project" {
  description = "資源の名前とタグに使う、案件の名前"
  type        = string
  default     = "minato"
}

variable "allowed_cidr" {
  description = "ロードバランサーに届いてよい IP アドレスの範囲（練習では自分の IP/32）"
  type        = string
}

variable "image_tag" {
  description = "動かすイメージのタグ（Git のコミットの短い ID）"
  type        = string
}

variable "desired_count" {
  description = "動かし続けるタスクの数。イメージを置く前は 0 にする"
  type        = number
  default     = 0
}

variable "backend" {
  description = "API の中身。fake（偽物）か minato（本物）"
  type        = string
  default     = "fake"

  validation {
    condition     = contains(["fake", "minato"], var.backend)
    error_message = "backend は fake か minato のどちらか。"
  }
}

variable "model_arns" {
  description = "タスクが呼んでよいモデルの ARN（B-3 の手順 5 で確かめたもの）"
  type        = list(string)
}
```

- 環境ごとに変わる値を変数にする。`backend` には `validation` を付け、間違った値を `plan` の前に止める（理論 §7）
- `desired_count` の既定は 0。イメージを置く前にサービスを作るため（理論 §6）

`practice/foundations/b5/iam.tf`:

```hcl
data "aws_caller_identity" "current" {}

# 誰が引き受けてよいか: 自分のアカウントの ECS のタスクだけ（B-3 の trust-ecs-tasks.json と同じ）
data "aws_iam_policy_document" "ecs_tasks_trust" {
  statement {
    actions = ["sts:AssumeRole"]

    principals {
      type        = "Service"
      identifiers = ["ecs-tasks.amazonaws.com"]
    }

    condition {
      test     = "StringEquals"
      variable = "aws:SourceAccount"
      values   = [data.aws_caller_identity.current.account_id]
    }
  }
}

# タスク実行ロール: ECS がタスクを起動するのに使う（B-4 理論 §4）
resource "aws_iam_role" "execution" {
  name               = "${var.project}-assist-api-execution"
  assume_role_policy = data.aws_iam_policy_document.ecs_tasks_trust.json
}

resource "aws_iam_role_policy_attachment" "execution" {
  role       = aws_iam_role.execution.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}

# タスクロール: コンテナの中のプログラムが使う。決めたモデルを呼ぶことだけを許す
resource "aws_iam_role" "task" {
  name               = "${var.project}-assist-api-task"
  assume_role_policy = data.aws_iam_policy_document.ecs_tasks_trust.json
}

data "aws_iam_policy_document" "task" {
  statement {
    sid       = "InvokeClaudeModels"
    actions   = ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"]
    resources = var.model_arns
  }
}

resource "aws_iam_role_policy" "task" {
  name   = "invoke-bedrock"
  role   = aws_iam_role.task.id
  policy = data.aws_iam_policy_document.task.json
}
```

- B-3 の JSON（`trust-ecs-tasks.json`、`task-permissions.json`）と同じ中身を、`aws_iam_policy_document` で書く。JSON を手で書くより、書き間違いに `plan` の前に気づきやすい
- アカウント ID は、データ（`aws_caller_identity`）から読む。コードに書かない
- タスクロールには、B-4 の手順 2 で考えた「ログを書く権限」を入れていない（`awslogs` を使う限り要らない）

`practice/foundations/b5/network.tf`:

```hcl
# 練習では、既定の VPC のパブリックのサブネットを使う（B-4 理論 §6）
data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}

# --- ロードバランサー用 ---
resource "aws_security_group" "alb" {
  name        = "${var.project}-assist-api-alb"
  description = "ALB for assist-api"
  vpc_id      = data.aws_vpc.default.id
}

resource "aws_vpc_security_group_ingress_rule" "alb_http" {
  security_group_id = aws_security_group.alb.id
  description       = "HTTP from allowed range only"
  cidr_ipv4         = var.allowed_cidr
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
}

# Terraform で作るセキュリティグループには、外へ出る規則が付かない。要る出口を書く
resource "aws_vpc_security_group_egress_rule" "alb_to_tasks" {
  security_group_id            = aws_security_group.alb.id
  description                  = "To tasks"
  referenced_security_group_id = aws_security_group.task.id
  ip_protocol                  = "tcp"
  from_port                    = 8000
  to_port                      = 8000
}

# --- タスク用 ---
resource "aws_security_group" "task" {
  name        = "${var.project}-assist-api-task"
  description = "Tasks for assist-api"
  vpc_id      = data.aws_vpc.default.id
}

resource "aws_vpc_security_group_ingress_rule" "task_from_alb" {
  security_group_id            = aws_security_group.task.id
  description                  = "From ALB only"
  referenced_security_group_id = aws_security_group.alb.id
  ip_protocol                  = "tcp"
  from_port                    = 8000
  to_port                      = 8000
}

# タスクは、ECR からイメージを取り出し、Bedrock と CloudWatch Logs を呼ぶ（HTTPS）
resource "aws_vpc_security_group_egress_rule" "task_https" {
  security_group_id = aws_security_group.task.id
  description       = "HTTPS to AWS services"
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 443
  to_port           = 443
}

# --- ロードバランサー ---
resource "aws_lb" "api" {
  name               = "${var.project}-assist-api"
  load_balancer_type = "application"
  internal           = false
  security_groups    = [aws_security_group.alb.id]
  subnets            = data.aws_subnets.default.ids
  idle_timeout       = 120 # B-1 §6: 中の処理より長く待つ
}

resource "aws_lb_target_group" "api" {
  name        = "${var.project}-assist-api"
  port        = 8000
  protocol    = "HTTP"
  vpc_id      = data.aws_vpc.default.id
  target_type = "ip"

  health_check {
    path     = "/health"
    interval = 15
    matcher  = "200"
  }
}

resource "aws_lb_listener" "http" {
  load_balancer_arn = aws_lb.api.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.api.arn
  }
}
```

- 既定の VPC とサブネットは、作らずに読む（データ）
- セキュリティグループの規則は、規則ごとの資源（`aws_vpc_security_group_ingress_rule` など）で書く
- **Terraform で作ったセキュリティグループには、外へ出る規則が付かない**。CLI や画面で作ると「すべて許す」が最初から付くが、Terraform では消える。要る出口（ALB からタスクへ、タスクから AWS のサービスへの HTTPS）を書く。書き忘れると、タスクが ECR からイメージを取り出せない
- ALB とタスクのセキュリティグループは、互いを参照する。規則を別の資源にしているので、循環にならない

`practice/foundations/b5/ecs.tf`:

```hcl
resource "aws_cloudwatch_log_group" "api" {
  name              = "/${var.project}/assist-api"
  retention_in_days = 14
}

resource "aws_ecr_repository" "api" {
  name                 = "${var.project}-assist-api"
  image_tag_mutability = "IMMUTABLE"
  force_delete         = true # 練習用。本番では消すときにイメージごと消えないよう、外す

  image_scanning_configuration {
    scan_on_push = true
  }
}

resource "aws_ecr_lifecycle_policy" "api" {
  repository = aws_ecr_repository.api.name
  policy = jsonencode({
    rules = [{
      rulePriority = 1
      description  = "直近の 10 個のイメージだけを残す"
      selection    = { tagStatus = "any", countType = "imageCountMoreThan", countNumber = 10 }
      action       = { type = "expire" }
    }]
  })
}

resource "aws_ecs_cluster" "this" {
  name = var.project
}

resource "aws_ecs_task_definition" "api" {
  family                   = "${var.project}-assist-api"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "512"
  memory                   = "1024"
  execution_role_arn       = aws_iam_role.execution.arn
  task_role_arn            = aws_iam_role.task.arn

  runtime_platform {
    cpu_architecture        = "ARM64"
    operating_system_family = "LINUX"
  }

  container_definitions = jsonencode([{
    name         = "api"
    image        = "${aws_ecr_repository.api.repository_url}:${var.image_tag}"
    essential    = true
    portMappings = [{ containerPort = 8000, protocol = "tcp" }]
    environment = [
      { name = "MINATO_BACKEND", value = var.backend },
      { name = "MINATO_PROVIDER", value = "bedrock" },
      { name = "AWS_REGION", value = var.region },
    ]
    stopTimeout = 30
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.api.name
        "awslogs-region"        = var.region
        "awslogs-stream-prefix" = "api"
      }
    }
    healthCheck = {
      command     = ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health', timeout=2)"]
      interval    = 30
      timeout     = 5
      retries     = 3
      startPeriod = 10
    }
  }])
}

resource "aws_ecs_service" "api" {
  name            = "assist-api"
  cluster         = aws_ecs_cluster.this.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = var.desired_count
  launch_type     = "FARGATE"

  network_configuration {
    subnets          = data.aws_subnets.default.ids
    security_groups  = [aws_security_group.task.id]
    assign_public_ip = true
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.api.arn
    container_name   = "api"
    container_port   = 8000
  }

  health_check_grace_period_seconds  = 30
  deployment_minimum_healthy_percent = 100
  deployment_maximum_percent         = 200

  deployment_circuit_breaker {
    enable   = true
    rollback = true
  }

  propagate_tags = "SERVICE"

  # リスナーができる前にサービスを作ると、ターゲットグループがロードバランサーにつながっておらず失敗する
  depends_on = [aws_lb_listener.http]
}
```

- B-4 の `task-definition.json` と `service.json` と同じ中身。タスク定義のコンテナの部分は、`jsonencode` で書く
- イメージの場所は、ECR の資源から組み立てる（`aws_ecr_repository.api.repository_url`）。アカウント ID を手で埋めない
- サービスは、リスナーができてから作る（`depends_on`）。ターゲットグループがロードバランサーにつながる前にサービスを作ると、失敗する

`practice/foundations/b5/outputs.tf`:

```hcl
output "alb_url" {
  description = "API の URL"
  value       = "http://${aws_lb.api.dns_name}"
}

output "ecr_repository_url" {
  description = "イメージを置く場所（docker push の先）"
  value       = aws_ecr_repository.api.repository_url
}

output "task_definition_revision" {
  description = "いま登録されているタスク定義の版"
  value       = aws_ecs_task_definition.api.revision
}
```

## 手順 3: 初期化と検査

```sh
cd foundations/b5
terraform init
terraform fmt -check -diff
terraform validate
```

- `init` で AWS のプロバイダーが取り込まれ、`.terraform.lock.hcl` ができる
- `fmt -check` で書き方の揃いを、`validate` で書き方と参照の正しさを確かめる。エラーが出たら、文を読んで直す（冒頭の注意）

## 手順 4: 最初の `plan`

`terraform.tfvars.example` を `terraform.tfvars` にコピーして、値を入れる。

`practice/foundations/b5/terraform.tfvars.example`:

```hcl
# terraform.tfvars にコピーして値を入れる。terraform.tfvars はリポジトリに入れない（自分の IP アドレスが入るため）

allowed_cidr  = "203.0.113.10/32" # 自分の IP アドレス/32（curl -s https://checkip.amazonaws.com で調べる）
image_tag     = "abc1234"         # git rev-parse --short HEAD
desired_count = 0                 # 最初は 0。イメージを置いてから 1 にする
backend       = "fake"            # fake か minato

model_arns = [
  "arn:aws:bedrock:ap-northeast-1::foundation-model/（使うモデル ID）",
  "arn:aws:bedrock:ap-northeast-1::foundation-model/（断られたときに切り替えるモデル ID）",
]
```

```sh
cp terraform.tfvars.example terraform.tfvars
# allowed_cidr、image_tag、model_arns を書き換える
```

**`plan` の前に**、作られる資源の数を予想して `notes.md` に書く。`.tf` の `resource` の数を数える（`data` は作らないので数えない）。

```sh
terraform plan -out=plan.bin
```

最後の行の数（`Plan: N to add, 0 to change, 0 to destroy.`）が予想と合っているかを確かめる（理論 §5）。合わなければ、どれを数え違えたかを探す。

## 手順 5: 作る

```sh
terraform apply plan.bin
terraform output
```

`desired_count` が 0 なので、サービスはできるが、タスクは起動しない。

確かめること（`notes.md` に書く）:

- AWS の画面で、作られたものに `Project=minato` と `ManagedBy=terraform` のタグが付いているか
- もう一度 `terraform plan` を実行すると、何も変わらないこと（`No changes.`）。理論 §2 の「2 回実行しても変わらない」

## 手順 6: イメージを置いて、タスクを起動する

B-4 の手順 3 と同じように、イメージを作って ECR に置く。置き場所は `terraform output` から取る。

```sh
cd ../..
REPO=$(terraform -chdir=foundations/b5 output -raw ecr_repository_url)
IMAGE_TAG=$(git rev-parse --short HEAD)
aws ecr get-login-password | docker login --username AWS --password-stdin ${REPO%%/*}
docker build -t $REPO:$IMAGE_TAG .
docker push $REPO:$IMAGE_TAG
cd foundations/b5
```

`terraform.tfvars` の `image_tag` を、置いたタグに合わせる。`desired_count` を 1 にする。

```sh
terraform plan -out=plan.bin
```

`plan` を読む。

- タスク定義は `-/+`（作り直し）、サービスは `~`（その場で変える）になるはず。タスク定義が作り直しになる理由（`forces replacement` の行）を `notes.md` に書く（理論 §5）
- イメージのタグが手順 4 と同じなら、タスク定義は変わらず、サービスの `desired_count` だけが変わる

```sh
terraform apply plan.bin
aws ecs wait services-stable --cluster minato --services assist-api
curl -s $(terraform output -raw alb_url)/health
curl -s -X POST $(terraform output -raw alb_url)/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": "GX-2410 でエラーが出ます"}'
```

## 手順 7: 本物に切り替える（費用あり）

`terraform.tfvars` の `backend` を `minato` にする。

```sh
terraform plan -out=plan.bin     # タスク定義の -/+ と、サービスの ~ を確かめる
terraform apply plan.bin
aws ecs wait services-stable --cluster minato --services assist-api
curl -s -X POST $(terraform output -raw alb_url)/v1/classify \
  -H 'Content-Type: application/json' \
  -d '{"text": "佐藤花子です。GX-2410 で E11 が出ます"}'
```

B-4 の手順 8 と同じ結果になれば、手作業の構成を、コードで同じように作り直せている。
`backend = "fak"` のように間違えて `plan` を実行し、`validation` で止まることも確かめる。

## 手順 8: ドリフトを起こして直す

AWS の画面で、2 つを手作業で変える（理論 §8）。

1. CloudWatch Logs のロググループ `/minato/assist-api` の保存期間を、14 日から 30 日に変える
2. ECS のサービス `assist-api` のタスクの数を、1 から 2 に変える

```sh
terraform plan
```

`plan` が、2 つとも **コードの姿（14 日、1 つ）に戻そうとする** ことを確かめる。

それぞれについて、手作業の変更を「残す」か「戻す」かを決める。

- 残すなら、コード（`ecs.tf` の `retention_in_days`、`terraform.tfvars` の `desired_count`）を書き換えてから `plan`。変更が無くなることを確かめる
- 戻すなら、そのまま `apply`

決めたことと理由を `notes.md` に書く。手作業の変更を残すなら、**コードに反映しない限り、次の `apply` で消える** ことも書く。

## 手順 9: 状態ファイルを読む

```sh
terraform state list
terraform state show aws_ecs_service.api
```

- Terraform が管理しているもの（資源とデータ）の一覧と、1 つの資源の記録を見る
- `terraform.tfstate` をエディタで開き、何が書かれているかを見る。リポジトリに入れてはいけない理由を、中身から説明して `notes.md` に書く（理論 §4）。開くだけで、書き換えない

## 手順 10: 構成の説明を書く

`practice/foundations/b5/README.md` に、ミナトホームの運用担当向けの、構成の説明を書く（理論 §10）。

- 何がどのファイルにあるか
- 値の渡し方（`terraform.tfvars` の項目と意味）
- 変更の流れ（`plan -out` → 読む → `apply`）と、`plan` で特に気をつける印
- 状態ファイルの場所と、触ってよい人
- イメージを入れ替えるとき（手順 6 の流れ）と、前の版に戻すとき（`image_tag` を前のタグにして `apply`）
- 画面で手作業で変えないという決まり

## 手順 11: 状態ファイルを S3 に移す（チームで使う形）

状態ファイルを、手元から S3 に移す（理論 §4）。

状態ファイルを置くバケットを作る。バケットの名前は世界で一意なので、アカウント ID を入れる。版の管理を有効にし、状態ファイルを壊したときに前の版に戻せるようにする。

```sh
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
STATE_BUCKET=minato-tfstate-$ACCOUNT_ID
aws s3api create-bucket --bucket $STATE_BUCKET \
  --create-bucket-configuration LocationConstraint=ap-northeast-1
aws s3api put-bucket-versioning --bucket $STATE_BUCKET \
  --versioning-configuration Status=Enabled
```

状態ファイルのバケットは、Terraform で管理する構成の外に作る。構成の中に入れると、`destroy` で状態ファイルの置き場所ごと消える。

`versions.tf` の `terraform` の中に、置き場所を足す（`<STATE_BUCKET>` を置き換える。ここには変数を使えない）。

```hcl
  backend "s3" {
    bucket       = "<STATE_BUCKET>"
    key          = "minato/assist-api/terraform.tfstate"
    region       = "ap-northeast-1"
    use_lockfile = true
    encrypt      = true
  }
```

```sh
terraform init -migrate-state
terraform plan       # No changes. になること
```

`init` が、手元の状態ファイルを S3 に移してよいかを聞くので、`yes` と答える。移ったあと、手元の `terraform.tfstate` の中身が空になっていることを確かめる。

2 つのターミナルで同時に `terraform plan` を実行し、片方が鍵で待たされる（または止まる）ことを確かめる。

## 手順 12: 片付ける

```sh
terraform plan -destroy
terraform destroy
```

- `plan -destroy` で、消えるものの数が、手順 4 で作った数と合っているかを確かめる
- B-4 では 15 行ほどのコマンドを順に打った片付けが、1 つのコマンドで済む。順番は Terraform が決める（理論 §2）

消え残りが無いかを確かめる。

```sh
aws ecs list-clusters --query 'clusterArns'
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName'
aws ecr describe-repositories --query 'repositories[].repositoryName'
```

最後に、状態ファイルのバケットを消す。版の管理を有効にしたバケットは、古い版も含めて空にしないと消せない。AWS の画面の S3 で、バケットを選んで「空にする」を実行してから、消す。

```sh
aws s3api delete-bucket --bucket $STATE_BUCKET
colima stop    # Colima の場合
```

翌日に、Billing and Cost Management で費用を確かめる。

## 手順 13: 自分で足す

1. **消せないようにする**: `aws_cloudwatch_log_group.api` に `lifecycle { prevent_destroy = true }` を付けて `terraform plan -destroy` を実行し、止まることを確かめる（理論 §9）。確かめたら外す
2. **モジュールにする**: `network.tf` の中身を `modules/network/` に移し、入力（VPC、許す IP）と出力（ターゲットグループの ARN、タスクのセキュリティグループの ID）を決めて、モジュールとして呼ぶ。`terraform plan` で、作り直し（`-/+`）が出ないように移す方法（`moved` ブロック）を調べて使う
3. **検証と本番を分ける**: `terraform.tfvars` を環境ごと（`staging.tfvars`、`production.tfvars`）に分け、状態ファイルの `key` も環境ごとに分ける方法を考え、`README.md` に書く

## 終わったら

- [ ] `init`・`fmt`・`validate` を通した（直したことがあれば書いた）
- [ ] 作られる資源の数を `plan` の前に予想し、合っているかを確かめた
- [ ] タスクの数を 0 で作り、イメージを置いてから 1 にする段階を踏んだ
- [ ] タスク定義が作り直し（`-/+`）になる理由を、`plan` から読み取った
- [ ] ドリフトを起こし、残すか戻すかを決めてコードに反映した
- [ ] 状態ファイルの中身を見て、リポジトリに入れない理由を説明できる
- [ ] 状態ファイルを S3 に移し、鍵がかかることを確かめた
- [ ] 運用担当向けの構成の説明を書いた
- [ ] `destroy` で片付け、消え残りが無いこと、翌日の費用を確かめた

次: [B-6 理論: 運用](../06-operations/theory.md)
