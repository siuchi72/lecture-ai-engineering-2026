# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： [tool call] glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を追加した。
- 結果：ツール一覧が1個から2個になり、第2回について質問すると [tool call] glossary_get_lecture_summary({'lecture': 2}) が呼び出された。pytest は21件すべて通過した。
- 気づき・疑問：エージェント側のコードや設定を変更しなくても、サーバー側で公開したツールを利用できることが確認できた。
