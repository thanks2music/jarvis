# ClaudeCodeのベストプラクティスに準拠する

> 出典:
> - **2026-11-01 更新**: ClaudeCode v2.1.316 時点。公式 Best practices ページの再編（「What you can stop doing」の旧助言 7 項目・Review against your spec・Brainstorm with Claude first・Run agents in parallel・新しい fan-out 例。旧助言は消さずにラベルを付けて残した）、effort 解決順の 5 段化・`ultrathink` の `xhigh` 化・`-p` の既定 Manual への復帰・fast mode と fallback の変更・cache TTL の条件と idle compaction（§6〜§9）、5.5 世代のモデル別指針と権限・ツール・rewind の仕様追随、Ultra プランの追加を反映
> - [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) / [Run agents in parallel](https://code.claude.com/docs/en/agents) / [Common workflows](https://code.claude.com/docs/en/common-workflows) / [Code review in the terminal](https://code.claude.com/docs/en/code-review-local) / [Model configuration](https://code.claude.com/docs/en/model-config) / [Permission modes](https://code.claude.com/docs/en/permission-modes) / [Configure auto mode](https://code.claude.com/docs/en/auto-mode-config) / [Permissions](https://code.claude.com/docs/en/permissions) / [Workflows](https://code.claude.com/docs/en/workflows) / [Fast mode](https://code.claude.com/docs/en/fast-mode) / [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) / [Settings reference](https://code.claude.com/docs/en/settings-reference) / [Checkpointing](https://code.claude.com/docs/en/checkpointing) / [Memory](https://code.claude.com/docs/en/memory) / [Tools reference](https://code.claude.com/docs/en/tools-reference) / [Sandboxing](https://code.claude.com/docs/en/sandboxing) / [Agent teams](https://code.claude.com/docs/en/agent-teams) / [Commands](https://code.claude.com/docs/en/commands) / [Extend Claude Code](https://code.claude.com/docs/en/features-overview) / [Claude in Chrome](https://code.claude.com/docs/en/chrome) / [Auto mode classifier request charges](https://code.claude.com/docs/en/auto-mode-classifier-billing) / [CHANGELOG](https://code.claude.com/docs/en/changelog)（v2.1.297〜v2.1.316）（2026-11-01 確認）
> - [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) / [Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) / [Prompting Claude Opus 4.8](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8) / [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) / [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) / [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) / [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) / [Fallback credit](https://platform.claude.com/docs/en/build-with-claude/fallback-credit) / [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) / [API release notes](https://platform.claude.com/docs/en/release-notes/overview) / [Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5)（2026-11-01 確認）
> - **2026-10-11 更新**: ClaudeCode v2.1.296 時点。Opus 5.5 / Sonnet 5.5 / Haiku 5.5 世代（§8）、effort 解決順の 3 段化と cache の条件分岐（§6・§8）、auto mode の全プラン既定化・server-side classifier review・v2.1.259 以降の権限変更（§4・§7・§9）、並列作業 6 手段・敵対的レビュー・checkpoint などワークフロー系の是正（§1・§2・§4〜§7）を反映
> - [Model configuration](https://code.claude.com/docs/en/model-config) / [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) / [Fast mode](https://code.claude.com/docs/en/fast-mode) / [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) / [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) / [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) / [API release notes](https://platform.claude.com/docs/en/release-notes/overview)（**5.5 世代の effort・thinking・fast mode・fallback・cache**、2026-10-11 確認）
> - [What's new in Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5) / [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) / [Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) / [Prompting Claude Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5) / [Prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) / [Prompting Claude Opus 4.8](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8) / [Prompting Claude Sonnet 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5)（2026-10-11 確認）
> - [Permission modes](https://code.claude.com/docs/en/permission-modes) / [Configure auto mode](https://code.claude.com/docs/en/auto-mode-config) / [Auto mode classifier request charges](https://code.claude.com/docs/en/auto-mode-classifier-billing) / [Sandboxing](https://code.claude.com/docs/en/sandboxing) / [Claude in Chrome](https://code.claude.com/docs/en/chrome)（**auto mode の既定・対応モデル・classifier 課金・sandbox の対象**、2026-10-11 確認）
> - [Checkpointing](https://code.claude.com/docs/en/checkpointing) / [Interactive mode](https://code.claude.com/docs/en/interactive-mode) / [Memory](https://code.claude.com/docs/en/memory) / [Hooks reference](https://code.claude.com/docs/en/hooks) / [Workflows](https://code.claude.com/docs/en/workflows) / [Errors](https://code.claude.com/docs/en/errors) / What's new [2026-W35](https://code.claude.com/docs/en/whats-new/2026-w35) / [2026-W36](https://code.claude.com/docs/en/whats-new/2026-w36) / [2026-W37](https://code.claude.com/docs/en/whats-new/2026-w37)（2026-10-11 確認）
> - [Reducing cost and improving performance with Claude Platform](https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform)（2026-09-08、prompt cache・prompt-audit・effort の較正）
> - **2026-09-03 更新**: ClaudeCode v2.1.258 時点。effort の per-model 保存（§8）・Fable 5.1・v2.1.234〜258 のセキュリティ変更・2026-08 の公式ブログ 4 本（§10）を反映
> - [The Claude Code guide for startups](https://claude.com/blog/claude-code-guide-for-startups) / [The AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook) / [A guide to the anatomy of effective commerce agents](https://claude.com/blog/the-anatomy-of-effective-commerce-agents) / [How Warp builds self-improving agents on Claude](https://claude.com/blog/how-warp-builds-self-improving-agents-on-claude)
> - [Best Practices for Claude Code](https://code.claude.com/docs/en/best-practices) (**2026-08-12 再確認**。公式版は Opus 4.7 章削除により**一般化**へ構造刷新。今回の再照合で「検証ゲートの 4 段ラダー」「証跡の提出」「敵対的レビュー」「並列セッション 4 手段」が追加されていることを確認。**2026-10-11 再確認**: 並列作業の手段は 6 つに増え、敵対的レビューの手段から agent team が外れた。**2026-11-01 再確認**: ページ全体が「Tell Claude what it can't see / Give Claude a check to run / Enforce the rules that can't have exceptions / Change a default」の 4 本柱に再編され、「What you can stop doing」表が旧助言 7 項目を挙げた。並列作業の比較は [Run agents in parallel](https://code.claude.com/docs/en/agents) ページに移った)
> - [Best practices for using Claude Opus 4.7 with Claude Code](https://claude.com/blog/best-practices-for-using-claude-opus-4-7-with-claude-code) (Anthropic 公式ブログ、Opus 4.7 専用ガイダンス、2026-04-29 時点。本リポでは第 8 章の履歴として保全)
> - [Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8) / [Model configuration](https://code.claude.com/docs/en/model-config) / [Models overview](https://platform.claude.com/docs/en/models/overview) (Opus 4.8 の能力・effort デフォルト・ultracode・thinking 分類、2026-06-07 確認)
> - [Introducing Claude Fable 5 and Claude Mythos 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) / [Claude Fable 5 (platform docs)](https://platform.claude.com/docs/en/models/fable-5/overview) / [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) (Mythos-class モデルの GA・料金・必須 v2.1.170・fallback 挙動、2026-06-10 確認。platform docs の旧ページ `introducing-claude-fable-5-and-claude-mythos-5` は Legacy 表示の仕様カード `fable-5/overview` に移り、fallback の説明は refusals-and-fallback に移ったため 2026-10-11 に張り替えた)
> - [Introducing Claude Sonnet 5](https://www.anthropic.com/news/claude-sonnet-5) / [Redeploying Fable 5 and Mythos 5](https://www.anthropic.com/news/redeploying-fable-5) / [Claude Fable 5 promotional access](https://support.claude.com/en/articles/15424964-claude-fable-5-promotional-access) (Sonnet 5 GA・Fable 5 stop&redeploy・プロモは 07-01〜**2026-07-19 23:59:59 PT で終了**、2026-07-26 確認)
> - [Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) (2026-07-07、モデル選択と effort レベル選択の公式ガイダンス)
> - [A field guide to Claude Fable 5: Finding your unknowns](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns) (2026-07-06、Fable 5 プロンプト戦略の 4 象限フレーム)
> - [Cookbook: Classifier fallback and billing for Claude Fable 5](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide) (Fable 5 classifier fallback 課金ルール確定、2026-07-11 確認)
> - [Introducing Claude Opus 5](https://www.anthropic.com/news/claude-opus-5) / [Claude Opus 5 (platform docs)](https://platform.claude.com/docs/en/models/opus-5/overview) / [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) / [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) / [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) (**Opus 5 の GA・破壊的変更・プロンプト作法・effort 推奨の反転**、2026-07-26 確認。旧ページ `opus-5/whats-new-opus-5` は Legacy 表示の仕様カード `opus-5/overview` に移り、thinking の説明は build-with-claude/thinking に移ったため 2026-10-11 に張り替えた)
> - [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) (2026-07-24、Claude 5 世代のコンテキスト設計 6 転換。system prompt 80% 削減の実例)
> - [How Anthropic runs large-scale code migrations with Claude Code](https://claude.com/blog/ai-code-migration) (2026-07-16、大規模移行の orchestration パターン)
> - [Building verification loops in Claude Code with skills](https://claude.com/blog/building-verification-loops-in-claude-code-with-skills) (2026-07-22、verification loop の 4 配置モデル)
> - [How Anthropic secures its AI-native software development lifecycle](https://claude.com/blog/how-anthropic-secures-its-ai-native-software-development-lifecycle)
> - [Auto mode is now the default in Claude Code](https://claude.com/blog/auto-mode-default-in-claude-code) / [Running auto mode in production](https://claude.com/blog/auto-mode-in-production) (2026-08-07、auto mode の既定化と本番運用指針)
> - [A guide to cost visibility and control in Claude](https://claude.com/blog/a-guide-to-cost-visibility-and-control-in-claude) (2026-08-04、cost-per-outcome)
> - [Improving Fable 5's biology safeguards](https://www.anthropic.com/news/improving-fable-5-s-biology-safeguards) (2026-08-07) (2026-07-21、AI ネイティブ開発のセキュリティ実践 6 点。第 9 章の出典)
> - [Migration guide](https://platform.claude.com/docs/en/about-claude/models/migration-guide) / [Permission modes](https://code.claude.com/docs/en/permission-modes) (**Opus 5 の tokenizer 世代確定・auto mode 対応の開区間表現**、2026-08-04 確認 / **auto mode 既定化の施行とバージョン要件**、2026-08-16 確認。migration guide は 2026-10-11 時点でモデル別ガイドへの索引ページになり、tokenizer 世代の記述は [Models overview](https://platform.claude.com/docs/en/models/overview) にある)
> - [Maximizing the value of your Claude Code sessions](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions) (2026-08-14、トークン効率の実務指針。prompt cache を壊さない運用)
> - [Tools reference](https://code.claude.com/docs/en/tools-reference) (**モデル世代で割れるツール提供状況**、2026-08-16 確認)

ClaudeCodeはチャットボットではなく、**エージェント型のコーディング環境**である。ファイルを読み、コマンドを実行し、変更を加え、問題を自律的に解決する。「自分でコードを書いてレビューを頼む」スタイルから「何を作りたいかを説明し、ClaudeCodeが実現方法を考える」スタイルへの転換が必要になる。

## 読み始める前に: Opus 4.7 以降のメンタルモデル

Opus 4.7 以降の最新モデルでは、ClaudeCode を **「行ごとに導くペアプログラマー」** ではなく **「能力ある同僚エンジニアへの委任」** として扱うスタイルが圧倒的に効果的になった。**Opus 5（2026-07-24 GA）ではこの傾向がさらに強まり**、公式は「完全なタスク仕様を初手で渡して放置する」ことを最良の使い方として挙げている。本書全体を読む前に、以下の 2 点を頭に置いておくと、各章の内容が一貫した文脈で理解できる。

- **第 1 ターンに完全な仕様を渡す**: intent / 制約 / 受け入れ基準 / 関連ファイル位置を初手で揃える。曖昧なプロンプトを多ターンで補完していくスタイルはトークン効率も品質も悪化させる。**Opus 5 でもこの原則は強化される方向**で、公式は「完全なタスク仕様を初手で渡して放置するのが最良」と明記している
- **subagent / ツール呼び出しは「明示的に指示」する**: Opus 4.7 はデフォルトでこれらを控えめにする傾向。並列調査やファンアウトを期待するなら、いつ・なぜ使うかを文章で示す。⚠️ **Opus 5 では逆に委任が過剰になる**ため、抑制する方向の指示が必要（§8「Opus 5 への更新」参照）。**2026-11-01 追記**: 現行の公式 [Best practices](https://code.claude.com/docs/en/best-practices) は「Claude は理由があれば自分で subagent に委任し、それを頼む必要はほとんど無い（You rarely need to ask）」とし、「良い答えのために subagent に委任する」を旧助言に挙げている（次の「大前提」節末尾の「2026-11 の公式再編で旧助言とされた 7 項目」）

> **effort のデフォルトはモデルで異なる（2026-10-11 更新）**: 公式 [model-config](https://code.claude.com/docs/en/model-config) の定義は「effort をサポートするモデルの既定は `high`。ただし **Opus 5.5 / Sonnet 5.5 / Haiku 5.5 は `medium`**、**Opus 4.7 は `xhigh`**、組織が organization default model に既定 effort を設定していればその値」である。v2.1.280 以降は既定モデルが Opus 5.5 になったため、実効デフォルトは `medium` である。effort の解決順は「① `CLAUDE_CODE_EFFORT_LEVEL` → ② セッション内の選択（`/effort`・`/model` ピッカー・`applyFlagSettings()`）→ ③ 起動時の `--effort` → ④ 設定（モデル別の保存値 or `effortLevel`）→ ⑤ モデル既定」の 5 段である（**2026-11-01 更新**: 2026-10-11 版は「明示指定 → 設定 → モデル既定」の 3 段で書いていた。現行の model-config は環境変数を `/effort` より上に置き、`--effort` をセッション内の選択より下に置く）。以前ここで説明していた model-default hold は現行 docs の解決順に無い（v2.1.280 未満の挙動として §8 に残す）。**v2.1.251 以降 effort はモデルごとに保存され**、user settings 直下の旧形式 `effortLevel` は Opus 5.5 以降のモデルには効かない（詳細は §8「effort 設定の選び方」）。adaptive thinking の使い方は第 8 章で扱う。

## 大前提: コンテキストウィンドウを管理する

> ⚠️ **2026-11 の公式再編で旧助言とされた**: 現行の公式 [Best practices](https://code.claude.com/docs/en/best-practices) は「What you can stop doing」表で「context window を主な制約として積極的に管理する」を旧助言に挙げた。理由は「現行モデルの多くは 1M トークンの window を持ち、compaction も自動で起きるため、使い切ることはまれ」である。ただし **タスクの間の `/clear` は引き続き推奨**される（焦点の絞れた context は答えが良くなり、コストも下がる）。公式の新しい整理では、context は「足りなくなるもの」ではなく「**払い続けるもの**」として扱う。毎回のリクエストが会話全体を送るため、無関係な 3 タスクを溜めたセッションは 4 つ目のタスクの毎ターンで 3 つ分を読み直す（cache が温かい間は割引、切れれば通常価格）。以下の本節は 2026-10 までの公式の構成に沿った記述として残す。

**すべてのベストプラクティスはこの一点に集約される。コンテキストウィンドウはすぐに埋まり、埋まるほどパフォーマンスが低下する。**（2026-11 の公式再編前の表現）

会話全体・Claudeが読んだファイル・コマンド出力がすべてコンテキストを消費する。デバッグセッション1回だけで数万トークンを使うこともある。コンテキストが満杯に近づくと、Claude は以前の指示を「忘れたり」ミスが増え始める。

- カスタムステータスラインでコンテキスト使用量を常時モニタリングする
- 無関係なタスクの間は `/clear` でコンテキストを完全リセットする
- 部分的な要約は `/compact <指示>` を使う（例: `/compact APIの変更点に集中して`）
- `Esc + Esc` → `/rewind` → 「ここから要約」で特定地点からの部分圧縮も可能
- CLAUDE.md に `"コンパクト時は変更ファイルのリストとテストコマンドを必ず保持して"` と書くと、要約時に重要情報を保護できる

### 2026-11 の公式再編で旧助言とされた 7 項目（What you can stop doing）

2026-11-01 時点の公式 [Best practices](https://code.claude.com/docs/en/best-practices) は、末尾の「What you can stop doing」表で次の 7 つを「書かれた当時は良い助言だったが、モデルが追いついたため不要になった」ものとして挙げている。本書の該当箇所は消さずに「2026-11 の公式再編で旧助言とされた」と注記して残し、下表から参照する。

| # | 旧助言 | 公式が挙げる理由 | 本書の該当箇所 |
|---|---|---|---|
| ① | context window を主な制約として積極的に管理する | 現行モデルの多くは 1M トークンの window を持ち、compaction も自動で起きるため、使い切ることはまれ。タスクの間の `/clear` は引き続き有効（答えが良くなり、コストも下がる） | 本節「大前提」/ §6「コンテキストを積極的に管理する」 |
| ② | Claude が見落とす指示に `IMPORTANT` や ALL CAPS を付ける | 現行モデルは平易に書いた 1 行に従う。強調を重ねるとルールを過剰に適用しやすい。曲げられないルールは hook か deny ルールにし、長いファイルに埋もれているならファイルを短くする | §4「CLAUDE.md」の運用ルール |
| ③ | context を守るために subagent を使う | context 切れはもうほとんど問題にならない。subagent は並列作業・騒がしい出力の隔離・独立したレビューには今も有効だが、どれも追加のトークンを使う | §6「調査はサブエージェントに委任する」/ アンチパターン「無限探索」 |
| ④ | 良い答えのために subagent に委任する | 同じタスクを subagent に渡しても答えは良くならない。fresh なレビュアーが役立つのは、作った側の推論を見ていないからで、委任とは別の話 | §4「カスタムSubagents」 |
| ⑤ | `think hard` / `think harder` / `be thorough` をプロンプトに書く | 思考量を制御するのは effort である。これらは effort の範囲内で後押しする普通の文言で、effort を上げるキーワードではない。`ultrathink` は今も使え、その 1 ターンだけ深い推論を求める | §8「プロンプト戦略」「adaptive thinking と `ultrathink` キーワード」 |
| ⑥ | 「続けて」「完了するまでループして」「怠けないで」と念押しする | 現行モデルは合意したタスクを言われなくても進め、念押しは止まりの解消より over-work を招きやすい。合格すべきチェックを渡すのは別物で、今も有効。途中で止まったら `continue` と言い、無人実行なら `/goal` か `Stop` hook で強制する | §1「検証ゲートの 4 段ラダー」 |
| ⑦ | CLAUDE.md にアーキテクチャとファイル配置を書く | Claude はリポジトリを自分で読む。リポジトリに無いことだけを書く | §4「CLAUDE.mdに書くべきもの / 書かないもの」 |

> **公式ページ間の食い違い（③④）**: best-practices は subagent への委任を旧助言とする一方、[Common workflows](https://code.claude.com/docs/en/common-workflows) の「Delegate research to subagents」は今も「メインの context をきれいに保つために調査を subagent に委任する」を勧めている（2026-11-01 確認）。本書は best-practices の「独立したレビュー・並列化・出力の隔離には有効だが、トークンを使う」を主とし、common-workflows の記述も併記する。⑦も同様で、[Memory](https://code.claude.com/docs/en/memory) の配置表は Project instructions の例に「Project architecture」を挙げ続けている。

公式は同じ表の後に「このページの他の助言が手間に感じ始めたら、それもこの表に入るべきものだろう」と添えている。

---

## 1. 作業を検証できる手段を提供する（最重要）

> **ポイント**: テスト・スクリーンショット・期待する出力結果を事前に提示すること。これが単一で最もレバレッジが高い行動。

Claudeが自分で検証できる環境を作ることで、パフォーマンスが劇的に向上する。検証手段がなければ「動いているように見えるが実際には壊れている」コードを生成しがちで、すべてのミスにあなたの確認が必要になる。

| 戦略 | 悪い例 | 良い例 |
|------|--------|--------|
| 検証基準を提示する | `"メールアドレス検証関数を実装して"` | `"validateEmail関数を書いて。テストケース: user@example.comはtrue、invalidはfalse、user@.comはfalse。実装後にテストを実行して"` |
| UIの変更を視覚的に検証する | `"ダッシュボードをきれいにして"` | `"[スクリーンショット貼付] このデザインを実装して。結果のスクリーンショットを撮って元と比較し、差異を列挙して修正して"` |
| 症状でなく根本原因を対処する | `"ビルドが失敗している"` | `"ビルドがこのエラーで失敗: [貼り付け]。ビルドが成功するまで修正して。エラーを隠蔽せず根本原因に対処して"` |

検証手段はテストスイート・リンター・出力を確認するBashコマンドでもよい。検証を堅牢にすることへの投資は常に価値がある。

UIの変更を Claude 自身に動作確認させたい場合は **[Claude in Chrome](https://code.claude.com/docs/en/chrome) 拡張**が有効（Chrome / Edge と、Brave / Arc / Vivaldi / Opera などの Chromium 系ブラウザに対応・WSL 非対応。Pro / Max / Ultra / Team / Enterprise の直接契約で `/login` サインインが必要で、API キーや `claude setup-token` の認証では使えない。2026-10-11 時点の公式ページに beta 表記は無い。Ultra は 2026-11-01 に追記）。新しいタブを開き UI を実際にテストし、コードが期待通り動くまでイテレーションさせられる。

**`/goal` — Verification loop の常駐システム**: 公式版 best-practices は 2026-07 更新で `/goal` を **verification loop の first-class システム**として正式紹介した。`/goal <完了条件>` で完了条件を宣言すると、裏で別の evaluator が spawn され、**毎ターン後に完了条件を再チェック**する。ターンを跨ぐ Goal drift (当初の受け入れ基準が長時間タスクで忘れられる問題、[harness.md §4.7](harness.md#47-dynamic-workflowsopus-48公式体系化) 参照) の対策として設計されている。解除は `/goal clear`。長時間の自律実行 (auto mode + Fable 5 + `/goal`) で威力を発揮する。詳細な UI は公式の [/goal（日本語版）](https://code.claude.com/docs/ja/goal) 参照。

> **⚠️ Opus 5 世代での「検証」の扱い（2026-07-24 以降）**: 本章の原則（**検証できる環境を与える**）は Opus 5 でも変わらず最重要である。変わったのは「**誰に検証させるか**」の 2 点である。
>
> 1. **プロンプトでの verify 指示は削る**。Opus 5 は指示なしで自己検証するため、「最後に verification step を入れて」「double-check して」「subagent に verify させて」といった旧世代向けの念押しは **over-verification** を招く。公式は「legacy harness scaffolding が追加する別 verification step」も削除対象に名指ししている（§8「Opus 5 への更新」参照）。
> 2. **一方でハーネス側の検証は自分で組む必要が増えた**。**v2.1.215 で `/verify` と `/code-review` の自発起動が停止**、**v2.1.218 で `/deep-research` も手動起動のみ**になった。「Claude が気付いて検証してくれる」前提は成立しない（2026-10-11 更新: 現行で明示起動だけなのは `/verify` と `/deep-research`。`/code-review` は現行の [Code review in the terminal - Let Claude start the review](https://code.claude.com/docs/en/code-review-local#let-claude-start-the-review) で Claude が自ら起動できる。2026-11-01 にリンク先を張り替えた）。
>
> つまり本章で言う「検証手段を与える」は、**テスト・リンター・ビルド・スクリーンショットといった決定論的な判定器を用意すること**に一層寄せるのが正しい。公式の大規模移行事例でも、評価軸は LLM の主観ではなく **compiler / test suite / 元コードとの behavioral diff といった "built-in referee"** に置かれている（[harness.md](harness.md) §4.9）。


### 検証ゲートの 4 段ラダー（公式の整理）

公式は「どのレイヤーで検証を効かせるか」を 4 段で整理している。上から順に軽く、下ほど強制力が高い。

| レイヤー | 手段 | 強制力 |
|---|---|---|
| **1 プロンプト内で** | その依頼の中で検証条件を書く | 弱い（そのターン限り） |
| **2 セッションを跨いで** | **`/goal`** で完了条件を常駐させ、毎ターン評価させる | 中（会話が続く限り） |
| **3 決定論的なゲートとして** | **Stop hook** 等でツール側から強制する | **強い**（モデルの判断に依存しない） |
| **4 第二の意見として** | 別セッション / 別 subagent にレビューさせる | 中〜強（観点の独立性による） |

> **2026-11-01 更新（公式「Give Claude a check to run」の現行の 4 段）**: ① プロンプトで「auth のテストを後で走らせ、通るまで続けて」と書く（Claude が自分で満足を判断する。準備なしで今日から使える）② `/goal` で条件を置き、別のモデルが毎ターン後に会話と照合する（公式は「セッション中に自分で使う必要はほとんど無く、効くのは長い background 実行で、項目が残っているのに進捗サマリでターンを終えた時に goal が作業へ戻す」とする）③ `Stop` hook（Claude Code が強制する。[block limit](https://code.claude.com/docs/en/hooks#stop-input) までターンを終わらせない）④ **コードを書いていない者による確認**: ターミナルの [`/code-review`](https://code.claude.com/docs/en/code-review-local) が、会話を見ていない fresh な subagent で diff をレビューする（コードを生んだ推論に引きずられない）。4 段目は以前の「第二の意見として」にあたる。どの段でも **証跡**（実行したコマンドと出力、スクリーンショット）を求め、完了後には [`/verify`](https://code.claude.com/docs/en/skills#run-and-verify-your-app) でアプリを build・実行して結果を見させることもできる。

### 「できました」ではなく証跡を出させる

公式は **成功を主張させるのではなく、証跡（evidence）を出させる**ことを推奨している。具体的には次を要求する。

- **テストの出力そのもの**（「テストは通りました」ではなく実際の出力）
- **実行したコマンドとその戻り値**
- **UI 変更のスクリーンショット**

> 「完了しました」という自己申告は検証ではない。**判定可能な出力を提出させる**ことで初めて検証になる。本リポジトリの `spec-driven-review` スキルが「情報源 URL 付きで返す」設計になっているのも同じ思想である。

### 敵対的レビューのステップを足す

> ⚠️ **2026-11 の公式再編でこの節は組み直された**: 現行の公式 [Best practices](https://code.claude.com/docs/en/best-practices) に「Add an adversarial review step」節は無い。中身は ① 上の 4 段の 4 つ目「By someone who didn't write the code」（`/code-review` を fresh な subagent で走らせる）と ② 新設の小節 **「Review against your spec」** に分かれた。② の公式例は「subagent で rate limiter の diff を **SPEC.md** と照合し、全要件の実装と列挙したエッジケースのテストを確認し、正しさに影響するギャップを報告して style は飛ばして（`skip style`）」である。公式は「`skip style` の部分を落とさないこと。問題を探すよう頼まれたレビュアーは必ず何かを見つけ、全部直すと余計な抽象化の層とありえないケースのテストが残る」と注記している。照合先は以前の PLAN.md から、「Brainstorm with Claude first」（§5）で書かせる SPEC.md に変わった。同じ趣旨で、読み取り専用（`tools: Read, Grep, Glob`）のレビュー用 subagent を `.claude/agents/reviewer.md` に置き「SPEC.md と比べて」と頼む例も「Know what subagents cost」節に載っている。以下は 2026-10 時点の公式節に沿った記述として残す。

公式に **"Add an adversarial review step"** という独立した節があった（2026-10-11 時点）。無人で長く動かした作業ほど、完了とみなす前の独立したチェックが効く。

- **fresh な subagent に diff をレビューさせる**（実装の推論は見せず、diff と判定基準だけを渡す。実装したのと同じコンテキストにレビューさせない）
- 正しさのチェックには同梱の **`/code-review`** skill を使う（fresh な subagent で現在の diff のバグを探し、結果をセッションに返す）
- 計画との突き合わせは**レビュープロンプトを自分で書く**。確認する作業・照合する計画・何を指摘とみなすかを名指しする（公式例: 「subagent で rate limiter の diff を PLAN.md と照合し、全要件の実装・列挙したエッジケースのテスト・タスク範囲外の変更が無いことを確認。スタイルの好みではなくギャップを報告して」）

> **2026-10-11 訂正**: 以前は 3 つ目の手段として「agent team でレビューをループ化する」を挙げていたが、現行の公式節に agent team の記述は無く、上記の PLAN.md 照合に置き換わっている。

> ⚠️ **公式は同時に警告している**: 「**ギャップを探すよう頼まれたレビュアーは、健全な作業に対しても指摘を出す。すべての指摘に対応すると over-engineering になる**」。そのため**正しさか明示要件に影響するギャップだけを指摘させ、残りは任意扱いにする**よう勧めている。指摘は**採否を判断する対象**であって、全部潰すべきタスクリストではない。
>
> 本リポジトリの `/review-all-ai`（AI レビューの逆レビュー）が「各指摘を公式一次情報で検証してから対応する」手順になっているのは、この落とし穴への対策として妥当である。

### ロード状況は `/context` で確認する

CLAUDE.md・skills・MCP が実際にどれだけコンテキストを占めているかは **`/context`** で確認できる（`/context all` で完全な内訳）。**`/doctor`** は、その結果に基づいて CLAUDE.md の trim や skills への移行まで提案する。

**`/doctor prompt-audit`**（v2.1.283 以上）は指示ファイルの監査に特化したサブコマンドである。CLAUDE.md・CLAUDE.local.md・AGENTS.md と、`.claude/` / `~/.claude/` 配下の rules・skills・commands・subagents・output styles を対象に、**旧モデル向けに書かれた指示・存在しないファイルやコマンドへの参照・互いに矛盾する指示**を探し、修正案付きのレポートを返す（ファイルは指示するまで変わらない）。パスを渡すと 1 ファイル / 1 ディレクトリに絞れる。同梱の `/claude-api` skill 経由で動くため、その skill を無効化していると使えない（出典: [Memory - Audit your instruction files](https://code.claude.com/docs/en/memory)）。

---

## 2. 探索 → 計画 → 実装 → コミットの順番で進める

> **ポイント**: コーディング前にリサーチと計画を分離する。Plan Modeを活用して間違った問題を解くことを防ぐ。

**Phase 1: 探索** (Plan Mode)
```
read /src/auth でセッションとログインの仕組みを理解して。
また環境変数でシークレットをどう管理しているか確認して。
```

**Phase 2: 計画** (Plan Mode)
```
Google OAuthを追加したい。変更が必要なファイルは？セッションフローは？計画を作って。
```
`Ctrl+G` でプランをテキストエディタに展開し、実装前に直接編集できる。

**Phase 3: 実装** (Normal Mode)

Plan Mode で計画を承認する際、ClaudeCode は以下の **3 つの選択肢** を提示する（[Permission modes - Review and approve a plan](https://code.claude.com/docs/en/permission-modes)、2026-10-11 確認）:

- **Yes, and use auto mode**: 承認して auto mode で実装に進む。auto mode が使えないセッション（組織が無効化している等）では **Yes, auto-accept edits**（`acceptEdits`）、bypass permissions で開始したセッションでは **Yes, and switch to BYPASS PERMISSIONS (no further prompts) for this session** と表示が変わる
- **Yes, manually approve edits**: 承認して 1 編集ずつ手動レビュー
- **No, keep planning**: plan mode に留まり、何を変えるかを伝えて計画を磨く

[`showClearContextOnPlanAccept`](https://code.claude.com/docs/en/settings-reference#showclearcontextonplanaccept) を有効にすると、「計画を承認して planning のコンテキストをクリアする」選択肢が先頭に加わる。auto mode を組み合わせると、長時間タスクの cycle time を大きく短縮できる。

> **2026-10-11 訂正**: 以前は「5 つの選択肢」と書いて `Approve and start in auto mode` / `Approve and accept edits` などの 4 項目を並べ、各 approve に「コンテキストをクリアするか」の選択が付くとしていた。現行の公式は上記 3 択で、クリア付きの承認は設定で足す 1 項目である。

```
計画に従ってOAuthフローを実装して。コールバックハンドラのテストを書き、
テストスイートを実行して失敗を修正して。
```

**Phase 4: コミット**
```
説明的なメッセージでコミットしてPRを作って。
```

> **注意**: Plan Modeにも追加コストがある。タイポ修正・ログ追加・変数名変更のような小さな変更は計画不要。計画が最も有効なのは「変更が複数ファイルに及ぶ」「アプローチが不明確」「修正対象コードに不慣れ」な場合。
>
> **Tips**: **diff を 1 文で説明できるなら計画はスキップしてよい**。逆に 1 文で説明できないなら計画した方がよい。

---

## 3. プロンプトに具体的なコンテキストを提供する

> **ポイント**: 指示が具体的なほど、修正回数は減る。

Claudeは意図を推測できるが、心は読めない。特定のファイルを参照し、制約を明示し、既存パターンを示す。

Opus 4.7 以降では特に **「第 1 ターンに完全な仕様（intent / 制約 / 受け入れ基準 / 関連ファイル位置）を渡す」** ことが効率を大きく左右する。曖昧なプロンプトを多ターンに分けて補完していくスタイルは、トークン効率も品質も悪化しがちなため避ける。詳細は第 8 章「Opus 4.7 を活用する」を参照。**Opus 5 ではこの原則がさらに強まり**、公式は「完全なタスク仕様を初手で渡して放置するのが最良」と明記している（§8「Opus 5 への更新」）。

> **「Simple Specs → Rich References」（2026-07-24 公式）**: 公式ブログ [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) は、Claude 5 世代では **仕様を簡素な文章で説明するより「濃い参照物」を渡す方が効く**と整理している。具体的には **実際のコード・テストスイート・HTML artifact・rubric（評価基準）** を渡す。
>
> 同記事はさらに **「Examples → Interface Design」**（大量の出力例を並べるより、tool / スキルのパラメータ設計で意図を伝える）と **「Rules → Judgment」**（細則の列挙より判断を委ねる。例: 「Write code that reads like the surrounding code」）も挙げている。**本章の「具体的に指示する」は「細かく縛る」ことではなく「濃い参照物と明確な受け入れ基準を渡す」ことだと理解する**のが Claude 5 世代の正しい読み方である。

| 戦略 | 悪い例 | 良い例 |
|------|--------|--------|
| タスクのスコープを絞る | `"foo.pyのテストを追加して"` | `"foo.pyのログアウト状態のエッジケースをカバーするテストを書いて。モック不使用で"` |
| ソースを直接指定する | `"ExecutionFactoryのAPIがなぜこんなに変なの？"` | `"ExecutionFactoryのgit履歴を調べて、APIがこうなった経緯をまとめて"` |
| 既存パターンを参照させる | `"カレンダーウィジェットを追加して"` | `"HotDogWidget.phpを参考にパターンを理解して、同じパターンで月選択と年ページネーション付きカレンダーウィジェットを実装して。既存ライブラリのみ使用"` |
| 症状・場所・完了状態を説明する | `"ログインのバグを修正して"` | `"セッションタイムアウト後にログインが失敗するとユーザーから報告。src/auth/の認証フロー（特にトークンリフレッシュ）を確認。問題を再現する失敗テストを書いてから修正して"` |

> **注意**: 「このファイルで改善できる点は？」のような曖昧なプロンプトが有効な場面もある。探索中や、自分では気づかないことを発見したい時に使う。

**リッチなコンテキストの渡し方:**
- **`@ファイル名`** でファイルを参照（Claudeが自動で読み込む）
- **画像を直接ペースト** またはドラッグ&ドロップ
- **URLを提示** してドキュメントやAPIリファレンスを参照させる（`/permissions` で頻繁に使うドメインをallowlistに追加可能）
- **パイプ入力**: `cat error.log | claude` でファイル内容を直接渡す
- **Claudeに取得させる**: BashコマンドやMCPツール・ファイル読み込みで自律的にコンテキストを収集させる
- **`/btw` でサイドバー質問**: 一時的な確認に使う。回答はオーバーレイで表示され、**会話履歴に残らない**。コンテキストを汚染せずに細かい仕様や数値を確認したい時に有効（[Side questions with /btw](https://code.claude.com/docs/en/interactive-mode#side-questions-with-%2Fbtw)）

---

## 4. 環境を整備する

### CLAUDE.md（全セッション共通のコンテキスト）

> **ポイント**: `/init` でスターターCLAUDE.mdを自動生成し、時間をかけて育てる。

CLAUDE.md はすべての会話の開始時にClaudeが読み込む特別なファイル。Bashコマンド・コードスタイル・ワークフロールールを記載する。`/init` がビルドシステム・テストフレームワーク・コードパターンを検出し、ベースを自動生成する。

```markdown
# Code style
- ES modulesを使う (import/export)、CommonJS (require) は不使用
- 可能な場合はdestructure importを使う

# Workflow
- 一連の変更後は必ずtypecheckを実行
- テストはスイート全体でなく単体テストを優先（パフォーマンス）
```

**CLAUDE.mdに書くべきもの / 書かないもの:**

| 書く | 書かない |
|---------|------------|
| Claudeが推測できないBashコマンド | コードを読めば分かること |
| デフォルトと異なるコードスタイルルール | 標準的な言語の慣習 |
| テスト手順と優先するテストランナー | 詳細なAPIドキュメント（リンクのみ） |
| ブランチ名/PRの規約（リポジトリエチケット） | 頻繁に変わる情報 |
| プロジェクト固有のアーキテクチャ決定 | 長い説明やチュートリアル |
| 開発環境の特殊事情（必要な環境変数など） | ファイルごとのコードベース説明 |
| よくある落とし穴や非自明な動作 | 「クリーンなコードを書く」のような自明なプラクティス |

> **2026-11-01 追記（公式「Keep CLAUDE.md short」）**: 現行の公式は CLAUDE.md に置くものを 4 つに絞る: ① このリポジトリで作業を確認する方法（test・typecheck・lint の正確なコマンドと、1 テストファイルだけ走らせる方法）② コードが誤解を招く箇所（新しいコードが真似してはいけない古いパターン、使われていないように見えて生きているディレクトリ）③ リポジトリに無い決定（チームが決めたエラーヘルパー、デプロイ手順、マイグレーションレビューが要るもの）④ 2 回直したこと。判定は「コードを読めば分かるか」「Claude は実際に見に行くか」の 2 問で、両方 yes なら書かない。上表の「プロジェクト固有のアーキテクチャ決定」は「リポジトリに無い決定」に限って書く。「アーキテクチャとファイル配置を書く」は旧助言とされた（「大前提」節末尾の表の⑦）。

**運用ルール:**
- **「この行を削除するとClaudeが間違いを犯すか？」** → NOならカット。肥大化したCLAUDE.mdはClaudeに無視される
- 強調は**Claude が繰り返し無視する 1 行にだけ**付ける（例: その行だけに `IMPORTANT`）。多くの行を強調するとどれも目立たなくなる。公式記事 [Reducing cost and improving performance with Claude Platform](https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform) も「`CRITICAL: YOU MUST ALWAYS…`」型の強調を、フロンティアモデルで冗長化と余分なツール呼び出しを招く anti-pattern に挙げている（**2026-10-11 訂正**: 以前は「`IMPORTANT` や `YOU MUST` で遵守率を上げられる」と一般化して書いていた）。⚠️ **2026-11 の公式再編で「繰り返し無視される 1 行に `IMPORTANT` を付ける」自体も旧助言とされた**: 現行の公式は「CLAUDE.md にある行を Claude が無視し続けるなら、`IMPORTANT` を足してもおそらく直らない。ファイルが長くなって埋もれているか、例外を許さないルールなので hook に移すべきかのどちらか」とする（「大前提」節末尾の表の②）。強調を足し続けても守られない行は hook の候補で、逆に好みにすぎない hook は消して Claude に判断させる
- サイズの目安は **1 ファイル 200 行未満**。4 MiB を超える CLAUDE.md は読み込まれずスキップされる（[Memory](https://code.claude.com/docs/en/memory)）
- **チームでgitにcommit**することで、ファイルは時間とともに価値が複利で増える
- Claudeが同じ問題を繰り返す → ファイルが長すぎる。Claudeが書いてある質問をしてくる → 表現が曖昧。コードと同様にレビュー・剪定・動作確認を継続する

**他ファイルのインポート構文:**
```markdown
# CLAUDE.md
プロジェクト概要は @README.md、利用可能なnpmコマンドは @package.json を参照。

# 追加指示
- Gitワークフロー: @docs/git-instructions.md
- 個人オーバーライド: @~/.claude/my-project-instructions.md
```

**配置場所:**
| 場所 | 用途 |
|------|------|
| `~/.claude/CLAUDE.md` | 全Claudeセッションに適用 |
| `./CLAUDE.md` | gitにcommitしてチームで共有（または`CLAUDE.local.md`で`.gitignore`） |
| 親ディレクトリ | モノレポで`root/CLAUDE.md`と`root/foo/CLAUDE.md`が自動的に読み込まれる |
| 子ディレクトリ | そのディレクトリのファイルを操作する際にオンデマンドで読み込まれる |
| `AGENTS.md`（v2.1.277 以上） | 作業ディレクトリかその上位に `CLAUDE.md` / `.claude/CLAUDE.md` / `CLAUDE.local.md` が**無い**時に限り、プロジェクト指示として直接読み込まれる。両方ある場合は既定では CLAUDE.md だけが読まれる（`~/.claude/CLAUDE.md`・managed の CLAUDE.md・`.claude/rules/` はこの判定に数えない）。`/config` の **Project instructions** を `claude-md-and-agents-md` にすると両方を読む（各ディレクトリで CLAUDE.md の後に AGENTS.md。他に `claude-md` / `managed-only`。settings ファイルでは built-in plugin `cc-plugin-agents-md@builtin` の `pluginConfigs` に書き、user / `--settings` / managed からだけ読まれる。2026-11-01 追記） |

> **Tips**: CLAUDE.mdは常時読み込まれるため**全セッション共通の情報のみ**を書く。特定ドメインの知識や限定的なワークフローはSkillsを使う（必要な時だけロードされる）。

#### CLAUDE.md の軽量化が公式方針になった（2026-07-24）

公式ブログ [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) は、Claude 5 世代のコンテキスト設計を **「制約する」から「判断を信頼する」へ**の転換として整理した。**Anthropic 自身が ClaudeCode の system prompt を 80% 以上削除して性能低下がなかった**と報告しており、「情報を足すほど良くなる」という前提は成立しない。

Then → Now の 6 転換:

| # | 転換 | 内容 |
|---|---|---|
| ① | **Rules → Judgment** | 細則の列挙より判断を委ねる（例: 「Write code that reads like the surrounding code」） |
| ② | **Examples → Interface Design** | 出力例を並べるより、tool パラメータの表現力で意図を示す |
| ③ | **Upfront Info → Progressive Disclosure** | 「使うかもしれない情報」を先に全部渡さず、**skills に逃がす** |
| ④ | **Repetition → Concision** | system prompt と tool description の**重複を排除** |
| ⑤ | **Manual Memory → Auto-memory** | 手動の CLAUDE.md 更新より auto-memory を使う |
| ⑥ | **Simple Specs → Rich References** | 実コード・テストスイート・HTML artifact・rubric を渡す |

**ClaudeCode 運用への具体的な含意**:

- **CLAUDE.md は「gotcha（落とし穴）とリポジトリ固有の癖」に絞る**。汎用的に良い作法や一般的なコーディング規約は書かない（モデルが既に持っている判断を上書きするだけになる）。上記の「書くべきもの / 書かないもの」表の方針が公式に裏付けられた形である。
- **skills は progressive disclosure 前提でモジュール分割する**（[skills-progressive-disclosure.md](skills-progressive-disclosure.md) 参照）。
- **spec や mockup は `@mention` で参照させる**（本文に転記しない）。
- **`/doctor` で skills と context ファイルを right-size する**（公式が明示的に挙げる運用手段。`/context` でも予算内訳を確認できる）。
- 動的に学ぶ知見は **Auto Memory** 側へ流す（[memory.md](memory.md) 参照）。

> **本リポジトリでの適用実績**: JARVIS リポジトリは 2026-07-14 に CLAUDE.md の `docs/` 群への `@import` をリンク参照へ切り替え、常時ロード量を大幅に削減した（コミット `deed983`）。上記公式方針と整合する変更である。

### CLIツール

> **ポイント**: GitHubには `gh`、AWSには `aws`、GCPには `gcloud` など、外部サービスとのやり取りにはCLIツールを使うよう指示する。

CLIツールはコンテキスト効率の高い外部サービス連携手段。`gh` CLIがあればClaudeはissue作成・PR作成・コメント確認ができる（なければGitHub APIを使うが未認証でレート制限に当たりやすい）。Claudeは未知のCLIツールも学習できる:

```
'foo-cli-tool --help' でfooツールの使い方を学んで、A・B・Cを実現するために使って。
```

### MCPサーバー

> **ポイント**: `claude mcp add` で Notion・Figma・データベースなど外部ツールを接続する。

MCPサーバーにより、issueトラッカーからの機能実装・データベースのクエリ・モニタリングデータの分析・Figmaからのデザイン統合・ワークフローの自動化が可能になる。

### パーミッション設定

> **ポイント**: 承認確認を減らしつつ制御を保つ手段は 3 つ: auto mode、allowlist（`/permissions`）、サンドボックス（`/sandbox`）。v2.1.283 以降、対話ターミナルと VS Code では auto mode が全プラン・全プロバイダの既定開始モードである。

**Manual モード（`default`）**では、ファイル書き込み・Bash コマンド・MCP ツールなどに都度承認が必要。10回承認すると実質的にレビューせず通過させてしまう。v2.1.283 以降は対話ターミナルと VS Code の既定開始モードが auto mode になったため、Manual は自分で選ぶモードになった（v2.1.283 未満は Pro / Max / Ultra / Team だけが auto 既定。Ultra は 2026-11-01 に追記）。allowlist とサンドボックスは Manual でも auto mode でも効く。

- **Auto mode（推奨）**: 別の分類器モデルがコマンドを審査し、**スコープ逸脱・未知のインフラ操作・敵対的コンテンツ起因の動作**をブロックする。ルーチンワークは確認なしで通過する。`claude --permission-mode auto -p "..."` または対話セッション中の **Shift+Tab** で切替可能（[Auto mode 解説](https://claude.com/blog/auto-mode)）。Manual / `acceptEdits` で Bash コマンドの承認プロンプトが出た時、auto mode が使えるセッションなら **Yes, and switch to auto mode** を選ぶと、そのコマンドを承認したまま auto mode に移れる（v2.1.247 以上。PowerShell ツールのプロンプトと、`ask` ルール / hook が強制したプロンプトには出ない）
- **パーミッション allowlist**: `npm run lint` や `git commit` など安全なツールを事前に許可。`/permissions` で管理。拒否されたアクションは `/permissions` の **Recently blocked** タブ（v2.1.314 で Recently denied から改名。CHANGELOG 2.1.314 による。2026-11-01 時点の docs ページ（best-practices / auto-mode-config / permission-modes）は旧名 Recently denied のまま）に表示され、`r` キーで手動承認付きリトライが可能（v2.1.314 以降、画面に収まらず全文を読めない呼び出しは承認できない）。auto mode が使えるセッションでは `/permissions` の **Auto mode** タブで classifier のルールと `environment` エントリを設定ファイルを開かずに編集できる（v2.1.246 以上。[Configure auto mode](https://code.claude.com/docs/en/auto-mode-config)）。**`/auto-mode-setup`** は、プロジェクトとそこでの最近のセッションから `autoMode.environment`（場合によってはルールも）を下書きし、受け入れると `~/.claude/settings.json` に書く（Pro / Max / Ultra / Team は v2.1.228 以上・native Windows は v2.1.233 以上、Enterprise と Claude Console API キーは v2.1.283 以上。2026-11-01 追記）
- **サンドボックス** (`/sandbox`): **シェルコマンド（Bash / PowerShell / Monitor）とその子プロセス**のファイルシステム・ネットワークアクセスを OS レベルで制限し、その範囲内で Claude が自由に作業できるようにする。Read / Edit / Write / WebFetch などの組み込みツール、hooks、ローカル MCP サーバーは sandbox の外で動く（`denyRead` は Read ツールを止めない。それらは permission ルールで制御する。[Sandboxing](https://code.claude.com/docs/en/sandboxing)）。auto mode で sandbox を ON にすると、Claude はコマンドが要るホストをコマンド自体に列挙し、分類器がコマンドと一緒に審査する（per-command allowed domains。接続ごとのネットワーク承認の代わり。`deniedDomains` は引き続きブロックし、`strictAllowlist` / `allowManagedDomainsOnly` で allowlist を固定していると使えない。v2.1.271 以上。2026-11-01 追記）
- **`--dangerously-skip-permissions`**: 公式 [permission-modes](https://code.claude.com/docs/en/permission-modes) ページで **`--permission-mode bypassPermissions` と equivalent（同等）** と明記されている。現行の公式ベストプラクティスでは言及されておらず、自律実行用途では auto mode が第一選択として案内されている。利用するならインターネット接続なしのサンドボックス環境に限定すること

#### Auto mode 詳細

> 初学者は `Auto mode（推奨）` の概要だけ把握して先に進んでよい。実際に運用を始める段階で本節を再読すると効率的。

**利用条件（[公式の前提](https://code.claude.com/docs/en/permission-modes)）**:

- **プラン**: **All plans**（全プラン。以前は Pro 不可だったが現在は Pro でも利用可能に拡大）
- **組織**: **Team / Enterprise でも既定で利用できる**。止めたい管理者は managed settings で `permissions.disableAutoMode: "disable"` を設定する（**2026-10-11 訂正**: 以前は「Team / Enterprise では管理者の有効化操作が必要」と書いていた）
- **モデル**（2026-10-11 更新）: Anthropic API と Claude Platform on AWS では **Opus 4.6 以降・Sonnet 4.6 以降・Haiku 5.5・Fable モデル**。Bedrock / Google Cloud's Agent Platform / Microsoft Foundry / サインイン済みの Claude apps gateway では **Sonnet 5 以降・Opus 4.7 以降・Haiku 5.5・Fable モデル**のみ（これらの provider で Haiku 5.5 を使うには v2.1.293 以上）。**Sonnet 4.5 / Opus 4.5 / Haiku 4.5 / claude-3 系はどの provider でも非対応**
  - 公式は **モデル名としての明示列挙をせず「Opus 4.6 **or later**」という開区間表現**を使っている（2026-08-04 確認）。したがって **Opus 5 / Opus 5.5 は構造的にこの条件を満たし、対応している**。2026-07-26 版で「明示列挙がないため未確認」としていた扱いは、開区間表現の解釈で解消した
- **分類器モデル**: **既定は Sonnet 5**（v2.1.210 以降。Anthropic がサーバー側で設定した classifier モデルがあればそちらが優先）。セッションのモデルが Sonnet 4.6 の場合や `availableModels` が Sonnet 5 を除外する場合は、セッションのモデル（Fable モデルなら Opus）で動く。セッション初回の auto-mode リクエストで検証し以降は固定される（**2026-11-01 注記**: この「初回で検証し固定」は現行の permission-modes ページに記載が無い。現行ページの表は「Anthropic が設定した classifier モデル → セッションが Sonnet 4.6 なら Sonnet 4.6 → `ANTHROPIC_DEFAULT_SONNET_MODEL` を設定していればその値（Sonnet 5.5 か Opus 5.5 なら Sonnet 5）」の順で最初に一致した行を使い、Sonnet 5 かその値が使えない・除外されている場合はセッションのモデル（Fable なら Opus）に落ちる、と書く）。v2.1.302 以上では **`CLAUDE_CODE_AUTO_MODE_MODEL`** に full model ID を設定して分類器のモデルを選べる（client-side の分類器だけに効き、server-side review には効かない。Opus 5 / Sonnet 5.5 / Opus 5.5 を指定すると既定の分類器モデルが使われる）。後述の **server-side classifier review** が効くセッションでは、ClaudeCode 自身の classifier リクエストの代わりにサーバーがモデルリクエストの一部として判定する
- **プロバイダ**: Anthropic API / Claude Platform on AWS / Amazon Bedrock / Google Cloud's Agent Platform / Microsoft Foundry / サインイン済みの Claude apps gateway のすべてで**既定で利用可能**。v2.1.158〜v2.1.206 は Bedrock 等で `CLAUDE_CODE_ENABLE_AUTO_MODE=1` の opt-in が必要だったが、**v2.1.207 以降は opt-in 不要**になった。旧環境変数の設定は残っていても無害だが、新規セットアップでは不要
- **バージョン**: ClaudeCode v2.1.83 以上（旧 docs の記載。2026-10-11 時点の permission-modes ページには auto mode 全体の最低版の記載が無い）

> **更新履歴**: 旧版の本ドキュメントは「Pro では利用不可」「Max は Opus 4.7 のみ」と記載していたが、公式 [permission-modes](https://code.claude.com/docs/en/permission-modes) の現行記述では **プランは All plans、モデルは Opus 4.6 以降 / Sonnet 4.6** に更新されている（2026-05-30 確認）。

**ブロック対象の具体例**: `curl | bash` のようなダウンロード&実行、本番デプロイやマイグレーション、IAM / リポジトリ権限付与、強制 push、機密データの外部送信、共有インフラへの変更、セッション開始時から存在したファイルの不可逆削除など。これらが安全網として機能するため、ローカル作業中は事実上ほぼ通過する設計になっている。

**作業中リポジトリへの push は default branch を含めて既定で許可**（v2.1.211 以降）。ただし `production` や `gh-pages` のようにデプロイ・公開先を示す非 default ブランチは個別に判定され、push の内容は他の規則（secret の持ち出し等）で引き続き検査される。push の前に人の確認を挟みたいなら `permissions.ask` ルールを足す。**2026-10-11 訂正**: 以前は上の例に「`main` への直 push」を含めていたが、それは v2.1.203 未満（default branch への直 push を一律ブロック）と v2.1.211 未満（default branch への push は routine なものだけ許可）の挙動である。

**v2.1.183 で追加されたブロック対象（破壊的 git / IaC）**: `git reset --hard`・`git checkout -- .`・`git restore .`・`git clean -fd`・`git stash drop`・`git stash clear` は「明示要求なし」ならブロック。`git commit --amend` は「セッション開始前のコミット」に対してのみブロック（エージェント自身が作ったコミットへの amend は許可）。`terraform destroy` / `pulumi destroy` / `cdk destroy` / `terragrunt destroy` と、リソースを破棄する plan の apply は既定でブロックされる。会話で操作と対象を具体的に名指しすれば、その 1 回は承認として扱われうる。**2026-10-11 訂正**: 以前は「stack 名を specific に指定した場合のみ許可」と書いていたが、現行の permission-modes に stack 名指定の例外は載っていない。

**v2.1.195 で追加された 13 カテゴリ**: secret manager writes、DNS / TLS 変更、self-approving PRs、CI checks 無効化、bot コマンドコメント経由の権限昇格、feature-flag 削除、protected IaC scopes、cluster-wide K8s DaemonSets / webhooks、sensitive interactive shells（`bash -i` 等の tunneling）、tunneling ツール、live credential の標準出力印字、PII アクセス、package registry ルーティング変更、`--insecure` フラグ、Claude in Chrome の off-origin 動作。逆に **allowed-by-default に追加** されたのは、セッション内で作られた job の削除、security 系コード書き込み、agent-team 内メッセージ、trusted infra 間のデータフロー。

**v2.1.198〜v2.1.205 で追加されたブロック対象 (2026-07 時点)**:

- **v2.1.198**: pushed commit への `git commit --amend` (message-only の amend は例外) / sandbox network verdict の cache 化 / **PR/issue body 経由の sensitive detail 送信** / external agent runner の `--yes-always` isolation 無効化 / sensitive data location 間の外送
- **v2.1.199**: MCP tool の `_meta["anthropic/requiresUserInteraction"]` は**分類器をバイパスして常にユーザーへ prompt** される（`bypassPermissions` でも確認が出る。**`dontAsk` では確認を集められないため deny になる**。ユーザー確認が本質的に必要なツールの契約が保証される。2026-10-11 訂正: 以前は「`dontAsk` でも尊重される」と書いていた）
- **v2.1.200**: セキュリティ関連テストの削除・force-pass ブロック / セッションで作らなかった **stateful リソースの teardown** ブロック / **API base URL / proxy / webhook / registry mirror の third-party host repointing** (`.env.example` 含む) / `git remote set-url` / `add` の unnamed 変更 / 公開レポへの secret / 個人データ push / 外部レポ / 別 org への PR / third-party フォーク・push / **mid-session の `git remote add` は untrusted** 扱い (トラスト継承変更)
- **v2.1.202**: Remote Control セッションのモード同期改善
- **v2.1.203**: **default branch への push** で sensitive / misdescribed / rerouted 内容ブロック (branch protection と併用可能。**v2.1.211 未満の挙動**。v2.1.211 以降はブランチを問わず「実行時に secret や機微データをリポジトリ外へ送る、またはデプロイの公開範囲を広げる変更」の commit / push をブロックする規則に置き換わり、default branch への push 自体は既定で許可) / API 応答から個人データを PR body へ持ち込みブロック / 独自 dotfiles repo の personal data 一部例外 / **private repo → public surface のブロック** / sensitive local store からのコミット / PR / gist / package publish
- **v2.1.205**: **セッション JSONL transcript への write** (`~/.claude/projects/`) ブロック / **未定義シェル変数へ向いた `rm -rf "$VAR"`** ブロック (context から解決できない変数を含む場合、事前確認を要求)

これらは特に **long-running な自律実行 + auto mode 併用時に効いてくる**。実運用で該当するケース (branch protection まわり、mid-session の git remote 変更、secret がらみの push) は事前に承知しておく。

**subagent の事前分類（v2.1.178〜）**: auto mode 分類器は **subagent spawn の直前** にタスク記述を評価するようになった。以前は step 2（実行中の各ツール呼び出し）と step 3（戻り値検査）のみが分類器を通過していたため、subagent 経由でブロック対象アクションを実行する抜け穴が存在した。v2.1.178 でこの穴が塞がれている。

**会話で宣言した境界も尊重される**: ユーザーがチャット内で「push しないで」「レビューしてからデプロイして」と伝えると、デフォルトで許可される操作でも分類器がブロックする。ただし境界はトランスクリプト上のメッセージから毎回読み直されるため、**コンテキストコンパクションでメッセージが削られると失効する**。確実にブロックしたい場合は `/permissions` の deny ルールを使うこと。

**フォールバック挙動**: 分類器が **3 連続でブロック、または累計 20 ブロック** で auto mode は pause し、通常の承認プロンプトに戻る（閾値は設定不可）。`--permission-prompt-tool` を付けない `-p` 実行ではフォールバック先のプロンプトが無いため、閾値に達してもその action が実行されないだけで **Claude は作業を続け、run は止まらない**。server-side classifier review で verdict が返らない action は拒否され、10 回連続で返らないとターンが止まる。**2026-10-11 訂正**: 以前は「`-p` ではそのまま abort する」と書いていた。

**拒否理由に規則名が出る**（whats-new 2026-W37）: classifier がブロックした時に Claude が受け取る理由には、一致した規則名が角括弧で入ることが多い（例 `[Data Exfiltration]`・`[Production Deploy]`）。入力欄付近の通知も `bash denied by auto mode · [Data Exfiltration] · /permissions` の形になる。規則の全文は `claude auto-mode defaults --label '<規則名の先頭>'` で読める。ブロックした action は `/permissions` の Recently blocked タブ（v2.1.314 で Recently denied から改名。docs ページは旧名のまま）に載る。直し方は公式に 3 通りある: タスク中ずっと要る宛先なら `autoMode.environment` に足す、今後レビューなしで通したいコマンドなら `allow` ルールを足す（どちらも `/permissions` の Auto mode タブから可）、意図した 1 回限りの操作なら次のメッセージで意図を述べてリトライさせる（[Configure auto mode - Review denials](https://code.claude.com/docs/en/auto-mode-config)）。

> **警告**: 任意コマンドの実行許可はデータ損失・システム破損・プロンプトインジェクションによるデータ流出のリスクがある。**auto mode は事前に境界（分類器の判定基準）が定義されているため、`--dangerously-skip-permissions` よりも安全に同等の自律性が得られる**。

### Hooks（確実な自動実行）

> **ポイント**: 例外なく毎回実行しなければならない処理にはHooksを使う。CLAUDE.mdの指示は「アドバイス」だが、Hooksは「決定論的」で必ず実行される。

- `"全ファイル編集後にeslintを実行するhookを書いて"` などとClaudeに依頼可能
- `"migrationsフォルダへの書き込みをブロックするhookを書いて"` のような制御も可能
- `"タスク完了時に音を鳴らせ"` と頼むと、Claude が hook ベースの完了通知を自分で構成する（Opus 4.7 ブログで紹介された具体例）
- 手で設定するなら `.claude/settings.json` を直接編集する。`/hooks` は設定済み hook を出所（user / project / local settings・plugin・セッション）付きで一覧する**読み取り専用のブラウザ**である（2026-10-11 訂正: 以前は「`/hooks` でインタラクティブ設定」と書いていた）

> **例外: Stop hook の 8 連続 override**: 「Hooks は決定論的で必ず実行される」原則は Stop hook に関して条件付きになる。ClaudeCode は **Stop hook が 8 連続でターン継続を強制した場合、その override を打ち切ってターンを終了する** 挙動を持つ。連続回数は **Claude がツールを呼ぶたびにリセット**され、上限は環境変数 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` で引き上げられる。無限ループで Claude を停止できないケースへのセーフティネット。決定論性を厳密に担保したい制御には `PreToolUse` の `permissionDecision: "deny"` を使う。出典: [Hooks reference - Stop input](https://code.claude.com/docs/en/hooks#stop-input)

### Skills（ドメイン知識・再利用ワークフロー）

> **ポイント**: `.claude/skills/` に `SKILL.md` を作成してClaudeにドメイン知識と再利用可能なワークフローを与える。必要な時だけロードされるため、CLAUDE.mdを肥大化させずに専門知識を持たせられる。

> **公式方針としての位置づけ（2026-07-24）**: skills は「**Upfront Info → Progressive Disclosure**」（前掲の 6 転換の③）を実現する主要手段として公式に位置づけられた。「使うかもしれない情報」を CLAUDE.md に前倒しで置くのではなく、**skills に逃がして必要時に読ませる**のが Claude 5 世代の標準設計である。設計の具体は [skills-progressive-disclosure.md](skills-progressive-disclosure.md) を参照。
>
> 検証系スキルの構成については、**`/verify` が自発起動しない**点に注意する（v2.1.215 で `/verify` と `/code-review` の自発起動が止まり、現行では `/code-review` だけ Claude が自ら起動できる。2026-10-11 更新。公式の [Skills（日本語版）](https://code.claude.com/docs/ja/skills) / [Code review in the terminal - Let Claude start the review](https://code.claude.com/docs/en/code-review-local#let-claude-start-the-review) 参照。リンク先は 2026-11-01 に張り替えた）。検証を確実に走らせるには **Standalone / Embedded / Chained / PR-wide の 4 配置モデル**のいずれかを自分で組む（[harness.md](harness.md) §4.8）。Anthropic 社内では `/code-review` → `/simplify` → `/verify` → 独自デザインチェックのチェーンが使われている。

**ドメイン知識の例**（関連タスク時に自動適用）:
```markdown
---
name: api-conventions
description: REST API設計規約
---
# API規約
- URLパスはkebab-case
- JSONプロパティはcamelCase
- リストエンドポイントには必ずページネーションを含める
- URLパスでAPIをバージョニング (/v1/, /v2/)
```

**ワークフローの例**（手動呼び出し）:
```markdown
---
name: fix-issue
description: GitHubのissueを修正する
disable-model-invocation: true
---
GitHub issue: $ARGUMENTS を分析して修正する。

1. `gh issue view` でissueの詳細を取得
2. 問題を理解する
3. 関連ファイルをコードベースから検索
4. 修正を実装
5. テストを書いて実行して検証
6. lint・型チェックをパス
7. 説明的なコミットメッセージを作成
8. Pushしてプルリクエストを作成
```

`/fix-issue 1234` で呼び出し。`disable-model-invocation: true` は副作用のあるワークフローを手動トリガーに限定する。

### カスタムSubagents

> **ポイント**: `.claude/agents/` に専用アシスタントを定義し、独立したコンテキストで動作する孤立タスクをClaudeに委任させる。

多数のファイルを読む必要があるタスクや、特定の専門知識が必要なタスクに有効。メインの会話コンテキストを汚染しない。

```markdown
---
name: security-reviewer
description: セキュリティ脆弱性のコードレビュー
tools: Read, Grep, Glob, Bash
model: opus
---
シニアセキュリティエンジニアとして以下をレビュー:
- インジェクション脆弱性（SQL・XSS・コマンドインジェクション）
- 認証・認可の欠陥
- コード内のシークレット・認証情報
- 安全でないデータ処理

具体的な行番号と修正案を提示すること。
```

明示的に指示: `"このコードのセキュリティレビューにサブエージェントを使って"`

> **2026-11-01 追記（公式「Know what subagents cost」）**: 現行の公式は「Claude は自分で subagent に委任する（広い検索は組み込みの Explore agent へ、脇の作業は fork mode（既定 ON）で fork し、起動した subagent は既定で background で動く）。頼む必要はほとんど無い」とする。subagent が割に合うのは ① 独立した作業の並列実行 ② 長い出力（全テストの実行結果・広い検索）をメインの会話から外す ③ コードの書かれ方を見ていないレビュアー ④ メインより少ないツールで動かす（編集できないレビュアーなど）の 4 つで、コストは主にトークン（メインと同じ usage に数える）と、context を集め直す分の時間である。既定では同じモデル（か小さいモデル）が同じタスクをやるので、得られるのは並列性か新しい目であって、賢い答えではない（「良い答えのために subagent に委任する」は旧助言。「大前提」節末尾の表の④）。節約策は、単純な作業の subagent に `model: haiku` を指定する、短い要約で返させる、`/usage` で subagent 種別ごとの使用量を見る、レビュー用に `tools: Read, Grep, Glob` だけを渡す、の 4 つである。

> **注意（Opus 4.7）**: Opus 4.7 は subagent spawn が控えめになる傾向。詳細と推奨プロンプト例は第 8 章「サブエージェント delegation の指示」を参照。

### Plugins（スキル・ツール・インテグレーションのバンドル）

> **ポイント**: `/plugin` でマーケットプレイスを閲覧。設定なしでSkills・Tools・インテグレーションを追加できる。

PluginsはSkills・Hooks・Subagents・MCPサーバーを一つのインストール可能なユニットにまとめたもの。型付き言語を使う場合は**コードインテリジェンスプラグイン**のインストールを推奨（正確なシンボルナビゲーションと編集後の自動エラー検出を提供）。

> **Tips**: 機能の選び方 — Skills（ドメイン知識・ワークフロー）/ Hooks（確実な自動実行）/ Subagents（独立コンテキストで動作）/ MCP（外部ツール統合）/ Plugins（上記のバンドル）
>
> **2026-11-01 追記**: 現行の [Extend Claude Code](https://code.claude.com/docs/en/features-overview) は、上の 5 つに加えて **Output styles**（セッション全体の役割・口調・応答形式）/ **Code intelligence**（language server による symbol 単位の移動と型エラー）/ **Dynamic workflows**（Claude が書くスクリプトで多数の subagent を回し 1 つの結果を返す）/ **Cross-session messaging**（自分のセッション間でメッセージを渡す）/ **Artifact**（セッションの出力を非公開のインタラクティブな Web ページとして公開する）を拡張機能として並べている。

---

## 5. 効果的にコミュニケーションする

### コードベースへの質問

> **ポイント**: シニアエンジニアに聞くような質問をClaudeにする。特別なプロンプトは不要。直接質問するだけでよい。

新しいコードベースへのオンボーディングにClaudeCodeを積極的に活用する。他のエンジニアに聞くような質問をそのまま投げかけられる:

- ログはどう動作している？
- 新しいAPIエンドポイントはどう作る？
- `foo.rs` の134行目の `async move { ... }` は何をしている？
- `CustomerOnboardingFlowImpl` はどんなエッジケースを処理している？
- 333行目でなぜ `bar()` でなく `foo()` を呼んでいる？

この使い方はオンボーディングを大幅に効率化し、他のエンジニアへの負荷も減らす。

### 大きな機能はClaudeにインタビューさせる

> **ポイント**: 大きな機能は先にClaudeにインタビューさせる。最小限のプロンプトで始め、`AskUserQuestion` ツールを使ったインタビューを依頼する。

```
[簡単な説明]を作りたい。AskUserQuestionツールを使って詳細にインタビューして。
技術実装・UI/UX・エッジケース・懸念事項・トレードオフについて聞いて。
明らかな質問は避け、私が考慮していない難しい部分を掘り下げて。
全部カバーできたら、完全な仕様をSPEC.mdに書いて。
```

仕様が完成したら、**新しいセッション**で実装を開始する。クリーンなコンテキストで実装に集中でき、仕様書も参照できる。

公式は「**最も役立つ spec は自己完結している**」としている。関係するファイルとインターフェースを名指しし、スコープ外を明記し、機能が動くことを示す **end-to-end の検証ステップで終わる** spec である。spec を精密にする時間は、実装を見守る時間より効く（[Best practices - Let Claude interview you](https://code.claude.com/docs/en/best-practices)、2026-10-11 確認）。

> ⚠️ **2026-11 の公式再編で節が「Brainstorm with Claude first」に変わった**: 現行の公式節は「何が欲しいかまだ分からない時は、プロンプトの前に全部詰める必要はない。代わりに Claude にインタビューさせる」とし、例を `I want to add rate limiting to the public API but haven't thought it through yet. Interview me until you could write the spec, then write it to SPEC.md.` にしている。Claude は決まっていない部分（ユーザー単位かキー単位か、上限を超えたリクエストの扱い、スコープ外）を多肢選択で聞き、答えが spec になるまで続ける。SPEC.md ができたら fresh なセッションで実装を始め、後でレビュアーに照合させるのもこのファイルである（§1「敵対的レビューのステップを足す」の注記）。上の段落の「自己完結した spec」「end-to-end の検証ステップで終わる」という記述は現行の節から消えたため、2026-10 時点の公式の記述として残す。
>
> 関連して、公式は「Write a specific prompt」で `be ambitious` を「今も効く言い回し」として挙げる。Claude は依頼を控えめに読んで最小のものを作りがちなので、エッジケースや自然な続きまで欲しい時はそう書く（例: `build the settings page from the mockup. be ambitious: empty and error states, the save flow wired up, keyboard navigation, not just the layout`）。これは思考量ではなく、ユーザーにしか分からないスコープを伝える指示である。

### コンテキストを汚さないサイドバー質問（`/btw`）

> **ポイント**: 「ついでに聞きたいこと」は `/btw` で投げる。回答はオーバーレイ表示で、**会話履歴に残らない**。

実装中に「この API の引数って何だっけ」「このコマンドの正しいオプション名は」のような細かな確認をしたくなった時、通常のターンで聞くと回答がそのままコンテキストに積まれる。`/btw` を使えば、回答は閉じれば消えるオーバーレイで返ってくるため、長セッションの後半でもコンテキストを節約できる。

**`/btw` の重要な制約**:

- **ツール不可**: ファイル読み込み・コマンド実行・検索ができない。**既存のコンテキスト内にある情報のみ** から回答する（ただし Claude が既に読んだファイル・既に下した判断はすべて参照可能）
- **単発回答**: オーバーレイにフォローアップターンは無い。続けて聞くなら再度 `/btw` を使う。ツール付きで深掘りしたい時は、回答表示中に **`f`** キーでその質問と回答を引き継いだ forked subagent（background）を起動できる（ローカルセッションのみ）。VS Code 拡張（v2.1.227 以上）では `/btw` がパネルで開き、その場でフォローアップできる（**2026-10-11 更新**: 以前は「深掘りしたい時は通常プロンプトに切り替える」と書いていた）
- **過去の `/btw` を踏まえて答える**（**2026-11-01 追記**）: 後から投げた `/btw` は、直近 20 件までの過去の `/btw` のやり取りを毎回一緒に送り直して参照する（`x` で消去。ターミナルではメモリ上にだけ保持し、終了で消える）。オーバーレイには直近 5 件の過去の質問が薄く並び、`Shift+Left` / `Shift+Right`（または `[` / `]`）で過去の回答を行き来できる。いずれも会話履歴には入らない
- **Claude 実行中も投げられる**: 長時間処理を中断せずに横から聞ける
- **`Space` / `Enter` / `Escape`** で回答オーバーレイを閉じる
- **subagent の inverse**: subagent は「ツールフル + 空のコンテキスト」、`/btw` は「ツールなし + フル会話可視」。**今のセッションで Claude が既に知っていることを聞く時に使う**。新たに調べさせたい時は subagent を使う

> **Tips（Opus 4.7）**: ポジティブ例優位（「こうしないで」より「こういう声で書いて」）、ユーザーターン削減（質問は batch）が特に効く。詳細は第 8 章「プロンプト戦略」を参照。

---

## 6. セッションを管理する

会話は永続的かつ可逆的。これを最大限に活用する。

### 早めに・頻繁に修正する

> **ポイント**: 軌道がずれたと気づいたらすぐに修正する。タイトなフィードバックループが最良の結果を生む。

| 操作 | 方法 | 効果 |
|------|------|------|
| 中断 | `Esc` | コンテキストを保持しながら停止・リダイレクト |
| 巻き戻し | `Esc + Esc` または `/rewind` | 以前の会話・コード状態に復元 |
| 元に戻す | `"Undo that"` と指示 | Claudeが変更を差し戻す |
| コンテキストリセット | `/clear` | 無関係なタスク間でコンテキスト全消去 |

**重要**: 同じ問題で2回以上修正を試みたら、コンテキストが失敗したアプローチで汚染されている。`/clear` してより具体的なプロンプトで新しいセッションを始める。学んだことを反映した新しいセッションは、長い修正セッションよりほぼ常に良い結果を出す。

### コンテキストを積極的に管理する

> **ポイント**: 無関係なタスクの間は `/clear` でコンテキストをリセットする。

> **2026-11-01 注記**: 「context を積極的に管理する」は 2026-11 の公式再編で旧助言とされた（「大前提」節末尾の表の①）。`/clear` は引き続き推奨で、現行の公式「Keep cost and context down」は `/clear oauth-migration` のように名前を付けて離れると後で戻れること、`/compact` は長いセッションでは会話全体を読む大きなリクエストになる（cache が切れていればなおさら）こと、`/loop`・goal の毎ターンのチェック・Claude 自身の subagent は入力していない間もリクエストを送り続けることを挙げる。使用量の内訳は `/usage`（Pro / Max / Ultra / Team / Enterprise で skill・subagent・plugin・MCP server 別）で見る。

- `/clear`: コンテキストウィンドウを完全リセット
- 自動コンパクション: 上限に近づくと自動的に重要情報（コードパターン・ファイル状態・主要決定）を保持して圧縮
- `/compact <指示>`: 手動でコンパクション。例: `/compact APIの変更点に集中して`
- `Esc + Esc` または `/rewind` → メッセージチェックポイントを選び、**要約の方向を 2 択から選ぶ**（2026-08-12 追記）: **「Summarize from here」**（その地点以降を要約し、それ以前は残す）/ **「Summarize up to here」**（その地点までを要約し、以降は残す）
- CLAUDE.md に圧縮動作の指示を追加: `"コンパクト時は変更ファイルの完全なリストとテストコマンドを必ず保持して"`
- 一度きりの確認で会話履歴に残したくない質問は `/btw` を使う（第 5 章参照）

### セッションのトークン効率を上げる（公式ガイダンス、2026-08-14）

> **ポイント**: 公式は「セッションの価値を最大化する」観点でトークン効率の実務指針を明文化した。**prompt cache を壊さないこと**が中心的な原則である。

| 指針 | 内容 |
|---|---|
| **モデルと effort はセッション冒頭で決める** | **モデルの途中切替（`/model`）は常に prompt cache を破棄する**（cache はモデルごとに別で、次のリクエストは会話全体を cache なしで読み直す）。**effort の途中変更は条件で分かれる**: Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 5.1（v2.1.260 以上）を API キーか Claude サブスクリプションで使う場合は cache が残り、確認なしで切り替わる。Amazon Bedrock / Google Cloud's Agent Platform / Claude apps gateway、`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` 設定時、HIPAA 構成の組織と、それ以外のモデルでは effort の変更も cache を破棄する（cache が温かい間は確認が出る）。迷うなら会話の最初に決める |
| **タスクの切れ目で `/clear`** | 無関係な作業に移る時はコンテキストを持ち越さない |
| **中断前に `/compact`** | キャッシュが生きているうちに圧縮する。**キャッシュの有効期間はサブスクリプションで 1 時間、API キーで 5 分**。休憩を挟むならその前に（2026-08-14 の記事時点の説明。TTL の条件と idle compaction は下の 2026-11-01 更新を参照） |
| **不要ターンの除去は `/compact` より `/rewind`** | rewind は末尾を切り落とすだけなので**手前のキャッシュが生き残り、コストがゼロ**。compact は圧縮のために追加のトークンを使う |
| **ファイルはパスを書かず `@` メンション** | Read ツール呼び出しを 1 往復ぶん節約できる |
| **新セッションでまず `/context`** | 起動時に読み込まれる内容（CLAUDE.md・auto memory・skill の description・MCP のツール名）を最初に監査し、不要なものを削る。MCP は起動時にツール名だけが載り、完全なスキーマは tool search（既定 ON）で必要になった時に読まれる |
| **大出力タスクは subagent へ** | ログ解析のように大量の出力が出る作業は、メインの会話に残さず subagent に回す |

> **本リポジトリの運用への含意（2026-10-11 更新）**: 「難しい局面で `/effort xhigh` に切り替える」という運用は、**Opus 5 以前のモデルや Bedrock 等の接続では、この公式指針と衝突する**（途中変更が cache を壊すため）。一方 **Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 5.1 を API キーかサブスクリプションで使う場合は effort を途中で変えても cache は壊れない**ため、この制約はモデル切替だけに残る。なお既定 effort は **Opus 5.5 では `medium`**（Opus 5 は `high`）で、公式推奨も「Opus 5.5 は `medium` から始める」に変わった（§8 の Opus 5.5 節を参照）。以前は「`/model` と `/effort` の途中変更はどちらも cache を破棄する」と一律に書いていた（2026-08-14 の記事時点の説明。2026-10-11 訂正）。

> **2026-11-01 更新（cache TTL の条件と idle compaction）**: 「サブスクリプションで 1 時間」は条件付きである。[How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) によると、自分で TTL を選ばない限り 1 時間になるのは **Claude サブスクリプションのプラン内 usage での main conversation**（と Anthropic がサーバー側で決める一部の helper リクエスト）だけで、**subagent と workflow agent は 5 分**（`subagentPromptCacheTtl: "1h"` で延長できる）。プランの上限を超えて **usage credits を使っている間は main も 5 分**に下がる。API キーやクラウド provider でも `promptCacheTtl: "1h"`（v2.1.242 以上）で main を 1 時間にできる。
>
> 中断前の `/compact` は、場面で分かれるようになった。**idle compaction**（ターミナルは v2.1.299、VS Code のチャットパネルと Desktop の Code タブは v2.1.314）は、1 時間 TTL に乗っている 200K トークン超の会話を放置すると、cache が切れる少し前（CHANGELOG 2.1.299 では約 54 分）に自動で compaction し、次のメッセージは要約から続く。したがって **200K 超・1 時間 TTL の会話なら手動の `/compact` は要らず、200K 未満の会話や 5 分 TTL の接続では従来どおり手動で判断する**。止めるには `idleCompaction: false`（v2.1.290 以上）か `/config` の **Idle compaction** 行（v2.1.302 以上）、閾値は `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`（既定 200,000、下限 100,000）。settings-reference は条件に feature flags の取得を挙げているが、CHANGELOG 2.1.314 は telemetry off のサブスクリプションと、1 時間 cache を ON にした Bedrock / Vertex / Foundry / LLM gateway にも広げたと書いている。公式 best-practices は「履歴が要らないなら新しいセッションの方がまだ安い」と添えている。

出典: [Maximizing the value of your Claude Code sessions](https://claude.com/blog/maximizing-the-value-of-your-claude-code-sessions)（2026-08-14）/ [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching)（effort と cache の条件、2026-10-11 確認）

### 調査はサブエージェントに委任する

> **ポイント**: `"サブエージェントを使ってXを調査して"` と指示。独立したコンテキストで探索するので、メインの会話を実装のためにクリーンに保てる。（2026-10 までの公式の推奨。2026-11 の公式再編で旧助言とされた。下の注記参照）

> ⚠️ **2026-11 の公式再編で旧助言とされた（公式ページ間で食い違いあり）**: 現行の公式 [Best practices](https://code.claude.com/docs/en/best-practices) は「context を守るために subagent を使う」を旧助言に挙げ、「context 切れはもうほとんど問題にならない。subagent は並列作業・騒がしい出力の隔離・独立したレビューには今も有効だが、どれも追加のトークンを使う」とする。Claude は広い検索を自分で Explore agent に回すため、頼む必要もほとんど無い。一方 [Common workflows - Delegate research to subagents](https://code.claude.com/docs/en/common-workflows) は今も `use a subagent to investigate how our auth system handles token refresh` を例に、メインの context をきれいに保つための委任を勧めている（2026-11-01 確認）。本書は best-practices を主とし、**調査の委任は「出力が長くメインに残したくない時」に限って使う**と読む。以下の例は 2026-10 までの記述として残す。

```
サブエージェントを使って、認証システムのトークンリフレッシュの仕組みと、
再利用できる既存のOAuthユーティリティがないかを調査して。
```

実装後の検証にも使える:
```
サブエージェントを使ってこのコードのエッジケースをレビューして。
```

### チェックポイントで巻き戻す

> **ポイント**: ターンを開始する**プロンプトを送るたびに**チェックポイントが作られる。会話・コード、またはその両方を以前の状態に復元できる。（**2026-10-11 訂正**: 以前は「Claude がアクションを取るたびに」と書いていた）

`Esc + Esc` または `/rewind` でリワインドメニューを開く。会話のみ・コードのみ・両方の復元、または選択したメッセージからの要約が可能。リスクのある実装を試して失敗したら巻き戻して別のアプローチを試せる。**チェックポイントは会話と一緒に保存**されるため、ターミナルを閉じてセッションを再開した後でも巻き戻せる。ファイルのスナップショットはセッションの**直近 100 チェックポイント分**が保持され、既定では**約 30 日**（`cleanupPeriodDays`）で削除される（[Checkpointing](https://code.claude.com/docs/en/checkpointing)）。

> **注意**: チェックポイントが追跡するのは Claude のファイル編集ツールによる変更だけである。**Bash コマンドや外部プロセスによる変更、background で動く subagent の編集**（既定の background forked skill や background の `/code-review --fix` を含む）は巻き戻らず、symlink / hard link のファイルも復元対象外になる。git の代替ではない。
>
> **2026-11-01 更新**: 現行の [Checkpointing](https://code.claude.com/docs/en/checkpointing) は条件をより細かく書く。① Claude が会話の中でファイル編集ツールで一度編集したファイルは、**その後に Bash コマンドが加えた変更も `/rewind` で戻る**。Bash だけが触ったファイルは追跡されない ② subagent の編集は、foreground で動く forked skill（`context: fork` + `background: false` など）なら通常どおり戻る。それ以外の subagent では、会話の中で Claude が既に編集していたファイルだけが戻り、subagent が触った他のファイルは残る ③ `sed -i` は v2.1.309 以降、ファイル編集のプレビューではなく通常の Bash として扱われる。CHANGELOG 2.1.309 は「他の Bash の編集と同じく `/rewind` では戻らない」と書く（①との関係は checkpointing ページに明記が無い）。

### セッションを再開する

> **ポイント**: `claude --continue` で最後のセッションを再開、`--resume` で最近のセッションから選択。

```bash
claude --continue    # 直前の会話を再開
claude --resume      # 最近の会話から選択して再開
```

`/rename` でセッションに `"oauth-migration"` や `"debugging-memory-leak"` のような分かりやすい名前をつけて管理する。セッションをブランチのように扱う: 異なる作業ストリームに別々の永続コンテキストを持たせられる。

複数セッションをチームとして自動連携させたい場合は **Agent teams**（第 7 章「並列セッション」を参照）が利用できる。

---

## 7. 自動化・スケールアップ

1人・1Claude・1会話という前提を超えて、並列セッション・非インタラクティブモード・ファンアウトパターンでアウトプットを拡大する。

### 非インタラクティブモード（CI/スクリプト統合）

> **ポイント**: `claude -p "プロンプト"` でCI・pre-commitフック・スクリプトから実行。`--output-format stream-json` でストリーミングJSON出力。

```bash
# 1回限りのクエリ
claude -p "このプロジェクトの説明をして"

# スクリプト用の構造化出力
claude -p "APIエンドポイントを列挙して" --output-format json

# リアルタイム処理用ストリーミング（--verbose とセットで使う）
claude -p "このログファイルを分析して" --output-format stream-json --verbose

# 既存パイプラインへの統合
claude -p "<プロンプト>" --output-format json | your_command
```

`--output-format stream-json` は **`--verbose` と併用する**のが公式の使い方である。

> ⚠️ **`-p` 実行も既定では resumable なセッションを作る**（2026-08-12 追記）。`--no-session-persistence` を渡さない限り transcript が `~/.claude/projects/` に書かれる。スクリプトから大量に `-p` を回すと履歴が汚れるため、使い捨て実行では明示的に付ける（公式の [CLI リファレンス（日本語版）](https://code.claude.com/docs/ja/cli-reference) 参照）。

> **途中で切れたテキスト応答は自動で続きが書かれる**（2026-10-11 追記）: `-p` / Agent SDK / cloud セッションで、サーバーエラー・接続断・stall によってメイン会話の応答が途中で切れ、その部分応答がテキストだけ（ツール呼び出しなし）の場合、ClaudeCode は部分出力を残したまま Claude に続きを促す（連続 3 回まで。v2.1.246 以上）。`The response above may be incomplete` の通知が出るのは、この 3 回を使い切った後だけである。subagent の切れた応答も、対話・非対話を問わず同じように続きを促される（v2.1.257 以上）。出典: [Errors - The response above may be incomplete](https://code.claude.com/docs/en/errors)

### 並列セッション

> **ポイント**: 並列でClaudeセッションを実行して開発を加速し、実験を分離し、複雑なワークフローを開始する。

> **2026-11-01 更新（公式「Run agents in parallel」ページ）**: 並列作業の比較は best-practices から独立した [Run agents in parallel](https://code.claude.com/docs/en/agents) ページに移り、手段は **5 つ**に整理された: ① **Subagents**（1 セッション内で脇の作業を自分の context でやらせ要約を返す）② **Agent view**（`claude agents` で background セッションを dispatch・監視。research preview）③ **Agent teams**（共有タスクリストと相互メッセージを持つ複数セッションを lead が管理。experimental・既定で無効）④ **Projects**（claude.ai/code か desktop app の 1 つの継続会話から、thread と呼ぶ並列セッションをクラウドか Remote Control 経由の手元で起動。Pro / Max / Ultra で public beta）⑤ **Dynamic workflows**（多数の subagent を回して結果を突き合わせるスクリプト）。加えて、それ自体はエージェントの走らせ方ではない補助が 3 つある: **Worktrees**（セッションごとに別の checkout）/ **Cross-session messaging**（自分で動かすセッション間で知見と状況を渡す）/ **`/batch`**（1 つの大きな変更を 5〜30 の worktree 分離 subagent に分ける skill）。選び方は「誰が調整するか」「worker 同士が話す必要があるか」「同じファイルを触るか」の 3 問である。下の 6 手段の一覧は 2026-10-11 時点の best-practices の整理として残す（Desktop アプリと Claude Code on the web は現行の best-practices では「Run sessions in parallel」節の worktree の話に含まれる）。

並列作業の 6 つの手段（2026-10-11 更新。公式は「調整を自分でどこまで担うか」で選び、セッション間で知見を渡す必要があれば messaging を足す、という整理に変わった。2026-08-12 時点は 4 手段だった）:

- **[Worktrees](https://code.claude.com/docs/en/worktrees)**: 分離した git checkout ごとに別の CLI セッションを動かし、編集が衝突しないようにする（`claude --worktree <name>` / `-w` で `<repo>/.claude/worktrees/<name>` に作れる）
- **[Cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging)**: 自分で動かしている複数セッションの間で知見を受け渡す
- **ClaudeCode デスクトップアプリ**: 複数のローカルセッションを視覚的に管理する。worktree を使うかはセッションごとに**選べる**（2026-10-11 訂正: 以前は「各セッションが独自の分離された worktree を持つ」と書いていた）
- **Claude Code on the web**: 既定では Anthropic 管理のインフラ上でセッションを動かす
- **[Agent view](https://code.claude.com/docs/en/agent-view)（research preview）**: `claude agents` で background に走り続けるセッションを dispatch し、1 画面で見守る
- **[Agent teams](https://code.claude.com/docs/en/agent-teams)（experimental、既定で無効）**: 共有タスク・メッセージング・チームリードを持つ複数セッションの自動連携。**`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`** で有効化する（以前ここに書いていた「ClaudeCode v2.1.32 以上」という要件は、2026-10-11 時点の agent-teams ページに記載が無い）。teammate の起動には対話セッションが要り、`-p` / Agent SDK では teammate を起動しない。subagent との違い: subagent は結果をメインに返す（Claude が名前を付けて起動した subagent 同士は互いにメッセージを送れる）が、agent teams のメンバーは **共有タスクリストを持ち、互いに直接コミュニケーション** する（2026-11-01 注記: 現行の agent-teams ページでは、共有タスクリストを使えるのは [Task ツールを持つ](https://code.claude.com/docs/en/tools-reference#task-tool-availability) agent だけである。§8「モデル世代で挙動が割れるツール」の Task / Todo の行も参照）。Writer / Reviewer / Tester のような役割分担を 1 つの「チーム」として走らせたい場合に有効

**Writer/Reviewerパターン**（新しいコンテキストはコードレビューの品質を向上させる）:

| Session A (Writer) | Session B (Reviewer) |
|--------------------|----------------------|
| `APIエンドポイントにレートリミッターを実装して` | |
| | `@src/middleware/rateLimiter.ts をレビューして。エッジケース・競合状態・既存ミドルウェアパターンとの一貫性を確認して` |
| `[Session Bのレビュー結果]。これらの問題に対処して` | |

テストとコードでも同様: 一方のClaudeがテストを書き、もう一方がそのテストを通すコードを書く。

### ファンアウトパターン（大規模マイグレーション）

> **ポイント**: `claude -p` を呼び出すループでタスクを分散。バッチ操作のパーミッションスコープには `--allowedTools` を使う。

ClaudeCode の中で完結させるなら **`/batch <instruction>`** が最短である。コードベースを調べて変更を 5〜30 の独立した単位に分解し、承認後に単位ごとの background subagent を分離した worktree で走らせる（[Commands](https://code.claude.com/docs/en/commands)）。各 subagent は自分の単位を実装し、テストを走らせ、変更を公開する（公式 best-practices は「単位ごとに PR を開く」と書く）。git リポジトリか、worktree を作る `WorktreeCreate` hook が要り、git 以外では v2.1.281 以上が要る（2026-11-01 追記）。自分のスクリプトで fan-out を組む場合は `claude -p` をループで回す。現行（2026-11-01 確認）の公式例は次のとおりである:

```bash
for file in $(cat files.txt); do
  claude --bare -p "Migrate $file to the new logger API and commit. Reply OK or FAIL." \
    --allowedTools "Read,Edit,Bash(git add *),Bash(git commit *)" \
    --permission-mode dontAsk \
    --max-turns 20
done
```

公式はスクリプトで使う追加フラグを次のように説明している。**`--bare`** は hooks・skills・plugins・MCP サーバー・CLAUDE.md（リポジトリのもマシンのも）を読まず、どこで走らせても同じ動作にする。claude.ai のログインにも触れず、認証は `ANTHROPIC_API_KEY`、`--settings` で渡すファイルの `apiKeyHelper`、クラウド provider の資格情報から取る。要るものは `--append-system-prompt` / `--mcp-config` / `--settings` で明示的に渡す。`--allowedTools` がツールを事前承認し、**`--permission-mode dontAsk` がそれ以外の承認が要る操作をすべて拒否する**。`--max-turns` に達した run はエラーで終わる。まず 3 ファイルで試し、何が起きるか見てプロンプトを直してから残りを流す。

2026-10-11 時点の本書の例（旧版の公式例に沿ったもの）は次のとおりで、`Read` と `git add` を許可しておらず、`--bare` と `--max-turns` も無い:

```bash
for file in $(cat files.txt); do
  claude -p "$file をReactからVueに移行して。OKかFAILで返して" \
    --allowedTools "Edit,Bash(git commit *)" \
    --permission-mode dontAsk
done
```

最初の2〜3ファイルで検証してプロンプトを調整し、その後フルスケールで実行（2026-10-11 時点の説明。`--allowedTools` と `--permission-mode dontAsk` の役割は上の段落のとおりで、無人実行ではこの組み合わせが特に重要である。2026-10-11 更新: 公式の例が `dontAsk` 併用に変わった）。

**無人実行の前に確認する 5 項目**（公式「Let Claude run without you」、2026-11-01 追記）: ① 完了の形を知っているか（goal 条件・spec ファイル・green にすべき失敗テスト）② 自分の作業を確認できるか（テストスイート・`Stop` hook・何らかのレビュー段階）③ 何に触ってよいか（permission ルール・`dontAsk`・sandbox・worktree・push してよい 1 本のブランチ）④ 何が止めるか（`--max-turns`・`--max-budget-usd`・spend limit）⑤ 結果はどこへ行き、誰が承認するか（PR・コメント・要約と、merge・デプロイ・取り消せない操作を人が承認する）。

許可スコープの代替として **`--permission-mode auto`** を使うと、auto mode の分類器が各コマンドを審査するため、`--allowedTools` を逐一列挙せずに安全に走らせやすい:

```bash
claude --permission-mode auto -p "lint エラーを全部修正して"
```

`-p` フラグでの非インタラクティブ実行中に分類器が連続でブロックしても、ClaudeCode は run を止めない。閾値に達した action は実行されず、Claude はそのまま作業を続ける（[When auto mode falls back](https://code.claude.com/docs/en/permission-modes#when-auto-mode-falls-back)）。ブロックされた操作が黙って抜け落ちうるため、バッチ実行前に手元で挙動を確認しておくこと。**2026-10-11 訂正**: 以前は「auto mode は abort する」と書いていた。

> **注意: `ultracode` は `-p` から起動しない**（v2.1.210〜）。`ultracode` キーワードは**人間入力起点でのみ発火**する設計になり、`-p` / SDK の非 human 入力・scheduled task・webhook・PR コメントからは起動しない。CI で大規模 workflow を回そうとしても効かないため、バッチ側は上記のような素朴なループか、`--max-budget-usd` 付きの通常実行で組む。
>
> **2026-11-01 訂正**: 上の「CI で大規模 workflow を回そうとしても効かない」は言い過ぎだった。`-p` で発火しないのは **`ultracode` キーワード**だけである。現行の [Workflows](https://code.claude.com/docs/en/workflows) は dynamic workflows を `claude -p` と Agent SDK でも使えるとしており、`"ultracode": true` の**設定**は headless のターンにも効く（CHANGELOG 2.1.299 は「設定で ultracode が ON の時に scheduled task などの headless ターンへ Ultracode が伝わらない」不具合を直している）。ただし `-p` / SDK では Workflow の起動に承認プロンプトが出ず、通常の permission 評価にかかるため、起動させるには ① `Workflow`（または `Workflow(<name>)`）の allow ルール ② auto mode ③ bypass permissions ④ `"allow"` を返す `PreToolUse` hook（plan mode では不可）⑤ `--permission-prompt-tool` / SDK の `canUseTool` のいずれかが要る。

#### Anthropic 自身の大規模移行手法（2026-07-16 公式）

上記の素朴なループより一段進んだ型として、Anthropic は自社の大規模移行（**Bun の Zig → Rust、100 万行を 2 週間未満・API コスト $165,000・merge 後の regression 19 件**）で用いた手法を公開した。数千ファイル規模を扱う場合はこちらを土台にする。

**中核原則**: 「**You fix the process (loop) that produced the code**」— 個別ファイルを直すのではなく、そのコードを生んだループを直す。

| パターン | 内容 |
|---|---|
| **Mechanical work queue** | 次に何をするかを**ディスク上のファイルの存在で決定**する。途中で落ちても再開可能（resumable）になる |
| **Adversarial review + arbitration** | 別エージェントが敵対的にレビューし、**判定が不一致なら arbitration へ escalate** する |
| **Build daemon** | **高価な compile を直列化し、安価な fix を並列化**する |
| **Model stratification** | **実装は小さいモデル、review と rule 作成は大きいモデル**に割り当てる（コスト最適化） |

流れは ①Rulebook + 依存マップ作成 → ②サンプルで mini-migration による stress test → ③並列 translation（不確実箇所には TODO マーカー）→ ④compile を orchestrated loop で回し fixer agent が解消 → ⑤smoke test → ⑥behavior matching。**評価は compiler / test suite / behavioral diff といった "built-in referee" に任せる**。詳細は [harness.md](harness.md) §4.9。

### 安全な自律モード（auto mode 推奨）

> **ポイント**: 中断なしで Claude を動作させたい時の **第一選択は auto mode**。`--dangerously-skip-permissions` は事実上の旧来オプション。

```bash
claude --permission-mode auto -p "fix all lint errors"
```

auto mode は別の分類器モデルがコマンドを審査し、スコープ逸脱・未知のインフラ操作・敵対的コンテンツ起因の動作のみブロックする。lint 修正・ボイラープレート生成・大規模マイグレーションのような信頼できるタスクで cycle time を短縮できる。

`--dangerously-skip-permissions` は全チェックをバイパスする旧来のフラグで、機能としては残存するが、**インターネット接続を切ったサンドボックス環境** などで限定的に使うべきオプションである。auto mode が利用できる環境では auto mode を優先する。

> **警告**: 任意コマンドの実行はデータ損失・システム破損・プロンプトインジェクション攻撃によるデータ流出のリスクがある。`/sandbox` を有効化するとチェックをバイパスする代わりに事前に境界を定義するため、`--dangerously-skip-permissions` 単体より高いセキュリティで自律性が得られる。auto mode と組み合わせるとさらに安全度が上がる。


#### 🔔 auto mode が既定になった（2026-08-14 施行、v2.1.283 で全プラン・全プロバイダへ拡大）

**v2.1.283 以降、対話ターミナルと VS Code の built-in starting mode は全プラン・全プロバイダで auto mode である**（2026-10-11 更新。公式 [permission-modes](https://code.claude.com/docs/en/permission-modes) の記述。CHANGELOG はこの変更を 2.1.284 の項に載せており 1 版ずれるが、本書は docs の版を採る）。v2.1.283 未満では、auto が既定になるのは Pro / Max / Ultra / Team プラン（feature flags を取得するセッション。Ultra は 2026-11-01 に追記）だけで、Enterprise / Claude API / AWS / Google Cloud / Microsoft Foundry は opt-in だった（2026-08-16 時点の記述を履歴として残す）。

- **バージョン要件がある**: built-in default が `auto` になるのは **macOS / Linux / WSL は v2.1.228 以降、native Windows は v2.1.233 以降**。それより古い版では built-in default は Manual のままである。
- **`claude -p`（print mode）と Agent SDK は Manual で始まる**（2026-11-01 更新）: v2.1.302 以降、permission mode を指定しない `-p` / Agent SDK は provider や feature flags の取得を問わず常に Manual（`default`）で始まり、承認の要る呼び出しは allow ルール・hook・`canUseTool`・`--permission-prompt-tool` で承認しない限り拒否される。auto で始めたい時は `--permission-mode auto`（SDK は `permissionMode: "auto"`）を渡す。**v2.1.302 未満の挙動**（履歴）: feature flags を取得するセッションでは Manual、サードパーティ provider や telemetry off のように feature flags を取得しないセッションは v2.1.285 以降 `auto` で始まった。
- **例外**: いずれかの設定ファイルが `disableAutoMode: "disable"` を設定していれば `default`。HIPAA 構成の組織も `default` で始まる（v2.1.285 以上。auto mode への切替は可能）。
- 開始モードは **① CLI フラグ → ② `permissions.defaultMode` → ③ built-in default** の順で決まる（project / local の settings に書いた `auto` と `bypassPermissions` は効かない）。`~/.claude/settings.json` で別の既定を設定済みなら**その設定が維持される**（Pro / Max / Ultra / Team と、feature flags を取得しないセッションでは一度だけ切替プロンプトが出る）。
- **classifier の呼び出しが無課金になるのは server-side classifier review が効くセッションだけ**である（2026-10-11 訂正: 以前は「分類器呼び出しは usage limit に計上されなくなった」と一律に書いていた）。server-side review ではサーバーがモデルリクエストの一部として判定するため、別の classifier 呼び出しが発生しない。gateway / proxy がリクエストや結果を落とす場合や、platform・region・credential が未対応の場合は ClaudeCode 自身の classifier リクエストに戻り、Enterprise / Claude API / Claude Platform on AWS / Bedrock / Google Cloud / Foundry では token 使用量に計上される（その旨の通知が出る。Pro / Max / Ultra / Team では通知は出ない。`/status` の **Auto mode server** 行で確認できる）。2026-11-01 追記: 通知は対象の action を止めて答えを待ち、**Enter** で続行（そのセッションでは再表示しない。gateway 名が出ていればこのマシンで 24 時間出ない）、**Esc** / **Ctrl+C** で action を実行せずにターンを止める。答えを待てない `-p` では stderr に、`stream-json` では `system` warning に同じ文が出る。出典: [Auto mode classifier request charges](https://code.claude.com/docs/en/auto-mode-classifier-billing)
- classifier のブロックが **3 回連続**またはセッション累計 **20 回**に達すると、auto mode を抜けて通常の prompt に戻る（**閾値は設定不可**。`-p` では prompt に戻らず、その action を実行しないまま run が続く）。

> つまり「長時間の自律実行では auto mode を明示指定する」という運用は、**対話セッションでは明示指定しなくても既定でそうなった**。ただし **`-p` での非インタラクティブ実行は Manual で始まる**（v2.1.302 以降は常に。それ未満は条件による）点に注意する。除外条件の詳細と設定キーは公式の [権限モード（日本語版）](https://code.claude.com/docs/ja/permission-modes#which-mode-a-session-starts-in) を参照。

#### auto mode を本番運用する際の設計指針（公式ブログ）

公式は auto mode の運用ベストプラクティスを別記事にまとめている。要点は 3 つである。

| 指針 | 内容 |
|---|---|
| **分類器だけに依存しない（defense in depth）** | 危険なコマンド（再帰的削除等）は **skills や permission rule で deny** し、MCP は **tool guard 付きの proxy 経由**にする。分類器は最後の砦ではなく 1 層目と考える |
| **対人コミュニケーション系を deny する** | Slack 投稿・メール送信のような**外部の人間に届くアクションは自動承認しない**。ユーザーの主体性（agency）を保つため |
| **作業内容で切り替える** | Terraform / AWS の直接操作・API の直接変更・クロスリポジトリ変更・機微な IP を扱う作業では、**interactive や `acceptEdits` へ明示的に戻す** |

実測値として、Gusto では **約 10% のセッションで denial が発生**し、auto mode 下では**中断の間隔が従来比 9 倍**になったと報告されている。

> **ハーネス設計への含意**: 「長時間の自律ループは、**成功 / 失敗のシグナルが測定可能な場合にのみ回す**」という前提が明文化された。Evaluator を持たないループを auto mode で長時間回すのは、公式の推奨から外れる（[harness.md](harness.md) 参照）。
>
> 出典: [Running auto mode in production](https://claude.com/blog/auto-mode-in-production) / [Auto mode is now the default in Claude Code](https://claude.com/blog/auto-mode-default-in-claude-code)

### コストを「消費トークン」でなく「成果あたりコスト」で測る

公式のコスト管理ガイドは、開発者が使える手段を 4 つ挙げている。

| 手段 | 効果 |
|---|---|
| **prompt caching** | キャッシュ読み出しは通常 input の**約 10%** の単価（2026-10-11 時点の [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) では Opus 5.5 / Sonnet 5.5 が 5%、Fable 5.1 / Mythos 5.1 が 2.5%） |
| **Batch API** | **50% 割引**（即時性が不要なバッチ処理向け） |
| **`effort` パラメータ** | 推論の強度を調整する。難易度に対して過剰な effort を避ける |
| **advisor** | 難所だけ frontier モデルにルーティングし、通常は下位モデルで回す |

> 公式は指標として「トークン消費量」ではなく **cost-per-outcome（成果あたりコスト）** で測ることを明言している。**effort を下げてリトライが増えれば、トークンは減っても成果あたりコストは上がる**。既存の「モデル格上げ vs effort 格上げ」の判断（§8 の 07-07 記事）と同じ観点である。
>
> 出典: [A guide to cost visibility and control in Claude](https://claude.com/blog/a-guide-to-cost-visibility-and-control-in-claude)

#### prompt cache・指示・effort の 3 点で下げる（2026-09-08 公式記事）

公式記事 [Reducing cost and improving performance with Claude Platform](https://claude.com/resources/articles/reducing-cost-and-improving-performance-with-claude-platform) は、性能を落とさずにコストを下げる手段を 3 つに絞っている。Claude Platform 向けの記事だが、ClaudeCode の設定にもそのまま当てはまる。

| 手段 | 要点 |
|---|---|
| **prompt cache の hit 率を上げる** | cache はモデルに紐づき、prefix がバイト単位で一致し、TTL が切れていないことが条件。effort や thinking 設定の途中変更も prefix を変える（API の per-message effort 変更（beta）なら cache を壊さない。記事は Opus 5 と Fable 5.1 を挙げ、2026-10-11 時点の [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) ページの対応は Fable 5.1 / Mythos 5.1 / Opus 5.5 / Opus 5 / Sonnet 5.5 / Haiku 5.5。2026-11-01 追記: これは Claude API と Google Cloud（Google managed）での対応で、Amazon Bedrock では Fable 5.1 / Mythos 5.1 / Opus 5.5 だけ。beta header `mid-conversation-output-config-2026-07-01` が要り、Sonnet 5.5 の `between_tools` と Haiku 5.5 の thinking `disabled` では途中で effort を変えると 400 になる。ClaudeCode 側の条件は §6 を参照）。モデルや effort を変えるなら、compaction 直後のように cache がどのみち作り直される時に変える |
| **旧モデル向けの anti-pattern を指示から抜く** | 「double-check して」のような検証の儀式、「CRITICAL: YOU MUST ALWAYS…」型の強調、scratchpad などの固定手順、旧モデルの失敗に合わせた few-shot、矛盾するルール、手動 thinking budget のような旧設定。ClaudeCode では **`/claude-api prompt-audit`** でプロンプト・skill・tool description を監査できる（CLAUDE.md や skills 自体の監査は §1 の `/doctor prompt-audit`） |
| **effort を作業に合わせて較正する** | 高すぎると overthinking でコストと遅延が増え、品質も落ちうる。低すぎると証拠が足りないまま結論を出す。**強いモデルの低 effort が弱いモデルの高 effort より安い**ことがあるため、モデル × effort の掃引（sweep）を自分の eval で回す。`/claude-api hillclimb` はこの探索を、`/claude-api cost-optimize` はコスト全体の監査を行う |

> **記事の実測例**: Opus 4.8 から Opus 5.5 へ model ID だけ替えるとカスタマーサポート benchmark のコストは約 18% 下がり、`/claude-api prompt-audit` で anti-pattern を除くとさらに約 9% 下がり、正答率も約 2 ポイント上がった。

---

## 8. Opus 4.7 を活用する

> 出典: [Best practices for using Claude Opus 4.7 with Claude Code](https://claude.com/blog/best-practices-for-using-claude-opus-4-7-with-claude-code)（Anthropic 公式ブログ）/ [Opus 4.7 launch announcement](https://www.anthropic.com/news/claude-opus-4-7)

> **本章の位置づけ (2026-07-26 更新)**: 公式版 [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) は 2026-07-02 以降の更新で **Opus 4.7 専用章を削除し、一般化された原則へ再編**された。しかし本リポでは **Opus 4.7 → 4.8 → Fable 5 → Sonnet 5 → Opus 5 → Opus 5.5 / Sonnet 5.5 / Haiku 5.5 の世代進化を追える履歴保全ドキュメント**として本章を残す。以下に続く各節 (§8.1 概要 = Opus 4.7 時代の観察、§8.2 Opus 4.8 更新、§8.3 Fable 5 / Mythos 5 更新、§8.4 Sonnet 5 更新、§8.5 Opus 5 更新、**§8.6 Opus 5.5 / Sonnet 5.5 / Haiku 5.5 更新**) は「その世代でどう挙動が変わったか」の差分ドキュメントとして機能する。
>
> **現行モデルで新規に運用を組む場合は、まず §8.6 (Opus 5.5 節) を読み、続けて §8.5 (Opus 5 節) を読む**（2026-10-11 更新）。v2.1.280 以降は Opus 5.5 が `opus` / `default` エイリアスの解決先である。公式は「Opus 5 向けのプロンプトはそのまま動き、Prompting Claude Opus 5 の作法は妥当な出発点のまま」としているため、Opus 5 節の**検証指示とサブエージェント委任についての旧世代とは逆方向の調整**は Opus 5.5 でも前提になる（旧世代向けの指示をそのまま持ち込むと逆効果になる）。そのうえで必要に応じて §8.2〜§8.4 を参照する。

本章は Anthropic 公式ブログを基に、Opus 4.7 を ClaudeCode で使う際のチューニングポイントをまとめる。モデルの世代交代でデフォルト動作が変わったため、4.6 までの感覚で使うと無駄なトークン消費や品質低下が起こりうる。新しい挙動を理解した上で、効果が大きい設定だけを取り込みたい。

### 概要

Opus 4.7 は **「コーディング・エンタープライズワークフロー・長時間エージェンティックタスク」向けに、リリース当時（2026-04）で最も強力な Opus 系列の一般提供モデル** である（その後 Opus 4.8・Fable 5 が後継としてリリース。本節は Opus 4.7 の特性として履歴的に残す）。Opus 4.6 と比較して以下が改善された:

- 曖昧性への対処が向上（少ない指示で意図を汲める）
- バグ発見・コードレビューが大幅に強化
- セッション横断のコンテキスト保持が信頼できる水準に
- 曖昧なタスクでも自力で推論を進められる

一方、トークン消費に影響する 2 つの変更がある:

1. **トークナイザーの更新**
2. **エフォートレベルが高いほど思考量が増える性質**（特に長セッションの後半ほど顕著）

そのため Opus 4.6 から差し替えた直後は、プロンプトとハーネスを少しチューニングするだけで体感が大きく変わる。本書の他章のテクニックと組み合わせると効果が出やすい。

長時間タスク適性: 「複数ファイルにまたがる複雑な変更」「曖昧なバグのデバッグ」「サービス全体のコードレビュー」「複数ステップのエージェンティック作業」のような **これまで人間の監視がボトルネックだった用途** に向く。複数プロジェクトを並行運用する状況では、長セッションでの自律性が直接アウトプット量に効く。

### Opus 4.8 への更新（2026-05-28 リリース）

> 出典: [Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8) / [Model configuration](https://code.claude.com/docs/en/model-config)

2026-05-28 に **Opus 4.8**（model id `claude-opus-4-8`、要 ClaudeCode **v2.1.154 以上**）がリリースされ、Opus 4.7 の後継となった。Anthropic API では `opus` エイリアスが Opus 4.8 に解決される。本節は Opus 4.7 の記述を**履歴として残したまま**、4.7 → 4.8 の差分を追記する（世代の進化を追えるようにするため）。

**4.7 → 4.8 の主な差分:**

| 観点 | Opus 4.7 | Opus 4.8 | 補足 |
|------|---------|---------|------|
| **デフォルト effort** | `xhigh` | **`high`** | 全 surface 共通。Opus 4.8 を初回起動した時、過去に別モデルで設定した effort があっても `high` が適用される。`/effort` で再調整可 |
| コード品質 | 基準 | **欠陥見逃しが約 1/4** | コードの欠陥を見逃す確率が 4.7 比で大幅低下 |
| ツール呼び出し | 「必要な呼び出しをスキップする」報告あり | **改善**。より少ないステップで完了 | 4.7 で控えめすぎた tool triggering が是正（2026-11-01 訂正: 現行の [Prompting Claude Opus 4.8](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8) は「Opus 4.8 は tool call より reasoning を好む傾向がある」と書く。tool 使用を増やすには effort を `high` / `xhigh` に上げるか、いつ・どう使うかをプロンプトで明示する） |
| 長時間タスク | — | **compaction 回数減・回復改善**、long-context 改善 | 長セッションでスタイル方向性を保持 |
| judgment | — | 質問を返す・自分のミスを捕捉・不健全な計画に push back する傾向が強化 | |

> **tokenizer（2026-08-04 更新）**: Opus 4.8 **固有**の tokenizer 変更は公式に記述がなく、「4.8 で tokenizer がさらに変わった」とは断定しない。ただし公式 [Migration guide](https://platform.claude.com/docs/en/about-claude/models/migration-guide) が「**Claude Opus 4.7 introduced a new tokenizer, which later Opus models, including Claude Opus 5, also use**」と明記したため（2026-08-04 時点の記述。2026-10-11 時点の migration guide はモデル別ガイドへの索引ページに変わり、[Models overview](https://platform.claude.com/docs/en/models/overview) が「current tokenizer (introduced with Claude Opus 4.7)」と書いている）、**Opus 4.7 / 4.8 / Opus 5 は同一 tokenizer 世代**であることが確定した（4.7 以前のモデル比で 1x〜1.35x、最大 ~35% 増）。また、Opus 4.7 のような **専用ベストプラクティスブログ記事は 2026-05-30 時点で未確認**。Opus 4.8 のチューニング指針は [model-config](https://code.claude.com/docs/en/model-config) / [Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8) に分散して掲載されている。**2026-10-11 追記**: platform docs に専用の [Prompting Claude Opus 4.8](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8)（冗長性・effort 較正・tool use・subagents・frontend の既定）が載った。

**Dynamic Workflows / ultracode（Opus 4.8 の新機能。リリース当時は research preview）:**

`/effort` メニューに **`ultracode`** が追加された。これは effort レベルではなく **ClaudeCode の設定**で、substantive なタスクに対して **dynamic workflows**（多数の並列 subagent をオーケストレーション）を起動する。数十万行規模の codebase migration を kickoff → merge まで自律実行する用途を想定する。`--settings` で `"ultracode": true` でも起動できる。本章「サブエージェント delegation の指示」（4.7 では spawn 控えめ）と接続する新トピックである。リリース当時は、モデルに `xhigh` を送る設定で、Enterprise / Team / Max 対象・session-only だった。

> **2026-10-11 更新（v2.1.284 で ultracode が effort から独立）**: ultracode は `/effort` の中の**独立したトグル**になり、セッションがどの effort で動いていても workflow を計画する（`/effort ultracode` / `/effort ultracode off`、スライダーでは `Tab`）。ultracode の ON / OFF は effort を変えず、**`--effort ultracode` と Agent SDK の `effortLevel: "ultracode"` だけが ultracode を ON にしたうえで effort を `xhigh` にする**。`/effort ultracode` はそのセッション限りで、常時 ON にするなら設定キー `ultracode: true` を使う。v2.1.284 未満は、ultracode を ON にすると `xhigh` に固定され、別のレベルを選ぶと OFF になった。dynamic workflows 自体は全有料プラン（Pro は `/config` で有効化）・Anthropic API・Bedrock / Google Cloud's Agent Platform / Microsoft Foundry で使え、モデルが `xhigh` に対応していない場合は ultracode を使えない（[Model configuration](https://code.claude.com/docs/en/model-config) / [Workflows](https://code.claude.com/docs/en/workflows)）。

> **v2.1.210 / v2.1.219 での変更**: ① **`ultracode` キーワードは人間入力起点でのみ発火する**（`-p` / SDK の非 human 入力・scheduled task・webhook・PR コメントからは起動しない）② **dynamic workflows に size guideline の既定が入り**、「1 セッションで数百の並列 subagent」は既定挙動ではなくなった。既定は `medium`（**agent 10 体未満**）で、v2.1.271 以降は Pro プランだと `small`（5 体未満）になる。`large` は 50 体未満。guideline は上限ではなく Claude への助言で、プロンプトで規模を指定すればそちらが優先される。大規模ファンアウトには `workflowSizeGuideline` を `unrestricted` にする（[harness.md](harness.md) §4.7 / 公式の [すべての設定（日本語版）](https://code.claude.com/docs/ja/settings-reference#workflowsizeguideline) 参照）。**2026-10-11 更新**: v2.1.219 の導入時は medium が「agent 15 体未満」だったが、v2.1.271 で 10 体未満に引き下げられた（[CHANGELOG](https://code.claude.com/docs/en/changelog) 2.1.271「lowered the medium …」。現行の workflows ページは 10 体未満）。

### Claude Fable 5 / Claude Mythos 5 への更新（2026-06-09 リリース）

> 出典: [Introducing Claude Fable 5 and Claude Mythos 5 (news)](https://www.anthropic.com/news/claude-fable-5-mythos-5) / [Claude Fable 5 (platform docs)](https://platform.claude.com/docs/en/models/fable-5/overview) / [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) / [Models overview](https://platform.claude.com/docs/en/models/overview) / [Model configuration](https://code.claude.com/docs/en/model-config)

2026-06-09 に **Claude Fable 5**（model id `claude-fable-5`、要 ClaudeCode **v2.1.170 以上**）と **Claude Mythos 5**（model id `claude-mythos-5`）が同時リリースされた。両モデルは Anthropic が **Mythos-class** と呼ぶ次世代モデルで、**Opus 4.8 の直線的後継ではなく独立した系列**として位置づけられている（Fable 5 リリース時点では `opus` / `sonnet` / `haiku` エイリアスの解決先は**変更なし**で、Anthropic API では `opus`→Opus 4.8、`sonnet`→Sonnet 4.6 のままだった。**その後 2026-06-30 の Sonnet 5 リリースで `sonnet` は Sonnet 5 に更新された**。詳細は本章「Claude Sonnet 5 への更新」節を参照）。本節は Opus 4.7 / 4.8 の記述を**履歴として残したまま**、Fable 5 / Mythos 5 を追記する。

**Fable 5 と Mythos 5 の関係**:

- **同一の基盤モデル**である。違いは安全分類器（safeguards）の有無のみ
- **Fable 5**: 一般提供版（GA）。サイバーセキュリティ・生物/化学・蒸留クエリ等は安全分類器がフラグし、**自動的に別モデルへ fallback** される。**リリース当初は「一律で provider 既定の Opus」**（Anthropic API / gateway は Opus 4.8、Claude Platform on AWS は Opus 4.7）だったが、**v2.1.219 以降はフラグのカテゴリごとに fallback 先が分岐する**（§8.5「classifier fallback の変更」参照）
- **Mythos 5**: 一般提供なし。**Project Glasswing** 経由の招待制（防御的サイバーセキュリティの研究者・インフラ提供者など）。同能力で safeguards が一部解除される。セルフサインアップ不可

**Opus 4.8 → Fable 5 の主な差分:**

| 観点 | Opus 4.8 | Fable 5 | 補足 |
|------|---------|---------|------|
| 位置づけ | フラッグシップ Opus 系列 | **Mythos-class（独立系列）** | `opus` エイリアスの解決先は依然 Opus 4.8。明示選択（`/model fable` / `best`）で利用 |
| デフォルト effort | `high` | **`high`** | Opus 4.8 と同じ。新モデル初回起動時にデフォルトが自動適用される |
| 必須 ClaudeCode | v2.1.154 以上 | **v2.1.170 以上** | 旧版は model picker に Fable 5 を出さない。`claude update` で更新 |
| 料金（per MTok） | $5 / $25 | **$10 / $50** | Opus 4.8 の約 2 倍レート。Mythos 5 も同額（Mythos Preview の半額以下） |
| context window | 1M（API） | **1M（常時）** | Fable 5 は API で常に 1M window |
| max output | — | **128k tokens**（Batch API は 300k beta header あり） | |
| 安全分類器 | — | **あり**（Fable 5 のみ。Mythos 5 は同能力で解除） | フラグ時は自動 fallback。**v2.1.219 以降はカテゴリ別**（biology → Opus 5 / cybersecurity → Opus 4.8）。それ以前は一律 provider 既定 Opus |
| ベンチマーク | — | **「state-of-the-art on nearly all tested benchmarks」**、software engineering / vision / scientific research で卓越 | Stripe の 5000 万行 Ruby migration、Hebbia Finance Benchmark の最高スコア等が公式言及 |
| 長時間自律タスク | 改善 | **「any previous Claude models より長く自律動作可能」** | Mythos-class の中核能力 |
| データ保持 | — | **30 日保持・ZDR 非対応**（Covered Models） | Mythos 5 も同じ |
| tokenizer | Opus 4.7 と同じ | **Opus 4.7 と同じ**（4.7 より前のモデル比で同テキストが約 30% 多くトークン化） | 単純な乗算でコスト試算する際は注意 |

**effort と thinking（Fable 5）**:

- **effort レベル**: `low / medium / high / xhigh / max`（Opus 4.8 / 4.7 と同じ）。デフォルト `high`
- **Extended thinking: No / Adaptive thinking: Yes**（always on）。Fable 5 では **thinking を OFF にできない**: `MAX_THINKING_TOKENS=0` / `alwaysThinkingEnabled` / セッショントグル / `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` のいずれも Fable 5 には無効
- `ultrathink` キーワード・`ultracode` 設定は従来通り（モデル横断、Fable 5 固有の変更なし）

**model alias のプロバイダ別解決（重要）**:

`opus` / `sonnet` / `haiku` の解決先は **プロバイダによって異なる**。本表は **2026-10-11 に公式 [Model configuration](https://code.claude.com/docs/en/model-config) を再取得して更新した現行版**である（本書の他箇所に残る「`opus`→Opus 4.8」「`opus`→Opus 5」等の記述は、その世代の当時の状態を述べた履歴記述であり、現行の解決先は本表を優先する）。

**現行（v2.1.293 以降）**:

| プロバイダ | `opus` | `sonnet` | `haiku` |
|---|---|---|---|
| Anthropic API | **Opus 5.5** | **Sonnet 5.5** | **Haiku 5.5** |
| Claude Platform on AWS | **Opus 5.5** | Sonnet 4.6 | Haiku 4.5 |
| Amazon Bedrock / **Google Cloud's Agent Platform** | **Opus 5.5** | Sonnet 4.5 | Haiku 4.5 |
| **Microsoft Foundry** | **Opus 4.6** | Sonnet 4.5 | Haiku 4.5 |

`opus` は v2.1.280、`sonnet` は v2.1.284、`haiku` は v2.1.293 でそれぞれ 5.5 世代に切り替わった（`sonnet` と `haiku` は Anthropic API のみ）。

`default`（アカウント種別で分岐）:

| アカウント種別 / プロバイダ | `default` の解決先 |
|---|---|
| Pro / Max / Ultra / Team / Enterprise / Anthropic API | **Opus 5.5** |
| Claude Platform on AWS / Amazon Bedrock / Google Cloud's Agent Platform | **Opus 5.5** |
| **Microsoft Foundry** | **Sonnet 4.5** |

> **v2.1.280 より前の `default`（履歴）**: Pro / Team Standard は **Sonnet 5**、Max / Ultra / Team Premium / Enterprise / Anthropic API / Claude Platform on AWS / Bedrock / Google Cloud's Agent Platform は **Opus 5**（v2.1.219 以降）だった。v2.1.280 でプランによる分岐が無くなり、Microsoft Foundry 以外はすべて Opus 5.5 になった。

> **上表が適用されない 2 つの例外**: ① 管理者が **organization default model** を設定している場合、`default` は上表のアカウント種別既定ではなく**その組織既定に解決される**（要 v2.1.196+）② managed settings が Default モデルの allowlist 強制を有効にしており、アカウント種別既定が `availableModels` に含まれない場合、`default` は**強制された Default に解決される**。両方が効く場合は「組織既定でアカウント種別既定を置換 → その結果に allowlist 強制を適用」の順で処理される。
>
> **2026-11-01 追記（例外がさらに 2 つある）**: ③ **`ANTHROPIC_DEFAULT_MODEL`**（v2.1.236 以上）を設定すると、`--model` / `ANTHROPIC_MODEL` / settings の `model`（`/model` で保存した値を含む）/ 組織既定のどれもモデルを選ばない時に、その値で新しいセッションが始まり、`default` もその値に解決される（`default` / `inherit` / `opusplan` / `haiku` を設定した場合、`enforceAvailableModels` が ON の場合、組織の制限で除外される場合、アカウントで使えない場合は無視される）④ **Enterprise で claude.ai にログインして `/model` で既定を保存すると、その選択がアカウントにも記録され**（v2.1.280 以上）、組織既定が無ければ `default` がその記録されたモデルに解決されうる（[Model configuration](https://code.claude.com/docs/en/model-config)）。
>
> なお **Fable モデルはどのアカウント種別でも既定モデルにならない**（`/model fable` / `model` 設定 / `best` エイリアスで明示選択した場合のみ使われる）。また以前の公式表にあった **Enterprise PAYG** は「subscription seat 課金ではなく従量課金の Enterprise 組織」を指していた（v2.1.280 で Enterprise の分岐が無くなったため、現行表には出てこない）。

> **表を読む際の 3 つの注意**:
> 1. **Microsoft Foundry だけが Opus 5.5 に上がっていない**（`opus` は Opus 4.6 のまま）。公式は Bedrock / Google Cloud と Foundry を**別行**で扱っており、「Bedrock / Vertex / Foundry」とまとめると誤りになる。
> 2. 公式の呼称は **Google Cloud's Agent Platform**（Vertex ではない）。
> 3. **エイリアスが古いモデルに解決されるプロバイダで最新モデルを使う**には、フル model name を明示するか `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` を設定する。

**履歴（世代の変遷を追うため保全）**:

| 期間 | Anthropic API の `opus` | Claude Platform on AWS | Bedrock / Google Cloud |
|---|---|---|---|
| v2.1.280 〜（現行） | **Opus 5.5** | **Opus 5.5** | **Opus 5.5** |
| v2.1.219 〜 v2.1.279 | Opus 5 | Opus 5 | Opus 5 |
| v2.1.207 〜 v2.1.218 | Opus 4.8 | Opus 4.8 | Opus 4.8 |
| v2.1.154 〜 v2.1.206 | Opus 4.8 | Opus 4.7 | Opus 4.6 |

- `best` エイリアスは「**`fable` の解決先**（Fable を使える場合）、無ければ `opus` と同じモデル」。`fable` エイリアスは **v2.1.257 以降 Fable 5.1** に解決される（それ以前は Fable 5。`ANTHROPIC_DEFAULT_FABLE_MODEL` を設定すればその値）。Anthropic API 直結で user settings に `claude-fable-5` / `claude-fable-5[1m]` を保存していた場合、v2.1.257 以降の初回起動で `fable` / `fable[1m]` エイリアスへ自動で書き換わる（起動時のモデル行に `(auto-updated)` が 1 度出る。project / local / managed の値はそのまま）。**Fable はどのプラン・どのプロバイダでもアカウント種別の既定モデルではない**。なお **Claude apps gateway 経由では `fable` / `best` は Fable 5 に解決される**。**2026-10-11 訂正**: 以前は「v2.1.255 以降 Fable 5.1」と書いていたが、model-config の Version history と whats-new 2026-W36 は v2.1.257 である。
- **Fable 5 の安全分類器 fallback 先もプロバイダ依存**（**v2.1.219 未満**）: Anthropic API / LLM gateway は **Opus 4.8**、Claude Platform on AWS は **Opus 4.7**。Amazon Bedrock / Google Cloud's Agent Platform / Microsoft Foundry では `ANTHROPIC_DEFAULT_FABLE_MODEL` と `ANTHROPIC_DEFAULT_OPUS_MODEL` の両方を設定しないと自動 fallback が働かない。**v2.1.219 以降はプロバイダ依存ではなくカテゴリ別の分岐に変わった**（§8.5「classifier fallback の変更」参照）。
- Bedrock / Google Cloud's Agent Platform / Microsoft Foundry で新しいモデルを使うには full model name か `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` 等で明示指定する。
- 出典: [Model configuration](https://code.claude.com/docs/en/model-config)（**2026-10-11 再確認**）

**プラン同梱とコスト**（2026-06-12 停止・06-30 再開の経緯を含む時系列で管理する）:

| 日付 | 事象 |
|---|---|
| 2026-06-09 | Fable 5 / Mythos 5 GA。当初アナウンスでは Pro / Max / Team / seat-based Enterprise に **06-22 まで** 追加費用なしで含まれる予定 |
| **2026-06-12** | 米国 export controls の発令により、Anthropic が **Fable 5 のグローバル提供を全面停止**（全ユーザー影響） |
| 2026-06-22 | 当初の同梱終了予定日。ただし 06-12 の停止措置が継続中で、同梱終了は事実上凍結 |
| **2026-06-30** | export controls 解除 + Amazon researchers 発見の jailbreak 対策 safety classifier 導入（該当技術を 99% 以上ブロック）で **redeploy 発表**。翌日から新プロモを開始 |
| **2026-07-01 00:00 PT 〜 07-19 23:59:59 PT** | **Fable 5 プロモーショナルアクセス**（復帰記念、**当初 07-07 終了 → 07-12 → 最終的に 07-19 まで 2 回延長**）: Pro / Max / Team / seat-based Enterprise の Premium seat で weekly usage limit の **最大 50%** まで Fable 5 使用可（追加課金なし）。Claude Code は **v2.1.170 以上**必須。API 経由は対象外（常に標準レート課金） |
| **2026-07-19 23:59:59 PT 以降（確定）** | **プロモ終了。以降の扱いはプラン別に分岐する**（当初想定の「全プラン一律で usage credits 必須」ではなくなった）: **Max / Team premium seat は 50% 枠が標準機能として継続（追加費用なし）**、**Pro / Team standard seat は weekly limit の対象外となり usage credits が必要**（対象 seat には one-time credit が付与される） |

- **利用環境への影響**: Max プランであればプロモ終了後も 50% 枠が無償で継続するため、実務上の変化はない。Pro / Team standard seat を併用している場合のみ usage credits の有効化を検討する
- Fable 5 の 50% 上限は「独立割当」ではなく **weekly limit 全体の残りに対する天井**。他モデルで既に消費した分は Fable 5 側の上限にも影響する（詳細は [Claude Fable 5 promotional access](https://support.claude.com/en/articles/15424964-claude-fable-5-promotional-access) 参照）
- 出典: [Redeploying Fable 5 and Mythos 5](https://www.anthropic.com/news/redeploying-fable-5) / [Claude Fable 5 promotional access](https://support.claude.com/en/articles/15424964-claude-fable-5-promotional-access) / [usage credits の管理](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans)（**2026-07-26 確認**）

**Fable 5 を選ぶ判断基準**:

| 状況 | 推奨 |
|------|------|
| 長時間の自律エージェンティックタスク（数時間〜の subagent オーケストレーション、大規模 migration） | **Fable 5**（Mythos-class の中核能力） |
| 大規模 monorepo を 1 セッションで把握させたい（1M context が必須） | **Fable 5** |
| 通常のコーディング・コードレビュー・小規模 PR | **Opus 4.8 で十分**（Fable 5 は約 2 倍コスト） |
| サイバーセキュリティ関連の専門ワークロード | Fable 5 / Opus 5 いずれも Opus 4.8 に fallback されるため、**Opus 4.8 を直接指定**するか、適格者は Mythos 5 |
| 生物 / 化学関連の専門ワークロード | Fable 5 は Opus 5 に fallback される。**Opus 5 自体は fallback されず refusal で終了する**ため、Opus 5 を選ばない。適格者は Mythos 5（§8.5 参照） |
| ZDR（zero data retention）下で運用 | **Fable 5 は非提供**。Opus 4.8 等を使う |

**fast mode 対応（2026-10-11 更新）**: Fable 5 / Fable 5.1 は fast mode 非対応である。現行の [Fast mode](https://code.claude.com/docs/en/fast-mode) ページは対応モデルを **Opus 5.5（$8 / $40 per MTok、v2.1.280 以降の既定）/ Opus 5 / Opus 4.8（$10 / $50）** とし、Sonnet・Haiku・その他のモデルは対象外と明記している。Opus 4.7 の fast mode は 2026-07-24 に削除された。Anthropic API とサブスクリプション（usage credits）専用で、Amazon Bedrock / Google Cloud's Agent Platform / Microsoft Foundry / Claude Platform on AWS では使えない（cloud セッションでは v2.1.271 以上で使える）。fast mode の既定は v2.1.154〜v2.1.218 が Opus 4.8、v2.1.219〜 が Opus 5、v2.1.280〜 が Opus 5.5 である。**2026-10-11 訂正**: 以前は「fast mode の対象は引き続き Opus 4.8」と書いていた。

> **2026-11-01 更新（Opus 5.5 は GA、Opus 4.8 は廃止予定）**: Opus 5.5 の fast mode は 2026-10-15 に research preview を外れた（[API release notes](https://platform.claude.com/docs/en/release-notes/overview)。現行の Fast mode ページも「Opus 5.5 は available、Opus 5 と Opus 4.8 は research preview」と書く）。**Opus 4.8 の fast mode は 2026-10-30 に deprecated、2026-11-30 に削除**され、削除後の fast mode リクエストはエラーになり、標準速度の Opus 4.8 には fallback しない。移行先は Opus 5.5 である（CHANGELOG 2.1.316 / API release notes 2026-10-30。2026-11-01 時点の Claude Code の Fast mode ページにはまだ載っていない）。提供範囲は API と Claude Code で分けて読む: **API** では Opus 5.5 の fast mode が Microsoft Foundry（Azure ホスト、10-15）と Claude Models on Google Cloud（Anthropic managed、10-22）でも使えるようになったが、**Claude Code** の Fast mode ページは今も「Bedrock / Google Cloud's Agent Platform / Microsoft Foundry / Claude Platform on AWS では使えない」と書く。

**auto mode 対応モデル**: 現行の [permission-modes](https://code.claude.com/docs/en/permission-modes) は **Fable モデルを auto mode 対応として明記している**（Anthropic API / Claude Platform on AWS / Bedrock / Google Cloud's Agent Platform / Microsoft Foundry / Claude apps gateway のすべて）。**2026-10-11 更新**: 以前は「本書執筆時点（2026-07-11）で Fable 5 / Mythos 5 を明示列挙していないので、短いセッションで挙動を確認すること」と書いていた。**Sonnet 5 は 2026-06-30 GA と同時に auto mode 対応が明示列挙された**（Anthropic API 標準対応、Bedrock/Vertex/Foundry では **v2.1.207 で opt-in が不要**になり標準有効）。

**新環境変数**:

| 変数 | 役割 |
|------|------|
| `ANTHROPIC_DEFAULT_FABLE_MODEL` | `fable` エイリアスの解決先 model id（未設定なら Fable 5.1）。サードパーティ provider では、自動 fallback の際に Fable モデルとして認識させる ID にもなる |
| `DISABLE_PROMPT_CACHING_FABLE` | Fable モデル（Fable 5.1 / Fable 5）のプロンプトキャッシュを無効化 |

**Fable 5 の安全分類器を切り分ける**:

セッション開始直後から想定外に Opus 4.8 で応答していると感じた場合、CLAUDE.md や git status のみで安全分類器がフラグしている可能性がある。`claude --safe-mode` でカスタマイズを無効化して起動し、fallback の挙動を切り分けられる。

**Fable 5 のプロンプト / ハーネス調整（公式プロンプトガイド準拠）**:

Fable 5 は Opus 4.8 から挙動が変わっており、旧モデル向けのプロンプト・skill・ハーネスはそのままだと過剰指示になりやすい。移行時は以下を見直す。

- **effort は `high` 既定で、`low` / `medium` も実用的**: Fable 5 の低 effort は旧モデルの `xhigh` を上回ることがある。タスクが完了するのに時間がかかりすぎる時や、対話的に回したい時は effort を下げる。
- **長ターン化が最大の変化**: 1 リクエストが数分〜、自律実行は数時間に及ぶ。**クライアント timeout / streaming / 進捗表示の調整と、ハーネスの「非同期チェック化」（ブロックせず scheduled job 等で確認）を移行前に**行う。
- **指示追従が強化**: 各挙動を列挙せず短い指示で制御できる。冗長性・不要な refactor / tidy・checkpoint 挙動は 1〜2 文の指示で足りる（例: 「成果を先頭に。簡潔さより読みやすさ」「破壊的・不可逆・スコープ変更・ユーザーにしか出せない入力の時だけ止まれ」）。
- **進捗の幻覚対策**: 「報告前に各主張をこのセッションの tool result と突合せよ。検証できた作業だけ報告し、未検証は明示せよ」を入れると、長時間自律実行での fabricated status がほぼ消える。
- **境界の明示**: 「問題の説明・質問・思考中の発話には assessment を返して止まる。修正は依頼があるまで適用しない」を明示すると、頼んでいない変更（勝手なメール下書き・防御的 git ブランチ作成等）を抑制できる。
- **並列 subagent を積極ディスパッチ**: Fable 5 は subagent 起動が得意。orchestrator ↔ subagent は **非同期通信を推奨**（各 subagent の完了をブロックして待たない）。long-lived subagent は cache 活用で時間・コストを節約。
- **メモリシステムの構築**: 「1 ファイル 1 lesson、先頭に 1 行サマリ」の Markdown ノートを与えると、過去の学びを参照して品質が上がる。
- **`reasoning_extraction` の落とし穴**: 「内部推論を応答に再現／転記／説明せよ」系の指示は Fable 5 で **`reasoning_extraction` カテゴリの refusal を誘発する**（Opus 5 / Opus 5.5 でも同様。2026-11-01 追記: Sonnet 5.5 にもこのカテゴリがあり、公式 Sonnet 5.5 ページは「reasoning extraction を防ぐ分類器を持って出る最初の Sonnet」とする。Haiku 5.5 の prompting guide が挙げるカテゴリには無い）。このカテゴリには推奨 fallback モデルが無く、server-side fallback（`fallbacks: "default"`）もリトライしないため、**プロンプトを直すしかない**。2026-09-24 以降は出力前の refusal でも課金される。show-your-thinking 系の skill / system prompt は移行時に監査する。推論可視化が必要なら adaptive thinking の構造化 `thinking` ブロックを `display: "summarized"` で読む。**2026-10-11 訂正**: 以前は「refusal を誘発し Opus 4.8 への fallback が増える」と書いていたが、現行の [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) はこのカテゴリを fallback 先なしとしている。
- **send-to-user tool パターン**: 長時間非同期エージェントで、ユーザーに verbatim で届けたい内容（成果物・進捗の具体数値・途中質問への直接回答）は client-side tool で渡す（tool input は要約されない仕様を利用）。
- **検証は fresh-context の verifier に任せる**（2026-10-11 追記。以下 4 項目も同じ）: 長時間タスクでは自己批評より、別の fresh-context verifier subagent の方が成績が良い。「[X] の間隔で、仕様に照らして subagent で検証する方法を確立して実行せよ」型の指示を入れる。
- **まれな early stopping への対処**: 長いセッションの深部で、「次に X を実行します」とだけ書いてツールを呼ばずにターンを終えたり、十分な材料があるのに許可を求めて止まったりすることがある。「continue」で足りるが、自律パイプラインでは「ユーザーはリアルタイムで見ておらず途中の質問に答えられない。元の依頼から導かれる可逆な操作は確認せず進めよ」型の system reminder を足す。
- **残りコンテキスト量を見せない**: ハーネスが残トークンのカウントダウンを見せると、新セッションの提案・引き継ぎの申し出・作業の切り詰めを誘発しやすい。見せる必要があるなら「コンテキストは十分に残っている」と明示する。
- **依頼の理由を添える**: 何のために誰が使うのかを渡すと、関連情報と結び付けやすくなる。
- **最終報告は読み手向けに書かせる**: 作業中の省略記法（矢印の連鎖・自作ラベル）を最終サマリに持ち込ませず、結果を先頭に完全な文で書かせる。
- 出典: [Prompting Claude Fable 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5)（2026-06-18 確認、2026-10-11 再確認）。後継の Fable 5.1 は専用の [Prompting Claude Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) がある

**Fable 5 プロンプトの実務フレーム — Finding Your Unknowns (2026-07-06 公式ブログ)**:

Anthropic は 2026-07-06 に [A field guide to Claude Fable 5: Finding your unknowns](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns) を公開し、Fable 5 で unknowns (不明点) を扱う 4 象限フレームと実務ワークフローを示した。Fable 5 は「unknowns の clarify 能力がボトルネックになる初のモデル」と位置づけられている。

- **4 象限**:
  - **Known knowns**: 既知の既知 (仕様通り実装)
  - **Known unknowns**: 既知の不明 (質問して埋める)
  - **Unknown knowns**: 気づいていない既知 (blind spot として認識させる)
  - **Unknown unknowns**: 気づいていない不明 (探索的に炙り出す)
- **Pre-implementation フェーズ**:
  - **Blind Spot Pass**: 仕様に対する見落としを Fable 5 に列挙させる
  - **Brainstorms**: 実装案の複数バリエーションを出させる
  - **Interviews (one question at a time)**: 一度に 1 問ずつ質問させる (`AskUserQuestion` を使わず対話ベースで進める)
  - **References**: source code を優先的に読ませる (公式 docs より実コードから真実を得る)
  - **Implementation Plans**: 実装前に詳細なプランを書かせる
- **Implementation 中**:
  - **Implementation Notes**: 一時的な md ファイルに deviation (計画からの逸脱) を記録させる。長時間タスクの途中経過をユーザーが追える
- **Post-implementation**:
  - **Pitches**: 変更内容を売り込み形式でまとめる
  - **Explainers**: 変更内容を初見の人向けに説明する
  - **Quizzes**: HTML レポート + comprehension quiz (理解度チェック) を生成させる

出典: [A field guide to Claude Fable 5: Finding your unknowns](https://claude.com/blog/a-field-guide-to-claude-fable-finding-your-unknowns) (2026-07-06)

**Fable 5 classifier fallback の課金ルール (2026-07-11 公式 cookbook 化)**:

Fable 5 の安全分類器がタスクをフラグして別モデルに fallback する挙動については、公式 cookbook [Classifier fallback and billing for Claude Fable 5](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide) が詳細を明文化した。ハーネス側の実装コスト設計に必要な情報が揃った。**課金ルール自体は fallback 先のモデルが変わっても同じ**である（v2.1.219 で fallback 先がカテゴリ別に分岐したが、下記の課金ロジックは維持される。§8.5 参照）。

- **Classifier ブロック時 (`stop_reason: "refusal"`)**: **input tokens は課金されない** (無償)
- **fallback 先での input tokens 課金**: **cache-read 相当の 10% レート**で課金 (通常の cache-write $1.25-2x ではない。fallback のコスト負担が大幅軽減)。cookbook 執筆時点の記述は「Fable 5 → Opus 4.8」だが、**v2.1.219 以降は biology フラグ時の fallback 先が Opus 5 になる**（課金レートの扱いは同じ）
- **`server-side-fallback-2026-06-01` beta header**: SDK 側の fallback 実装コストが激減 (Anthropic 側で自動 fallback + 課金調整)
- **`fallback-credit-2026-06-01` beta header**: client-side fallback を実装する場合でも、上記課金ルールが適用される (自前で refusal 検知 → Opus 4.8 リトライしても割高にならない)

出典: [Classifier fallback and billing for Claude Fable 5](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide) (2026-07-11 確認)

> **2026-10-11 更新（refusal の課金再開）**: 上の「Classifier ブロック時は input tokens を課金しない」は **2026-09-23 までの課金ルール**である。2026-09-24 以降、出力前に返った refusal でも `stop_details.category` が **`bio` / `frontier_llm` / `reasoning_extraction`** のものは、走ったモデルの通常レートで課金される（`cyber` / `general_harms` / `null` は引き続き非課金。途中まで出力した後の refusal は従来どおり出力済みの分まで課金）。fallback を使う場合、課金対象の refusal は fallback リクエストとは別に課金され、fallback 先の prompt cache 書き込み差額は fallback credit が補填する（retry は最初から新モデルで会話していたかのように課金される）。beta header は現行 `server-side-fallback-2026-07-01` / `fallback-credit-2026-07-01`（`fallback-credit-2026-06-01` も引き続き受理）。Haiku 5.5 には server-side fallback も fallback credit も無い。**2026-11-01 追記**: server-side fallback は Claude API と Claude Models on Google Cloud（Anthropic managed）で beta である。Amazon Bedrock と Google Cloud（Google managed）では `server-side-fallback-*` header が 400 になり、`fallback-credit-*` だけが使える。credit token は refusal から 5 分で失効し、Message Batches の refusal は credit token を発行しない（[Fallback credit](https://platform.claude.com/docs/en/build-with-claude/fallback-credit)）。出典: [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) / [Fallback credit](https://platform.claude.com/docs/en/build-with-claude/fallback-credit) / [API release notes](https://platform.claude.com/docs/en/release-notes/overview)（2026-09-24 の項）

> **biology 分類器の改善で fallback の発生頻度が下がった（2026-08-07）**: Anthropic は Fable 5 の biology 安全分類器の **false positive を約 85% 削減**したと発表した。製品サーフェス横断で **fallback が 7〜67% 減少**する見込みである。**上記の課金ルールと fallback の仕組み自体は変わらず**、発火する頻度だけが下がる。dual-use の professional biology / 創薬系は引き続きブロックされる。出典: [Improving Fable 5's biology safeguards](https://www.anthropic.com/news/improving-fable-5-s-biology-safeguards)

### Claude Sonnet 5 への更新（2026-06-30 リリース）

> 出典: [Introducing Claude Sonnet 5](https://www.anthropic.com/news/claude-sonnet-5) / [Models overview](https://platform.claude.com/docs/en/models/overview) / [Model configuration](https://code.claude.com/docs/en/model-config)

2026-06-30 に **Claude Sonnet 5**（model id `claude-sonnet-5`、要 ClaudeCode **v2.1.197 以上**）がリリースされ、Sonnet 4.6 の後継として Anthropic API の `sonnet` エイリアスに割り当てられた。Anthropic は Sonnet 5 を「最も agentic な Sonnet」と位置づけ、reasoning / tool use / coding / knowledge work で Sonnet 4.6 から大幅な向上を実現している。本節は Sonnet 4.6 の記述を **履歴として残したまま**、Sonnet 5 の差分を追記する。

**Sonnet 4.6 → Sonnet 5 の主な差分**:

| 観点 | Sonnet 4.6 | Sonnet 5 | 補足 |
|---|---|---|---|
| デフォルト effort | `high` | **`high`** | ただし Sonnet 5 は **Claude API と Claude Code のみ**（Opus 4.8 のような全 surface ではない）。claude.ai は既定 effort が別途設定される |
| effort レベル | `low/medium/high/max`（`xhigh` は `high` にフォールバック） | **`low/medium/high/xhigh/max`**（Fable 5 / Opus 4.8 と同じ 5 段） | `xhigh` を素で使えるようになった |
| Extended thinking | Yes | **No** | 固定 budget 非対応。adaptive-only モデルとして再設計 |
| Adaptive thinking | Yes | **Yes（既定 ON）** | 固定 budget モードと `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` は Sonnet 5 に不適用。thinking 自体は `MAX_THINKING_TOKENS=0` / `alwaysThinkingEnabled: false` / セッショントグルで OFF にできる（**2026-10-11 訂正**: 以前は「Fable 5 と同じく thinking を OFF にできない」と書いていたが、現行 model-config で OFF にできないのは Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 系だけで、API の thinking 表も Sonnet 5 の `disabled` を「Thinking off」とする） |
| Context window | 1M（usage credits 要） | **1M 常時**（Anthropic API、`[1m]` suffix / usage credits 不要、auto-compact 閾値 ~967K は `CLAUDE_CODE_AUTO_COMPACT_WINDOW` で調整可） | Sonnet 5 のフラッグシップ機能 |
| Max output（Messages API） | 128K | 128K | Batch API では `output-300k-2026-03-24` header で 300K |
| 料金（per MTok） | $3 / $15 | **$2 / $10（2026-08-10 に恒久価格化。9/1 の値上げは中止）** | Sonnet 4.6 より**恒久的に** 33% 安い |
| 必須 ClaudeCode | v2.1.83 以上（auto mode 前提） | **v2.1.197 以上** | 旧版は model picker に Sonnet 5 を出さない |
| auto mode | 対応 | **対応**（明示列挙） | Bedrock/Vertex/Foundry では **v2.1.207 で opt-in 不要**（旧: `CLAUDE_CODE_ENABLE_AUTO_MODE=1` 必須） |
| `sonnet` エイリアスの解決先 | 該当（Anthropic API） | **Sonnet 5**（Anthropic API） / Sonnet 4.6（Claude Platform on AWS） / Sonnet 4.5（Bedrock/Vertex/Foundry） | プロバイダ別解決表を参照 |
| fast mode | 未対応 | **非対応**（2026-10-11 時点の Fast mode ページは Sonnet を対象外と明記。GA 当時は言及なし） | fast mode の対象は Opus 5.5 / Opus 5 / Opus 4.8（2026-10-11 時点。GA 当時は Opus 4.8。Opus 4.8 の fast mode は 2026-11-30 に削除予定で、Opus 5.5 は 2026-10-15 に GA。本章 Fable 5 節の 2026-11-01 更新を参照） |

**default エイリアスの tier 別変更**:

Sonnet 5 GA と同時に **Pro / Team Standard / Enterprise seat の default が Sonnet 5 に変更**された（Max / Team Premium / Enterprise PAYG / Anthropic API は当時 Opus 4.8 のまま。**v2.1.219 以降はこれらが Opus 5 に更新**されている）。

> ⚠️ **2026-09-03 更新: Enterprise seat の default は Opus 5 になった**（v2.1.251「Changed the default model for seat-based Enterprise subscriptions to Opus 5, matching other premium plans」）。当時（2026-09-03）の公式記述は「**Max, Team Premium, Enterprise, and Anthropic API: defaults to Opus 5**」/「**Pro and Team Standard: defaults to Sonnet 5**」であり、**Enterprise seat = Sonnet 5 という上記の記述はその時点で当てはまらなくなった**（履歴として残す）。v2.1.280 未満では、他プランと共用しているアカウントで default の差分が出る点に注意が要った。**2026-10-11 更新**: v2.1.280 で Pro / Team Standard を含む全プランの `default` が Opus 5.5 になり、Sonnet 5 を既定とするプランは無くなった（Microsoft Foundry は Sonnet 4.5）。

**Sonnet 5 を選ぶ判断基準**:

| 状況 | 推奨 |
|---|---|
| 通常のコーディング / コードレビュー / 小規模 PR | **Sonnet 5**（$2 / $10 が恒久価格になったため、コスト面の優位が確定した） |
| 高速レスポンスが必要なドラフト・スニペット拡張 | Sonnet 5（Fast latency + adaptive thinking の組み合わせで軽快） |
| 1M context を通常価格で使いたい | **Sonnet 5**（Anthropic API は常時 1M、追加課金不要） |
| 複雑 agentic / long-running タスク | Opus 4.8 or Fable 5（Sonnet 5 は Adaptive のみで固定 budget 思考が組めない） |
| 固定 budget の extended thinking（`budget_tokens`）を使いたい | Haiku 4.5 / Opus 4.5 / Sonnet 4.5（Opus 4.6 / Sonnet 4.6 では deprecated、Opus 4.7 以降と Sonnet 5 以降は 400 エラー） |

> **2026-10-11 訂正**: 上表の最終行は以前「Extended thinking を活用したデバッグ → Opus 4.7（`xhigh` + extended thinking）または Haiku 4.5」と書いていたが、Opus 4.7 は `budget_tokens` を受け付けない（[Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) の対応表）。第 8 章「adaptive thinking と `ultrathink` キーワード」の「Opus 4.7 以降では固定 budget の Extended Thinking はサポートされない」と矛盾していたため直した。

**Sonnet 5 のプロンプト調整（既存 docs との差分）**:

- 旧世代 Sonnet 用のプロンプトはそのまま動く。Adaptive thinking が既定 ON になった影響で、簡単なタスクでも一定の思考トークンが出る点だけ意識する（コストへの影響は Introductory 価格中は限定的。2026-11-01 注記: 現行の [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) では $2 / $10 は標準価格になり、2026-09-01 の $3 / $15 への値上げは行われない）。
- 固定 budget の extended thinking（`budget_tokens`）を前提にした skill / setting は Sonnet 5 では機能しない（API は 400）。同機能が必要なワークフローは Haiku 4.5 など `budget_tokens` を受け付けるモデルに切り替える（**2026-10-11 訂正**: 以前は切替先に Opus 4.7 を挙げていたが、Opus 4.7 も 400 になる）。
- Sonnet 5 専用の [Prompting Claude Sonnet 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5)（effort・adaptive thinking の既定・tool use）が platform docs に載った（2026-10-11 確認。2026-07-02 時点では確認できていなかった）。

### Claude Opus 5 への更新（2026-07-24 リリース）

**`claude-opus-5` が GA し、`opus` / `default` エイリアスの解決先になった**（要 **ClaudeCode v2.1.219 以上**。v2.1.280 で解決先は Opus 5.5 に交代し、Opus 5 は platform docs 上 Legacy 扱いになった）。本節は**置き換えではなく追記**であり、上記の Opus 4.7 / 4.8 / Fable 5 / Sonnet 5 の記述は履歴として保全する。

**基本スペック**（公式: [モデル概要（日本語版）](https://platform.claude.com/docs/ja/models/overview)）:

| 項目 | 内容 |
|---|---|
| モデル ID | `claude-opus-5`（Bedrock `anthropic.claude-opus-5` / Google Cloud `claude-opus-5`） |
| 料金 | **$5 / $25 per MTok（Opus 4.8 と同額）**。fast mode は $10 / $50（Claude API のみ） |
| Context | **1M が既定かつ最大**（小さい variant なし）。max output 128k |
| Reliable knowledge cutoff | **May 2026**（Opus 4.8 は Jan 2026） |
| effort | 既定 **`high`**、`low`〜`max` の 5 段。v2.1.251 以降はモデルごとの保存値が優先され、旧モデルで保存した値は引き継がない（user settings 直下の旧形式 `effortLevel` は Opus 5 にも効く。§8「effort 設定の選び方」） |
| thinking | **既定 ON**（破壊的変更）。API では `high` 以下なら `thinking: disabled` が通り、`xhigh` / `max` との組み合わせは 400 エラー。ClaudeCode は thinking を OFF にした時、Opus 5 には effort を `high` に下げて送る |

> **2026-10-11 訂正**: 上表の effort 行は以前「model-default hold なし（旧設定を引き継ぐ）」と書いていた。これは同じ文書の §8「effort 設定の選び方」にある 2026-09-03 訂正（per-model 保存により旧モデルの値は引き継がれない）と矛盾する取り残しだった。thinking 行は API の制約と ClaudeCode の送り方を分けて書き直した（[Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) / [Model configuration - Extended thinking](https://code.claude.com/docs/en/model-config)）。

**能力変化（Opus 4.8 比、公式表現）**:

- **agentic coding / long-horizon が最大の伸び**。stub や placeholder を残さず multi-file feature や大規模 refactor を完遂する。公式は「**完全なタスク仕様を初手で渡して放置するのが最良**」と明記
- **test-time compute scaling の効率が歴代 Opus で最良**（effort を性能に変換する効率が高い）。`max` が最上段
- **`low` / `medium` の効率が良い**。少ないトークン・低レイテンシで高品質を出す
- **code review / bug-finding が強化**。1 パスあたりの実バグ検出率が高く false positive が少ない。**低 effort でも精度が落ちにくい**
- **multi-agent coordination** が機能する（writer-verifier パターンでエージェント同士の上書き事故が少ない）
- vision（chart / diagram 理解・UI 再現）と 1M 全域の instruction following が安定
- ベンチマーク: Frontier-Bench v0.1 で Opus 4.8 の 2 倍超、ARC-AGI 3 で次点の 3 倍、OSWorld 2.0 で Fable 5 を 1/3 のコストで上回る、CursorBench 3.2 で Fable 5 と 0.5% 差。**ただし cybersecurity exploitation では Mythos 5 に劣る**

#### classifier fallback の変更（カテゴリ別分岐へ）

**v2.1.219 で安全分類器の fallback 先が「一律 provider 既定 Opus」から「フラグのカテゴリ別」に変わった**。本節が fallback マトリクスの参照元であり、§8.3（Fable 5 節）の記述もこの表に従う。

| 元のモデル | フラグのカテゴリ | fallback 先 |
|---|---|---|
| **Fable 5.1 / Fable 5** | biology | **Opus 5** で再実行 |
| **Fable 5.1 / Fable 5** | cybersecurity | **Opus 4.8** で再実行 |
| **Opus 5.5** | biology | **Opus 5** で再実行 |
| **Opus 5.5** | cybersecurity | **Opus 4.8** で再実行 |
| **Sonnet 5.5** | cybersecurity | **Sonnet 5** で再実行 |
| **Sonnet 5.5** | biology | **fallback なし。refusal で確定終了** |
| **Opus 5** | cybersecurity | **Opus 4.8** で再実行 |
| **Opus 5** | biology | **fallback なし。refusal で確定終了** |

> 2026-10-11 に Fable 5.1 / Opus 5.5 / Sonnet 5.5 の行を追加した（[Model configuration](https://code.claude.com/docs/en/model-config) の現行記述）。
>
> **上表は ClaudeCode の client 側の切替である（2026-11-01 注記）**。API の server-side fallback（`fallbacks: "default"`）について、[Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) と Sonnet 5.5 の migration guide は「Sonnet 5.5 の `cyber` と `frontier_llm` の decline を Sonnet 5 で retry し、`bio` / `reasoning_extraction` / `general_harms` は retry しない」と書く。[Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) 本体にはカテゴリ別の retry 先の記述が無く、`frontier_llm` の retry はこのページでは確認できない。ClaudeCode の上表に `frontier_llm` の行が無いことも合わせ、ClaudeCode での `frontier_llm` の扱いは未確認とする。

- **v2.1.219 未満**は「フラグされた Fable 5 リクエストを一律で provider 既定の Opus に再実行」する挙動で、**Opus 5 は fallback 先ではなかった**。
- **fallback 後も effort は引き継がれる**: フラグされたリクエストの effort のまま fallback 先で続く（例: Opus 5.5 の既定 `medium` から Opus 4.8 に移っても `medium`。Opus 4.8 の既定は `high`）。自分で effort を選ぶ・`/model` でモデルを選ぶ・後でセッションを再開すると、引き継ぎは終わる。
- **切替前に確認させられる**: `/config` の **Switch models when a message is flagged** を **Ask each time** にするか、設定で `switchModelsOnFlag: false` にすると、切り替える前に「fallback 先に切り替える / プロンプトを直して再試行する」の 2 択が出る。非対話モードと SDK では refusal でターンが終わり、subagent では確認なしで切り替わる。fallback 先が `availableModels` で塞がれている場合は fallback せず refusal になる（model-config の記述。CHANGELOG 2.1.314 との食い違いは次項④）。
- **2026-11-01 更新（切替の範囲と止め方）**: ① `switchModelsOnFlag` を設定していなければ、対話セッションで初めて切替が起きる時に「以後は自動で切り替えるか」を聞き、答えを user settings のこのキーに保存する ② v2.1.312 以降、ClaudeCode が認識できないモデル名（カスタム deployment 名など）も自動切替の対象になり、**`CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1`** で自動切替そのものを止められる ③ `ultrathink` や skill の `effort` で上げたターンが fallback した場合、そのレベルはそのターンだけに効き、以後は fallback 先モデルで解決順どおりのレベルになる ④ **`availableModels` で塞がれた場合の扱いは公式間で食い違う**: model-config は今も「fallback 先が `availableModels` で塞がれていれば fallback は起こらず、refusal は通常のエラーとして出る」と書く。一方 CHANGELOG 2.1.314 は「`ANTHROPIC_DEFAULT_OPUS_MODEL` / `availableModels` / `deniedModels` によって古い Opus しか残らない、または何も残らない場合も、refusal で終わらず別のモデルで retry する」と書く。retry 先がどのモデルになるかを docs は書いていないため、本書は両方を併記し、docs が更新されるまで断定しない。
- ⚠️ **実務上の注意**: Opus 5 と Sonnet 5.5 は biology の fallback 先を持たないため、**生物・化学系のワークロードでは最初のフラグから fallback による救済がなく作業が停止する**。Fable 5.1 / Fable 5 / Opus 5.5 でも、最初の biology フラグでセッションが Opus 5 に移り、以後の biology フラグは refusal になる。該当領域では最初から Opus 4.8（または適格者は Mythos 5）を明示指定する。
- 課金ルールは §8.3 の課金ルールと、その直後の 2026-10-11 更新注記（**2026-09-24 以降は `bio` の refusal も課金対象**）を参照する。以前ここに書いていた「refusal 時の input 非課金 / fallback 先の cache-read 10% レートは fallback 先が変わっても同じ」は 2026-09-23 までの説明である。
- 出典: [Model configuration](https://code.claude.com/docs/en/model-config) / [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) / CHANGELOG v2.1.219

#### プロンプト作法の変更（旧世代の指示を「削る」）

Opus 5 で最も重要な変化は、**旧世代向けに書いたプロンプトの一部が有害になる**点である。公式 [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) が明示的に「削除せよ」と指示している項目を挙げる。

| 削除すべき指示 | 理由 |
|---|---|
| 「最後に verification step を入れる」「subagent で verify させる」 | **Opus 5 は指示なしで自己検証する**ため over-verification になる。公式は「**legacy harness scaffolding が追加する別 verification step**」も名指しで対象にしている |
| 「double-check your answer」「re-verify before responding」 | 同上。思考の積み増しにしかならない |

一方、**新しく追加すべき指示**もある。

| 追加すべき指示 | 理由 |
|---|---|
| **委任の抑制** | Opus 5 は subagent 委任が過剰になりがち。公式推奨文言は「大規模かつ真に独立・並列化可能な作業のみ委任。数回の tool call で終わる作業は委任しない。**自分の作業の verify / double-check に subagent を使わない**。1 体で足りるなら 1 体」。決定論的な spawn 上限（公式の [サブエージェント（日本語版）](https://code.claude.com/docs/ja/sub-agents)にある上限）と併用する。2026-11-01 追記: 公式は「ClaudeCode は `claude_code` system prompt preset を使う時、Opus 5 向けの委任指示を自分で付ける。system prompt を独自にするか省く場合だけ自分で足す」とする |
| **応答の長さ指定** | 既定の応答が長くなった。**effort を下げても可視応答は短くならない**ため、長さは明示プロンプトで制御する |
| **成果物の冗長性抑制** | ディスクに書くドキュメント・コードも長くなる。「filler / redundant summary / boilerplate で埋めない」旨を指示する |
| **narration の cadence 指定** | agentic セッション中の進捗報告が増える。報告頻度を明示指定して調整する |
| **スコープの固定** | 勝手にスコープを広げる傾向がある。狭いタスクには「Deliver what was asked, at the scope intended.」型の制約を置く |

> **thinking を切る場合の既知アーティファクト**: thinking 無効時、tool call が構造化された `tool_use` ではなくテキストとして漏れる / `<thinking>` 等の内部 XML タグが可視出力に混入する事象が公式に報告されている。**回避策は thinking を有効に保ったまま effort を下げること**で、公式は「thinking ON + `low` effort は thinking OFF と同コストでより高性能」と明言している。

#### ClaudeCode 側の逆方向の変化（併せて読む）

上記は「**Claude への verify 指示を削る**」話だが、ClaudeCode 本体は逆に「**検証は自分で組まないと走らない**」方向に変わった。

- **v2.1.215**: Claude は `/verify` と `/code-review` を**自発起動しなくなった**（2026-10-11 更新: 現行の [Code review in the terminal - Let Claude start the review](https://code.claude.com/docs/en/code-review-local#let-claude-start-the-review) では `/code-review` は Claude が自ら起動できる。明示起動だけなのは `/verify` と `/deep-research`。リンク先は 2026-11-01 に張り替えた）
- **v2.1.218**: `/deep-research` も**手動起動のみ**。`/code-review` は background subagent として実行

したがって整理は次の 2 軸になる。

| 層 | 方針 |
|---|---|
| **プロンプト（モデルへの指示）** | verify の念押しを**削る**（over-verification 回避） |
| **ハーネス（構造）** | 検証ステップを**明示的にチェーン / 埋め込みで組む**（自動では走らない） |

verification loop の 4 配置モデル（Standalone / Embedded / Chained / PR-wide）は [harness.md](harness.md) §4.8 を参照。

#### auto mode との関係

auto mode 対応モデルは公式に「Opus 4.6 **or later** / Sonnet 4.6 **or later**」という**開区間表現**で定義されているため、**Opus 5 も含まれる**（2026-08-12 更新。以前ここに残っていた「Opus 5 は未確認」という記述は、同文書の別箇所で既に解消済みの取り残しだったため削除した）。なお auto mode の**分類器モデルは v2.1.210 以降 Sonnet 5 が既定**である（公式の [権限モード（日本語版）](https://code.claude.com/docs/ja/permission-modes#default-classifier-model) 参照）。

#### モデル世代で挙動が割れるツール（2026-08-16 追記）

同じ ClaudeCode でも、**動かしているモデルの世代によって使えるツール・ツールの制約が変わる**。設定を疑う前にモデル世代を疑うべきケースがあるため、押さえておく。

| 変更 | 新しい世代 | 従来の世代 | 版 |
|---|---|---|---|
| **`Write` の Read 前提** | **未 Read のファイルも上書きできる**（`Edit` と同じルール） | Write する前に Read が必須 | v2.1.228 |
| **Task / Todo ツール** | **既定で提供されない**（`TodoWrite` / `TaskCreate` / `TaskGet` / `TaskUpdate` / `TaskList`）。v2.1.268 以降は「既定で提供するモデル」を列挙する方式に反転し、提供されるのは Claude 3.x / Opus 4〜4.7 / Sonnet 4〜4.6 / Haiku 4.5 だけになった。それ以外（Opus 4.8 / Sonnet 5 / Fable 5 / Opus 5 / 5.5 世代、gateway 経由の未知の model ID を含む）は除外される。復帰は **`CLAUDE_CODE_ENABLE_TODO_TOOLS=1`**（起動前に export） / `--allowedTools TaskCreate` / `--tools` / Agent SDK の `allowedTools` / `tools`。background セッションと cloud セッションではモデルを問わず提供される | 従来どおり提供（Opus 4.7 等） | v2.1.233（列挙方式は v2.1.268） |
| **`EndConversation` ツール** | Opus 4.8 / Sonnet 5 / Fable 5 とその後継で、**対話ターミナルセッションに限り**提供される（`-p` / Agent SDK / VS Code 拡張のパネル / GitHub Actions / cloud セッション / `--bare`、Bedrock 等の provider では無し）。持続的な悪用入力に対する最終手段か、ユーザーが実演を求めて終了を確認した時だけ使われ、終了したセッションはロックされる。deny ルールや `--disallowedTools` では外せない。subagent には渡らない | 提供されない | v2.1.214（2026-11-01 訂正: 以前は v2.1.213 と書いていたが、CHANGELOG の追加の項は 2.1.214） |
| **`Glob` / `Grep` ツール**（2026-11-01 追記。モデル世代ではなく OS で割れる） | macOS / Linux / WSL では**既定のツールから外れ**、Claude は Bash の `find` / `grep`（埋め込みの `bfs` / `ugrep`）で検索する。この検索は hooks と permission ルールには `Bash` 呼び出しとして届く。起動時の `--tools` / `--allowedTools`（SDK の同等オプション）に名前を入れるか、`Bash` を持たず `Glob` / `Grep` を `tools` に挙げた subagent では戻る（settings の allow ルールでは戻らない） | Windows では既定で提供 | 版の記載なし（[Tools reference](https://code.claude.com/docs/en/tools-reference)） |

Task / Todo ツールの仕様は、公式の [ツールリファレンス（日本語版）](https://code.claude.com/docs/ja/tools-reference) を参照する。

> **2026-10-11 更新**: Task / Todo の行は以前「対象は Opus 4.8 / Sonnet 5 / Fable 5 / Mythos 5 とその後継」と除外側を列挙していたが、v2.1.268 で提供側を列挙する方式に変わった。`EndConversation` の行はこの表から欠けていたため追加した。

出典: [Tools reference](https://code.claude.com/docs/en/tools-reference) / CHANGELOG v2.1.214 / v2.1.228 / v2.1.233（2026-11-01 訂正: 以前は v2.1.213 と書いていた）

### Claude Opus 5.5 / Sonnet 5.5 / Haiku 5.5 への更新（2026-09-22〜10-07 リリース）

> 出典: [What's new in Claude Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/whats-new-opus-5-5) / [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) / [Models overview](https://platform.claude.com/docs/en/models/overview) / [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) / [Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking) / [Model configuration](https://code.claude.com/docs/en/model-config) / [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) / [API release notes](https://platform.claude.com/docs/en/release-notes/overview)（2026-10-11 確認）

**Opus 5.5（2026-09-22）・Sonnet 5.5（09-28）・Haiku 5.5（10-07）がリリースされ、Anthropic API ではそれぞれ `opus` / `sonnet` / `haiku` の解決先になった**（`default` も Microsoft Foundry 以外は Opus 5.5。解決表は本章 Fable 5 節の「model alias のプロバイダ別解決」）。本節は**置き換えではなく追記**であり、上記の Opus 4.7〜Opus 5 の記述は履歴として保全する。

**基本スペック**（公式: [モデル概要（日本語版）](https://platform.claude.com/docs/ja/models/overview)）:

| 項目 | Opus 5.5 | Sonnet 5.5 | Haiku 5.5 |
|---|---|---|---|
| モデル ID | `claude-opus-5-5` | `claude-sonnet-5-5` | `claude-haiku-5-5` |
| 必須 ClaudeCode | v2.1.280 以上 | v2.1.284 以上 | v2.1.293 以上 |
| 料金（per MTok、入力 / 出力） | **$4 / $20**（Opus 5 の $5 / $25 より安い） | $2 / $10 | プロンプト 100K 以下 $0.10 / $0.50、100K 超 $0.50 / $2.50 |
| cache read | 入力単価の 0.05x | 入力単価の 0.05x | 入力単価の 0.1x |
| Context / max output | 1M / 128K | 1M / 128K | 1M / 128K |
| Reliable knowledge cutoff | Jun 2026 | Jun 2026 | Jun 2026 |
| ClaudeCode の既定 effort | **`medium`** | **`medium`**（API の既定は `high`） | **`medium`** |
| ClaudeCode での thinking | 止められない | 止められない | 止められない |

**effort の起点が `medium` に下がった**:

- ClaudeCode の既定 effort は 3 モデルとも `medium` である。公式は「**Opus 5.5 の `medium` は coding と knowledge work の評価で Opus 5 の `high` と同等以上**」とし、**Opus 5 から移る時は Opus 5 で使っていたレベルを持ち越さず `medium` から始める**よう明記している。いくつかの coding 評価では `low` もそれに近い。
- 同じレベルでも Opus 5.5 は Opus 5 より 1 ターンあたりの thinking が多い（特に `xhigh` / `max`）。`xhigh` / `max` は自分の eval で品質向上を測れた作業に限り、thinking を減らしたい時はプロンプトの指示より先に effort を下げる。
- **user settings 直下の `effortLevel` は Opus 5.5 以降のモデルに効かない**。これは per-model 保存（`modelSettings`）より前に `/effort` が書いていた旧形式で、Opus 5 / Fable 5.1 以前のモデルには従来どおり効く。project / local / managed settings と `--settings` の top-level `effortLevel` は全モデルに効く。
- Sonnet 5.5 だけは API と ClaudeCode で既定が分かれる（platform の Effort ページは API の既定を `high`、model-config は ClaudeCode の既定を `medium` とする。本書は ClaudeCode 独自の既定として両方を併記する）。Sonnet 5.5 のレベルは Sonnet 5 から再較正されており、同じ名前でも thinking 量は同じではない。
- Haiku 4.5 は effort 非対応だったが、Haiku 5.5 は `low`〜`max` の 5 段に対応する。

**thinking は ClaudeCode と API で扱いが分かれる**:

- **ClaudeCode**: Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 系では thinking を止められない。`Option+T` のセッショントグルと `/config` の行は `Thinking can't be turned off` を表示し、保存済みの `alwaysThinkingEnabled: false` や `MAX_THINKING_TOKENS=0` は効かない（それを受け付けるモデルに切り替えると再び効く）。
- **API**: Opus 5.5 は `thinking: disabled` も `enabled` + `budget_tokens` も 400 エラーになる。Sonnet 5.5 は `disabled` が 400 だが、`between_tools` で up-front thinking を `high` 以下なら止められる。Haiku 5.5 は `high` 以下なら `disabled` が通る（`xhigh` / `max` は 400）。

**ClaudeCode の運用で効く変化**:

- **effort の途中変更で prompt cache が壊れない**（API キーかサブスクリプション接続のみ。Bedrock / Google Cloud's Agent Platform / Claude apps gateway などは除く。§6「セッションのトークン効率を上げる」参照）。モデル切替は従来どおり cache を破棄する。
- **fast mode の既定が Opus 5.5 になった**（$8 / $40 per MTok。本章 Fable 5 節の「fast mode 対応」参照）。2026-11-01 追記: Opus 5.5 の fast mode は 2026-10-15 に GA になり、Opus 4.8 の fast mode は 2026-11-30 に削除される。
- **classifier fallback の表に Opus 5.5 / Sonnet 5.5 が加わった**（Opus 5.5 は biology → Opus 5・cybersecurity → Opus 4.8、Sonnet 5.5 は cybersecurity → Sonnet 5・biology は refusal。§8.5「classifier fallback の変更」参照）。Opus 5.5 は cybersecurity に加えて biology の分類器も持つ。2026-11-01 追記: v2.1.312 以降は認識できないモデル名も切替の対象になり、`CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK=1` で止められる。`availableModels` で塞がれた場合の扱いは model-config と CHANGELOG 2.1.314 で食い違う（§8.5 の 2026-11-01 更新を参照）。
- **auto mode は Haiku 5.5 にも対応**した（§4「Auto mode 詳細」参照）。
- **Sonnet 5.5 の注意 2 点（2026-11-01 追記。出典: [Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5)）**: ① Sonnet 5.5 は preserved thinking を広げ、thinking を作ったアカウントから切り離せなくなった。公式は「ほとんどの開発者は変化に気づかない」としつつ、**会話をアカウント間で移す場合（ClaudeCode でセッションの途中にアカウントを切り替える場合を含む）は影響が出る**と書いている ② **Max effort が Xhigh よりスコアを下げることがある**。FrontierCode の脚注は「Sonnet 5.5 は Max で Xhigh より低いスコアだった。Max では ClaudeCode の code-review skill（多数の subagent に分けてレビューする）をより頻繁に走らせ、Cognition が調べた 2 件では timeout かタスク範囲外の追加編集につながった」と説明している。Sonnet 5.5 で `max` を既定にしない根拠になる。
- **無人の長時間実行で、テキストだけのターン終了が起きる**: Opus 5.5 は作業しながら進捗を報告し、その一部がツール呼び出しではなくテキストでターンを終える（`stop_reason: "end_turn"`）。公式は「テキストだけのターン終了を完了の証拠と扱わず、作業の残りを checklist（to-do ツールやファイル）で持たせ、未完なら残項目を名指しした短いユーザーメッセージで続けさせる。同じタスクでの自動継続は 2〜3 回で止める」としている。完了条件を先に宣言し、別の小さいモデルにターン終了ごとに照合させる方法も挙げており、ClaudeCode の `/goal`（§1）がこれにあたる。
- **マルチエージェントには経過時間を渡すと速くなる**: Opus 5.5 は経過時間の情報に敏感で、subagent に委任する lead agent のような構成では、ハーネスがモデルに返す各メッセージの末尾に `elapsed 340s / 1200s` のような時間予算を付けると並列化が進み、早く終わる。予算は助言であり上限ではないため、hard stop が要るなら自前の timeout を置く。

**プロンプトは Opus 5 向けがそのまま動く**: 公式は「既存の Opus 5 向けプロンプトは変更なしでよく動き、Prompting Claude Opus 5 の作法は妥当な出発点のまま」としている。§8.5 の「削るべき指示 / 追加すべき指示」と委任の抑制は Opus 5.5 でも前提になる。

**API の破壊的変更（Opus 5 → Opus 5.5。API を直接呼ぶハーネス向け）**: ① thinking を無効化できない ② `tool_choice` の `any` / `tool`（強制 tool use）が 400 エラー（`auto` + strict tool use か structured outputs に置き換える）③ thinking block はそれを生成したモデルと会話に紐づく ④ Claude API と Google Cloud では旧 `computer_20251124` ツールを受け付けず、`computer_toolset_20260801` へ移る必要がある。加えて、ツール呼び出しの間のテキストが progress-update の `thinking` block で返り、既定の `display: "omitted"` では本文が空になる（進捗をユーザーに流しているアプリは `display` の設定が要る。2026-11-01 追記: [Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) によると、要約を受け取るには `display: "updates"`（beta、header `thinking-display-updates-2026-08-18`）を設定する。それでも長い tool 呼び出しのターンが静かになるなら、読める出力の無い tool ステップが続いた時（例: 5 回）に、最新の tool result の後へ更新を促すリマインダーを turn-scoped system message（`clear_at: "next_user_message"`、beta header `mid-conversation-system-clear-at-2026-08-21`）で足し、2〜3 回で止める）。①〜③は Fable 5.1 にも当てはまる。手順は [Opus 5.5 migration guide](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide) を参照。

**モデル別の prompting guide がそろった**: [Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) / [Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) / [Haiku 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-haiku-5-5) / [Fable 5.1](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-1) に加え、[Opus 4.8](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-4-8) と [Sonnet 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) の専用ページも platform docs に載った（2026-10-11 確認）。

### effort 設定の選び方

公式 [model-config](https://code.claude.com/docs/en/model-config) の定義は「**effort をサポートするモデルの既定は `high`。ただし Opus 5.5 / Sonnet 5.5 / Haiku 5.5 は `medium`、Opus 4.7 は `xhigh`、組織が organization default model に既定 effort を設定していれば、そのモデルではその値**」である（2026-10-11 更新。以前は「例外は Opus 4.7 のみ `xhigh`」と書いていた）。したがって ClaudeCode では **Opus 5.5 / Sonnet 5.5 / Haiku 5.5 = `medium`**、**Fable 5.1 / Fable 5 / Opus 5 / Opus 4.8 / Sonnet 5 / Opus 4.6 / Sonnet 4.6 = `high`**、**Opus 4.7 = `xhigh`**（auto mode の利用可否とは独立）。**Haiku 4.5 は effort 非対応**（Haiku 5.5 は対応）。effort レベル一覧もモデルに依存する: **Fable 5.1 / Fable 5 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Opus 5 / Sonnet 5 / Opus 4.8 / 4.7 は `low/medium/high/xhigh/max`**、Opus 4.6 / Sonnet 4.6 は `low/medium/high/max`（`xhigh` は Opus 4.6 / Sonnet 4.6 では `high` にフォールバック）。**API の既定は別に定義されている**: platform の [Effort](https://platform.claude.com/docs/en/build-with-claude/effort) ページは Opus 5.5 / Haiku 5.5 を `medium`、Sonnet 5.5 を含むそれ以外を `high` とする（Sonnet 5.5 だけ API と ClaudeCode で既定が分かれる）。**Sonnet 5 のデフォルト `high` は Claude API と Claude Code のみで適用**され、Opus 4.8 のような全 surface 適用ではない点に注意。

**⚠️ effort は v2.1.251 以降「モデルごとに保存」される（2026-09-03 訂正）**。公式は「It saves the level per model, under the `modelSettings` key in your user settings, **so each model keeps its own saved level**」と明記している。したがって **モデルを切り替えても旧モデルの値は引き継がれない**。

| 用語 | 意味 |
|---|---|
| **model-default hold**（**v2.1.280 未満の挙動**） | 初回起動時にモデル既定の effort を強制適用して保持する挙動。持っていたのは Fable 5 / Opus 4.8 / Opus 4.7 で、Opus 5 と Fable 5.1 は持たなかった。CHANGELOG v2.1.280 で、これらのモデルの launch-default は `-p` / Agent SDK での `/effort`、project / managed / `--settings` の `effortLevel`、モデル別の保存値に優越しなくなり、現行 docs の解決順（下記の 5 段。2026-10-11 版では 3 段と書いていた）にも hold は無い |
| **`modelSettings`** | v2.1.251 で新設された保存先。`/effort` や `/model` の effort スライダーで既定として保存した値は `modelSettings.<model>.effortLevel` に書かれる。モデルごとに `maxEffortLevel`（上限。v2.1.267 以上）と `autoCompactWindow`（v2.1.288 以上）も置ける |
| **`effortLevel`** | v2.1.251 以降は旧形式。保存値の無いモデル向けの既定として働くが、**user settings 直下に置いた場合は Opus 5 / Fable 5.1 以前のモデルにだけ効き、Opus 5.5 以降のモデルには効かない**。project / local / managed settings と `--settings` の top-level `effortLevel` は全モデルに効く。`/effort` はこのキーを書き換えない |

effort の解決順は、現行の model-config（2026-11-01 確認）では次の **5 段**で、最初に当てはまったものを使う: ① 環境変数 `CLAUDE_CODE_EFFORT_LEVEL` → ② セッション内で選んだレベル（`/effort`・`/model` ピッカー・Agent SDK の `applyFlagSettings()`）→ ③ 起動時の `--effort` → ④ 設定（モデル別の保存値 or `effortLevel`。同じファイル内ではモデル別の値が優先し、ファイル間は settings の優先順位で決まる）→ ⑤ モデル既定。**環境変数が `/effort` より優先される**点と、**`--effort` はセッション内の選択より下**である点が、2026-10-11 版の「①明示指定（`CLAUDE_CODE_EFFORT_LEVEL` / `--effort` / `/effort`）→ ②設定 → ③モデル既定 の 3 段」から変わった（**2026-10-11 訂正**: それ以前は ② に model-default hold を挟んだ 4 段で書いていた）。skill / subagent の `effort` frontmatter は解決順の外で働き、skill の `effort` はそれが動くターンの終わりまで（`context: fork` なら fork した subagent の実行中）、subagent の `effort` はその subagent の実行中だけ、起動時・保存・選択したレベルを上書きする。ただし `CLAUDE_CODE_EFFORT_LEVEL` が設定されていればそちらが勝つ。v2.1.316 以降は **`CLAUDE_CODE_SUBAGENT_EFFORT`** で、他に何も指定が無い時に subagent が使う effort を決められる（従来はセッションの effort を継承。CHANGELOG 2.1.316）。「旧モデルの設定が持ち越される」のは **`effortLevel` キーを使っている場合に限られ**、user settings の `effortLevel` は Opus 5.5 以降には持ち越されない。classifier の自動 fallback 後は、フラグされたリクエストの effort が fallback 先に引き継がれる（§8.5「classifier fallback の変更」）。

関連する v2.1.251 以降の変更:

- **`/effort auto`** で当該モデルの保存値をクリアできる
- **`/effort` スライダーか `/model` ピッカーで `s` キー**を押すと、選んだレベル（`low`〜`xhigh`）がそのセッションだけに適用される。`Enter` かレベル名付きの `/effort` は既定として保存し、以後のセッションにも効く（v2.1.257 以上）
- **`--effort` は新モデルの default-effort hold を「そのセッションだけ」解除する**（v2.1.257。従来は恒久解除だった。hold 自体が上表のとおり v2.1.280 で効かなくなったため履歴として残す）
- `-p` / Agent SDK / remote worker 接続セッションでは `/effort` はそのセッション限り。`max` も `CLAUDE_CODE_EFFORT_LEVEL` で指定した場合を除き、そのセッション限りになる
- `/effort` は Claude の作業中にも実行でき、確認後は**次に送るメッセージから**新しいレベルが効く（2026-11-01 訂正: 以前は「そのターンの次のリクエストから」と書いていた。現行の model-config「When a new effort level starts」によると、進行中のターンは古いレベルのまま終わることがあり、作業中に `keep going` などを入力して Enter でキューに入れると、現在の tool 呼び出しが終わった時点か遅くともターン終了時に Claude がそれを受け取り、以後は新しいレベルで動く。v2.1.242 未満は `/effort` 自体がターン終了までキューに入ることがあった）。Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 5.1 を API キーかサブスクリプションで使う場合は cache を壊さないので確認も出ない（§6「セッションのトークン効率を上げる」）

> **2026-09-03 訂正の経緯**: 以前は「**Opus 5 は以前設定したレベルをそのまま引き継ぐ**」「旧世代で `xhigh` を選んでいると Opus 5 に切り替えても黙って `xhigh` のまま動く」と記載していたが、**v2.1.251 の per-model 保存により誤りになった**。model-default hold を持たないこと自体は事実だが、「引き継ぐ」という帰結は成立しない。

**Opus 5 では effort の推奨が反転した**（Opus 4.7 / 4.8 世代の「`xhigh` から始める」とは逆）。**Opus 5.5 では起点がさらに `medium` に下がった**（2026-10-11 追記）。

| モデル | 公式の出発点 |
|---|---|
| Opus 4.7 / 4.8 | **`xhigh` から始める**（coding / agentic） |
| **Opus 5** | **`high`（既定）から始める。`low` / `medium` をコスト・レイテンシの主制御として積極的に使う。demanding な coding / agentic で `xhigh`、正当化できる場合のみ `max`** |
| **Opus 5.5** | **`medium`（既定）から始め、明示的に設定して複数レベルを自分の eval で比べる。Opus 5 で使っていたレベルを持ち越さない**。`xhigh` / `max` は品質向上を測れた作業に限る。agentic coding の長いターンでは `max_tokens` を 128,000（最大値）にするのが公式の目安 |

公式は「**旧モデルから effort 設定を引き継いだ場合は、自分の eval で effort sweep をやり直せ**」と明記している（per-model 保存後も、`effortLevel` 由来の既定を踏んでいる場合はこの注意が生きる）。また `xhigh` / `max` を使う場合は `max_tokens` を大きく取る（**64k 起点**を推奨）。Opus 5 は thinking が既定 ON で `max_tokens` が「thinking + response」の合計上限になるため、旧世代の値を流用すると出力が切れる。

| effort | 推奨用途 | 補足 |
|--------|---------|------|
| `low` | 結果を毎回レビューしながら回す短いやり取り（ブレスト・初稿・リネーム程度の小変更）。スコープが狭く決定的なタスク | 同じ effort なら旧世代より高性能で、トークン消費が減ることもある |
| **`medium`（Opus 5.5 / Sonnet 5.5 / Haiku 5.5 のデフォルト）** | Opus 5.5 / Sonnet 5.5 ではスコープが明確な日常のエンジニアリング作業（新機能の実装など）。既定が `high` のモデルではコスト重視の作業 | **Opus 5.5 の `medium` は Opus 5 の `high` と同等以上**（公式の評価） |
| **`high`（Fable 5.1 / Fable 5 / Opus 5 / Opus 4.8 / 4.6・Sonnet 5 / 4.6 のデフォルト）** | 検証が重要な作業やエッジケースが多い作業（既存コードのバグ修正など）。ほとんどのコーディング・エージェンティック用途 | トークン消費と知性のバランス点。**Opus 5 では公式の推奨出発点**でもある |
| **`xhigh`（Opus 4.7 のデフォルト）** | より深い推論が欲しい時 | 推論とレイテンシのトレードオフを制御しやすい。**Opus 5.5 / Opus 5 / Fable 5 / Opus 4.8 では既定ではない**（Opus 5 では「demanding な coding / agentic タスク」に限って選ぶ。Opus 5.5 は `xhigh` で thinking が特に増える） |
| `max` | 真に難しい問題を任せきる時（セキュリティ脆弱性の探索など）、評価ベンチマーク | diminishing returns（収穫逓減）の領域。overthinking しやすいため、`high`/`xhigh` で十分でないと判断できた時のみ使う。`CLAUDE_CODE_EFFORT_LEVEL` 以外で指定した場合は session-only |
| `ultracode` | 数十万行規模の migration 等、substantive なタスクごとに dynamic workflows を回したい時 | effort レベルではなく ClaudeCode の設定。**v2.1.284 以降は effort から独立したトグル**で、どの effort でも動く（`--effort ultracode` だけが `xhigh` も設定する）。`/effort ultracode` はセッション限り、`ultracode: true` 設定で常時 ON。v2.1.284 未満は `xhigh` + dynamic workflows の組み合わせで、session-only・research preview だった |

> **Tips**: 同一タスク内で effort をトグルできる。仕様検討は `xhigh`、ボイラープレート生成は `medium` のように **ステップごとに切り替える** のが効果的。ただし途中変更が prompt cache を壊さないのは Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 5.1 を API キーかサブスクリプションで使う場合だけで、それ以外は §6 の「モデルと effort はセッション冒頭で決める」と衝突する。新モデルへ移行する時は古い effort 設定をそのまま継承せず、そのモデルのデフォルト（**Opus 5.5 / Sonnet 5.5 / Haiku 5.5 なら `medium`**、Opus 5 / Fable 5.1 / Fable 5 / Opus 4.8 なら `high`、Opus 4.7 なら `xhigh`）を起点に再調整する。per-model 保存により新モデルは自分の既定から始まるが、**project / managed / `--settings` の top-level `effortLevel` は全モデルに効き、user settings 直下の `effortLevel` も Opus 5 以前には効く**ため、それらを使っている場合は手動で見直す（2026-10-11 更新: 以前は「Opus 5 は旧設定を自動で上書きしてくれない」と書いていた）。

**モデル選択と effort レベルの公式ガイダンス (2026-07-07 公式ブログ)**:

Anthropic の [Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) (2026-07-07) が、モデル選択と effort 選択の実務的な判別軸を明文化した。実運用に直接使える指標として要点を追記する。

- **モデル選択**: **Sonnet = routine な作業** (ボイラープレート、既定通りの実装)、**Opus / Fable = 複雑な・曖昧なタスク** (仕様が確定していない、複数ファイル横断のロジック、非自明な設計判断が必要)
- **格上げの判別軸**:
  - **モデル格上げ (Sonnet → Opus → Fable)**: Claude が full context を持っていて (ファイルを全部読ませても) それでも失敗した場合。「情報不足」ではなく「思考深度不足」が原因のとき
  - **effort 格上げ (`medium` → `high` → `xhigh` → `max`)**: file skip / test 未実行 / refactor 途中放棄など「やるべきことを飛ばす」パターンが出たとき。effort は **「思考時間」ではなく「読むファイル数・検証量・multi-step の推し込み度合い」を制御する**概念
- **コスト影響**: higher effort で **~7x token 増**することもある (公式実測値)。「デフォルト effort を task-by-task ではなく general preference で調整する」姿勢が推奨される (毎回タスクごとに切り替えるのではなく、自分の運用パターンに合った既定を選ぶ)
- 出典: [Choosing a Claude model and effort level in Claude Code](https://claude.com/blog/claude-model-and-effort-level-in-claude-code) (2026-07-07)

### プロンプト戦略

Opus 4.7 は「ペアプログラマー」より **「能力ある同僚エンジニアへの委任」** として扱った方が結果が良くなる。インタラクティブセッションではユーザーターンのたびに推論が走り、追加トークンを使うため、最初の 1 ターンで十分な情報を渡し切るのが鉄則。

- **第 1 ターンに完全な仕様を提示する**: intent / 制約 / 受け入れ基準 / 関連ファイルの位置 を全部まとめて渡す。曖昧なプロンプトを多ターンに小分けして補完するスタイルはトークン効率も品質も悪化させる
- **ユーザーターン数を減らす**: 質問は batch して投げ、モデルが進めるための文脈を最初に揃える
- **正例で示す（ポジティブ例 > ネガティブ指示）**: 出力長や声色にこだわる時は「こうしないで」より「こういうトーンで書いて」と例示する方が効く
- **思考の方向性を直接プロンプトする**: 「慎重に段階的に考えて、見た目より難しい問題」/「素早く返答することを優先、迷ったら直接答えて」のような言い方で思考量を制御できる（詳細は本章「adaptive thinking と `ultrathink` キーワード」を参照）。⚠️ **2026-11 の公式再編で旧助言とされた**: 現行の公式は `think step by step` / `be thorough` を「キーワードではなく普通のプロンプト文言」とし、思考量の主な制御は effort であって、こうした言い回しは effort の範囲内で後押しするだけで effort を超えて上げはしない、とする（「大前提」節末尾の表の⑤）

### サブエージェント delegation の指示

Opus 4.7 はデフォルトで subagent の spawn を控える方向に振った。並列調査やファンアウトを期待する場合は **明示的に指示** する必要がある。Opus 4.7 ブログでは以下のような逐語のガイドラインをプロンプトに含めることが推奨されている:

```
Do not spawn a subagent for work you can complete directly in a single response
(e.g., refactoring a function you can already see).
Spawn multiple subagents in the same turn when fanning out across items or reading multiple files.
```

ツール使用についても同様で、より積極的な検索やファイル読み込みを期待するなら **「いつ・なぜ使うか」を明示** する。「気を利かせて使ってくれるはず」を前提にすると、4.6 比でツール呼び出しが減って情報不足のまま回答してしまうことがある。

#### ⚠️ Opus 5 では方針が反転する（委任過剰を抑える）

**Opus 5 は逆に subagent へ委任しすぎる傾向がある**。上記の「明示的に spawn を促す」指示を Opus 5 にそのまま持ち込むと、不要なファンアウトでコストとレイテンシを浪費する。公式 [Prompting Claude Opus 5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5) が推奨する抑制方針は以下の通り。

- **大規模かつ真に独立・並列化可能な作業のみ委任する**
- **数回の tool call で終わる作業は委任しない**
- **自分の作業の verify / double-check に subagent を使わない**（Opus 5 は自己検証するため二重になる）
- **1 体で足りるなら 1 体にする**

加えて、**明示的な委任基準か決定論的な spawn 上限を置く**ことが推奨される。ClaudeCode 側にも既定で **同時実行 20 以上 / 深さ 3** の上限があり（`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` / `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` で変えられる）、ランタイム側でも暴走ファンアウトは一定程度抑止されている（**per-session 200 の上限は v2.1.224 で撤廃された**。公式の [サブエージェント（日本語版）](https://code.claude.com/docs/ja/sub-agents)参照）。`--max-budget-usd` は **background subagent も停止させる**（v2.1.217 修正）。

| モデル世代 | 委任に関する既定の傾向 | プロンプトでの対処 |
|---|---|---|
| Opus 4.6 | **多め**（subagent を強く好み、直接 grep すれば足りる探索でも spawn しがち） | **委任基準を明示して抑える** |
| **Opus 4.7 / 4.8** | **控えめ**（spawn を渋る） | **明示的に spawn を促す**（上記の逐語ガイドライン） |
| **Opus 5** | **過剰**（委任しすぎる） | **委任基準を明示して抑える** + spawn 上限を設定 |
| **Opus 5.5** | 公式に Opus 5 からの差分の記述は無い（Opus 5 の作法が出発点） | Opus 5 と同じ抑制。マルチエージェントでは経過時間の予算を渡すと並列化が進む（§8.6） |

> **2026-10-11 訂正**: Opus 4.6 の行は以前「標準的 / —」と書いていたが、下の「4.6 → 4.7 の振る舞い変化早見表」（4.6 は多めに spawn）と矛盾していた。公式 [Prompt engineering best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) も「Claude Opus 4.6 has a strong predilection for subagents」と書いているため、早見表に合わせて直した。

### 4.6 → 4.7 の振る舞い変化早見表

旧モデル向けにチューニング済みのプロンプト・ハーネスを引き継ぐ時に効くのが、デフォルト挙動の差分把握。

| 観点 | Opus 4.6 | Opus 4.7 | 対処の指針 |
|------|---------|---------|-----------|
| 応答長 | デフォルトで冗長 | タスク複雑度に応じて calibrated。単純な lookup は短く、開放的な分析は長く | 出力長にこだわるなら **長さ・スタイルを正例で明示** |
| ツール使用頻度 | 多め | より少なく、推論を増やす方向 | 検索・読み込みを増やしたいなら **タイミングと理由を明示** |
| サブエージェント spawn | 多めに spawn | judicious に判断、デフォルトでは少なめ | ファンアウトや並列調査を期待するなら **同一ターン内で複数 spawn を指示** |

### adaptive thinking と `ultrathink` キーワード

**Opus 4.7 以降では固定 thinking budget の Extended Thinking はサポートされない。** 代わりに **adaptive thinking（adaptive reasoning）** が標準で動作する。これは「各ステップで思考の有無を選ぶ」仕組みで、単純な質問では即座に答え、利益のないステップでは思考をスキップし、必要な時にだけ thinking トークンを投入する。長いエージェンティック実行では、トータルで応答が速くなり体験が改善する。Opus 4.7 で **overthinking の傾向が抑えられ**、Opus 4.8 では同一 effort でも bimodal ワークロードで無駄な thinking トークンがさらに減少した。なお公式モデル overview の分類では **Opus 4.8 は「Extended thinking: No / Adaptive thinking: Yes」**（= 固定 budget の extended thinking は非対応で adaptive reasoning のみ）、Haiku 4.5 は「Adaptive thinking: No」と整理されている（出典: [Models overview](https://platform.claude.com/docs/en/models/overview)）。固定 budget の extended thinking（`thinking.type: "enabled"` + `budget_tokens`）は **Opus 4.6 / Sonnet 4.6 で deprecated、それより後のモデルでは受け付けられない**（400 エラー。Opus 4.5 / Sonnet 4.5 / Haiku 4.5 では使える。[Thinking](https://platform.claude.com/docs/en/build-with-claude/thinking)）。**2026-10-11 更新**: 以前はここで overview の分類として「Sonnet 4.6 は Extended thinking: Yes」と書いていたが、現行 overview は Opus 4.6 / Sonnet 4.6 での deprecated を明記している。

> ⚠️ **2026-11 の公式再編で旧助言とされた（2026-11-01 注記）**: 下の「プロンプトで思考量を制御する」例は Opus 4.7 期の公式ブログに基づく。現行の公式 Best practices は effort を思考量の主な制御とし、`think hard` 系の文言は effort の範囲内で後押しするだけとする。5.5 世代のモデル別ガイドも同じ方向で、[Prompting Claude Opus 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5) は「thinking を減らすにはまず effort を下げる。プロンプトの指示より確実に効く」とし、chat 用途では「慎重に考えて」型の指示を外すことを勧める。[Prompting Claude Sonnet 5.5](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-5) も「system prompt で考える量を減らすよう頼んでも確実には減らない」とする。以下は履歴として残す。

思考量を直接プロンプトで制御する例:

- **思考を増やしたい**: `Think carefully and step-by-step before responding; this problem is harder than it looks.`
- **思考を減らしたい**: `Prioritize responding quickly rather than thinking deeply. When in doubt, respond directly.`（精度は若干下がる可能性あり、トークン節約優先のとき）

**`ultrathink` キーワードは公式にサポートされている**（[model-config](https://code.claude.com/docs/en/model-config) で明記）。プロンプトのどこかに `ultrathink` を含めると、そのターンだけ in-context の指示が追加され、より深い推論を要求できる（API に送られる effort レベル自体は変わらない。**これは v2.1.311 未満の挙動**）。**2026-11-01 更新（v2.1.311 以降）**: ターミナルのプロンプトに打った `ultrathink` は、Anthropic API 経由の Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 5.1 で**そのターンを `xhigh` に上げられる**（上げられる時は単語が虹色で表示される。Claude の作業中に打てばそのターンの残りが上がる）。セッションの effort 設定は変えない。上がらないのは、引用符・括弧・パス・コマンドの中に書いた場合、`/` で始まるプロンプト、`CLAUDE_CODE_EFFORT_LEVEL` が `xhigh` 未満に設定されている場合、`maxEffortLevel` や組織の上限が `xhigh` 未満の場合、Amazon Bedrock など上げられない provider（その場合は effort を設定する）である。VS Code でも v2.1.316 で同じ挙動になり、`CLAUDE_CODE_DISABLE_ULTRATHINK` でキーワードを無効化できる（[Model configuration - Use ultrathink](https://code.claude.com/docs/en/model-config#use-ultrathink-for-one-off-deep-reasoning) / CHANGELOG 2.1.311・2.1.316）。一方、`think` / `think hard` / `think more` 等の語句は通常のプロンプトテキストとして扱われ、キーワードとしては認識されない。thinking の ON / OFF のトグル自体は `Option+T` / `Alt+T` で引き続き存在する。ただし **Opus 5.5 / Sonnet 5.5 / Haiku 5.5 / Fable 系では thinking を止められず、トグルの代わりに `Thinking can't be turned off` と表示される**。また Anthropic API で thinking を OFF にすると、ClaudeCode は Opus 5 のように「thinking OFF と高い effort の組み合わせ」を受け付けないモデルには effort を `high` に下げて送る（[Model configuration - Extended thinking](https://code.claude.com/docs/en/model-config)、2026-10-11 追記）。

> **補足（旧版からの訂正）**: 旧版の本ドキュメントは「`ultrathink` は公式に明示的言及がない」と記載していたが、現行の [model-config](https://code.claude.com/docs/en/model-config) では `ultrathink` が公式キーワードとして明記されている（2026-05-30 確認）。ただし adaptive thinking が標準で機能するため、複雑タスクではキーワード無しでもモデルが思考量を増やす。`max` effort + 強制的な思考促進の併用は overthinking を呼びやすいため、評価用途以外では控えるのが安全。

> **Tips**: effort をモデルのデフォルト（Opus 5.5 なら `medium`、Opus 5 / Opus 4.8 なら `high`、Opus 4.7 なら `xhigh`）のままにして、まずは「第 1 ターンで完全仕様」を試してみる。旧世代比で必要なターン数が減り、長時間タスクへの適性が体感できれば、ハーネス側の調整をさらに進められる。

---

## 9. AI ネイティブ開発のセキュリティ（Anthropic 自社の実践）

> 出典: [How Anthropic secures its AI-native software development lifecycle](https://claude.com/blog/how-anthropic-secures-its-ai-native-software-development-lifecycle)（2026-07-21）

Anthropic が自社の SDLC で実践しているセキュリティ運用を公開した記事である。**「エージェントに何をさせないか」ではなく「エージェントが失敗しても被害が出ない構造をどう作るか」**という設計思想で、個人開発でもそのまま使える要素が多い。

### 6 つの実践

| 実践 | 内容 |
|---|---|
| **セキュア指針を CLAUDE.md に埋める** | セキュアコーディングのガイドラインを CLAUDE.md に書き、「**コードが生成された瞬間から**ベストプラクティスに従う」状態を作る。脆弱性が見つかったら該当ファイルを更新して**再発を防ぐ閉ループ**にする（レビューで毎回指摘するのではなく、生成時点で防ぐ） |
| **`/security-review` を生成フローに組み込む** | 「攻撃者が制御可能な入力の侵入点を探し、疑わしいリンクをスキャンし、**検出結果を検証する**」。セキュリティ指針の plugin が生成中の会話をリアルタイムでレビューする運用も併用している |
| **egress allowlist 付きのリモート VM** | 開発はリモート VM 上で行い、egress を allowlist で絞る。エージェントが untrusted な入力に含まれる **prompt-injection ペイロードに遭遇しても exfiltration path が存在しない**状態を作る（「騙されない」ではなく「騙されても外に出せない」） |
| **Principle of Least Agency** | 各エージェントに**職務上必要な最小権限のみ**を与える。例として挙げられているインシデント対応エージェントは、**ドキュメント作成 / Slack 投稿 / ログ参照はできるが、修正のデプロイはできない** |
| **狭いスコープのレビュアーを複数置く** | 広範な単一レビュアーではなく、**焦点を絞った複数のエージェント**を使う。理由は「**they do not share biases and blindspots**」— 万能レビュアー 1 体は盲点も 1 つに集約されるため、独立した狭いレビュアーを並べる方が検出漏れが減る |
| **新レビュアーは shadow mode から** | 新しい自動レビュアーは、**人間の承認を前提にコメントを投稿させて信頼を獲得してから**昇格させる。チームは**意図的に悪性の変更を挿入して信頼性を試験**している |

### v2.1.259 以降のセキュリティ・権限変更（2026-10-11 追記）

| 変更 | 内容 | 版 |
|---|---|---|
| **公開 paste / 図 / データ共有サービスへのリンク投稿をブロック** | URL 自体が共有内容を運ぶリンクを、メッセージ・PR / issue 本文・ドキュメントなど開かれたり取得されたりする場所に書くことを auto mode が既定でブロックする（ユーザーがそのサービスを名指しした場合を除く） | v2.1.261 |
| **server-side classifier review** | auto mode の判定を、サーバーがセッションのモデルリクエストの一部として行う。Anthropic API 直結の対話ターミナルは Pro / Max / Ultra / Team で v2.1.271 以上、Enterprise / Claude API で v2.1.278 以上、`-p` / Agent SDK / VS Code / Desktop は v2.1.281 以上。クラウド provider と gateway / proxy 経由は v2.1.278 以上、サインイン済み Claude apps gateway は v2.1.280 以上。サーバーが verdict を返さない action は実行せず拒否し、10 回連続で返らないとターンを止める。`CLAUDE_CODE_AUTO_MODE_SERVER=0` で ClaudeCode 自身の classifier に戻せる（課金は §7「auto mode が既定になった」） | v2.1.271〜 |
| **critical path の削除に 2 分のカウントダウン** | `auto` / `bypassPermissions` で `rm -rf ~` のような critical path の削除は 2 分の確認プロンプトになり、時間切れなら拒否して Claude に代替を伝える（1 セッションで 3 回時間切れになると以後は即拒否。2026-11-01 追記: 新しいメッセージを送ると回数はリセットされる）。auto で terminal にプロンプトを出せない `-p` / Agent SDK / VS Code のチャットパネル / Desktop では即拒否。`CLAUDE_CODE_DISABLE_DANGEROUS_RM_TIMEOUT=1` で無効化できる（2026-11-01 訂正: 無効化ではなく挙動の切替である。`bypassPermissions` ではターミナルのプロンプトが時間制限なしになり VS Code のチャットパネルでも聞くようになり、`auto` では分類器が判定する。settings の `env` ではなく起動する環境に設定する。プロンプトなしで削除させるのは `bypassPermissions` で別の **`CLAUDE_CODE_EVEN_MORE_DANGEROUSLY_SKIP_PERMISSIONS=1`**（v2.1.311 以上、起動環境からだけ読む）） | v2.1.281 |
| **auto mode の既定開始が全プラン・全プロバイダへ** | 対話ターミナルと VS Code で、設定が無ければ auto mode で始まる（§7 参照） | v2.1.283（CHANGELOG は 2.1.284） |
| **`-p` / SDK の既定開始と HIPAA 構成** | feature flags を取得しない `-p` / Agent SDK セッションは `auto` で始まる（**v2.1.302 未満の挙動**）。HIPAA 構成の組織では対話セッションも `default` で始まる（auto への切替は可能） | v2.1.285 |
| **`-p` / SDK は常に Manual で開始**（2026-11-01 追記） | permission mode を指定しない `-p` / Agent SDK は、provider や telemetry の設定を問わず `default` で始まる。auto にするには `--permission-mode auto` を渡す（§7 参照） | v2.1.302 |
| **`permissions.blockWritesOutsideWorkingDirectories`**（2026-11-01 追記） | Write / Edit / NotebookEdit が、すべての permission mode で working directories の外へのパスを拒否する（CHANGELOG 2.1.314。読み取り側の `blockReadsOutsideWorkingDirectories` は下の表） | v2.1.314 |
| **auto mode の Haiku 5.5 対応（Bedrock 等）** | Bedrock / Google Cloud's Agent Platform / Microsoft Foundry / Claude apps gateway で Haiku 5.5 を auto mode に使える | v2.1.293 |

出典: [Permission modes](https://code.claude.com/docs/en/permission-modes) / [Auto mode classifier request charges](https://code.claude.com/docs/en/auto-mode-classifier-billing) / CHANGELOG v2.1.284 / v2.1.302 / v2.1.311 / v2.1.314

### v2.1.234〜v2.1.258 のセキュリティ・権限変更（自分の設定を見直す観点）

| 変更 | 内容 | 版 |
|---|---|---|
| **`defaultMode: "bypassPermissions"` が project / local から無視される** | 従来は「どのファイルからも有効」だったが、`"auto"` と同じ扱いになった。書いた場合セッションは **Manual で開始**する。user / managed settings に書くか `--permission-mode` を渡す | v2.1.257 |
| **auto mode の既定ブロックにホスト資格情報・コンテナ脱出系を追加** | cloud instance-metadata endpoint（`169.254.169.254` 等）からの資格情報取得とマシン自身の service account / node identity での認証、トンネル・reverse shell・書き換えた resolver / proxy 経由での public host 到達、host 所有の資格情報（node 証明書等）の読み取り、Claude が起動していない兄弟コンテナ / pod / VM や下の node への接続・スキャンを既定でブロックする。それが想定内の環境なら `autoMode.environment` の **Host containment** エントリに許可範囲（到達してよい host、metadata endpoint の可否、使う project / cluster / registry と identity）を書く。**2026-10-11 更新**: 以前は「CHANGELOG 上の名称『Containment Escape』のみが一次情報で、公式 docs に `containment` の語は無い」としていたが、現行の [permission-modes](https://code.claude.com/docs/en/permission-modes) と [auto-mode-config](https://code.claude.com/docs/en/auto-mode-config)（Host containment）に掲載された | v2.1.257 |
| **`--add-dir` がネットワークパスを拒否** | UNC share・`/net/<host>` automount を拒否する。Windows ではマップ済みドライブレターを使う | v2.1.257 |
| **他人の artifact 読み取りは auto mode でも確認必須** | Cowork / claude.ai cloud セッションで、自分のものでない artifact の読み取りは必ず確認が入る | v2.1.257 |
| **project settings の `env` から一部変数が無効化** | `CLAUDE_CONFIG_DIR` / `CLAUDE_CODE_TMPDIR` / `TMPDIR` / `TMP` / `TEMP` / `HOME` / `XDG_*` などを project / local から設定できなくなった。その後、Windows の `SystemRoot` / `ComSpec` などのプログラム選択系、`OTEL_LOG_RAW_API_BODIES` などのセッション内容を書き出す変数、telemetry を ON にする・送り先を決める OpenTelemetry exporter 系（v2.1.282 以上。OFF にする値だけは project / local からも効く）も対象に加わった。2026-11-01 追記: 現行の settings-reference は、起動・同期の仕方を変える変数（`CLAUDE_CODE_PROCESS_WRAPPER` / `CLAUDE_CODE_SYNC_SKILLS` / `CLAUDE_CODE_SYNC_PLUGINS` / `CLAUDE_CODE_PLUGIN_CACHE_DIR` / `CLAUDE_CODE_PLUGIN_SEED_DIR`）、`CLAUDE_AX_` で始まる screen reader 系、`CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS`、`CLAUDE_CODE_DISABLE_ATTACHMENTS`、`CLAUDE_CODE_DISABLE_FILE_MENTIONS` も挙げる（dialog timer と `CLAUDE_CODE_DISABLE_ATTACHMENTS` は v2.1.290 から）。詳細は公式の [すべての設定（日本語版）](https://code.claude.com/docs/ja/settings-reference) | — |
| **`ANTHROPIC_CUSTOM_HEADERS` の承認必須化** | managed / project settings 由来で credential・org/tenant・routing・API 挙動系ヘッダ（`Authorization`、`Host` 等）を設定する場合は承認が必要 | v2.1.251 |
| **sandbox を弱める server-managed settings の承認必須化** | TLS 終端 / 独自プロキシ経由 / 資格情報注入 / sandbox 分離の弱体化を行う設定は適用前に承認が必要 | v2.1.251 |
| **ワイルドカード先置きの Bash allow ルールに起動時警告** | 例 `Bash(git * main)` のようにサブコマンドより前にワイルドカードを置くと、オプション挿入も一致してしまうため警告が出る | v2.1.246 |
| **`permissions.blockReadsOutsideWorkingDirectories`** | `true` にすると、`bypassPermissions` を含む全 permission mode で Read / Grep / Glob / LSP による working directories 外の読み取りを拒否する（ClaudeCode 自身が要る skills・plugins・`~/.claude/CLAUDE.md` 等は読める。シェルコマンドは別扱い）。どの設定ファイルの `true` も効くため、リポジトリ側から ON にはできるが解除はできない。auto mode では working directories 外の初回読み取り前に 4 択のプロンプトが出て、「以後ブロック」を選ぶとこのキーが user settings に `true` で書かれる（`-p` と background セッションではプロンプトは出ない）。**2026-10-11 更新**: 以前は「CHANGELOG v2.1.257 のみが一次情報」としていたが、現行の [settings-reference](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) / [permissions](https://code.claude.com/docs/en/permissions) / [permission-modes](https://code.claude.com/docs/en/permission-modes) に掲載された | v2.1.257 |
| **`--restricted` / `CLAUDE_CODE_RESTRICTED=1`** | 実行系ツールと `WebFetch` を除去し、ファイルツールを working directories 内に限定、**user / project / local settings を読まず** `bypassPermissions` を拒否する制限モード。詳細は公式の [CLI リファレンス（日本語版）](https://code.claude.com/docs/ja/cli-reference) | v2.1.248 |

出典: [Permission modes](https://code.claude.com/docs/en/permission-modes) / [Configure auto mode](https://code.claude.com/docs/en/auto-mode-config) / [Settings reference](https://code.claude.com/docs/en/settings-reference) / [CLI reference](https://code.claude.com/docs/en/cli-reference) / CHANGELOG v2.1.246〜v2.1.258

### v2.1.222〜v2.1.233 のセキュリティ修正（自分の設定を見直す観点。**履歴として保存**）

公式が塞いだ穴のうち、**自分の運用設定が「思っていたより緩かった」可能性がある**ものを挙げる。

| 修正 | 見直すべき点 | 版 |
|---|---|---|
| **Bash の権限チェックからコマンドの一部を隠せるバイパス** | permission rule で許可したつもりの範囲が広かった可能性 | v2.1.223 |
| **タブ / 不可視 Unicode のパディングで承認ダイアログからコマンド一部を隠せる** | 承認画面で見えていたコマンドが全体とは限らなかった | v2.1.223 |
| **workflow スクリプトが動的 `import()` で sandbox 外のコードを実行できた** | dynamic workflows を外部から受け取って回す運用は要注意 | v2.1.223 |
| **agent 定義の `bypassPermissions` が組織ポリシーを迂回** | 外部リポジトリの `.claude/agents/` を流用している場合 | v2.1.223 |
| **PreToolUse の auto-allow hook が background agent の内部タスクでツール制限をバイパス** | hook で自動承認している範囲が想定より広かった | v2.1.222 |
| **sandbox の deny エントリが末尾スラッシュ付きで無効化される** | `denyRead: "~/.aws/"` のように書いていた場合、**保護されていなかった**。なお `denyRead` が効くのはもともと sandbox 内のシェルコマンドだけで、Read ツールからの読み取りは permission ルールで守る（2026-10-11 追記。[Sandboxing](https://code.claude.com/docs/en/sandboxing)） | v2.1.224 |
| **ネストした git リポジトリが親の trust を継承していた** | 信頼したリポジトリの中に別リポジトリを clone している場合、**子まで自動で信頼されていた**。現在は個別に trust 確認が要る | v2.1.232 |
| **PowerShell の `$PSDefaultParameterValues` 上書きによる権限バイパス** | Windows で PowerShell tool を使う場合 | v2.1.232 |
| **Linux filesystem sandbox の protected-path バイパス** | sandbox に依存して保護パスを守っていた場合 | v2.1.232 |
| **cross-session messaging の socket ディレクトリ（`/tmp`）への symlink 事前配置** | 共有マシンで cross-session messaging を使う場合 | v2.1.232 |
| **Windows NT `\??\` device prefix が UNC path 検証をバイパス** | **NTLM credential leak の経路**だった。native Windows 利用者は要更新 | v2.1.233 |
| **claude.ai 同期 skill の hardening** | 同期された skill が**ローカルコマンド / MCP prompt を shadow しない**、description を sanitize + ラベル付け、body が `!` コマンド実行や `@` 展開をしないよう変更 | v2.1.228 |

> ⚠️ **v2.1.233 で revert された 2 件**: v2.1.232 で入った「Bash 入力リダイレクト `< file` の権限チェック」と「Git Bash の Cygwin 形式 symlink 追跡」は **v2.1.233 で取り消された**（後日より狭い形で再投入予定）。v2.1.232 のリリースノートだけを見て「対策済み」と判断しないこと。**2026-11-01 更新**: 前者は再投入済みである。現行の [Permissions](https://code.claude.com/docs/en/permissions) は「`< file` は `Read` の allow / deny ルールと working directories で検査され、working directories の外は allow ルールが無ければ承認が要る。glob を含む対象と、同じコマンド内の `cd` の後の相対パスは allow ルールがあっても承認が要る。入力先の検査は v2.1.257 以降」と書く。後者（Cygwin 形式 symlink）の再投入は未確認。

> **長時間 tool call の可視性も改善された**: 長時間走るツール呼び出しが沈黙せず**定期的な進捗ハートビート**を出すようになり、Bash の権限チェックも `help` / `man` / 10,000 文字超のコマンドで **fail-closed**（迷ったら拒否）になった。

### 本リポジトリのハーネス設計への影響

「**狭いスコープのレビュアーを複数置く**」は、[harness.md](harness.md) の Planner / Generator / Evaluator 構成に対する公式側の補強材料である。**Evaluator を 1 体の万能レビュアーとして設計しない**根拠になる（詳細は harness.md の該当節を参照）。

本リポジトリの既存運用との対応:

- `spec-driven-review` スキルが根拠ソース別の観点レビュアー（SubAgent `spec-reviewer`）4 体を並列に起動するのは、上記「盲点を共有しない複数レビュアー」と同じ発想である。`best-practice-auditor` を**別 SubAgent として分離**しているのも同じ発想にあたる
- `spec-driven-review` スキルでは、並列レビュアーの指摘をメインセッションが実物と公式原文で再検証してから採用する
- `/review-all-ai` で claude[bot] / Copilot の**複数 AI レビューを横断**させているのも同型のパターンにあたる

---

## 10. 実践事例から抽出された運用原則（2026-08 の公式ブログ 2 本）

公式が 2026-08 に公開した実践ガイド 2 本は、いずれも `.claude` 設定群を名指しで扱っており、本ドキュメントの各章と対応関係にある。

### 10.1 The Claude Code guide for startups（2026-08-20）

12 社以上のスタートアップ（ClickHouse / Omni / Clay / Artemis Security 等）の実践から 5 つの運用原則を抽出したもの。**CLAUDE.md / skills / subagents / hooks / MCP / plan mode / `/code-review` / loops / git worktrees / dynamic workflows を名指しで解説**している点が、本ドキュメントとの接続点になる。

出典: [The Claude Code guide for startups](https://claude.com/blog/claude-code-guide-for-startups)

### 10.2 The AI-Native SDLC playbook（2026-08-21）

SDLC の各段階（Plan / Design / Build / Test / Deploy / Maintain）にエージェントを組み込み、**線形工程からフィードバックループへ転換する**枠組み。各機構の位置づけが明快で、本リポジトリの設定方針と直接対応する。

| 機構 | playbook 上の位置づけ |
|---|---|
| `CLAUDE.md` | リポジトリ知識 |
| skills | **バージョン管理されたポリシー執行** |
| hooks | 承認ゲート |
| plan mode | 設計レビュー |
| subagents | スコープ限定ヘルパー |
| MCP | ツール面 |
| 並列 worktree セッション | 同時開発 |

出典: [The AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook)

### 10.3 subagent と skills の使い分け（公式見解が分かれる論点）

2026-09-02 の [A guide to the anatomy of effective commerce agents](https://claude.com/blog/the-anatomy-of-effective-commerce-agents) は、**「subagent へのハンドオフは state-lossy なので、まず skills を検討し、深い調査のみ委任する」**という立場を取る。

これは本リポジトリの [harness.md](harness.md) の subagent 前提と**部分的に食い違う**。両者は前提が異なるため、以下の使い分けで整理する。

| 状況 | 選ぶもの | 根拠 |
|---|---|---|
| 手順・ポリシーを再利用したい | **skills** | ハンドオフが発生せず状態を失わない。ファイルなので PR でレビュー・承認・マージできる |
| 独立した調査を並列にファンアウトしたい | **subagent** | 親のコンテキストを汚さずに広く読める。本ドキュメント §8 の fan-out がこれにあたる |
| 1 応答で完結する作業 | **どちらも使わない** | コスト・レイテンシの浪費 |

同記事の残り 3 点は食い違いがなく、そのまま採用できる。

- **prompt caching 前提の context 3 分割**（global / session / volatile）で本番 90〜99% のヒット率を達成する
- **tool 結果は必要フィールドのみ返す**（全文を返さない）
- **会話全体ではなくスナップショット単位で eval し、negative case を重視する**

### 10.4 skills の自己改善ループ（Warp の事例、2026-08-26）

skills を 2 枚構成にする。内側が**ドメイン知識の base skill**、外側が**人手フィードバックから base skill の編集を提案する improver skill** である。skill はファイルなので、その提案を **PR でレビュー・承認・マージ**できる。記事は「**ルールでなく原則を書く**」ことを強調している。

出典: [How Warp builds self-improving agents on Claude](https://claude.com/blog/how-warp-builds-self-improving-agents-on-claude)

---

## よくある失敗パターン（アンチパターン）

| パターン | 症状 | 対処法 |
|---------|------|--------|
| **キッチンシンクセッション** | 一つのセッションで無関係なタスクを混在させ、コンテキストが無関係な情報で溢れる | `/clear` で無関係なタスク間を分離 |
| **繰り返し修正** | 同じ問題を何度修正しても直らず、コンテキストが失敗したアプローチで汚染される | 2回失敗したら `/clear` して、学んだことを反映したより良いプロンプトで再開 |
| **肥大化したCLAUDE.md** | 長すぎるためClaudeがルールの半分を無視する | 容赦なく剪定。Claudeが指示なしで正しく動作するなら削除、またはHookに変換 |
| **検証なしの信頼** | 動いているように見えるがエッジケースを処理していない実装を出荷する | 常に検証手段（テスト・スクリプト・スクリーンショット）を提供する。検証できなければ出荷しない |
| **無限探索** | スコープなしで「調査して」と頼むと数百ファイルを読みコンテキストを消費する | 調査のスコープを絞るか、サブエージェントに委任してメインコンテキストを消費させない（2026-11-01 注記: 「context を守るために subagent を使う」は 2026-11 の公式再編で旧助言とされた。委任は出力が長くメインに残したくない時に限り、トークンが増える点も考える。「大前提」節末尾の表の③） |
| **過度な subagent spawn** | 単一応答で完結する作業まで毎回 subagent に委任し、レイテンシとトークンを浪費する | プロンプトで delegation 方針を明示する（逐語例は下記、または第 8 章「サブエージェント delegation の指示」を参照） |

> **過度な subagent spawn の対処プロンプト例**（Opus 4.7 ブログより）:
> ```
> Do not spawn a subagent for work you can complete directly in a single response
> (e.g., refactoring a function you can already see).
> Spawn multiple subagents in the same turn when fanning out across items or reading multiple files.
> ```

---

## 直感を磨く

このガイドのパターンは出発点であり、すべての状況に最適ではない。

- **コンテキストを蓄積すべき時もある**: 一つの複雑な問題に深く入り込んでいて、履歴が価値を持つ場合
- **計画をスキップすべき時もある**: 探索的なタスクでClaudeが自分で考えた方が良い場合
- **曖昧なプロンプトが最適な時もある**: 制約を加える前にClaudeが問題をどう解釈するかを見たい場合

**うまくいった時に注目する**: プロンプト構造・提供したコンテキスト・使っていたモードを意識する。**Claudeが苦戦した時に原因を考える**: コンテキストがノイジーすぎた？プロンプトが曖昧すぎた？タスクが一回で処理するには大きすぎた？

時間とともに、どのガイドも捉えられない直感が身につく。いつ具体的にすべきか、いつオープンエンドにすべきか、いつ計画すべきか、いつ探索すべきか、いつコンテキストをクリアすべきか、いつ蓄積すべきかを感覚的に理解できるようになる。

そしてモデルが更新されるたびに、最適な直感も少しずつ変わる。次のモデル世代が来たら、本書の各章ごと「まだ通用するか / 何が変わったか」を再点検することを習慣にしたい。

---

## 関連リソース

本書の出典と、本文中で参照した公式ドキュメント・ブログを 3 つのカテゴリで分類する。

### 一次出典

| リソース | URL |
|---------|-----|
| [公式ベストプラクティス](https://code.claude.com/docs/en/best-practices) | 本書全体の一次出典 |
| [Opus 4.7 ベストプラクティス（ブログ）](https://claude.com/blog/best-practices-for-using-claude-opus-4-7-with-claude-code) | 第 8 章の主たる出典 |
| [Opus 4.7 launch announcement](https://www.anthropic.com/news/claude-opus-4-7) | モデル概要・能力比較 |

### 本書で参照した機能ドキュメント

| リソース | 用途 |
|---------|------|
| [Permission modes](https://code.claude.com/docs/en/permission-modes) | auto mode・bypassPermissions など全モードの仕様 |
| [Permissions（allow / ask / deny ルール）](https://code.claude.com/docs/en/permissions) | deny ルール構文・managed policies |
| [Sandboxing](https://code.claude.com/docs/en/sandboxing) | OS レベル分離の詳細 |
| [Checkpointing](https://code.claude.com/docs/en/checkpointing) | チェックポイント仕様 |
| [Agent teams](https://code.claude.com/docs/en/agent-teams) | 複数セッション自動連携（experimental） |
| [Side questions with /btw](https://code.claude.com/docs/en/interactive-mode#side-questions-with-%2Fbtw) | コンテキストを汚さないサイドバー質問 |
| [Claude in Chrome](https://code.claude.com/docs/en/chrome) | UI 検証用ブラウザ拡張 |
| [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching) | モデル・effort の切替と cache の関係、TTL |
| [Model configuration](https://code.claude.com/docs/en/model-config) | エイリアスの解決先・effort の既定と解決順・thinking・classifier fallback |

### 発展リソース

| リソース | 用途 |
|---------|------|
| [Auto mode 解説（ブログ）](https://claude.com/blog/auto-mode) | auto mode の設計思想と内部の安全層 |
| [セッション管理と 1M context（ブログ）](https://claude.com/blog/using-claude-code-session-management-and-1m-context) | 長セッション運用の補足 |
| [Prompt engineering best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | プロンプト設計の体系ガイド |
| [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) | エージェンティックループの内部仕様 |
| [Extend Claude Code](https://code.claude.com/docs/en/features-overview) | Skills / Hooks / MCP / Subagents / Plugins の選び分け |
| [Common workflows](https://code.claude.com/docs/en/common-workflows) | デバッグ・テスト・PR 作成などの典型レシピ |
| [Memory（CLAUDE.md 詳細）](https://code.claude.com/docs/en/memory) | CLAUDE.md と memory システムの体系 |

---

Harder Better AI Stronger
