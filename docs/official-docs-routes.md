# 技術ごとの公式ドキュメントの参照経路

> この doc は、公式の説明は各提供元に任せ、自分の判断・実測・運用だけを書く。用語（提供元公式・マーケット掲載・非公式・参照経路）は [GLOSSARY.md](../GLOSSARY.md) で定めている。
>
> 調べた日: 2026-12-16（2026-12-21 に、表の URL を curl で、MCP のツール名を `tools/list` で確かめ直した）

個人開発と業務で使う技術のすべてについて、提供元公式の Plugin・MCP・Skill・llms.txt があるかを調べた。そのうえで、Claude Code が公式ドキュメントをすぐに引ける環境を作った。この doc はその結果と、情報収集の順番を組み替えた理由をまとめる。

## 結論

- 認証のいらない提供元公式の docs MCP を、user スコープに 5 つ足した（Claude API・Claude Code・OpenAI・Bun・Docker）。MongoDB は公式 Plugin を入れた。docs の検索は接続文字列なしで使える
- 情報収集の順番を「まず Context7」から、**提供元の MCP → 提供元の一次テキスト（同梱 docs・llms.txt・`.md`）→ Context7 → DeepWiki → WebSearch** に変えた
- 認証が要る docs ツール（Stripe・Sentry・Prisma・GitHub MCP の docs）は認証せず、llms.txt と `.md` ページを第一経路にした
- 指針を足す Skill は、Next.js 公式の 7 つだけを入れた

## 順番を組み替えた理由

以前は「ライブラリの docs はまず Context7」というルールで運用していた。調べ直すと、次の 3 つが分かった。

1. **Context7 は第三者の索引である。** 提供元の原文ではなく、索引の更新が遅れることがある。実際、2026-11-08 時点の Claude Code の索引は v2.1.278 までで、手元は 2.1.319 だった
2. **提供元が原文を機械向けに出すようになった。** 多くの提供元が `llms.txt` と、ページの `.md` 版を出している。Next.js 16.2 以降は docs を `node_modules/next/dist/docs` に同梱していて、プロジェクトのバージョンとずれない。Next.js の公式ガイドも、フレームワークの知識は同梱 docs から得るとしている
3. **提供元の MCP にも、中身が Context7 の物がある。** Vercel の MCP の docs 検索は、ツールの説明で Context7 の索引を使うと書いている。正確な文面が要るときは `vercel.com/docs/<page>.md` を読む

そこで、提供元の原文を先に読み、Context7 は「提供元の経路が無い技術」と「複数バージョンをまたいだ検索」に使うことにした。DeepWiki はリポジトリの実装を調べる道具で、docs の代わりにはしない。

Context7 の MCP サーバーは「必ず最初に Context7 を呼ぶ」と指示してくる。同じ指示の中に「ユーザーやプロジェクトの指示が優先する」とあるので、グローバルの指示に上の順番を書けば、そちらが勝つ。

## 技術ごとの参照経路

「第一経路」が最初に使う物、「次の経路」は第一経路で足りないときの物である。

### 提供元の MCP がある技術

