# 第7回 解答

## 演習

- **STEP 3 の plan の最後の行**：`Plan: 36 to add, 0 to change, 0 to destroy.`
- **STEP 3 の plan（aws_lambda_function.chat）**：

~~~text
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
~~~

- **STEP 4 の apply の最後の行**：未記録（state list とアプリの動作で構築を確認）。
- **STEP 4 の cloudfront_distribution_id**：`E8DPSHB5W8CQA`
- **STEP 5 のログイン前の API の結果**：`HTTP/2 401`
- **STEP 5 の Lambda のログ**：

~~~text
2026-12-03T12:01:38.437000+00:00 2026/12/03/[$LATEST]a5bb72ce329a48e6b32f2be70820f8fb Using model: us.amazon.nova-lite-v1:0
2026-12-03T12:01:39.397000+00:00 2026/12/03/[$LATEST]a5bb72ce329a48e6b32f2be70820f8fb Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-03T12:01:42.484000+00:00 2026/12/03/[$LATEST]a5bb72ce329a48e6b32f2be70820f8fb Bedrock response: {"output": {"message": {"content": [{"text": "日本は東アジアに位置する国で、東京都を首都としています。東京はアジア有数の大都市で、世界的な金融センター、商業、文化、教育、研究の中心地です。皇居は東京都千代田区に位置し、天皇陀の住居とされており、訪日観光客にも人気のスポットです。また、東京スカイツリーや東京タワー、浅草寺、渋谷や原宿などの観光スポットも有名です。\n\nまた、日本の政府機関はほぼすべて東京に集中しており、内閣官房、衆議院、参議院、最高裁判所などの主要機関が集中しています。東京は日本の経済、政治、文化の中心地であり、国内外から多くの人々が訪れる都市です。\n\n東京都は13世紀に鎌倉幕府が設立されて以来、日本の首都として機能してきました。現在、東京は世界で最も人口の多い都市圏の一つであり、約3億800万人の人々が住んでいます。東京は、地理的、経済的、文化的に日本を代表する都市であり、世界中の多くの人々に知られています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 7, "outputTokens": 257, "totalTokens": 264, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T12:01:42.498000+00:00 2026/12/03/[$LATEST]a5bb72ce329a48e6b32f2be70820f8fb REPORT RequestId: 00e4cfc4-b51c-4c78-9029-503d3eb0a74b    Duration: 5787.85 ms    Billed Duration: 6084 ms    Memory Size: 128 MB    Max Memory Used: 92 MB    Init Duration: 295.35 ms
~~~

- **気づき**：自分のAWSアカウントではBedrockの日次トークン上限に達していたが、共有Bedrockに切り替わり回答を取得できた。

## 宿題

- **取り組んだレベル**：基礎
- **やったこと**：Terraformでチャットアプリを構築し、ログイン、回答生成、未認証APIアクセスの拒否を確認した。
- **動作**：12月3日21:01（日本時間）に質問を実行。モデルは`us.amazon.nova-lite-v1:0`、入力7・出力257トークン（合計264）。Lambdaの実行時間は5.79秒、課金対象時間は6.084秒、最大使用メモリは92 MB（割当128 MB）。
- **公開範囲**：画面はURLを知っていればアクセスできるが、チャットAPIの利用にはCognitoの認証が必要。未認証では401が返った。自己サインアップは無効で、登録済みユーザーのみ利用できる。S3は非公開設定（planで確認）。

### 構成

| 役割 | 主なTerraformリソース（state listで確認） |
|---|---|
| 画面配信 | `aws_cloudfront_distribution.website` |
| 画面の保存 | `aws_s3_bucket.website`、`aws_s3_object.frontend` |
| 認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito` |
| 処理 | `aws_lambda_function.chat` |
| 推論 | Amazon Bedrock（Lambdaから呼び出し。権限は`aws_iam_role_policy.chat_lambda_bedrock`） |
| ログ | `aws_cloudwatch_log_group.chat_lambda` |

### 月額試算

- **前提**：20人 × 1日10回 × 月20日 = 4,000回。1回あたり入力7・出力257トークン（実測）。
- **単価**：Nova Liteは入力100万トークンあたり$0.06、出力$0.24（[AWS公式記事](https://aws.amazon.com/blogs/migration-and-modernization/migrate-your-ai-workloads-to-amazon-bedrock/)を参考）。
- **推定費用**：4,000 × (7 × 0.06 + 257 × 0.24) ÷ 1,000,000 = $0.2484／月。
- **制約**：1回の実測から推論費用のみを試算した。無料枠の控除前で、Lambda等の料金は含まない。会話履歴や回答の長さによっても変わる。

- **AIの利用**：ChatGPTで手順の整理、設定エラーやログインの対処、費用計算、解答の整理を行った。コマンドの実行、アプリの操作、ログの取得は自分で行った。
- **気づき・疑問**：認証や推論、ログの管理を分離して構築できることが分かった。一方、回答には東京の人口や歴史に誤りがあった。システムの動作確認と回答の品質評価は分けて行う必要があると感じた。

## 片付け

- 片付けの状況：済
- `terraform destroy` の最後の行：未記録（state に管理中のリソースがないことを確認）。
- state用のバケットの削除：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
