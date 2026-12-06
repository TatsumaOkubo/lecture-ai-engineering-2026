# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1ZFX1JSJSLH31
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T08:24:45.684000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 Using model: us.amazon.nova-lite-v1:0
2026-12-06T08:24:49.892000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがあれば、遠慮なく教えてくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 28, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T08:24:49.894000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 REPORT RequestId: 2b5a0bef-d22b-48ce-bde8-60f285327c0f    Duration: 6007.47 ms    Billed Duration: 6337 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 328.61 ms
2026-12-06T08:26:44.623000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 Using model: us.amazon.nova-lite-v1:0
2026-12-06T08:26:45.398000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 Bedrock response: {"output": {"message": {"content": [{"text": "「今日の」というと、いろいろな情報を想像しますね。例えば、天気、ニュース、予定、気分などなど。具体的にどんな情報を知りたいのか教えていただけると、より的確にお手伝いできると思います。天気、ニュース、おすすめの本や映画、今日の気分など、なんでも結構です。どんなことを知りたいのか教えてください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 38, "outputTokens": 85, "totalTokens": 123, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T08:26:45.400000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 REPORT RequestId: b7433f72-a81d-4a22-b9fa-9caeeefe23fc    Duration: 786.99 ms     Billed Duration: 787 ms Memory Size: 128 MB     Max Memory Used: 92 MB
2026-12-06T08:26:50.552000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 Using model: us.amazon.nova-lite-v1:0
2026-12-06T08:26:51.248000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、私がリアルタイムの天気情報を提供することはできません。最新の天気情報を確認するには、お住まいの地域の気象庁のウェブサイトや天気予報アプリをご利用いただくことをお勧めします。これらの情報源はリアルタイムで更新され、詳細な天気予報を提供しています。また、地域によってはラジオやテレビの天気予報も信頼できる情報源となるでしょう。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 132, "outputTokens": 96, "totalTokens": 228, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T08:26:51.263000+00:00 2026/12/06/[$LATEST]d66d079f7a034741a323a7afb10eb427 REPORT RequestId: 9e5b9665-94ca-4612-bfa0-e5f92081a27b    Duration: 711.53 ms     Billed Duration: 712 ms Memory Size: 128 MB     Max Memory Used: 92 MB
```

- 気づき・疑問：
ログイン前に curl で POST すると 401（x-amzn-errortype: UnauthorizedException）が返った。Cognito オーソライザーが効いていて、トークンなしでは Lambda まで届かないことを確認できた。ログイン後にブラウザから送った質問だけが Lambda のログに出ている。
API Gateway の URL をブラウザで直接開くと {"message":"Missing Authentication Token"} が出た。認証の問題ではなかった。存在しないパスやメソッド（/ への GET や /chat への GET）にアクセスしたときも API Gateway はこのメッセージを返す。/chat には POST と OPTIONS しか定義していない。
1 回目の呼び出しは Duration が約 6.0 秒（Init Duration 328.61 ms を含む）で、2 回目以降は 0.7〜0.8 秒だった。コールドスタートと、最初の Bedrock 呼び出しにかかる時間の差が大きいと考えられる。
inputTokens が 3 → 38 → 132 と増えている。conversationHistory で過去のやり取りを毎回送っているためで、会話が長くなるほど入力トークン（料金）が増える。
天気を聞くと、Nova Lite は「リアルタイムの情報は提供できない」と答えた。外部のデータにつながっていない LLM の限界がそのまま見えた。
401 のレスポンスに x-cache: Error from cloudfront があった。API Gateway（エッジ最適化）の前にも CloudFront が入っていることがわかった。
Lambda のメモリ 128 MB に対して、最大使用量は 92 MB だった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習で作ったアプリについて、動作・公開範囲・構成をログと plan で確かめ、推論の月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - **動作**
    - 2026-12-06 08:24:45〜08:26:51（UTC。日本時間 17:24〜17:26）に、ログイン後の画面から 3 回質問した。3 回とも `Using model: us.amazon.nova-lite-v1:0` で、Bedrock から応答が返った（`stopReason: end_turn`）。

      | 回 | 時刻（UTC） | inputTokens | outputTokens | Duration |
      |---|---|---|---|---|
      | 1 | 08:24:45 | 3 | 28 | 6007.47 ms（Init Duration 328.61 ms を含む） |
      | 2 | 08:26:44 | 38 | 85 | 786.99 ms |
      | 3 | 08:26:50 | 132 | 96 | 711.53 ms |

    - 1 回目だけ遅いのはコールドスタートのため。2 回目以降は 1 秒以内に応答した。メモリは 128 MB 中、最大 92 MB を使った。
    - 会話を続けると inputTokens が 3 → 38 → 132 と増えた。それまでの会話（`conversationHistory`）が毎回入力に含まれるため。
  - **公開範囲**
    - 画面の URL（CloudFront）：誰でも開ける（`geo_restriction` は `none`）。ただし画面を開けるだけで、ログインしないとチャットは使えない。S3 バケットはパブリックアクセスをすべてブロックしていて（`block_public_acls` などがすべて `true`）、CloudFront の OAC 経由でしか読めない。
    - API（`/chat` への POST）：URL 自体はインターネットから届くが、`authorization = "COGNITO_USER_POOLS"` なので、Cognito でログインして得たトークンがないと使えない。ログイン前に `curl` で POST すると `HTTP/2 401`（`UnauthorizedException`）が返り、Lambda は動かなかった（ログに出ない）。認証なしで通るのは CORS 用の OPTIONS だけ。
    - サインアップ：`allow_admin_create_user_only = true` なので、利用者が自分でアカウントを作ることはできない。使えるのは、Terraform で作った `aws_cognito_user.allowed[0]`（自分 1 人）だけ。
    - Lambda と Bedrock：Lambda を呼べるのは API Gateway だけ（`aws_lambda_permission` の `principal = "apigateway.amazonaws.com"`）。Bedrock を呼ぶ権限は Lambda の IAM ロールにだけ付けている。
    - ログインしないとできないこと：チャットの送信（API の呼び出し）と、それによる Bedrock の推論のすべて。
  - **構成**（`terraform state list` のリソース。plan では 36 個）

    | 役割 | リソース |
    |---|---|
    | 画面のファイルを置く | `aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.frontend[...]`（JS・CSS）、`aws_s3_object.config_js`（API の URL などの設定） |
    | 画面のファイルを守る | `aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_cors_configuration.website` |
    | 画面を配信する | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | ログイン（認証） | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod` |
    | API の認可 | `aws_api_gateway_authorizer.cognito` |
    | CORS | `aws_api_gateway_method.options[...]`、`aws_api_gateway_integration.options[...]`、`aws_api_gateway_method_response.options[...]`、`aws_api_gateway_integration_response.options[...]`、`aws_api_gateway_gateway_response.cors[...]` |
    | 推論を呼ぶ処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway` |
    | Lambda の権限 | `aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`（保持 7 日） |
    | 推論（モデル） | Amazon Bedrock の `us.amazon.nova-lite-v1:0`（Terraform では作らない。Lambda の環境変数 `MODEL_ID` で指定） |

  - **月額試算**
    - 前提
      - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
      - 1 回あたりのトークン数：STEP 5 のログの 3 回の平均を使う。入力 (3 + 38 + 132) / 3 ≈ 57.7、出力 (28 + 85 + 96) / 3 ≈ 69.7。
      - 単価（`us.amazon.nova-lite-v1:0`、オンデマンド）：入力 $0.06／100 万トークン、出力 $0.24／100 万トークン
    - 計算
      - 1 回あたり：57.7 × 0.06 / 1,000,000 + 69.7 × 0.24 / 1,000,000 ≈ $0.0000035 + $0.0000167 ≈ $0.0000202
      - 月額：20,000 × $0.0000202 ≈ **$0.40／月**
    - 考察：入力は会話が続くほど増える。1 回の入力が 1,000 トークン・出力が 100 トークンまで増えたと仮定しても、20,000 × (1,000 × 0.06 + 100 × 0.24) / 1,000,000 ≈ $1.68／月で、推論の費用は小さい。この試算は推論だけで、CloudFront・API Gateway・Lambda・Cognito などの料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：ほぼAIを使いました。
- 気づき・疑問：apply の後にもう一度 terraform plan を実行すると No changes. Your infrastructure matches the configuration. になった。コードと実際の環境が一致していれば、何度 plan しても差分が出ない（冪等）ことを確認できた。ただし -out=day7.tfplan を付けたので、STEP 3 の plan ファイルが変更なしの plan で上書きされてしまった。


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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
