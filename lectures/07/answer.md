# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```test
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
- STEP 4 の `cloudfront_distribution_id`：E3KCBV5UEFDREL
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：Using model: us.amazon.nova-lite-v1:0

```text
2026-12-01T15:35:45.170000+00:00 2026/12/01/[$LATEST]7c8167d1d06a4442995c05de2719e387 Using model: us.amazon.nova-lite-v1:0
2026-12-01T15:35:49.012000+00:00 2026/12/01/[$LATEST]7c8167d1d06a4442995c05de2719e387 Bedrock response: {"output": {"message": {"content": [{"text": "演習を途中でやめる場合には、以下のステップを踏むことをお勧めします：\n\n1. **現状の保存：**\n   - 作業を保存し、進捗状況を記録しておきます。例えば、ファイルを保存したり、メモを取ったりします。\n\n2. **環境のクリーンアップ：**\n   - 使用していたツールやアプリケーションを閉じます。必要なリソースを開放しておきます。\n\n3. **適切な終了方法：**\n   - 演習やプロジェクトが実行中のツールやプログラムがある場合は、適切な方法で終了します。例えば、開発環境の場合はビルドやサーバーを停止します。\n\n4. **フィードバック：**\n   - もし可能であれば、途中でやめる理由や今後の予定について、チームや指導者にフィードバックしておきます。これにより、他のメンバーがあなたに代わって対応できる場合もあります。\n\n5. **計画の再評価：**\n   - 将来的に同じような状況に陥らないよう、スケジュールや計画を見直し、改善点を見つけることが重要です。\n\n6. **学習の継続：**\n   - もし時間的余裕がある場合、途中でやめた部分から再開して学習を続けることを検討します。途中でやめた部分は、後で復習することで理解が深まることが多いです。\n\nこれらのステップを踏むことで、演習を中断しても無駄にならずに済み、また次回の学習に役立てることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 330, "totalTokens": 343, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T15:35:49.032000+00:00 2026/12/01/[$LATEST]7c8167d1d06a4442995c05de2719e387 REPORT RequestId: bbd2aaf4-d03d-4431-8076-cff5fbb5656b      Duration: 5582.68 ms    Billed Duration: 5898 ms        Memory Size: 128 MB     Max Memory Used: 90 MB    Init Duration: 314.80 ms

```

- 気づき・疑問：
認証情報があるかないかで、動きが違うことが確認できた。また、ログでトークン数などがわかるためどのくらいのコストがかかっているかがわかるのがいいと思った。宿題は明日やろうと思っているのだが、片付けをしなくても大丈夫か不安になった。


<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習（STEP 1〜6）で作ったアプリの動作をログで確認。公開範囲・構成を Terraform のコードと `terraform state list` で確認し、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

#### 動作

演習の STEP 5 の Lambda のログ（`aws logs tail ... --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'`）より。

| 項目 | 値 |
|---|---|
| 時刻 | 2026-12-01T15:35:45Z（日本時間 12/2 00:35）に受信、15:35:49Z に Bedrock の応答 |
| 使ったモデル | `us.amazon.nova-lite-v1:0`（`Using model:` の行）。`Switching to the shared Bedrock role` の行は出ていないので、自分のアカウントの Bedrock で動いた |
| トークン数 | 入力 13、出力 330、合計 343（`usage`）。`stopReason` は `end_turn`（途中で切れていない） |
| 実行時間 | Duration 5582.68 ms（課金 5898 ms）、Init Duration 314.80 ms（コールドスタート）、メモリ 128 MB 中 90 MB 使用 |

- 実行時間の大半は Bedrock の応答待ち（Using model から Bedrock response まで約 3.8 秒）。

#### 公開範囲

| 対象 | 誰が使えるか | ログインしないとできないこと |
|---|---|---|
| 画面の URL（CloudFront） | URL を知っている人なら誰でも、画面ファイル（HTML・JS）を取得できる。HTTP は HTTPS に転送される | 画面は表示されるが、ログインしないと質問できない |
| 画面ファイルの S3 バケット | 一般公開はすべて禁止（Public Access Block）。CloudFront（OAC）からだけアクセスできる | S3 の URL を直接開いても読めない |
| API（API Gateway `POST /chat`） | Cognito のトークンを付けたリクエストだけが Lambda に届く（`authorization = "COGNITO_USER_POOLS"`） | トークンなしで呼ぶと 401（演習の STEP 5 で `HTTP/2 401` を確認）。このとき Lambda は呼ばれない |
| サインアップ・ログイン（Cognito） | `allow_admin_create_user_only = true` で、自分ではサインアップできない。ログインできるのは `allowed_emails` に書いた自分のアドレスだけ | — |

