# JARVIS

> *"Just a Really Very Intelligent System"*

[日本語版はこちら](#jarvis-1)

A personal repository documenting experiments, best practices, and ongoing learnings in AI-powered development.

## Why JARVIS?

"JARVIS" is an homage to Tony Stark's J.A.R.V.I.S. — a personal attempt to build a "Just a Really Very Intelligent System" in the age of AI and LLMs.

Keeping up with every advancement in the rapidly evolving LLM/AI landscape isn't realistic. However, the outlines of a "grand design for AI-powered development" are starting to take shape. This repository captures that journey — recording and visualizing the process on GitHub, with a focus on reproducibility, version control, and continuously improving the development workflow.

### Principles

- **Progress over perfection** — Improve step by step rather than chasing the ideal
- **AI as a tool, humans at the helm** — Design, decisions, and accountability always rest with the human
- **Document for reproducibility** — Record specifics so the same setup can be rebuilt in any environment
- **Keep it fresh** — Actively update or remove outdated information

## Documentation

| Document | Description |
|----------|-------------|
| [Tool Stack](docs/tool-stack.md) | AI agents, MCP servers, and other tools in use |
| [Design Workflow](docs/design-workflow.md) | Which design tool to use when — Claude Design, Figma MCP, and design skills — plus adoption criteria for third-party design tools and how to make logos and brand assets |
| [AI Design Tools](docs/ai-design-tools.md) | Specs and current state of AI design tools — Claude Design (primary), Figma Make / Figma MCP (secondary), v0, Google Stitch — plus step-by-step `/design-sync` usage with Claude Code |
| [Design Tokens](docs/design-tokens.md) | Design tokens from first principles — the DTCG 2025.10 stable spec, where to put the source of truth (Figma / code + registry / neutral JSON), and how each AI tool ingests a design system |
| [ClaudeCode Configuration Files](docs/config-files.md) | 6 JSON config files — purpose, scope, precedence, and reference table |
| [Claude Desktop Configuration](docs/claude-desktop.md) | `claude_desktop_config.json` details and differences from ClaudeCode |
| [MCP Server Setup Guide](docs/mcp-setup.md) | `claude mcp add` syntax, JSON-to-CLI conversion, scope usage and precedence, and the plugin vs claude.ai connector duplicate that hides plugin tools in sessions |
| [Slack MCP with Multiple Workspaces](docs/slack-mcp-multi-workspace.md) | Using a work and a personal Slack workspace from Claude Code — why the plugin and the claude.ai connector cannot run in one session, and how to pick a workspace per project |
| [Figma MCP Auth & Account Switching](docs/figma-mcp.md) | How the official Figma plugin's MCP server signs in (OAuth), which files it can read, how to check the signed-in account, and how to switch Figma accounts |
| [ClaudeCode Slash Commands Guide](docs/slash-commands.md) | Built-in commands and bundled skills — context management, session control, and productivity workflows |
| [ClaudeCode Skills Guide](docs/skills.md) | Skills overview — prerequisites, usage, frontmatter, patterns, and tips |
| [Skills Progressive Disclosure](docs/skills-progressive-disclosure.md) | How skills load context on demand — progressive disclosure design and reference splitting |
| [ClaudeCode Plugins Guide](docs/plugins.md) | Plugins overview — structure, plugin.json, marketplace, installation, updates, and tips |
| [ClaudeCode Mods Guide](docs/mods.md) | Mods (function hooks shipped in plugins) — how they intercept Claude Code events, the trust model, built-in mods, and how to stop or manage them |
| [ClaudeCode SubAgents Guide](docs/sub-agents.md) | SubAgents overview — built-in agents, custom creation, practical patterns, and tips |
| [Claude Projects](docs/claude-projects.md) | Claude Projects — a coordinator that runs parallel threads as cloud sessions; what each thread loads, defaults, availability, and how it compares with subagents and dynamic workflows |
| [ClaudeCode Hooks Guide](docs/hooks.md) | Hooks overview — lifecycle events, configuration structure, hookSpecificOutput, and deterministic automation |
| [Harness Design Guide](docs/harness.md) | Anthropic's "agentic harness" design — multi-agent generator/evaluator pattern, sprint contracts, and Claude Code applications |
| [ClaudeCode Best Practices](docs/best-practices.md) | Best practices based on official documentation (kept fresh via the claude-docs-sync skill) |
| [Memory (CLAUDE.md) Guide](docs/memory.md) | Memory system — CLAUDE.md hierarchy, auto-memory, imports, and context management |
| [Session History & `--resume`](docs/session-history.md) | The session JSONL store, how `--resume` matches sessions by `cwd`, the safe project-directory rename procedure, and Zed/ACP session visibility |
| [Claude Tag (Slack)](docs/claude-tag.md) | The organization-shared `@Claude` in Slack — which Claude Code config carries over (`CLAUDE.md`, `.claude/rules/`, `.claude/skills/`) and which does not (repository hooks, `.mcp.json`, effort, local settings), the session/sandbox model, per-scope permissions, and usage-based billing |
| [Claude Meetings (Google Meet)](docs/claude-meetings.md) | Adding Claude to Google Meet calls (beta, Team / Enterprise) to take notes and produce meeting minutes — Owner and member setup, auto-join for internal meetings vs manual add with consent for external guests, a minutes prompt, pricing and data retention, and coexistence with Granola |
| [GitHub Actions Claude Code Review](docs/github-actions-claude-code-review.md) | Setting up the claude[bot] PR review action — the two-layer permission model, copy-paste workflow, troubleshooting, and the `/setup-github-claude-code-review` skill |
| [Managed Code Review](docs/code-review.md) | Anthropic-hosted PR review for Team / Enterprise (GA 2026-10-15) — setup, review levels, REVIEW.md / CLAUDE.md, billing, and how it compares with local `/code-review` and the GitHub Action |
| [Why Claude Reviews Claude's Code](docs/why-ai-review-ai-code.md) | Why code written with Claude locally still gets a `claude[bot]` review in CI — what each Claude can see, self-evaluation bias, what CI adds over local `/code-review`, examples from this repository, and the limits |
| [Zed Editor Guide](docs/zed.md) | Using Zed as the ACP host for Claude Code — core usage, recommended shortcuts, dev workflow, and parallel agents across projects |
| [Zed Shortcuts Cheatsheet](docs/zed-shortcuts.md) | Personal cheatsheet for the customized `keymap.json` — multi-project navigation, focus flow, mnemonics, and troubleshooting |
| [Terminal Display Readability](docs/terminal-display.md) | Why Claude Code replies render in one color, themes vs. mods, coloring replies with the `splash` mod, tmux truecolor, and the Zed agent panel |
| [Model Comparison & Plan Limits](docs/model-comparison.md) | Per-token pricing, tokenizer generations, thinking overhead, and weekly-limit consumption for Fable 5.1 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 (with the previous Fable 5 / Opus 5 / Sonnet 5 / Haiku 4.5 generation kept for comparison), effort defaults, and the Fable 5 promotional access that ended 2026-07-19 |
| [LLM API Pricing Comparison](docs/llm-api-pricing-comparison.md) | Cross-vendor API pricing and specs for Anthropic / OpenAI / Google — unit prices, caching and batch discounts, long-context surcharges, tokenizer generation gaps, and image-token formulas |
| [Remote Work & Async Communication](docs/remote-async-communication.md) | Practices for making asynchronous communication actually work on a small remote team — sync/async decision criteria, the reaction-vs-reply boundary, response-time norms, a by-team-size adoption ladder, and failure patterns, sourced from GitLab / Doist / Microsoft / Buffer primary material |
| [Programming Language Trends](docs/programming-language-trends.md) | Where to check programming-language popularity — Languish, GitHut 2.0, Google Trends, TIOBE, PYPL, RedMonk, IEEE Spectrum, GitHub Octoverse, Stack Overflow Survey, and JetBrains — what each one actually measures, with screenshots and caveats |
| [Matt Pocock's AI Coding Environment](docs/matt-pocock-dev-environment.md) | How the author of mattpocock/skills actually runs AI coding, checked against his own X posts — Cursor → VS Code on WSL → a Hetzner VM driven from Discord, plus a home repo with an LLM wiki and Sandcastle |
| [mattpocock-skills Guide](docs/mattpocock-skills/README.md) | Japanese guide to all 27 skills in the mattpocock-skills plugin (v1.3.1): what each does, who can invoke it, and what it writes to git / GitHub, plus a playbook for running the flows in personal and team repositories |
| [Key People Behind Claude](docs/claude-key-people.md) | Who to follow to learn Claude-centered development — 14 people inside Anthropic (Claude Code, MCP, Agent Skills) and outside (skills packs, the Ralph loop, context engineering), with where they publish, what to learn, and who left in 2026 |
| [Their AI Coding Environments](docs/claude-key-people-dev-environments.md) | How 13 of the key people (Boris Cherny, David Soria Parra, Simon Willison, Kieran Klaassen, Geoffrey Huntley, Dex Horthy and others) run AI coding — agents and models, parallel sessions and worktrees, local vs cloud, editors — verified from their own posts and blogs |
| [AI Frameworks Learning Guide](docs/ai-frameworks/README.md) | A beginner's series on 15 AI / ML frameworks across four layers — deep-learning foundations (PyTorch, JAX, Keras 3, TensorFlow), models and training (Transformers, TRL + PEFT), inference and serving (MLX-LM, vLLM, SGLang), and agents (LangGraph, Pydantic AI, OpenAI Agents SDK, Claude Agent SDK, Vercel AI SDK, Mastra) — with hands-on code verified on an Apple Silicon Mac and work use cases |
| [Python Learning Guide](docs/python/README.md) | A step-by-step Python guide for web developers coming from JavaScript / TypeScript (Node.js, Bun), as of 2026-11 — hands-on steps that grow one app (setup with uv, language differences, project layout, typing and Pydantic, Ruff and mypy, pytest, a Typer CLI, asyncio, a FastAPI service, data processing with Polars / pandas / DuckDB, and packaging with Docker and CI) plus per-tool topic summaries (uv, pip and venv, pyproject.toml, imports, package managers, Ruff, type checkers, pytest, Pydantic, and a library map), with examples run on an Apple Silicon Mac |
| [Static Site Hosting](docs/static-hosting.md) | How to choose a static-site host with a permanent free tier, as of 2026-11 — GitHub Pages, Cloudflare (Workers Static Assets / Pages), Vercel, Netlify, AWS S3 + CloudFront, Firebase Hosting, Azure Static Web Apps, Render, and GitLab Pages — with picks by use case (single page, ~50 pages, a page added daily; non-commercial vs monetized), monthly cost estimates at 10k / 100k / 1M page views, selection criteria, custom-domain setup (apex vs subdomain, whether DNS can stay at your registrar), and how GitHub Pages URLs are assigned |

---

<a id="jarvis-1"></a>

# ジャーヴィス

[English version is above](#jarvis)

AI を活用した開発における試行錯誤・実験・検証の記録と、現時点のベストプラクティスをまとめる個人リポジトリ。

## Why JARVIS?

"JARVIS" は Tony Stark の J.A.R.V.I.S. へのオマージュである。AI・LLM 時代に、自分だけの "Just a Really Very Intelligent System" を構築する試みとして名付けた。

LLM/AI の進化すべてに追従するのは現実的に難しい。しかし「AI を使って開発するためのグランドデザイン」の輪郭が見え始めてきた。このリポジトリは、その試行錯誤の過程を GitHub 上に記録・可視化し、再現性・バージョン管理を重視しながら、開発プロセスを継続的に改善していくことを目的としている。

### 方針

- **完成よりも継続** — 完璧を目指さず、ステップ・バイ・ステップで改善する
- **AI は手段、人間が主体** — 設計・判断・責任は常に人間が担う
- **再現性を意識した記録** — 環境が変わっても再構築できるよう具体的に残す
- **鮮度を保つ更新** — 古い情報は積極的に更新または削除する

## ドキュメント

| ドキュメント | 内容 |
|------------|------|
| [使用ツールスタック](docs/tool-stack.md) | AI エージェント・MCP サーバーなど使用ツール一覧 |
| [デザインワークフロー](docs/design-workflow.md) | デザインツールの使い分け — Claude Design・Figma MCP・各種スキル — と外部デザインツールの採否基準、ロゴ・ブランドアセットの作り方 |
| [AI デザイン制作ツール](docs/ai-design-tools.md) | AI デザインツールの仕様と現在地 — Claude Design（主）・Figma Make / Figma MCP（次点）・v0・Google Stitch — と Claude Code との `/design-sync` 実践手順 |
| [デザイントークン](docs/design-tokens.md) | デザイントークンの概念と規格 — DTCG 2025.10 安定版・正本をどこに置くか（Figma / コード + registry / 中立 JSON）・各 AI ツールへの渡し方 |
| [ClaudeCode の設定ファイル一覧と役割](docs/config-files.md) | 6 つの JSON 設定ファイルの目的・スコープ・優先順位・対応表 |
| [Claude Desktop の設定ファイル](docs/claude-desktop.md) | `claude_desktop_config.json` の詳細と ClaudeCode との違い |
| [MCP サーバーの追加方法ガイド](docs/mcp-setup.md) | `claude mcp add` の構文・JSON からの変換方法・スコープの使い分けと優先順位・plugin と claude.ai の connector の重複でセッションから plugin のツールが消える問題 |
| [Slack の MCP で複数のワークスペースを使い分ける](docs/slack-mcp-multi-workspace.md) | 仕事用と個人用の Slack を ClaudeCode から使う手順 — plugin と claude.ai の connector を 1 つのセッションで併用できない理由と、プロジェクトごとにワークスペースを分ける方法 |
| [Figma MCP の認証とアカウント切り替え](docs/figma-mcp.md) | 公式 Figma plugin の MCP の認証方式（OAuth）・読めるファイル・サインイン中のアカウントの確かめ方・アカウントの切り替え手順 |
| [ClaudeCode スラッシュコマンドガイド](docs/slash-commands.md) | 組み込みコマンド・バンドルスキル — コンテキスト管理・セッション制御・生産性ワークフロー |
| [ClaudeCode Skills ガイド](docs/skills.md) | Skills の全容 — 前提知識・使い方・frontmatter・設計パターン・Tips |
| [Skills の段階的開示](docs/skills-progressive-disclosure.md) | Skills が必要な時だけコンテキストを読み込む仕組み — progressive disclosure 設計とリファレンス分割 |
| [ClaudeCode Plugins ガイド](docs/plugins.md) | Plugins の全容 — 構造・plugin.json・マーケットプレイス・インストール・アップデート・Tips |
| [ClaudeCode Mods ガイド](docs/mods.md) | Mods（plugin に入れる関数 hook）— Claude Code のイベントへの割り込み方・信頼モデル・組込み mod・止め方と組織での管理 |
| [ClaudeCode SubAgents ガイド](docs/sub-agents.md) | SubAgents の全容 — 組み込みエージェント・カスタム作成・実践パターン・Tips |
| [Claude Projects](docs/claude-projects.md) | Claude Projects — coordinator が並列 thread（cloud session）を回す仕組み・thread が読む設定・既定値・提供範囲・subagent / dynamic workflows との違い |
| [ClaudeCode Hooks ガイド](docs/hooks.md) | Hooks の全容 — ライフサイクルイベント・設定構造・hookSpecificOutput・決定論的な自動実行 |
| [ハーネス設計ガイド](docs/harness.md) | Anthropic 提唱の「agentic harness」— マルチエージェントの生成器/評価器パターン・スプリント契約・ClaudeCode への応用 |
| [ClaudeCode のベストプラクティス](docs/best-practices.md) | 公式ドキュメントに基づくベストプラクティス（claude-docs-sync スキルで鮮度を維持） |
| [メモリ（CLAUDE.md）ガイド](docs/memory.md) | メモリシステム — CLAUDE.md の階層・auto-memory・インポート・コンテキスト管理 |
| [セッション履歴と `--resume`](docs/session-history.md) | セッション JSONL ストア・`--resume` が `cwd` で突合する仕組み・プロジェクトディレクトリの安全なリネーム手順・Zed/ACP セッションの可視性 |
| [Claude Tag（Slack）](docs/claude-tag.md) | Slack 上で動く組織共有の `@Claude` — 継承される ClaudeCode 設定（`CLAUDE.md`・`.claude/rules/`・`.claude/skills/`）と継承されないもの（リポジトリの hooks・`.mcp.json`・effort・ローカル設定）・セッション / sandbox モデル・スコープ単位の権限・従量課金 |
| [Claude Meetings（Google Meet）](docs/claude-meetings.md) | Google Meet の通話に Claude を参加させて議事録を作る（beta、Team / Enterprise）— Owner とメンバーの設定・社内会議は Auto-join・社外会議は同意を取って手動追加・議事録の整形プロンプト・料金とデータ保持・Granola との併用 |
| [GitHub Actions Claude Code レビュー設定](docs/github-actions-claude-code-review.md) | claude[bot] による PR 自動レビューの設定 — 2 層の権限モデル・コピペ用 workflow・トラブルシュート・`/setup-github-claude-code-review` スキル |
| [マネージド Code Review](docs/code-review.md) | Team / Enterprise 向けの Anthropic ホスト型 PR レビュー（2026-10-15 GA）— 有効化・review level・REVIEW.md / CLAUDE.md・課金、ローカル `/code-review` や GitHub Actions 版との比較 |
| [Claude で書いたコードを、なぜ Claude にレビューさせるのか](docs/why-ai-review-ai-code.md) | ローカルの Claude で書いたコードを CI の `claude[bot]` にレビューさせる理由 — 2 つの Claude が持つ情報の違い・自己評価の甘さ・ローカルの `/code-review` に対して CI が足すもの・本リポジトリでの実例・限界 |
| [Zed エディタ活用ガイド](docs/zed.md) | Claude Code の ACP ホストとしての Zed — 主要な使い方・推奨ショートカット・開発ワークフロー・複数プロジェクトの Parallel Agents |
| [Zed ショートカット・チートシート](docs/zed-shortcuts.md) | カスタム `keymap.json` の個人用速習ガイド — 複数プロジェクト運用・フォーカス移動・記憶の補助・トラブルシュート |
| [端末での表示を見やすくする](docs/terminal-display.md) | 返答が白一色になる理由、テーマと mod の違い、`splash` mod による返答の色分け、tmux の truecolor、Zed のエージェントパネル |
| [モデル比較とプラン制限](docs/model-comparison.md) | Fable 5.1 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5（比較用に前世代の Fable 5 / Opus 5 / Sonnet 5 / Haiku 4.5 も残す）の per-token 料金・tokenizer 世代差・思考トークンオーバーヘッド・weekly limit 消費速度・既定 effort + 2026-07-19 に終了した Fable 5 プロモーショナルアクセス解説 |
| [LLM API 料金・スペック比較](docs/llm-api-pricing-comparison.md) | Anthropic / OpenAI / Google の API 料金横断比較 — 単価・キャッシュ / Batch 割引・長コンテキスト割増・tokenizer 世代差・画像トークン換算式 |
| [リモートワークと非同期コミュニケーション](docs/remote-async-communication.md) | 少人数リモートチームで非同期を機能させる実践集 — 同期 / 非同期の判断基準・リアクションと返信の境界・返信期待時間・チーム規模別の導入段階・失敗パターン（GitLab / Doist / Microsoft / Buffer の一次情報ベース） |
| [プログラミング言語の人気トレンドの調べ方](docs/programming-language-trends.md) | 言語の人気度を確認できるサイトとレポート — Languish・GitHut 2.0・Google Trends・TIOBE・PYPL・RedMonk・IEEE Spectrum・GitHub Octoverse・Stack Overflow Survey・JetBrains — が何を測っているか、スクリーンショットと読むときの注意 |
| [Matt Pocock の AI コーディング環境](docs/matt-pocock-dev-environment.md) | mattpocock/skills の作者が AI コーディングをどんな環境で行っているかを、本人の X の投稿で確かめた記録 — Cursor → WSL 上の VS Code → Discord から操作する Hetzner の VM、Home Repo と LLM wiki、Sandcastle |
| [mattpocock-skills ガイド](docs/mattpocock-skills/README.md) | mattpocock-skills plugin（v1.3.1）の 27 の skill を 1 本ずつ日本語で解説し、起動の区分と git / GitHub への書き込みをまとめたもの。個人開発とチーム開発で流れを回すための手順書つき |
| [Claude の開発を引っ張る人たち](docs/claude-key-people.md) | Claude を使った開発を学ぶためにフォローしたい 14 人 — Anthropic 社内（Claude Code・MCP・Agent Skills）と社外（スキル集・Ralph ループ・context engineering）、発信場所と学べること、2026 年に離れた人 |
| [Claude の主要人物の開発環境](docs/claude-key-people-dev-environments.md) | 上の 13 人（Boris Cherny・David Soria Parra・Simon Willison・Kieran Klaassen・Geoffrey Huntley・Dex Horthy ほか）の AI コーディングの環境 — エージェントとモデル、並列セッションと worktree、ローカルかクラウドか、エディタ — を本人の投稿とブログで確かめた記録 |
| [AI フレームワーク学習ガイド](docs/ai-frameworks/README.md) | AI / ML のフレームワーク 15 本を 4 層で学ぶ初学者向けシリーズ — 深層学習の基盤（PyTorch・JAX・Keras 3・TensorFlow）・モデルと学習（Transformers・TRL + PEFT）・推論と配信（MLX-LM・vLLM・SGLang）・エージェント（LangGraph・Pydantic AI・OpenAI Agents SDK・Claude Agent SDK・Vercel AI SDK・Mastra）。Apple Silicon の Mac で実行を確かめたハンズオンと、業務でのユースケース |
| [Python 学習ガイド](docs/python/README.md) | JavaScript / TypeScript で Web 開発をしてきたエンジニア向けに、2026-11 時点の Python の標準的な道具と書き方を順に学ぶシリーズ — 1 つのアプリを育てるステップ（uv での環境構築・文法の差分・プロジェクト構成・型と Pydantic・Ruff と mypy・pytest・Typer の CLI・asyncio・FastAPI の API・Polars / pandas / DuckDB でのデータ処理・Docker と CI での配布）と、道具ごとの要約（uv・pip と venv・pyproject.toml・import・パッケージマネージャ・Ruff・型チェッカー・pytest・Pydantic・ライブラリ地図）。Apple Silicon の Mac で実行を確かめた |
| [静的サイトホスティングの選び方](docs/static-hosting.md) | 恒久的な無料枠がある静的サイトホスティングの選び方（2026-11）— GitHub Pages・Cloudflare（Workers Static Assets / Pages）・Vercel・Netlify・AWS S3 + CloudFront・Firebase Hosting・Azure Static Web Apps・Render・GitLab Pages。用途別のおすすめ（単体ページ・50 ページ程度・毎日 1 ページ追加 × 非商用 / 収益化）、月 1 万 / 10 万 / 100 万 PV のコスト試算、判断基準、独自ドメイン・サブドメインで運用する場合の設定（DNS を今の業者に残せるか）、GitHub Pages の URL の決まり方 |
