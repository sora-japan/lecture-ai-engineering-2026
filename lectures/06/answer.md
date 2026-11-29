# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
モデルに見えているツール: 1 個

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

- STEP 3 の [tool call]：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/ "HTTP/1.1 307 Temporary Redirect"
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md "HTTP/1.1 200 OK"
Model Context Protocol（MCP）は、AIアプリケーションと外部のデータソースやツールを接続するためのオープンソースの標準規格です。
AIにとっての「USB-Cポート」のような役割を果たし、多様な外部システムとの標準化された接続を実現します。
これにより、開発者は効率的にAIエージェントの機能を拡張し、ユーザーにより強力でパーソナライズされたAI体験を提供できるようになります。

--- trace ---
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
[usage] 入力 2,230 tokens / 出力 108 tokens / モデル応答 2 回

- STEP 4 の [tool call]：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
Amazon S3 のバージョニングとは、同一バケット内で1つのオブジェクトの複数のバージョンを同時に保持し、上書きや削除からデータを保護・復元できるようにする機能です。オブジェクトが更新・削除されても古いバージョンが残り、必要に応じていつでも復元できます。

--- trace ---
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'Amazon S3 FAQs', 'context': '#### What is Versioning?\n\nVersioning …
[usage] 入力 6,359 tokens / 出力 91 tokens / モデル応答 2 回

- 気づき・疑問：
awsが提供しているmcpサーバーの料金や、awsだけでなくasureとかでも似たようなことができるのかが気になりました。
awsのmcpサーバーに他にはどのようなツールがあるのか(他の方が出しているツールにどのようなものがあるのか気になります)。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと： mcpサーバーにツールを追加する。
- 結果：
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、「ファインチューニングとLoRA」をテーマに以下の内容を学びます。

- **事前学習とファインチューニングの違い**：事前学習で汎用的な言語能力を身につけたモデルを、目的に合うデータで追加学習させる意義や、向く場面・向かない場面を理解します。
- **SFT（教師ありファインチューニング）**：入力と望ましい出力のペアを用いて学習させる方法とそのポイントを学びます。
- **PEFTとLoRA**：全パラメータを更新せず、小さな低ランク行列だけを学習させることで、必要なGPUメモリや保存容量を大幅に削減するLoRAの考え方を学びます。
- **QLoRAとの関係**：重みを4bit量子化してベースモデルのメモリを削るQLoRAの仕組みについても触れます。
- **演習**：Google Colab上で小さなモデルを架空FAQデータでLoRA学習させ、学習の前後で出力形式や正解率がどう変化するかを体験します。

（関連する回：第2回）

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 253 tokens / モデル応答 2 回

- 気づき・疑問：
今回はマルチエージェントではなく、個人としての利用みたいな形だったので、mcpサーバーのありがたみが薄いのですが、実際に多くのエージェントを動かしながらの検証をいつかしてみたいと感じました。
ただ、server.tool()(tools.get_lecture_summary)の１文でサーバーに追加できるのはすごく楽で助かります。
