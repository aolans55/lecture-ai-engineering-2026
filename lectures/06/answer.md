# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：mcp_server.jsonに設定を足すだけで、新たな機能（MCP）が利用可能になって便利

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：ツールをもう1つ公開する
- 結果：mcp_server.py に１行追加しただけで、MCP公開できてしまった
- 気づき・疑問：
mcp_server.pyに追加した行は１行だが
指定している「tools.get_lecture_summary」は
`app/tools.py` に既に存在しているメソッドである。
完全オリジナルのMCPを公開したければ
tools.pyにメソッドを追加し、その参照をmcp_server.py に１行追加すればよい