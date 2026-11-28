# 第6回 解答

## 演習

- **回答モデル**：gemini-3.5-flash-lite
- **ツール一覧**：app.agentはsearch_materials（1個）、app.mcp_agentはglossary_search_glossary（1個）。
- **第3回との違い**：関数を直接呼び出す方式から、MCPサーバーを経由する方式に変わった。MCP経由でもツール名、説明文、引数がモデルに渡される。
- **公開したツール**：
  - search_glossary：講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。引数はquery（文字列）。
  - get_lecture_summary（宿題で追加）：指定した回の講義の要点を返す。引数はlecture（整数）。

### 各方式の結果

| MCPサーバー | ツール数 | 入力／出力トークン数 | モデル応答回数 |
|---|---:|---:|---:|
| glossary | 1 | 715／150 | 2 |
| fetch追加 | 2 | 2230／105 | 2 |
| AWS追加 | 7 | 11257／138 | 3 |

- **用語集検索**：glossary_search_glossary({'query': '3レベル'})を1回呼び出し、宿題の3レベルについて回答した。
- **fetch**：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})を1回呼び出した。robots.txtの取得、リダイレクトを経て200 OKが返され、Webページの内容を日本語3行で要約した。
- **AWS Knowledge**：aws_aws___search_documentationを2回呼び出し、Amazon S3のバージョニングについて回答した。検索語は「Amazon S3 バージョニング 概要」「Using versioning S3 developer guide」で、topicsはいずれもgeneral。
- **気づき**：エージェント本体を変更せず、設定ファイルの変更だけで利用可能なツールを追加できた。

## 宿題

- **取り組んだレベル**：基礎
- **やったこと**：app/mcp_server.pyに`server.tool()(tools.get_lecture_summary)`を追加した。
- **質問**：第2回では何を学びますか？
- **結果**：ツール数が7個から8個に増加した。glossary_get_lecture_summary({'lecture': 2})を1回呼び出し、講義の概要を回答した。
- **トークン数**：入力5942・出力267トークン、モデル応答2回。
- **テスト結果**：変更前後ともに21 passed。
- **気づき**：ツールの提供側と利用側を分離することで、既存の検索・分析システムにAIを組み込む際にも、機能追加や保守が容易になると考えた。
- **疑問**：入力トークン数に大きな違いがあった。ただし質問や取得内容、ツール数が異なるため単純比較はできない。ツールの説明文や取得結果の情報量が、回答精度や費用にどの程度影響するか検証したい。