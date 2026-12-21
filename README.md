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

Official explanations of Claude Code features are left to the [official Japanese docs](https://code.claude.com/docs/ja). The docs here hold only the owner's judgment, measurements, and operations.

| Document | Description |
|----------|-------------|
| [Tool Stack](docs/tool-stack.md) | AI agents, MCP servers, and other tools in use |
| [Design Workflow](docs/design-workflow.md) | Which design tool to use when — Claude Design, Figma MCP, and design skills — plus adoption criteria for third-party design tools and how to make logos and brand assets |
| [AI Design Tools](docs/ai-design-tools.md) | Specs and current state of AI design tools — Claude Design (primary), Figma Make / Figma MCP (secondary), v0, Google Stitch — plus step-by-step `/design-sync` usage with Claude Code |
| [Design Tokens](docs/design-tokens.md) | Design tokens from first principles — the DTCG 2025.10 stable spec, where to put the source of truth (Figma / code + registry / neutral JSON), and how each AI tool ingests a design system |
| [MCP Server Setup Guide](docs/mcp-setup.md) | Converting JSON MCP configs to `claude mcp add`, and the measured plugin vs claude.ai connector duplicate that hides both in sessions |
| [Official Docs Routes](docs/official-docs-routes.md) | Which official route Claude uses to read each technology's docs — vendor docs MCPs, bundled docs, llms.txt and `.md` pages, then Context7 — why the order changed from Context7-first, and what was installed |
| [Slack MCP with Multiple Workspaces](docs/slack-mcp-multi-workspace.md) | Using a work and a personal Slack workspace from Claude Code — why the plugin and the claude.ai connector cannot run in one session, and how to pick a workspace per project |
| [Figma MCP Auth & Account Switching](docs/figma-mcp.md) | How the official Figma plugin's MCP server signs in (OAuth), which files it can read, how to check the signed-in account, and how to switch Figma accounts |
| [Skills Progressive Disclosure](docs/skills-progressive-disclosure.md) | When to split a skill into references — thresholds for Japanese text, a decision flow, and the report-session example |
| [ClaudeCode SubAgents Guide](docs/sub-agents.md) | How this setup runs subagents: the flat-parallel policy and the JARVIS plugin's parallel dispatch |
| [Harness Design Guide](docs/harness.md) | Anthropic's "agentic harness" design — multi-agent generator/evaluator pattern, sprint contracts, and Claude Code applications |
| [ClaudeCode Best Practices](docs/best-practices.md) | Best practices based on official documentation, with the owner's judgment (updates are proposed by the `claude-whats-new` skill and applied only after approval) |
| [Memory (CLAUDE.md) Guide](docs/memory.md) | Memory notes from practice: the symlink and 4-hop limits, the measured import savings, and how JARVIS routes memories |
| [Session History & `--resume`](docs/session-history.md) | What was verified about the session JSONL store and `--resume`, and the runbook for renaming a project directory safely |
| [GitHub Actions Claude Code Review](docs/github-actions-claude-code-review.md) | Setting up the claude[bot] PR review action — the two-layer permission model, copy-paste workflow, troubleshooting, and the `/setup-github-claude-code-review` skill |
| [Why Claude Reviews Claude's Code](docs/why-ai-review-ai-code.md) | Why code written with Claude locally still gets a `claude[bot]` review in CI — what each Claude can see, self-evaluation bias, what CI adds over local `/code-review`, examples from this repository, and the limits |
| [Zed Editor Guide](docs/zed.md) | Using Zed as the ACP host for Claude Code — recommended shortcuts, dev workflow, and parallel agents across projects |
| [Zed Shortcuts Cheatsheet](docs/zed-shortcuts.md) | Personal cheatsheet for the customized `keymap.json` — multi-project navigation, focus flow, mnemonics, and troubleshooting |
| [Terminal Display Readability](docs/terminal-display.md) | Why Claude Code replies render in one color, themes vs. mods, coloring replies with the `splash` mod, tmux truecolor, and the Zed agent panel |
| [Model Comparison & Plan Limits](docs/model-comparison.md) | Why weekly limits drain faster on some models (an estimate), model selection guidance, and what to do after a promotion ends |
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

Claude Code の機能の公式な解説は [公式の日本語版ドキュメント](https://code.claude.com/docs/ja) に任せる。ここに置くのは、自分の判断・実測・運用の記録だけである。

| ドキュメント | 内容 |
|------------|------|
| [使用ツールスタック](docs/tool-stack.md) | AI エージェント・MCP サーバーなど使用ツール一覧 |
| [デザインワークフロー](docs/design-workflow.md) | デザインツールの使い分け — Claude Design・Figma MCP・各種スキル — と外部デザインツールの採否基準、ロゴ・ブランドアセットの作り方 |
| [AI デザイン制作ツール](docs/ai-design-tools.md) | AI デザインツールの仕様と現在地 — Claude Design（主）・Figma Make / Figma MCP（次点）・v0・Google Stitch — と Claude Code との `/design-sync` 実践手順 |
| [デザイントークン](docs/design-tokens.md) | デザイントークンの概念と規格 — DTCG 2025.10 安定版・正本をどこに置くか（Figma / コード + registry / 中立 JSON）・各 AI ツールへの渡し方 |
| [MCP サーバーの追加方法ガイド](docs/mcp-setup.md) | JSON の MCP 設定を `claude mcp add` に変換する手順と、plugin と claude.ai の connector の重複で両方が使えなくなる問題（実測） |
| [技術ごとの公式ドキュメントの参照経路](docs/official-docs-routes.md) | 技術ごとに、Claude が公式 docs を読む経路 — 提供元の docs MCP・同梱 docs・llms.txt と `.md`・Context7 — と、「まず Context7」から順番を変えた理由、入れた物 |
| [Slack の MCP で複数のワークスペースを使い分ける](docs/slack-mcp-multi-workspace.md) | 仕事用と個人用の Slack を ClaudeCode から使う手順 — plugin と claude.ai の connector を 1 つのセッションで併用できない理由と、プロジェクトごとにワークスペースを分ける方法 |
| [Figma MCP の認証とアカウント切り替え](docs/figma-mcp.md) | 公式 Figma plugin の MCP の認証方式（OAuth）・読めるファイル・サインイン中のアカウントの確かめ方・アカウントの切り替え手順 |
| [Skills の段階的開示](docs/skills-progressive-disclosure.md) | skill を references に分ける判断 — 日本語での目安・判断フロー・report-session の実践例 |
| [ClaudeCode SubAgents ガイド](docs/sub-agents.md) | SubAgent の運用 — フラット並列の方針と、JARVIS Plugin による並列ディスパッチ |
| [ハーネス設計ガイド](docs/harness.md) | Anthropic 提唱の「agentic harness」— マルチエージェントの生成器/評価器パターン・スプリント契約・ClaudeCode への応用 |
| [ClaudeCode のベストプラクティス](docs/best-practices.md) | 公式ドキュメントに基づくベストプラクティスと自分の判断（更新は `claude-whats-new` スキルが提案し、承認したものだけ反映する） |
| [メモリ（CLAUDE.md）ガイド](docs/memory.md) | メモリの運用 — symlink と 4 hops の制約、インポートの節約の実測、JARVIS の振り分け |
| [セッション履歴と `--resume`](docs/session-history.md) | セッション JSONL ストアと `--resume` について実機で確かめたこと・プロジェクトディレクトリの安全なリネーム手順 |
| [GitHub Actions Claude Code レビュー設定](docs/github-actions-claude-code-review.md) | claude[bot] による PR 自動レビューの設定 — 2 層の権限モデル・コピペ用 workflow・トラブルシュート・`/setup-github-claude-code-review` スキル |
| [Claude で書いたコードを、なぜ Claude にレビューさせるのか](docs/why-ai-review-ai-code.md) | ローカルの Claude で書いたコードを CI の `claude[bot]` にレビューさせる理由 — 2 つの Claude が持つ情報の違い・自己評価の甘さ・ローカルの `/code-review` に対して CI が足すもの・本リポジトリでの実例・限界 |
| [Zed エディタ活用ガイド](docs/zed.md) | Claude Code の ACP ホストとしての Zed — 推奨ショートカット・開発ワークフロー・複数プロジェクトの Parallel Agents |
| [Zed ショートカット・チートシート](docs/zed-shortcuts.md) | カスタム `keymap.json` の個人用速習ガイド — 複数プロジェクト運用・フォーカス移動・記憶の補助・トラブルシュート |
| [端末での表示を見やすくする](docs/terminal-display.md) | 返答が白一色になる理由、テーマと mod の違い、`splash` mod による返答の色分け、tmux の truecolor、Zed のエージェントパネル |
| [モデル比較とプラン制限](docs/model-comparison.md) | モデルによって weekly limit の消費が速い理由の見立て・モデル選択の指針・プロモーション終了後の運用 |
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
