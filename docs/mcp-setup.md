# MCP サーバーの追加方法ガイド

> この doc は、公式の説明は公式の日本語版に任せ、自分の判断・実測・運用だけを書く。公式: [MCP を使用して Claude Code をツールに接続する](https://code.claude.com/docs/ja/mcp) / [組織の MCP サーバーアクセスを制御する](https://code.claude.com/docs/ja/managed-mcp)
>
> 最終更新: 2026-12-13
>
> 技術ごとに、どの docs の MCP を入れて何を第一経路にしているかは [技術ごとの公式ドキュメントの参照経路](official-docs-routes.md) を参照。

## JSON 設定から `claude mcp add` への変換方法

多くの MCP ツールの GitHub には、Claude Desktop 向けの JSON 設定しか記載されていない。これを `claude mcp add` コマンドに変換する手順を解説する。

### 変換ルール

JSON の各フィールドは `claude mcp add` の以下の要素に対応する:

```
{
  "mcpServers": {
    "<name>": {                    → コマンドの <name> 引数
      "command": "<cmd>",          → -- の直後に置く
      "args": ["arg1", "arg2"],    → command の後ろに続ける
      "env": {
        "KEY": "VALUE"             → -e KEY=VALUE として指定
      }
    }
  }
}
```

**変換の公式**:
```
claude mcp add --transport stdio [-s <scope>] <name> [-e KEY=VALUE]... -- <command> <args...>
```

> **引数順序の注意**: `-e`（`--env`）は複数の `KEY=VALUE` を受け付けるため、**`--env` の直後にサーバー名を置くと、CLI はサーバー名も env ペアとして読んで拒否する**（`Invalid environment variable format: <name>` というエラーになる）。回避策は 2 つある。上の「変換の公式」のように `<name>` を `-e` より前に置くか、MCP ページの例 `claude mcp add --env AIRTABLE_API_KEY=YOUR_KEY --transport stdio airtable -- npx -y airtable-mcp-server` のように `--env` とサーバー名の間に `--transport stdio` など別のオプションを 1 つ以上挟む。
>
> **2026-10-11 訂正**: 以前は「`<name>` は `-e` より前に置かなければならない」と書いていたが、MCP ページは「`--env` とサーバー名の間に別のオプションを 1 つ以上挟めばよい」としている。

### 具体例: brave-search-mcp-server

GitHub（[brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server)）に記載されている JSON:

```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@brave/brave-search-mcp-server"],
      "env": {
        "BRAVE_API_KEY": "YOUR_API_KEY_HERE"
      }
    }
  }
}
```

**変換手順**:

| JSON フィールド | 値 | 変換先 |
|----------------|-----|--------|
| キー名 `"brave-search"` | — | `<name>` → `brave-search` |
| `"command"` | `"npx"` | `--` の直後 → `npx` |
| `"args"` | `["-y", "@brave/brave-search-mcp-server"]` | command の後 → `-y @brave/brave-search-mcp-server` |
| `"env"` | `{"BRAVE_API_KEY": "..."}` | `-e` オプション → `-e BRAVE_API_KEY=YOUR_API_KEY_HERE` |

**結果**:
```bash
# user スコープ（全プロジェクトで使いたい場合）
claude mcp add --transport stdio -s user brave-search -e BRAVE_API_KEY=YOUR_API_KEY_HERE -- npx -y @brave/brave-search-mcp-server

# local スコープ（デフォルト、現在のプロジェクトのみ）
claude mcp add --transport stdio brave-search -e BRAVE_API_KEY=YOUR_API_KEY_HERE -- npx -y @brave/brave-search-mcp-server
```

> **注意**: `npx -y` の `-y` は npm パッケージの自動インストール確認をスキップするフラグである。MCP サーバーの引数ではなく npx 自体のオプション。

### 具体例: codex (OpenAI)

Claude Desktop の `claude_desktop_config.json` に記載されている JSON:

```json
{
  "mcpServers": {
    "codex": {
      "command": "codex",
      "args": ["mcp-server"],
      "env": {
        "OPENAI_API_KEY": "sk-YOUR_OPENAI_API_KEY"
      }
    }
  }
}
```

**変換手順**:

| JSON フィールド | 値 | 変換先 |
|----------------|-----|--------|
| キー名 `"codex"` | — | `<name>` → `codex` |
| `"command"` | `"codex"` | `--` の直後 → `codex`（`codex` CLI がインストール済みである前提） |
| `"args"` | `["mcp-server"]` | command の後 → `mcp-server` |
| `"env"` | `{"OPENAI_API_KEY": "..."}` | `-e` オプション → `-e OPENAI_API_KEY=sk-YOUR_OPENAI_API_KEY` |

**結果**:
```bash
# user スコープ（全プロジェクトで使いたい場合。サブ AI エージェントとしての一般的な使い方）
claude mcp add --transport stdio -s user codex -e OPENAI_API_KEY=sk-YOUR_OPENAI_API_KEY -- codex mcp-server
```

> **前提**: `codex` コマンドが PATH に存在する必要がある（`npm install -g @openai/codex` 等でインストール済みであること）。`command` に `codex` を直接指定するのは、JSON 側の `"command": "codex"` と同じく「PATH 上の実行ファイルを起動する」という意味。
>
> **API キーの扱い**: `-s user` で追加すると `~/.claude.json`（MCP サーバーの保存先。settings.json ではない）に平文保存される。キーのローテーションや共有端末での利用時は、事前に `export OPENAI_API_KEY=...` しておき `-e OPENAI_API_KEY=$OPENAI_API_KEY` で渡す運用も検討する（ただし毎回 export が必要）。

### 変換時の注意点

1. **トランスポートの判定**: JSON に `"command"` があれば `stdio`、`"url"` なら `type` に合わせて `http` か `sse`（`sse` は非推奨のため新規は `http`）。`claude mcp add-json` で `url` のエントリを足すときは `type` を必ず付ける（公式は、`type` の無いエントリを stdio として読み、そのサーバーを読み込まないとしている）。`wss://` の WebSocket は `--transport` では足せないので、公式の [Option 4](https://code.claude.com/docs/ja/mcp#option-4-add-a-remote-websocket-server) の手順を使う
2. **`--` セパレータは stdio のみ**: `http` / `sse` では不要（URL を直接指定する）
3. **環境変数に API キーを含む場合**: `-e` で渡すか、事前に `export` しておく。`-s user` / `local` で保存すると `~/.claude.json` にキーが平文で保存される点に注意
4. **`--transport http` が args に含まれる場合**: これは MCP サーバー自体の内部オプション（サーバーが HTTP モードで起動する指示）であり、`claude mcp add` の `--transport` とは別物である。ClaudeCode と MCP サーバー間の通信は `stdio`（stdin/stdout 経由）のまま

## plugin と connector が同じ URL だと両方とも使えなくなる

> **2026-11-07 実測（v2.1.318）**。docs の優先順位（同じ URL のサーバーを ClaudeCode 側で追加していればそちらが優先され、claude.ai の connector は `/mcp` で hidden になる。公式: [MCP を使用して Claude Code をツールに接続する](https://code.claude.com/docs/ja/mcp)）と食い違う挙動であり、不具合と考えられる。changelog と issue での裏付けは取っていない。ただし公式は、`claude -p`・Agent SDK・VS Code のセッションでは逆に connector が plugin より優先されるとしている（"In `claude -p`, Agent SDK, and VS Code sessions, connectors rank above plugin-provided servers."。同ページの「スコープの階層と優先順位」）。

- **症状**: `claude mcp list` では plugin のサーバーが `✔ Connected` なのに、セッションの中にその plugin のツール（`mcp__plugin_<plugin>_<server>__*`）が 1 つも無い。claude.ai 側の同じサービスの connector が、要認証として表示されることがある。`claude mcp list` と `claude mcp get` はセッションとは別に接続を確かめるため、この状態を検出できない
- **原因**: plugin が提供するサーバーと claude.ai の connector が、同じ URL を指している。docs どおりなら plugin が優先され、connector が hidden になる。実際には互いを抑止し、両方のツールが消えた
- **connector が未接続でも起きる**。ClaudeCode は、一度もサインインしていない connector も一覧として取得するためである（docs: "Connectors you have never signed in to are collapsed behind a `Show unused connectors` row"）
- **確認した組み合わせ**: `plugin:figma:figma` と `claude.ai Figma`、`plugin:Notion:notion` と `claude.ai Notion`

**調べ方**: 小さいモデルで 1 回だけ実行し、ログを専用のファイルに書き出して検索する。プロジェクトの CLAUDE.md を読み込ませないよう、プロジェクトの外で実行する。

```bash
cd /tmp && log=$(mktemp) && claude -p "Reply with OK only." --model haiku --debug-file "$log"
grep -E 'Lazy dedup|Suppressing claude.ai connector' "$log"; rm -f "$log"
```

- ログには環境の情報なども書き出される。`mktemp` は所有者だけが読める（mode 0600）ファイルを作るので、それを `--debug-file` に渡し、確認後に消す。`/tmp/...` を直接渡すと、他のユーザーも読める権限（644）で作られた（実測）
- 検索している文言は ClaudeCode 内部のログで、版によって変わりうる（v2.1.318 で確認）

次の 2 行が**両方**出れば、この問題が起きている。上の確認は `claude -p` で動かすので、1 行目（plugin を抑止した）だけなら公式どおりの優先順位である。問題は、2 行目のように connector の側も抑止され、どちらも残らないことにある。

```
[MCP] Lazy dedup: suppressing 2 plugin server(s) that duplicate claude.ai connectors: plugin:figma:figma, plugin:Notion:notion
Suppressing claude.ai connector "claude.ai Figma": duplicates manually-configured "plugin:figma:figma"
```

**直し方**: `~/.claude/settings.json` の `deniedMcpServers` に、connector を**名前で**追加する。

```json
{
  "deniedMcpServers": [
    { "serverName": "claude.ai Figma" },
    { "serverName": "claude.ai Notion" }
  ]
}
```

- user 設定に書くので、すべてのプロジェクトでその connector が使えなくなる。connector ではなく plugin を使う前提の対処である
- `serverUrl` では指定しない。plugin も同じ URL を使うため、URL パターンで止めると plugin まで止まるおそれがある
- Figma は `~/.claude/settings.json` に、Notion は `--settings` で一時的に追加して試した。どちらもログから該当の行が消え、plugin のツールが使えるようになった（実測）
- 他の止め方と、実測で確かめたかどうかは次のとおり。どのセッションに効くか（ターミナル・cloud セッション・desktop app で効く設定が違う）は、公式 [MCP を使用して Claude Code をツールに接続する](https://code.claude.com/docs/ja/mcp) を参照する

| 方法 | 実測 |
|---|---|
| `ENABLE_CLAUDEAI_MCP_SERVERS=false` | plugin のツールが使えるようになった（すべての connector が止まる） |
| `disableClaudeAiConnectors: true` | 未検証（docs は上の環境変数と同じ効果としている） |
| `/mcp` でその connector をオフにする | 未検証。抑止されている状態の connector に効くかは確かめていない |

> ⚠️ **claude.ai 側で connector を削除しない**。組織（Team / Enterprise）が追加した connector は、claude.ai の設定画面のメニューに「全員に対して削除」しか無い。押すと、組織のメンバー全員から消える。自分の ClaudeCode だけで起きている問題は、ClaudeCode 側の設定で直す。

Figma に固有の手順（アカウントの確認と切り替え）は [figma-mcp.md](figma-mcp.md) にある。Slack で 2 つのワークスペースを使い分ける手順（plugin と connector を併用できなかった実測を含む）は [slack-mcp-multi-workspace.md](slack-mcp-multi-workspace.md) にある。

## 関連ドキュメント

- [figma-mcp.md](figma-mcp.md) — Figma MCP のアカウント確認と切り替え
- [slack-mcp-multi-workspace.md](slack-mcp-multi-workspace.md) — Slack で 2 つのワークスペースを使い分ける手順
- [tool-stack.md](tool-stack.md) — 接続している connector と MCP サーバーの一覧
- [memory.md](memory.md) — CLAUDE.md と Auto Memory の運用
