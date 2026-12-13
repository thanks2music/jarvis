# ClaudeCode SubAgents ガイド

> この doc は、公式の説明は公式の日本語版に任せ、自分の判断・実測・運用だけを書く。公式: [カスタムサブエージェントの作成](https://code.claude.com/docs/ja/sub-agents) / [エージェントを並列実行する](https://code.claude.com/docs/ja/agents)
>
> 最終更新: 2026-12-13

## nested subagent を使わずフラット並列にする

> **JARVIS Plugin の運用方針との関係**: 公式機能としては、サブエージェントが自身のサブエージェントを spawn する nested subagent が使える（既定でメインの会話から 3 層下まで。公式: [カスタムサブエージェントの作成](https://code.claude.com/docs/ja/sub-agents)）。本リポジトリの JARVIS Plugin は、コンテキスト連鎖・デバッグ容易性・コストの観点から **運用方針としてはフラット並列（nested を使わない）** を採る（後述「JARVIS Plugin による並列 SubAgent ディスパッチ」参照）。「機能として可能」と「運用方針として使う」はレイヤーが別である点に注意する。

## JARVIS Plugin による並列 SubAgent ディスパッチ

`/jarvis {内容}` の単一エントリで、内容に応じて部署 SubAgent を**並列起動**する運用パターン。本リポの JARVIS Plugin v0.6.0 で実装された (`~/.claude/plugins/jarvis/plugins/jarvis/skills/jarvis/SKILL.md` の「並列 SubAgent spawn プロトコル」セクション参照)。

**仕組み**:

1. メイン Claude がユーザーの発話をキーワード分類 (SKILL.md の「部署への振り分け」表)
2. 単一部署で完結する場合は 1 つの `Task` 呼び出し
3. **複数部署横断の場合は 1 アシスタントメッセージ内に複数の `Task` 呼び出しを配置** (並列 fan-out)
4. 各 SubAgent が部署 CLAUDE.md (`.jarvis/[部署]/CLAUDE.md`) を Read して責任範囲を厳守
5. メイン Claude が結果を統合し、矛盾がある場合は `AskUserQuestion` でユーザーに判断を仰ぐ

**重要な制約 (SubAgent 仕様より)**:

- SubAgent からは `AskUserQuestion` が使用不可。ユーザーへの問いはメイン Claude のみが担う
- SubAgent は「ユーザー確認が必要な事項」セクションを返却し、メイン Claude がそれを集約して `AskUserQuestion` で問う
- nested SubAgent は使わない (フラット並列)
- 部署 SubAgent を会話と別のモデル（定義の `model`）で動かすときは、定義に `effort` も書く。v2.1.317 から、別モデルの SubAgent は会話の effort を引き継がず、そのモデルに保存された値か既定値で動く（公式: "On another model, that level doesn't apply. To choose its level, set the `effort` field."。[カスタムサブエージェントの作成](https://code.claude.com/docs/ja/sub-agents)）
- サブ職能 SubAgent は**事前生成しない** (公式 "Define a custom subagent when you keep spawning the same kind of worker" 準拠)。運用で繰り返しパターンが見えてから SKILL.md の「サブ職能の自動提案」フローで追加する

**使い分け** (`/harness-loop` との対比):

| 用途 | 並列 SubAgent spawn | `/harness-loop` |
|---|---|---|
| 時間スケール | ~30 分、1 往復 | 数時間〜、反復ループ |
| 主観評価ドメイン | 部署観点レビューが目的 | UI/UX 等の Generator/Evaluator 反証 |
| メイン⇔ワーカー通信 | 結果サマリのみ返却 | 同左 (Anthropic 公式の Agent Teams は不採用) |

詳細は本リポ `docs/jarvis/jarvis-harness-integration.md` の「並列 SubAgent spawn ワークフロー」セクションを参照。

## 関連ドキュメント

- [カスタムサブエージェントの作成](https://code.claude.com/docs/ja/sub-agents) — 公式 SubAgents ドキュメント
- [エージェントを並列実行する](https://code.claude.com/docs/ja/agents) — subagents / agent view / agent teams などの比較
- [Claude がプロジェクトで進行中の作業を調整する](https://code.claude.com/docs/ja/claude-projects) — coordinator が並列 thread を回す Projects
- [Claude をスキルで拡張する](https://code.claude.com/docs/ja/skills) — Skills との連携（context: fork、skills プリロード）
- [harness.md](harness.md) — `/harness-loop` を含むハーネス設計
- [ClaudeCode のベストプラクティス](best-practices.md) — 本リポジトリの ClaudeCode ベストプラクティス
