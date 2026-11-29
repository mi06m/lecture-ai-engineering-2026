# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'search_phrase': '"What is versioning" Amazon S3'})
- 気づき・疑問：エージェント本体のコードを変更せず、設定ファイルに数行追加するだけで、外部のツールを利用できることが分かった。また、AWSのドキュメント検索では、日本語で検索した後に英語で再検索しており、モデルが自ら検索内容を変えて情報を取得している点が興味深かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加し、ツール一覧の表示と質問による動作確認を行った。また、pytestを実行した。
- 結果：app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加し、ツール一覧の表示と質問による動作確認を行った。また、pytestを実行した。

結果：ツール数が7個から8個に増え、glossary_get_lecture_summaryが追加された。「第2回では何を学びますか？」と質問すると、追加したツールが引数lecture: 2で呼び出され、第2回の講義内容が回答された。また、21件すべてのテストに合格した（21 passed in 4.49s）。
- 気づき・疑問：サーバー側にコードを1行追加するだけで、エージェント側を変更せずに新しいツールを利用できることが分かった。サーバーとエージェントが独立していることで、機能の追加や変更がしやすくなると感じた。