- 画面の URL は誰でも開けるので、URL 自体は秘密ではない。守っているのは API（＝Bedrock を使う部分）で、そこは Cognito の認証で、登録した自分だけになっている。
- OPTIONS（CORS のプリフライト）は認証なし（`authorization = "NONE"`）だが、ヘッダーを返すだけで Lambda は呼ばない。

#### 構成

`terraform state list` の結果を、「演習で作るアプリ」の表の役割ごとに分けた）。

| 役割 | リソース |
|---|---|
| 画面の配信（CDN） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
| 画面ファイルの保存 | `aws_s3_bucket.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_bucket_policy.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend["..."]`（ビルドした画面ファイルの数だけ） |
| 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
| API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_method.options[...]`、`aws_api_gateway_integration.options[...]`、`aws_api_gateway_method_response.options[...]`、`aws_api_gateway_integration_response.options[...]`、`aws_api_gateway_gateway_response.cors[...]`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` |
| アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway から Lambda を呼ぶ許可）、`aws_iam_role.chat_lambda`（実行ロール） |
| 回答の生成 | Bedrock 自体は Terraform で作らない。`aws_iam_role_policy.chat_lambda_bedrock`（`bedrock:InvokeModel` などの許可）と、Lambda の環境変数 `MODEL_ID` |
| ログ | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`（ログを書く権限） |

- 合計 36 個（apply の `36 added` と一致）。

#### 月額試算（推論）

前提：

- 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = **20,000 回／月**
- 1 回あたりのトークン数：STEP 5 のログの `usage` から、**入力 13、出力 330**（会話の履歴なしの 1 問目）
- モデル：`us.amazon.nova-lite-v1:0`（us-east-1、オンデマンド）
- 単価：入力 **0.06 ドル／100 万トークン**、出力 **0.24 ドル／100 万トークン**

計算：

```text
1 回あたり = 13 × 0.06/1,000,000 + 330 × 0.24/1,000,000
           = 0.00000078 + 0.0000792
           = 0.00007998 ドル
月額       = 20,000 × 0.00007998 ≒ 1.60 ドル／月（約 240 円、1 ドル 150 円として）
```

- 費用のほぼすべて（99%）は出力トークン。回答を短くさせる（`maxTokens` を下げる、指示で短くする）と、ほぼ比例して安くなる。
- 会話を続けると、それまでの履歴が毎回入力に加わる。仮に 1 回あたりの入力が平均 1,000 トークンになっても、入力分は 20,000 × 1,000 × 0.06/1,000,000 = 1.2 ドル増えるだけで、合計 約 2.8 ドル／月。
- 推論以外（無料利用枠を引く前、目安）：Lambda は 20,000 回 × 約 5.9 秒 × 0.125 GB ≒ 14,750 GB 秒で約 0.25 ドル＋リクエスト料金 約 0.004 ドル、API Gateway（REST）は約 0.07 ドル。CloudFront・S3・CloudWatch Logs は、この利用量ならいずれも数セント程度。推論と合わせても、月 2 ドル前後の見込み。無料利用枠の条件は別途確認する。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude）を使った箇所：基礎の記録の下書き（公開範囲・構成を Terraform のコードから整理、料金の調べものと月額の計算）
  - 自分で確かめた範囲：ログの値を演習の出力と照合した／terraform state list を実行して構成の表と一致することを確かめた／Bedrock の料金ページで Nova Lite の単価を確かめた／計算を確かめた 
- 気づき・疑問：
  - 推論の費用は出力トークンでほぼ決まり、1 回 0.0001 ドル以下と安い。一方、回答に 5 秒以上かかるので、注意が必要。
  - 画面の URL は誰でも開けるが、API は Cognito で守られているので、URL が漏れても Bedrock を勝手に使われることはない。どこで守っているかを、構成ごとに分けて考えることが大事だと分かった。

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

- 片付けの状況：後で行う（予定の時期：20261231）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：


