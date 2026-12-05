# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：  Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3KIAZBUYDNCQK(aie2026-exercises)
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T10:02:00.187000+00:00 2026/12/05/[$LATEST]0035d1ac31b04a28ad24b06d0710e81f Using model: us.amazon.nova-lite-v1:0
2026-12-05T10:02:02.237000+00:00 2026/12/05/[$LATEST]0035d1ac31b04a28ad24b06d0710e81f Bedrock response: {"output": {"message": {"content": [{"text": "Terraformは、クラウドサービスやオンプレミスのインフラストラクチャを自動化するためのツールです。開発者がコードを用いてインフラを記述し、そのコードをもとにTerraformがインフラを自動的に作成、更新、削除します。\n\n主な特徴：\n1. **デクララティブな設定**：インフラをコード（主にHCLと呼ばれるTerraformの独自言語）で記述します。\n2. **プロバイダー対応**：Amazon Web Services (AWS)、Microsoft Azure、Google Cloud Platform (GCP) など多くのクラウドサービスに対応。\n3. **状態管理**：インフラの状態を追跡し、変更を適用します。\n4. **モジュール化**：コードを再利用可能にし、管理を容易にします。\n\n簡潔にまとめると、Terraformはインフラストラクチャの自動化と管理を可能にするツールです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 204, "totalTokens": 217, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T10:02:02.249000+00:00 2026/12/05/[$LATEST]0035d1ac31b04a28ad24b06d0710e81f REPORT RequestId: 6ad83661-56a8-4fa2-b724-94e8f378dc7e Duration: 3799.02 ms Billed Duration: 4120 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 320.21 ms
```

- 気づき・疑問：  Terraformを利用することで、36個ものAWSリソースを個別に設定することなく、一括で構築できることに驚いた。また、実際にチャットアプリを公開し、AIから回答が返ってくることを確認できた。ログインしていない状態ではAPIへのアクセスが拒否されることや、ログからトークン数や処理時間を確認できることも学んだ。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：構築したチャットアプリの動作確認、公開範囲の確認、AWSリソースの構成確認、月額利用料金の試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
【動作】
実行日時：2026年12月5日19時02分
使用モデル：us.amazon.nova-lite-v1:0
入力トークン数：13
出力トークン数：204
合計トークン数：217
Lambdaの処理時間：3799.02 ms
最大メモリ使用量：90 MB

【公開範囲】
チャット画面はインターネット上に公開されているが、登録されたユーザーのみチャット機能を利用できる。未認証でAPIにアクセスした際にはHTTP/2 401が返された。また、利用者自身による新規登録は禁止されている。

【構成】
terraform state listを実行し、AWSリソースの構成を確認した。
CloudFront：チャット画面の配信
S3：フロントエンドの保存
Cognito：ユーザー認証
API Gateway：APIリクエストの受付
Lambda：チャットの処理
Bedrock：AIによる回答生成
CloudWatch：実行ログの記録
IAM：アクセス権限の管理
また、Terraformのstateは別のS3バケットで管理されている。

【月額試算】
100人が1日10回、月20日利用すると仮定した。
月間質問数：100×10×20＝20000回
1000トークンあたりの料金は、入力0.00006ドル、出力0.00024ドルとした。

入力料金：20000×13÷1000×0.00006＝0.0156ドル
出力料金：20000×204÷1000×0.00024＝0.9792ドル
合計：0.9948ドル/月

1ドル150円と仮定すると、約149円/月となる。
なお、1回の質問の実測値を用いた概算であり、無料枠やBedrock以外のサービスの料金は考慮していない。

- AI ツールを使った箇所と、自分で確かめた範囲：  ChatGPTを利用してコマンドの意味やAWSサービスの役割を確認し、月額料金の計算を行った。コマンドの実行、チャットアプリの動作確認、ログやリソース一覧の取得は自分で行った。
- 気づき・疑問：  チャットアプリを動かすために多くのAWSサービスが連携していることが分かった。また、ログから実際のトークン数を取得することで、利用料金を具体的に見積もれることが印象に残った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。