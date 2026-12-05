# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-3b08522a88c70becb7752d3e73"
- STEP 4 の `cloudfront_distribution_id`：E378HRXX5PE7LC
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T13:02:20.667000+00:00 2026/12/03/[$LATEST]24989440e85d4602aff420db26a9adbf Using model: us.amazon.nova-lite-v1:0
2026-12-03T13:02:21.603000+00:00 2026/12/03/[$LATEST]24989440e85d4602aff420db26a9adbf Bedrock response: {"output": {"message": {"content": [{"text": "3 かける 2 は 6 です。具体的には、数学の基本的な乗算操作によって、3 と 2 を掛け合わせると結果は 6 となります。以下に計算を示します：\n\n\\[ 3 \\times 2 = 6 \\]\n\nこのように、3 と 2 を掛けると、結果は 6 になります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 105, "outputTokens": 87, "totalTokens": 192, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T13:02:21.609000+00:00 2026/12/03/[$LATEST]24989440e85d4602aff420db26a9adbf REPORT RequestId: f3b5f1f4-892d-4531-bf66-931e9b8569b7      Duration: 2692.98 ms    Billed Duration: 3039 ms Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 345.09 ms

```

- 気づき・疑問：講義でブラウザで表示していた管理コンソールはどうやって表示するのだろう？  
→ログインした後の「student」をクリックするだけだった

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：  
ログインしてチャットを利用、他のブラウザからわざとパスワードを間違えてログインできないことを確認、
構成は archtecture.png にあるもの以外に CloudWatch Logs が lambda の実行ログの保管に使用されていた。  
月額試算：Logの保管にかかる料金等はここでは無視して、LambdaとBedlockのみを考慮すると  
１秒あたり３回、１か月で 3 * 60 * 60 *24 * 30 = 7,776,000回 のリクエスト、上記ログのトークン数で計算すると  
Lambda コンピューティング　0.125 GB × 3.039秒 × 7,776,000回 × $0.0000166667　= $49.23
Lambda リクエスト 7,776,000回 ÷ 1,000,000 × $0.20 = $1.56
Bedrock 入力トークン 105 × 7,776,000回 ÷ 1,000,000 × $0.06 = $48.99
Bedrock 出力トークン 87 × 7,776,000回 ÷ 1,000,000 × $0.24 = $162.36
$262.14 / 月
Lambdaの料金の割合は20%程。  
Nova Proだとほぼ11倍　$2,868.81。入出力のトークン料金が大半となり Lambda の料金の割合は 2% にまで下がる


- AI ツールを使った箇所と、自分で確かめた範囲：試算で必要な単価の情報や計算式はAIに確認した。マネジメントコンソールでLambdaのログを見るまでの手順はある程度AIに聞いた。
- 気づき・疑問：トークン数が多くなるとログのサイズも大きくなり、保管のための料金）もかかってくるのかな、とAIに聞いたらCloudWatch Logs 側の料金がかかるとのことだった。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：エラーし、terraform init -backend-config=backend.hcl　を行えとの指示がでますが、それもエラーしました。AWS マネジメントコンソールで（よくわからないながらも）各マネージドサービスを確認し、S3バケットのみ残っているようだったので削除しました。
