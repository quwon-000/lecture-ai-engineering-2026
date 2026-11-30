# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：サーバー名とツール名が結合され、設定の追加だけでツール一覧と呼び出しが増える。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `get_lecture_summary` を公開する1行を追加した。
- 結果：一覧に `glossary_get_lecture_summary` が増え、「第2回では何を学びますか？」でツールが呼ばれた。テストは22件すべて通過した。
- 気づき・疑問：エージェント側の設定やコードは変えず、サーバー再起動時に公開ツールを一覧へ反映できた。
