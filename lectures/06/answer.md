# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 Versioning overview what is it'})
- 気づき・疑問：
  - 設定ファイルにサーバーを書き足すだけで、エージェントのコードを変えずにツールが増えた。
  - ツールが 7 個になっても、モデルは質問に合うツールを選べた。ただし使わないツールの定義の分も、入力トークンが増える。
  - fetch の説明文に、モデルへの指示を上書きするような文が入っていた。足す前に説明文を読んでおくべきだと思った。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に `server.tool()(tools.get_lecture_summary)` を 1 行足した。エージェント側（app/mcp_agent.py・app/mcp_servers.json）は変えていない。
- 結果：
  - `--list-tools` で glossary_get_lecture_summary が増えた（7 個 → 8 個）。
  - 「第2回では何を学びますか？」の [tool call]：glossary_get_lecture_summary({'lecture': 2})
  - `uv run pytest -q`：21 passed
- 気づき・疑問：
  - サーバー側に 1 行足すだけで、エージェントを変えずに新しいツールが使えた。
  - 「第2回」という質問から、モデルが引数を整数の 2 にして呼べていた。docstring と型ヒントがそのまま説明文と引数になるので、関数の書き方が大事だと思った。

