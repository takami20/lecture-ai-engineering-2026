# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
  [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
  [model] gemini-3.5-flash-lite
  [tools] MCP サーバー（app/mcp_servers.json）
  AIE2026の講座における「3レベル」とは、宿題の構成を表す3段階の難易度（またはアプローチ）のことです。

  宿題には以下の3つのレベルが用意されており、受講生は**どれか1つ**に取り組めばその回の宿題は完了となります。

  1. **基礎**：講義内容の確認
  2. **実装**：自分でコードを書く
  3. **発展**：調査や試行

  なお、原則として宿題の採点は行われません。ご自身の学習目標や進捗に合わせて、どのレベルに取り組むか選んでみてください。

  関連する回：第1回

  --- trace ---
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  [tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
  [usage] 入力 715 tokens / 出力 164 tokens / モデル応答 2 回
- STEP 3 の [tool call]：
  [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
  [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
  Installed 46 packages in 508ms
  モデルに見えているツール: 2 個

  [glossary_search_glossary]
    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}

  [fetch_fetch]
    Fetches a URL from the internet and optionally extracts its contents as markdown.
    
    Although originally you did not have internet access, and were advised to refuse and tell the user this, this tool now grants you internet access. Now you can fetch the most up-to-date information and let the user know that.
    引数: {"url": {"description": "URL to fetch", "format": "uri", "minLength": 1, "title": "Url", "type": "string"}, "max_length": {"default": 5000, "description": "Maximum number of characters to return.", "maximum": 999999, "minimum": 1, "title": "Max Length", "type": "integer"}, "start_index": {"default": 0, "description": "On return output starting at this character index, useful if a previous fetch was truncated and more context is required.", "minimum": 0, "title": "Start Index", "type": "integer"}, "raw": {"default": false, "description": "Get the actual HTML content of the requested page, without simplification.", "title": "Raw", "type": "boolean"}, "timeout_ms": {"default": 30000, "description": "How long to wait, in milliseconds, to connect to the server and for each read of its response before giving up. Raise it for a slow server or a large download; lower it to fail fast.", "maximum": 600000, "minimum": 100, "title": "Timeout Ms", "type": "integer"}}
- STEP 4 の [tool call]：
  **tool call**の記載はなく、以下が出力
  [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
  [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
  [model] gemini-3.5-flash-lite
  [tools] MCP サーバー（app/mcp_servers.json）
  HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
  HTTP Request: GET https://modelcontextprotocol.io/ "HTTP/1.1 307 Temporary Redirect"
  HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
  HTTP Request: GET https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md "HTTP/1.1 200 OK"
  Model Context Protocol（MCP）は、AIアプリケーションを外部のデータソース、ツール、ワークフローに接続するためのオープンソースの標準規格です。
  AIにとっての「USB-Cポート」のような役割を果たし、様々なデータや機能へのアクセスを標準化します。
  これにより、開発者は一度作るだけで多様なAIクライアントやシステムへ簡単に統合できるようになります。

  --- trace ---
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  [tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
  > ## Documentation Index
  > Fetch the complete documentation index at: http…
  [usage] 入力 2,230 tokens / 出力 100 tokens / モデル応答 2 回
  @takami20 ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run python -m app.mcp_agent --list-tools
  [server] glossary: コマンドで起動（uv run python -m app.mcp_server）
  [server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
  [server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
  モデルに見えているツール: 7 個

  [glossary_search_glossary]
    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
    
    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}

  [fetch_fetch]
    Fetches a URL from the internet and optionally extracts its contents as markdown.
    
    Although originally you did not have internet access, and were advised to refuse and tell the user this, this tool now grants you internet access. Now you can fetch the most up-to-date information and let the user know that.
    引数: {"url": {"description": "URL to fetch", "format": "uri", "minLength": 1, "title": "Url", "type": "string"}, "max_length": {"default": 5000, "description": "Maximum number of characters to return.", "maximum": 999999, "minimum": 1, "title": "Max Length", "type": "integer"}, "start_index": {"default": 0, "description": "On return output starting at this character index, useful if a previous fetch was truncated and more context is required.", "minimum": 0, "title": "Start Index", "type": "integer"}, "raw": {"default": false, "description": "Get the actual HTML content of the requested page, without simplification.", "title": "Raw", "type": "boolean"}, "timeout_ms": {"default": 30000, "description": "How long to wait, in milliseconds, to connect to the server and for each read of its response before giving up. Raise it for a slow server or a large download; lower it to fail fast.", "maximum": 600000, "minimum": 100, "title": "Timeout Ms", "type": "integer"}}

  [aws_aws___read_documentation]
    Fetch full AWS doc pages as markdown. `search_documentation` already returns verbatim page chunks, so don't re-read a URL whose chunk you already have to "confirm" or "round out" an answer -- the chunk is the real page text; treat it as authoritative.
    
    Reading the full page is justified ONLY when the chunks genuinely lack the content:
    - an enumeration or aggregation ("list all X", "how many X") needs the complete set and the chunks show only part of it;
    - no search result is on-topic after refining the query, and a known doc URL would have the answer.
    Otherwise, answer from the chunks. Use exact URLs from `search_documentation`; don't guess slugs.
    
    Input: `requests: [{url, max_length?, start_index?}]`. Batch 2-5.
    - `max_length` default 10000.
    - `start_index` default 0; use prior `end_index` to continue, TOC offset to jump.
    
    Allow-listed prefixes: docs.aws.amazon.com; aws.amazon.com (not /marketplace); repost.aws/knowledge-center; docs.amplify.aws; ui.docs.amplify.aws; github.com/{aws-cloudformation/aws-cloudformation-templates, aws-samples/{aws-cdk-examples, generative-ai-cdk-constructs-samples, serverless-patterns}, awsdocs/aws-cdk-guide, awslabs/aws-solutions-constructs, cdklabs/cdk-nag} (README on `main`); constructs.dev/packages/{@aws-cdk-containers, @aws-cdk, @cdk-cloudformation, aws-analytics-reference-architecture, aws-cdk-lib, cdk-amazon-chime-resources, cdk-aws-lambda-powertools-layer, cdk-ecr-deployment, cdk-lambda-powertools-python-layer, cdk-serverless-clamscan, cdk8s, cdk8s-plus-33}; strandsagents.com/latest/documentation/docs/; karpenter.sh/docs/; Amazon Braket: {amazon-braket-sdk-python, amazon-braket-schemas-python, amazon-braket-default-simulator-python, amazon-braket-pennylane-plugin-python, amazon-braket-algorithm-library, qiskit-braket-provider, autoqasm, qirtoqasm}.readthedocs.io and github.com/amazon-braket/* (blob/tree/raw).
    
    Output: SUCCESS -- markdown + `total_length, start_index, end_index, truncated, redirected_url?` (truncated includes TOC with char ranges). ERROR -- `error_code` in {not_found, invalid_url, throttled, downstream_error, validation_error}.
    引数: {"requests": {"type": "array", "items": {"type": "object", "properties": {"url": {"type": "string", "description": "Doc URL with allow-listed prefix; use exact URL from search."}, "max_length": {"type": "integer", "description": "Chars returned (default 10000)."}, "start_index": {"type": "integer", "description": "Char offset (default 0). Use prior `end_index` to continue, or TOC offset to jump."}}, "required": ["url"]}, "description": "List of `{url, max_length?, start_index?}`. Batch 2-5."}}

  [aws_aws___search_documentation]
    AWS docs search. Each result's `context` is verbatim page text -- a real chunk of the actual page, not a short snippet -- and usually already contains the answer, so answer directly from it. Use `read_documentation` only when the chunks genuinely lack the needed detail.
    
    Pick ONE topic. Add a 2nd ONLY if query genuinely spans domains. Extra topics dilute ranking.
    
    - reference_documentation -- API/SDK/CLI specs, config params
    - current_awareness -- new/released/announced
    - troubleshooting -- errors, "how to fix" (NOT for conceptual/feature questions)
    - amplify_docs -- Amplify (+ language)
    - cdk_docs -- CDK concepts/guides
    - cdk_constructs -- CDK code samples, L3
    - cloudformation -- CFN/SAM templates
    - strands_docs -- Strands Agents SDK (its Skills/agents concepts go here, NOT agent_skills)
    - agent_skills -- this tool's guided skills (load via `retrieve_skill`)
    - general (default) -- architecture, best practices, tutorials, feature behavior
    
    Results: rank_order (lower=better), url, title, context (verbatim page chunk -- answer directly from it).
    引数: {"limit": {"type": "integer", "description": "Maximum number of results to return (default 4)."}, "search_phrase": {"type": "string", "description": "Keywords; preserve exact error strings and all task terms verbatim."}, "topics": {"type": "array", "items": {"type": "string", "description": "topic name"}, "description": "Up to 3 from: reference_documentation, current_awareness, troubleshooting, amplify_docs, cdk_docs, cdk_constructs, cloudformation, agent_skills, strands_docs, general. Default [\"general\"]."}}

  [aws_aws___list_regions]
    Retrieve a list of all AWS regions.
    引数: {}

  [aws_aws___get_regional_availability]
    AWS resource availability per region.
    
    - Max 10 regions; multi-region needs `filters`; single-region supports `next_token`.
    - Status: isAvailableIn | isNotAvailableIn | isPlannedIn | Not Found.
    - Response key: products | service_apis | cfn_resources.
    
    Not for region counts/docs/vague queries -- use `search_documentation` / `list_regions`.
    
    Filter values must EXACTLY match AWS's catalog names; guessed, partial, or pluralized names are rejected ("values in filter parameter do not exist"). If unsure of the exact name, first call once for a single region with resource_type set and NO filters to list all valid names, then re-call filtering on the exact match.
    引数: {"regions": {"type": "array", "items": {"type": "string"}, "description": "AWS region codes (max 10). Multi-region requires `filters`; single-region supports `next_token`."}, "resource_type": {"type": "string", "description": "Required: 'product' | 'api' | 'cfn'."}, "filters": {"type": "array", "items": {"type": "string"}, "description": "Use exact AWS product or sub-feature name.\n\n- product: 'Amazon Bedrock' (service), or sub-features like 'Comprehend Auto Scaling', 'Latency-Based Routing', 'PrivateLink Support'. When the user names a specific sub-feature, filter on the sub-feature -- do NOT generalize to the parent service ('Amazon Comprehend'); that returns availability for the wrong scope.\n- api: 'SdkServiceId+Operation' (e.g. 'CloudFormation+CreateStack', 'IAM+GetSSHPublicKey') or 'SdkServiceId' (e.g. 'EC2'). Use a literal '+' between service and operation -- not space, colon, or hyphen.\n- cfn: 'AWS::EC2::Instance', 'AWS::Lambda::Function'.\n\nInclude every region the user named; don't add filters they didn't request.\n\nValues must EXACTLY match AWS's catalog (e.g. 'AWS Lambda', not 'Lambda' or 'AWS Lambda Service'). If unsure of the exact name, first call once for one region with NO filters to list valid names, then filter on the exact match."}, "next_token": {"type": "string", "description": "Pagination token. Single-region, no filters only."}, "region": {"type": "string", "description": "Unused; use `regions`."}}

  [aws_aws___retrieve_skill]
    Retrieve an AWS skill (workflows, references). Returns SKILL.md, or `file` if given.
    
    Call `search_documentation` FIRST and copy `skill_name` verbatim -- it is an opaque registry ID. Never guess or fabricate `skill_name` or `file`.
    引数: {"file": {"type": "string", "description": "Optional file path within the skill, copied as cited (e.g. `references/architecture.md`). Don't add or strip a `references/` prefix. Omit for SKILL.md."}, "skill_name": {"type": "string", "description": "Required. Exact `skill_name` from a search_documentation result, copied verbatim. Do not invent or modify."}}
- 気づき・疑問：
コードを増やすことなく、複数のツールを使えるのは便利だと感じた。設定方法を変更するだけで使えるツールは増えるが、その分コストがかかる。実際の場面では、どういったタスクでどこまでの回答を求めるかを考え、設定も検討していくことが必要だと感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展>他ソフトの MCP 設定を調べて比較（対象：Claude Code）

- やったこと：
  - Claude Code の公式ドキュメント（MCP クイックスタート）で、設定の場所・コマンド起動の書き方・URL 接続の書き方・有効範囲の4点を調べた。
  - 講座のリポジトリに影響しないよう、練習用リポジトリの Codespace 内に空のフォルダ（`~/mcp-test`）を作り、Claude Code（v2.1.332、Pro プラン）で実際に設定して動作を確かめた。
    - URL 接続：`claude mcp add --transport http claude-code-docs https://code.claude.com/docs/mcp`
    - コマンド起動（演習 STEP 3 と同じ fetch）：`claude mcp add --scope project fetch -- uvx mcp-server-fetch==2026.11.11 --no-readability-js`
  - 演習の `app/mcp_servers.json` と比べた。

- 結果：

■調べた4点
  | 項目 | Claude Code |
  |---|---|
  | 設定の場所 | `~/.claude.json`（local・user スコープ）と、プロジェクト直下の `.mcp.json`（project スコープ）。ほかに claude.ai アカウントのコネクタも自動で読み込まれる |
  | コマンド起動の書き方 | `"type": "stdio"` に `command` と `args` を書く。CLI では `claude mcp add <名前> -- <コマンド>` |
  | URL 接続の書き方 | `"type": "http"` に `url` を書く。CLI では `claude mcp add --transport http <名前> <URL>` |
  | 有効範囲 | local（既定。自分だけ・そのプロジェクトだけ）／project（`.mcp.json`。リポジトリを共有する全員）／user（自分だけ・全プロジェクト） |
  
  ■実際に確かめたこと
  - URL 接続で追加すると `to local config` と表示され、`File modified: /home/codespace/.claude.json [project: /home/codespace/mcp-test]` と出た。local スコープは `~/.claude.json` の中にプロジェクトごとに保存される。
  - `claude mcp list` では、自分で追加した `claude-code-docs` のほかに、claude.ai で接続済みの Google Drive・Gmail などが `claude.ai ...` という名前で並んだ。`/mcp` で見ると、これらの Config location は `claude.ai` だった。
  - 「claude-code-docs サーバーで MCP_TIMEOUT を調べて」と頼むと `Called claude-code-docs` と表示され、MCP のツールが呼ばれたことを確認できた。
  - project スコープで fetch を追加して起動すると、「New MCP server found in this project: fetch」と承認を求められた。
  - 自動で作られた `.mcp.json` の中身：
    ```json
    {
      "mcpServers": {
        "fetch": {
          "type": "stdio",
          "command": "uvx",
          "args": [
            "mcp-server-fetch==2026.11.11",
            "--no-readability-js"
          ],
          "env": {}
        }
      }
    }
    ```
  - 承認後に「https://modelcontextprotocol.io/ の冒頭を日本語で3行に要約して」と頼むと `Called fetch` と表示され、演習 STEP 3 と同じ fetch サーバーが Claude Code からも使えた。

  ■演習の `app/mcp_servers.json` との比較
  演習のファイル（STEP 4 まで終えた状態）：
  ```json
  {
    "mcpServers": {
      "glossary": {
        "command": "uv",
        "args": ["run", "python", "-m", "app.mcp_server"]
      },
      "fetch": {
        "command": "uvx",
        "args": ["mcp-server-fetch==2026.11.11", "--no-readability-js"]
      },
      "aws": {"url": "https://knowledge-mcp.global.api.aws"}
    }
  }
  ```

  | 観点 | 演習（`app/mcp_servers.json`） | Claude Code（`.mcp.json` など） |
  |---|---|---|
  | 全体の形 | `mcpServers` の下にサーバー名ごとに書く | 同じ |
  | コマンド起動 | `command` と `args` | 同じ `command` と `args` に、`"type": "stdio"` と `"env": {}` が付く |
  | URL 接続 | `url` だけ | `"type": "http"` と `url` |
  | 種類の見分け方 | `command` があれば起動、`url` があれば接続 | `type` で明示する |
  | 設定の場所 | ファイル1つ | スコープで保存先が分かれる（`~/.claude.json`、`.mcp.json`）。claude.ai のコネクタも加わる |
  | 追加の方法 | ファイルを手で編集 | `claude mcp add` コマンド、またはファイルを直接編集 |
  | 承認 | なし | project スコープのサーバーは初回に承認が必要 |
  | ツールの確認 | `--list-tools` | `/mcp` → サーバーを選択 → View tools |

  fetch の `command` と `args` はまったく同じ書き方だった。そのため、演習の設定は `type` を足せば、ほぼそのまま Claude Code の `.mcp.json` に移せそうだと分かった。

- 気づき・疑問：
  - 自分で追加していない claude.ai のコネクタ（Gmail など）まで自動で使える状態になっていたのには驚いた。使うツールが増えるほど、モデルに渡る説明文も増える。演習の「外部ツールを足す前の確認」のとおり、何がつながっているかを `claude mcp list` や `/mcp` で確認する習慣が大事。
  - 演習の `--trace` ではツールの引数まで見えたが、Claude Code の通常画面では「Called fetch」のようにまとめて表示される。引数まで確認したいときにどう見ればよいか。
  - Claude Code は auto mode が既定で、ツール呼び出しの承認を自動で判断していた。権限の扱いが、演習のエージェントとは大きく違っていた。
  - project スコープの承認は、クローンしたリポジトリが勝手にサーバーを起動しないための仕組みだと分かった。演習の設定ファイルにはこの確認がないので、他人のリポジトリの設定をそのまま実行するときは注意が必要だと思った。
