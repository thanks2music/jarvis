# ClaudeCode メモリガイド

> この doc は、公式の説明は公式の日本語版に任せ、自分の判断・実測・運用だけを書く。公式: [Claude があなたのプロジェクトを記憶する方法](https://code.claude.com/docs/ja/memory)
>
> 最終更新: 2026-12-13

## import と symlink の落とし穴（dotfiles の symlink 運用への影響）

公式の `@` import は、import されたファイルの中の import も含めて最大 4 hops まで再帰し、4 段を超えた分は読まれない（公式: [Claude があなたのプロジェクトを記憶する方法](https://code.claude.com/docs/ja/memory)）。この上限と Cowork の仕様は、`~/.claude/*` を symlink で運用する構成に次のとおり効く。

> ⚠️ **dotfiles の symlink 運用に直撃する追加仕様（2026-09-03 追記）**: Cowork では ① **`~/.claude/CLAUDE.md` それ自体が symlink / hard link の場合はスキップされる** ② **作業ディレクトリ外を指す symlink された `~/.claude/rules/` ディレクトリ・rule ファイルもスキップされる**。本リポジトリのように `~/.claude/*` を `~/dotfiles` や `avengers` の実体への symlink で運用している構成では、**Cowork セッションでこれらが一切読まれない**ことになる。
>
> **Cowork セッションでは user スコープの外部 import が展開されない（v2.1.232〜、2026-08-16 追記）**: **Claude Cowork のセッションは、user スコープの memory ファイル（`~/.claude/CLAUDE.md` 等）が持つ「外部ファイルへの `@`-import」をインライン展開しなくなった**。本環境の `~/.claude/CLAUDE.md` は `@~/.claude/work-style.md` / `@~/.claude/github-workflow.md` などの外部 import で構成されているため、**Cowork 経由では ClaudeCode CLI と同じ指示が読まれない**ことになる。CLI での挙動は従来どおり変わらない。出典: CHANGELOG v2.1.232

> **4 hops 制限は実運用に効く**: ルート `CLAUDE.md` → 中間ファイル → さらに import と重ねる構成では、深さを意識せずネストすると末端が読まれない。本リポジトリのように `CLAUDE.md` が persona ファイル群を直接 import する構成（1 hop）なら問題にならないが、**import されたファイルの中の import も数える**点に注意する。

## `@import` をリンク参照に切り替えて常時ロードを 215k → 24k に減らした

⚠️ **`@import` はコンテキストを節約しない**（2026-09-03 追記）。公式は「Splitting into `@path` imports **helps organization but doesn't reduce context**, since imported files load at launch」と明記している。**肥大化への対策は `paths:` 付きの path-scoped rules が正解**である。下記の「215k → 24k 削減」実績は `@import` 自体を廃止してリンク参照に切り替えた対応であり、この公式記述と矛盾しない。

> **本リポジトリでの適用実績**: JARVIS リポジトリでは 2026-07-14 に CLAUDE.md の `docs/` 群への `@import` をリンク参照へ切り替え、常時ロードを 215k → 24k 相当まで削減した（コミット `deed983`）。これは公式ブログ [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) が挙げる「Manual Memory → Auto-memory」の方針（CLAUDE.md は軽量に保ち、落とし穴とリポジトリ固有の癖に絞る）と整合する変更である。

## プロジェクト原則は CLAUDE.md、動的知見は Auto Memory

本 JARVIS リポジトリが典型的な例である。

| 内容 | どこに書くか |
|------|------------|
| 「ドキュメントはすべて日本語で記述」 | `CLAUDE.md` ← 不変のルール |
| 「`docs/best-practices.md` は編集禁止」 | `CLAUDE.md` ← 不変のルール |
| 「JARVIS のトンマナ（丁寧語 + 謙譲語）」 | `CLAUDE.md` ← 不変のルール |
| 「Context7/DeepWiki を WebSearch より優先」 | `feedback_*.md` ← 過去に受けた指導 |
| 「ユーザーの趣味・興味」 | `user_*.md` ← ユーザーの属性 |
| 「進行中の新規プロジェクトの背景」 | `project_*.md` ← プロジェクトの動的情報 |

## 関連ドキュメント

- [Claude があなたのプロジェクトを記憶する方法](https://code.claude.com/docs/ja/memory) — 公式メモリドキュメント
- [Claude をスキルで拡張する](https://code.claude.com/docs/ja/skills) — Skills との使い分け
- [コマンド](https://code.claude.com/docs/ja/commands) — `/memory` を含むコマンド一覧
- [ClaudeCode のベストプラクティス](best-practices.md) — 本リポジトリのベストプラクティス
- [skills-progressive-disclosure.md](skills-progressive-disclosure.md) — Claude 5 世代のコンテキスト設計
- [session-history.md](session-history.md) — Auto Memory ストアを含むセッション履歴の扱い