| 技術 | 第一経路 | 次の経路 | 備考 |
|---|---|---|---|
| Claude API / Managed Agents | `claude-platform-docs` MCP（`platform.claude.com/docs/mcp`） | 組み込みの `claude-api` skill | 認証なし |
| Claude Code / Agent SDK | `claude-code-docs` MCP（`code.claude.com/docs/mcp`） | `code.claude.com/docs/en/<page>.md` | 認証なし。Agent SDK の docs はこちらにある（Claude Platform の MCP には無い） |
| OpenAI API | `openai-docs` MCP（`developers.openai.com/mcp`） | `developers.openai.com/llms.txt` | 認証なし |
| Gemini API | `gemini-api-docs` MCP | `aistudio.google.com/llms.txt` | 認証なし |
| Bun | `bun-docs` MCP（`bun.com/docs/mcp`） | `bun.com/llms.txt` | 認証なし。提供元の告知は見つかっていない（下の「出典」） |
| Docker | `docker-docs` MCP（`ai-backend-service.docker.com/mcp`） | `docs.docker.com/llms.txt` | 認証なし。llms.txt で告知されている |
| MongoDB | `mongodb` Plugin の `search-knowledge` | `www.mongodb.com/docs/llms.txt` | 接続文字列なしで使える。Amazon DocumentDB は AWS の docs で引く |
| Supabase | `supabase` MCP の `search_docs` | `supabase.com/llms.txt` | 手元は個人アクセストークンを使う stdio 版（`--read-only`） |
| Firebase | `firebase` Plugin の `developerknowledge_*` | `firebase.google.com/static/docs/llms.txt` | Firebase CLI のログイン情報で動く（[Firebase MCP server](https://firebase.google.com/docs/ai-assistance/mcp-server)） |
| Google Cloud・Workspace API・Apps Script | Developer Knowledge MCP | ページの `.md` 版 | |
| Cloudflare | `cloudflare` Plugin の `docs` | `developers.cloudflare.com/<product>/llms.txt` | |
| Vercel | `vercel` Plugin の `search_vercel_documentation` | `vercel.com/docs/<page>.md` | 検索の中身は Context7 の索引 |
| AWS | `aws-docs` MCP。CDK / CloudFormation は `aws-iac` MCP | `docs.aws.amazon.com/llms.txt` | SAM も aws-docs で引ける |
| Terraform | provider・module は `terraform` Plugin | 言語・CLI は Context7 | Plugin はレジストリだけを扱う |
| Slack API | `slack` Plugin の `slack-docs`・`slack-api` skill | `docs.slack.dev/llms.txt` | Slack の MCP はワークスペースのデータ用 |
| Microsoft / Azure | `microsoft-docs` Plugin | | |
| 1Password（開発者向け） | `1password-dev` MCP | | 使い方のヘルプ（support.1password.com）は入っていないので WebFetch で読む |

### 提供元の一次テキストが第一経路の技術

| 技術 | 第一経路 | 次の経路 |
|---|---|---|
| Next.js | 同梱 `node_modules/next/dist/docs`（16.2+） | `nextjs.org/docs/llms.txt`・`llms-full.txt` |
| Turborepo | 同梱 `node_modules/turbo/docs`、`turbo docs <query>` | `turborepo.dev/llms.txt` |
| React・Node.js・shadcn/ui・Base UI・Fumadocs・GSAP・Vite・Vitest・PHPStan | 各サイトの `llms.txt` → `.md`（`react.dev`・`nodejs.org`・`ui.shadcn.com`・`base-ui.com`・`www.fumadocs.dev`・`gsap.com`・`vite.dev`・`vitest.dev`・`phpstan.org`） | Context7 |
| Zod・Hono・Composer・Pest | `llms-full.txt`（Hono は `llms-small.txt` もある） | Context7 |
| Drizzle ORM | `orm.drizzle.team/llms.txt` | Context7（llms-full は 3.8 MB あるので、全体の検索は Context7 が向く） |
| Laravel | `laravel.com/php/docs/{12.x\|13.x}/<page>.md`、検索は `laravel.com/llms/search?q=` | Context7 |
| Stripe・Sentry・Prisma・GitHub | 各 docs の `llms.txt` → `.md` | Context7。docs ツールは認証が要るので使っていない |
| Discord API | `docs.discord.com/llms.txt` → `.md` | Context7 |

### 提供元の経路が無いので Context7 を使う技術

TypeScript、Tailwind CSS、Auth.js、PHP、PostgreSQL、PostGIS、MySQL、Valkey、Backlog API、pnpm、Biome、ESLint、Prettier、Jest、Playwright、PHPUnit。

- いずれも、提供元の docs MCP も llms.txt も見つからなかった（2026-12-16）。原文は公式サイトを WebFetch で読む
- MySQL は Context7 の索引の評価が低く、dev.mysql.com は自動取得を 403 で拒むことがある。結論の根拠にするときは原文を開いて確かめる
- Valkey の docs として redis.io を使わない。Valkey は Redis から分かれた別の製品である
- Playwright・ESLint・shadcn・Drizzle Kit の MCP は操作用で、docs は引けない

## 入れた物と入れなかった物

### 入れた物（user スコープ）

```bash
claude mcp add --transport http --scope user claude-platform-docs https://platform.claude.com/docs/mcp
claude mcp add --transport http --scope user claude-code-docs https://code.claude.com/docs/mcp
claude mcp add --transport http --scope user openai-docs https://developers.openai.com/mcp
claude mcp add --transport http --scope user bun-docs https://bun.com/docs/mcp
claude mcp add --transport http --scope user docker-docs https://ai-backend-service.docker.com/mcp
claude plugin install mongodb@claude-plugins-official --scope user
npx skills add vercel/next.js -g -a claude-code -s 'next-*' -y
```

- `skills add` は取得した物を確認なしで入れる。入れた後に、7 つの SKILL.md が Markdown だけで、`curl`・`| sh`・`eval` などを含まないことを確かめた

- 5 つの HTTP MCP のツールは、どれも readOnlyHint（読み取り専用の印）付きだった。`tools/list` で確かめた
- MongoDB の Plugin は DB を操作するツールも持つ。提供元の既定のまま入れ、docs の 2 つ（`search-knowledge`・`list-knowledge-sources`）だけを確認なしで使えるようにした
- 新しい docs のツールは、`~/.claude/settings.json` の `PreToolUse`（allow を返す hook）と `PermissionRequest` の両方に、`mcp__bun-docs__search_bun` のような `mcp__<サーバー名>__<ツール名>` の完全一致で足した。片方だけだと、Plan モードかそれ以外のどちらかで承認待ちになる。Plan モードでは、読み取り専用でない呼び出しに PreToolUse の allow が効かないためである（[Hook approvals in plan mode](https://code.claude.com/docs/en/permissions#hook-approvals-in-plan-mode)）。MCP ツールは、`readOnlyHint` が `true` の物だけが読み取り専用と扱われる（[公式](https://code.claude.com/docs/en/plugins/mods/events#check-whether-a-tool-call-is-read-only)）
- 表に載せた docs のドメインは、`permissions.allow` に `WebFetch(domain:<host>)` で足した（[公式の書式](https://code.claude.com/docs/en/permissions.md)）

### 入れなかった物

| 物 | 理由 |
|---|---|
| Stripe・Sentry・Prisma の docs ツール、GitHub MCP の docs ツール | 認証が要る。llms.txt と `.md` で足りる |
| Discord の docs MCP（`docs.discord.com/mcp`） | 使う頻度が低い。llms.txt で引ける |
| Next.js 以外の指針系の Skill | Next.js 公式は「知識は同梱 docs から、Skill は作業手順」と分けている。手順の Skill だけを入れた |
| Laravel Boost | アプリごとに dev 依存として入れる物で、チームのリポジトリを変えることになる。チームへの提案に回した |

## Context7 の使い方

- 提供元の経路が無い技術と、複数のバージョンをまたいで探すときに使う
- `resolve-library-id` には、ライブラリ名だけでなく質問文も渡す。結果の ID は、名前の一致・説明・スニペット数・評価を見て選ぶ
- 結論の根拠として引用するのは、Context7 の要約ではなく、索引が指す公式ページの原文である

## 出典

- [Next.js: AI Agents](https://nextjs.org/docs/app/guides/ai-agents)（同梱 docs と AGENTS.md）
- [Claude Code: Permissions](https://code.claude.com/docs/en/permissions.md)（`WebFetch(domain:…)` の書式）
- [OpenAI: Docs MCP](https://developers.openai.com/learn/docs-mcp.md)
- Bun の docs MCP: 告知ページは見つからなかった。サーバーが提供元のドメイン（`bun.com/docs/mcp`）にあり、`initialize` の応答の `serverInfo` が「Bun docs」であることで提供元公式と判断した（2026-12-21）
- [Docker docs llms.txt](https://docs.docker.com/llms.txt)（9 行目で docs MCP を告知）
- [Next.js: Skills for multi-step workflows](https://nextjs.org/docs/app/guides/ai-agents#skills-for-multi-step-workflows)（「Framework knowledge comes from the bundled docs, not from Skills.」）
- [MongoDB MCP Server](https://github.com/mongodb-js/mongodb-mcp-server)
- [Laravel Boost](https://laravel.com/php/docs/12.x/boost)
- [llms.txt の提案](https://llmstxt.org/)
