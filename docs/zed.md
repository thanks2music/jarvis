# Zed エディタ活用ガイド（ClaudeCode を ACP で動かす）

> この doc は、公式の説明は公式のドキュメントに任せ、自分の判断・実測・運用だけを書く。公式: [External Agents](https://zed.dev/docs/ai/external-agents) / [Parallel Agents](https://zed.dev/docs/ai/parallel-agents)（英語のみ）
> 最終更新: 2026-12-13（ショートカット・仕様の確認は 2026-06-08、macOS 基準）

Zed の公式ドキュメントは英語のみのため、ClaudeCode の運用に効く操作と機能は日本語の要約として残している。UI の基本（Command Palette・ドック・Multibuffer など）は [Getting Started](https://zed.dev/docs/getting-started) に任せる。

[Zed](https://zed.dev) は Atom / Tree-sitter の開発者が作る高速なマルチプレイヤー型コードエディタである。本リポジトリの文脈では、**ClaudeCode を [ACP（Agent Client Protocol）](https://zed.dev/docs/ai/external-agents) 経由の External Agent として動かすホスト環境**として利用する。iTerm2 / Tabby のようなターミナルから `claude` を起動する代わりに、Zed の **Agent Panel** にスレッドとして JARVIS（ClaudeCode）を常駐させ、エディタの編集・差分レビュー・Git worktree 機能と統合された状態で開発できる。

> **本ガイドの裏取りについて**: 記載のショートカット・仕様はすべて Zed 公式ドキュメントと公式キーマップ（[`default-macos.json`](https://github.com/zed-industries/zed/blob/main/assets/keymaps/default-macos.json)）を一次情報として確認済みである。確認できなかった操作は本ガイドに含めていない。網羅的なキーバインドは必ず公式キーマップを参照すること。
>
> **プラットフォーム注記**: 本ガイドは **macOS** のキーバインドを基準とする。Linux / Windows では概ね `cmd` → `ctrl` に読み替える（一部例外あり）。

---

## 1. 覚えるのを推奨するショートカット

すべてを暗記する必要はない。以下は**実務で使用頻度が高く、覚える投資対効果が高いもの**を厳選した。すべて macOS の公式デフォルト（`default-macos.json`）で確認済み。

### 1.1 最優先（これだけは覚える）

| 操作 | ショートカット |
|------|--------------|
| Command Palette | `Cmd+Shift+P` |
| ファイルを開く | `Cmd+P` |
| プロジェクト全体検索 | `Cmd+Shift+F` |
| 統合ターミナル | `Ctrl+`` ` |
| 設定 | `Cmd+,` |

### 1.2 ナビゲーション

| 操作 | ショートカット | アクション名 |
|------|--------------|------------|
| 定義へジャンプ | `F12` | `editor::GoToDefinition` |
| 戻る / 進む | `Ctrl+-` / `Ctrl+_` | `pane::GoBack` / `pane::GoForward` |
| 行番号へジャンプ | `Ctrl+G` | `go_to_line::Toggle` |
| バッファ内シンボル | `Cmd+Shift+O` | `outline::Toggle`（自分の keymap では Open Recent Project に再割り当て済み。[zed-shortcuts.md](zed-shortcuts.md)） |
| Project Panel フォーカス | `Cmd+Shift+E` | `project_panel::ToggleFocus` |

### 1.3 編集

| 操作 | ショートカット | アクション名 |
|------|--------------|------------|
| 次の同一語を選択（マルチ選択） | `Cmd+D` | `editor::SelectNext` |
| カーソルを上 / 下に追加 | `Cmd+Alt+↑` / `Cmd+Alt+↓` | `editor::AddSelectionAbove/Below` |
| コメントのトグル | `Cmd+/` | `editor::ToggleComments` |
| バッファをフォーマット | `Cmd+Shift+I` | `editor::Format` |
| シンボルのリネーム | `F2` | `editor::Rename` |
| コードアクション | `Cmd+.` | `editor::ToggleCodeActions` |

### 1.4 ペイン・ドック

| 操作 | ショートカット | アクション名 |
|------|--------------|------------|
| 左ドック（ファイルツリー） | `Cmd+B` | `workspace::ToggleLeftDock` |
| 右ドック（Agent Panel） | `Cmd+R` / `Cmd+Alt+B` | `workspace::ToggleRightDock` |
| 下ドック（ターミナル等） | `Cmd+J` | `workspace::ToggleBottomDock` |
| ペインを右に分割 | `Cmd+\` | `pane::SplitRight` |
| 番号でペイン移動 | `Cmd+1`〜`Cmd+9` | `workspace::ActivatePane` |

### 1.5 AI / Agent（ClaudeCode 運用の要）

| 操作 | ショートカット | アクション名 |
|------|--------------|------------|
| Agent Panel のトグル | `Cmd+Shift+A` | — |
| 新規スレッド | `Cmd+N`（Agent Panel フォーカス時） | `agent::NewThread` |
| 新規スレッドメニュー | `Cmd+Alt+Shift+N` | — |
| スレッドスイッチャー（巡回） | `Ctrl+Tab` / `Ctrl+Shift+Tab` | `agents_sidebar::ToggleThreadSwitcher` |
| Threads Sidebar のトグル | `Cmd+Alt+J` | `multi_workspace::ToggleWorkspaceSidebar` |
| サイドバーにフォーカス | `Cmd+Alt+;` | — |
| 選択範囲をコンテキストに追加 | `Cmd+>` | — |
| エージェントの変更をレビュー | `Shift+Ctrl+R` | — |
| 使用モデルの変更 | `Cmd+Alt+/` | — |
| インラインアシスト | `Cmd+Enter` | — |

> **コンテキスト依存の衝突に注意**: 一部のキーは「どのパネルにフォーカスしているか」で意味が変わる。例として `Ctrl+G` はエディタでは「行ジャンプ」だが、Agent Panel フォーカス時は **Thread History** を開く（`agents_sidebar::ToggleThreadHistory`）。`Cmd+N` も Agent Panel フォーカス時は新規スレッド作成になる。

---

## 2. 実際の開発業務のワークフロー（Zed × ClaudeCode）

本リポジトリの [ベストプラクティス](best-practices.md) が掲げる「**探索 → 計画 → 実装 → コミット**」の流れを、Zed の機能にマッピングする。Zed の利点は、この各フェーズが**エディタ内で完結し、差分レビューと Git 操作がネイティブ統合**される点にある。

### Step 0: 準備（LLM プロバイダ / エージェント選択）

1. Agent Panel を開く（`Cmd+Shift+A`）
2. 新規スレッドメニュー（`Cmd+Alt+Shift+N`）で **External Agent（Claude Code）** を選択する
   - 内蔵の **Zed Agent** と、ACP 経由の **External Agent** から選べる
   - JARVIS（ClaudeCode）を使う場合は External Agent を選ぶ
3. 必要に応じて使用モデルを切り替える（`Cmd+Alt+/`）

### Step 1: 探索（コンテキストを与える）

ClaudeCode 公式の「具体的なコンテキストを与える」原則（[best-practices.md §3](best-practices.md)）を、Zed では `@`-mention で行う。

- メッセージ欄で `@` を入力 → ファイル・ディレクトリ・シンボル・過去スレッド・skill・diagnostics を参照として添付できる
- エディタで範囲選択 → `Cmd+>` でその選択をコンテキストに追加
- 画像はエディタに直接ドラッグして添付（vision 対応モデル向け）

### Step 2: 計画

- プロンプトで「まず計画を立てて」と依頼し、実装方針を固める（ClaudeCode の Plan Mode 相当）
- 長い会話がコンテキスト上限に近づいたら、新規スレッドメニューの **「New From Summary」** で会話を圧縮して引き継ぐ（ClaudeCode の `/compact` 相当）

### Step 3: 実装と追従

- プロンプト送信時に `Cmd`（または `Ctrl`）を押しながら送ると、エージェントの作業を**自動追従（follow）**する（左下のクロスヘアアイコンでも切替可能）
- ツール使用インジケータを見ながら、エージェントがファイルを読み・編集する様子を確認する

### Step 4: 差分レビュー（Zed の強み）

エージェントが編集を行うと、Agent Panel が「どのファイルを・何ファイル・何行編集したか」を提示する。

- `Shift+Ctrl+R` で **Multibuffer のレビューペイン**を開く
- 変更を**ハンク単位で個別に accept / reject**、または一括で承認できる
- エディタネイティブの差分表示なので、ターミナルで `git diff` を読むより精度高くレビューできる

### Step 5: チェックポイントと巻き戻し

- エージェントが軌道を外れたら、**checkpoint** から変更を巻き戻せる（ClaudeCode の `/rewind` 相当）
- 応答に thumbs up/down で評価を返すこともできる

### Step 6: コミット

- レビュー承認後は、Zed の Git 機能、または Claude に commit → push → PR を依頼する（本リポジトリは [CLAUDE.md の Git/GitHub Workflow](../CLAUDE.md) に従い自走可能）

> **ハーネスとの接続**: 主観評価が必要な UI/UX や長時間タスクでは、§3 の Parallel Agents で「実装スレッド」と「レビュー（評価器）スレッド」を分離すると、[harness.md](harness.md) の Generator / Evaluator 分離を Zed 上で再現できる。

---

## 3. 複数プロジェクトを Zed で起動する（Parallel Agents）

> 本セクションは 3 ソース（zed.dev / DeepWiki `zed-industries/zed` / Context7 の docs ソース）で裏取り済みである。

### 3.1 結論: プロジェクトを分けなくても複数セッションは並行できる

Zed には **Parallel Agents** という専用機能があり、「複数のエージェントスレッドとターミナルスレッドを同時並行で実行でき、**各スレッドが独立した agent・コンテキストウィンドウ・会話履歴を持つ**」。

したがって「複数プロジェクトを別々に立ち上げてセッションを分ける」必要はなく、**同一プロジェクト内でも複数スレッドを並行**できる。プロジェクトを分けるのは「別リポジトリを扱う場合」に限られる。

### 3.2 用語の整理（混同しやすい 2 つのビュー）

| ビュー | 仕様 | 開き方 |
|--------|------|--------|
| **Threads Sidebar** | スレッドを**プロジェクト別にグループ化**して表示（各プロジェクトにセクションヘッダー）。時系列ソートではない | `Cmd+Alt+J`（`ToggleWorkspaceSidebar`） |
| **Thread History** | アーカイブ含む**全スレッドを保持**するビュー | 時計アイコン（`agents_sidebar::ToggleThreadHistory`） |

Threads Sidebar には、エージェントスレッド・External Agent スレッド・ターミナルスレッドが**アイコンで区別されて共存**する。

### 3.3 スレッドの操作

| 操作 | 方法 |
|------|------|
| 新規スレッド | `Cmd+N`（Agent Panel フォーカス時） |
| 切り替え | サイドバーでクリック、または `Ctrl+Tab` / `Ctrl+Shift+Tab` で巡回 |
| サイドバーにフォーカス | `Cmd+Alt+;` |
| サイドバー内でスレッド検索 | サイドバーフォーカス時に `Cmd+F` |
| アーカイブ | スレッドにホバー → アーカイブアイコン、または `Shift+Backspace`（実行中はアーカイブ不可） |
| 復元 | Thread History で対象をクリック（削除された Git worktree も自動復元される） |
| 完全削除 | Thread History でゴミ箱アイコン（会話履歴と worktree データも削除） |

### 3.4 複数プロジェクトを 1 つのサイドバーで扱う

- サイドバー下部の**フォルダアイコン**でプロジェクトを追加する
- 最近のプロジェクトがポップオーバーに表示される（ローカル / リモート両対応）
- **マルチルートプロジェクト**: プロジェクト作成時に複数フォルダを選ぶと、1 スレッドで横断作業できる

### 3.5 ⚠️ Git worktree 分離（並行編集の競合回避）

複数スレッドが**同じファイルを並行編集すると競合する**。Zed はこれを worktree 分離でネイティブに解決する（公式の [サブエージェント（日本語版）](https://code.claude.com/docs/ja/sub-agents)の `isolation: worktree` と同じ思想）。

- タイトルバーの**プロジェクトピッカー右隣の worktree ピッカー**で、worktree の切替・新規作成（detached HEAD）ができる
- worktree とリンクしたスレッドは、その main worktree のプロジェクト配下にグループ表示される
- `create_worktree` トリガーの **Task hook** で、worktree 作成時の初期化処理を自動化できる（環境変数 `ZED_WORKTREE_ROOT` / `ZED_MAIN_GIT_WORKTREE` が利用可能）
- スレッドをアーカイブすると Git 状態は保持しつつディスク上の worktree を削除し、復元時に再構築する

> **Claude の自走運用との噛み合わせ**: 本リポジトリは Claude が git/PR を自走する。実装スレッドを 2 本以上並行させ、同一ファイルに触れる可能性がある場合は worktree 分離を推奨する。Zed 側がスレッドのライフサイクルと worktree を連動管理するため、手動の `git worktree` 管理より安全である。

### 3.6 推奨される並行ワークフロー（公式）

1. **プロジェクト準備**: サイドバーの Add Project で対象プロジェクトを開く
2. **分離戦略**: 同一ファイルを編集しうるスレッドには個別の Git worktree を作る
3. **エージェント割り当て**: スレッドごとに異なるエージェントを割り当てる（1 本は Zed Agent、別は External Agent 等）
4. **並行実行**: 1 本目にプロンプトを送り、完了を待たずに 2 本目で別タスクを開始する
5. **進捗監視**: `Ctrl+Tab` のスレッドスイッチャーで並行作業の進捗を確認する
6. **履歴管理**: 完了したスレッドをアーカイブし、変更は通常の Git ワークフローでレビュー・マージする

### 3.7 既存 ClaudeCode セッションのインポート

External Agent（Claude Code 等）がインストール済みなら、Zed は既存スレッドを検出する。Thread History ツールバーの**インポートアイコン**で、既存の ClaudeCode スレッドを Zed の Thread History に取り込める（※全 External Agent がインポート対応とは限らない）。

### 3.8 Claude-W（ターミナル＋ git worktree）運用との比較

> 追記: 2026-06-18。「Zed のパラレル開発は設計に含まれているのか？」という問いへの回答として、Context7（`/websites/zed_dev`）と DeepWiki（`zed-industries/zed`）で一次情報を再確認した結果をまとめる。

**結論**: Zed のパラレル開発は単なる「git worktree サポート」ではなく、**AI Agent との統合を前提に設計された "Parallel Agents" 機能**として一級市民扱いされている。Claude-W 運用で人力管理していた worktree のライフサイクルが、Zed では Thread と連動してネイティブに管理される。

| 観点 | Claude-W（ターミナル + git worktree） | Zed（Parallel Agents） |
|------|----------------------------------------|------------------------|
| worktree 作成 | CLI / shell スクリプトで明示 | タイトルバーの worktree ピッカー / `git::Worktree` アクション |
| HEAD 状態 | 任意（人力で detach 等を選ぶ） | **新規 worktree は detached HEAD**（ブランチ誤共有の防止） |
| Agent との結びつき | セッション = ディレクトリ単位で人間が管理 | Thread と worktree が紐づき自動管理（Threads Sidebar でグルーピング） |
| 並行スレッド管理 | tmux / 複数ターミナルウィンドウで人力 | Threads Sidebar に一元化（`Ctrl+Tab` で巡回） |
| 後片付け | 人力で `git worktree remove`（`temp/` が積もりがち） | Thread をアーカイブすると Git 状態保持のまま自動削除、復元時に再構築 |
| セットアップ自動化 | スクリプトを別途用意 | `create_worktree` Task hook（環境変数 `ZED_WORKTREE_ROOT` / `ZED_MAIN_GIT_WORKTREE` 利用可） |
| マルチプロジェクト | ターミナルタブ単位で分離 | 1 ウィンドウに複数プロジェクトを Add Project でき、レイアウト・thread 履歴も保持 |

### 3.9 ⚠️ Zed の MCP 経由で ClaudeCode を起動している場合の留意点

Zed の Parallel Agents / Threads Sidebar / worktree ライフサイクル管理は、Zed 公式ドキュメント上は **Zed の Agent Panel（Zed 内蔵 AI / 各種プロバイダ / ACP External Agent）を前提とした設計**である。

- 本リポジトリの推奨構成（**ACP 経由で ClaudeCode を External Agent として動かす**）であれば、§3.5–3.7 の機能はすべて適用される
- 一方、**Zed の MCP 経由で外部の `claude` CLI を起動する構成**（Zed をホストとしたサブプロセス起動）では、Threads Sidebar / worktree isolation のライフサイクル管理にどこまで乗るかが公式に明示されていない（DeepWiki も「Claude Code」固有の挙動への言及なしと回答）
- **推奨**: パラレル開発の恩恵を最大化したい場合は、ClaudeCode は ACP External Agent として接続する（§2 / §3 の構成）。MCP 経由起動はあくまで補助的な用途に留める

参考一次情報:
- [Zed Docs — Parallel Agents](https://zed.dev/docs/ai/parallel-agents)
- [Zed Docs — Agent Panel § Worktree Isolation](https://zed.dev/docs/ai/agent-panel)
- [Zed Docs — All Actions（`git::Worktree`）](https://zed.dev/docs/all-actions)

---

## 4. 推奨運用（まとめ）

> ここのキーは Zed の既定である。自分の keymap.json での実際のキーは [zed-shortcuts.md](zed-shortcuts.md) にまとめている。

本リポジトリ・JARVIS の運用文脈での推奨スタイル。

- **タブ（ワークスペース）= リポジトリ単位**で開く
- **同一リポジトリ内は `Cmd+N` で用途別スレッドを並行**（実装・調査・レビューを分ける）
- **切替は `Cmd+Alt+J`（サイドバー）と `Ctrl+Tab`（巡回）**
- **同一ファイルを並行編集する実装は worktree 分離**
- **差分レビューは `Shift+Ctrl+R` の Multibuffer** でハンク単位に承認

---

## 関連ドキュメント

- [使用ツールスタック](tool-stack.md) — Zed を含む開発環境
- [ClaudeCode のベストプラクティス](best-practices.md) — 探索→計画→実装の原則（本ガイド §2 の土台）
- [ハーネス設計ガイド](harness.md) — Generator / Evaluator 分離（Parallel Agents で再現）
- 公式の [サブエージェント（日本語版）](https://code.claude.com/docs/ja/sub-agents) — `isolation: worktree`（Zed の worktree 分離と同思想）
- [Zed Docs — Agent Panel](https://zed.dev/docs/ai/agent-panel)（公式一次情報）
- [Zed Docs — External Agents (ACP)](https://zed.dev/docs/ai/external-agents)（公式一次情報）
- [Zed Docs — Parallel Agents](https://github.com/zed-industries/zed/blob/main/docs/src/ai/parallel-agents.md)（公式一次情報）
