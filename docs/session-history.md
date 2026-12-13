# ClaudeCode セッション履歴と `--resume`（ディレクトリリネーム手順含む）

> この doc は、公式の説明は公式のドキュメントに任せ、自分の判断・実測・運用だけを書く。公式: [セッションの管理](https://code.claude.com/docs/ja/sessions)
> 最終更新: 2026-12-13

この doc の中心は、2026-06-08 のディレクトリリネーム事故から作った **プロジェクトディレクトリを安全にリネームする手順（§3）** と、その前提として実機で確かめた事実である。公式 docs に明記がない実機検証ベースの事実には「実証」と書き、§6 で公式との区別をまとめる。

---

## 1. JSONL ストアについて実機で確かめたこと

### encoded-cwd の導出で踏んだ罠

transcript は `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl` に置かれる（[セッションの管理](https://code.claude.com/docs/ja/sessions)）。`<encoded-cwd>` の導出では次の 2 点で手作業の導出が外れる。

- **`/` だけの置換ではない**（2026-08-12 訂正）。`.` や `_` などの記号も `-` になるため、**ドットやアンダースコアを含むディレクトリ名では `tr '/' '-'` による導出が一致しない**。§3 の runbook は `tr -c '[:alnum:]' '-'` で導出する
- **変換後の名前が 200 文字を超える場合、200 文字に切り詰めたうえでフルパスのハッシュが付加される**（2026-09-03 追記）。深いパスでは `tr -c '[:alnum:]' '-'` による導出も一致しないため、実ディレクトリを `ls ~/.claude/projects/` で直接探す

### JSONL の中身（絶対パスを持つフィールド）

各 JSONL は 1 行 = 1 イベントの JSON（`type` 別に `user` / `assistant` / `system` / `summary` 等）。リネーム時に問題になる「絶対パスを保持するフィールド」は次のとおり。

| フィールド | 内容 | リネーム時の影響 |
|---|---|---|
| `cwd` | そのイベント時点の作業ディレクトリ（絶対パス） | **`--resume` の突合キー。置換漏れすると履歴がピッカーから消える** |
| `timestamp` | イベントの ISO8601 時刻 | パスを含まない。`X ago` 表示の復元に使える（§3） |
| `gitBranch` | git ブランチ名 | パスを含まない |
| `head_at_capture` / `baseline_sha` 等 | git 状態（SHA・ファイル名のみ） | **絶対パスは保持しない** |

> **重要（実証）**: 絶対パスを保持しているのは事実上 `cwd` のみ。`head_at_capture` 等の git 系フィールドは SHA・ファイル名だけで絶対パスを持たない。したがってリネーム時に整合を取るべき本質的なフィールドは `cwd` である（2026-06-08 実機確認 + DeepWiki `anthropics/claude-code`）。
>
> ⚠️ **再検証が要る（2026-11-01 追記）**: v2.1.300 以降、transcript は**各 API リクエストの system prompt・tools・parameters も記録する**（CHANGELOG v2.1.300「Changed local session transcripts to also record each API request's system prompt, tools and parameters」）。公式 [Prompt caching](https://code.claude.com/docs/en/prompt-caching) によれば system prompt には auto memory のパス（`~/.claude/projects/<project>/memory/` 配下）が埋め込まれ、会話の冒頭では作業ディレクトリが告知される。このため v2.1.300 以降の JSONL では `cwd` 以外にも絶対パス・encoded 形のパスが現れる可能性が高い。上の「事実上 `cwd` のみ」は v2.1.300 より前の JSONL での実証であり、新しい JSONL では実機で確かめていない。**§3 の runbook は影響を受けない**: step 4 の `perl` はフィールドを問わずファイル全体の `$OLD` / `$OLD_ENC` を置換し、step 5 もファイル全体を grep するため、新しい記録に含まれる旧パスも置換・検出される。

### JSONL を直接パースする判断

公式 [Manage sessions](https://code.claude.com/docs/en/sessions) は、transcript の JSONL 形式について「**internal to Claude Code and changes between versions**」と明記し、内容を機械処理する場合は **`/export`** やスクリプトインターフェース経由を使うよう推奨している。

**本リポジトリはこれを承知の上で直接パースを採用している**。`/report-session` `/handoff` `copy-session-path` は、`/export` では取れない粒度（subagent の transcript、tool_use id の親子関係、effort level、tool-results への退避ファイル）を扱うため、現時点で代替手段がない。

**その代わり、次のリスクを受け入れている**:

- ClaudeCode のアップデートで**予告なくスキーマが変わりうる**（実際、v2.1.208 の backup 剪定・v2.1.212 の effort 記録・v2.1.219 の nested subagent キー付けでフィールドは変化してきた）
- 解析スクリプトは**壊れる前提**で書く（未知フィールドを無視し、`errors=replace` でデコードし、dict / str の型ガードを入れる）

**公式仕様に依拠したい場合は `/export` を使う**。「壊れても自分で直せる範囲か」で選択する。

### 保持期間についての判断

transcript は既定 30 日で自動削除される（設定キー `cleanupPeriodDays`。[設定ファイルと優先順位](https://code.claude.com/docs/ja/settings)）。**長期保全したい記録は 30 日以内に別の場所へ退避する必要がある**。本リポジトリの `/report-session` `/handoff` のように「セッションの内容を成果物として残す」運用は、この保持期間があるからこそ意味を持つ。

---

## 2. `--resume` のピッカーと、runbook の前に検討する手段

### 実証した表示ルール

ピッカーの絞り込み（現在の worktree、`Ctrl+W` / `Ctrl+A` での拡大など）は公式 [セッションの管理](https://code.claude.com/docs/ja/sessions) に書かれている。公式に記述がなく、実機で確かめたルールは次の 2 つである。

| ルール | 種別 | 内容 |
|---|---|---|
| **アクティブセッション除外** | 実証 | 現在稼働中（書き込み中）のセッションはピッカーから除外される。複数の Zed タブ等を同時に開いていると、それら全てが候補から外れる。**2026-08-12 時点の公式 docs にこの記述は見当たらず**（background セッションはむしろ `bg` マーク付きで表示される）、種別を「公式/実証」から**実証**へ格下げした |
| **`X ago` の表示順** | 実証 | 表示の新しさ順は**ファイルの mtime 起源**。一括書き換えで mtime が揃うと全件が同じ `X ago` になる（2026-06-08 実機確認） |

### 「ファイルはあるのに履歴が出ない」の典型原因

`~/.claude/projects/<encoded>/` に JSONL が物理的に存在するのにピッカーが空 → **JSONL 内の `cwd` が現在の cwd と一致していない**ことをまず疑う。ディレクトリリネーム後に最も起きやすい（§3 / §5）。

### runbook の前に検討する公式の手段

§3 の runbook は「リネーム後もピッカーに出す」ための整合作業である。会話を取り戻すだけなら、次の公式の手段で足りることが多い。

- **`claude --resume <session-id>`**: v2.1.223 以降はマシン全体がスコープで、どのディレクトリからでも再開できる。**ID 直指定での復元自体はリネーム前後を問わず可能**である。⚠️ 別プロジェクト側で ID が解決されるのは、その ID の transcript を持つプロジェクトがちょうど 1 つのときだけで、手でコピーした重複があると `No conversation found with session ID` になる（2026-10-11 追記）。§3 の runbook は履歴ディレクトリを `mv` で移し、バックアップを `~/.claude/projects/` の外に置くため、この条件には抵触しない
- **`claude --resume <transcript-path>`**: `.jsonl` の絶対パスを渡すと、`cwd` 突合や encoded-cwd の一致に依存せずに再開できる。§5 のトラブル時の確認手段にもなる（[CLI リファレンス](https://code.claude.com/docs/ja/cli-reference)）
- **`CLAUDE_CODE_PROJECT_DIR_NAME`**（v2.1.234〜）: `CLAUDE_CONFIG_DIR` と併用すると、起動リポジトリに関係なく `<config dir>/projects/<その名前>/` を使う。ディレクトリ名が履歴の置き場に影響しなくなるため、**§3 の runbook の代替手段**になる。`CLAUDE_CONFIG_DIR` 未設定時は無視され、settings の `env` ブロックからは設定できない（[環境変数](https://code.claude.com/docs/ja/env-vars)）

---

## 3. プロジェクトディレクトリを安全にリネームする手順（runbook）

ディレクトリ名を変えるときは、以下の **5 ステップを必ずセットで実施する**。1 つでも欠けると `--resume` ピッカーが壊れる。`$OLD` / `$NEW` は環境に合わせて置き換える。

```bash
OLD="/abs/path/to/old-name"
NEW="/abs/path/to/new-name"
# ClaudeCode は「非英数字」を '-' に置換する。'/' だけでなく '.' '_' 等も対象になる
# printf を使う（echo だと末尾改行まで '-' に変換されてしまう）
OLD_ENC="$(printf '%s' "$OLD" | tr -c '[:alnum:]' '-')"   # 例: -abs-path-to-old-name
NEW_ENC="$(printf '%s' "$NEW" | tr -c '[:alnum:]' '-')"
# 導出結果が実在するか必ず確認する（一致しない場合は ls で実物を探して手で指定する）
ls -d "$HOME/.claude/projects/$OLD_ENC" || echo "encoded 名が一致しない。ls ~/.claude/projects/ で実物を確認せよ"

# 0. 該当プロジェクトの ClaudeCode セッションを全て終了する
#    （pgrep -x claude では他プロジェクトの claude も拾うため、lsof で cwd を確認して個別判定する。§4 参照）

# 1. バックアップ（mtime 保持のため -p を必ず付ける。再実行・複数プロジェクトでの上書きを防ぐためサブディレクトリを明示）
mkdir -p ~/claude-migrate-backup-projects
cp -Rp ~/.claude/projects/"$OLD_ENC" ~/claude-migrate-backup-projects/"$OLD_ENC"

# 2. プロジェクトフォルダ自体をリネーム
mv "$OLD" "$NEW"

# 3. エンコード済み履歴ディレクトリをリネーム
mv ~/.claude/projects/"$OLD_ENC" ~/.claude/projects/"$NEW_ENC"

# 4. JSONL 内部の絶対パス + エンコード形を再帰置換（perl で GNU/BSD 非依存）
find ~/.claude/projects/"$NEW_ENC" -type f \( -name '*.jsonl' -o -name '*.txt' -o -name '*.md' \) -exec \
  perl -pi -e "s|\Q$OLD\E|$NEW|g; s|\Q$OLD_ENC\E|$NEW_ENC|g" {} +

# 5. 検証: 旧パス（絶対パス + エンコード形）を含むファイルが 0 件であること
#    basename だけで grep すると会話本文中の旧ディレクトリ名に誤マッチするため、フルパス + エンコード形で検証する
#    -F（固定文字列）でパス中の '.' 等が正規表現メタ文字として誤マッチするのを防ぐ
grep -rlF -e "$OLD" -e "$OLD_ENC" ~/.claude/projects/"$NEW_ENC"
```

### 各ステップの根拠

| ステップ | 根拠 |
|---|---|
| step 1 で `-p` 必須 | バックアップを「ロールバック元」として機能させるため。macOS デフォルトの `cp -R` は mtime を保持しないため、`-p` なしだと後述の mtime 復元にバックアップが使えなくなる |
| step 3（ディレクトリ rename） | エンコード形ディレクトリはプロジェクトのグループ化（並列読み込みの単位）に使われる。ここを揃えないとそもそも新パス配下に履歴が現れない |
| step 4 で `perl` を使う | BSD sed（`sed -i ''`）と GNU sed（`sed -i'<suffix>'`）で `-i` 構文が**非互換**。`perl -pi -e` は macOS / Linux どちらでも同一挙動。`\Q...\E` でパスを正規表現リテラルとして扱い、`.`（任意 1 文字）などのメタ文字を自動クオートして誤マッチを防ぐ（区切り文字に `\|` を使うため `/` のエスケープは不要） |
| step 4 でエンコード形も置換 | JSONL 内には絶対パスだけでなく `-Users-...` 形式の encoded path 文字列も含まれることがあるため |
| step 5 の grep 検証 | フルパス（`$OLD`）+ エンコード形（`$OLD_ENC`）で検証する。`basename "$OLD"` 単体だと会話本文中の旧ディレクトリ名（過去の grep コマンドやテキスト引用）に誤マッチして偽陽性が出るため。0 件にならない場合は `cwd` フィールドだけを Python / jq で抜き、実際の置換漏れか会話本文の引用かを切り分ける |

### `X ago` 表示の修復（mtime 復元）

step 4 の置換後、ピッカーで全セッションが「2 minutes ago」に揃う現象が起きる。`perl -pi` の atomic rename でファイル mtime が書き換え時刻に統一されるためである。各 JSONL の最終 `timestamp` フィールドから mtime を戻す。

```python
import os, json, glob, calendar
from datetime import datetime

DIR = os.path.expanduser('~/.claude/projects/-abs-path-to-new-name')  # ← この文字列を上の bash の $NEW_ENC の値（フルパス）に置き換える。例: ~/.claude/projects/-Users-yoshi-work-dev-my-projects-jarvis
for f in glob.glob(os.path.join(DIR, '*.jsonl')):
    last_ts = None
    with open(f, encoding='utf-8', errors='replace') as fh:
        for line in fh:
            try:
                t = json.loads(line).get('timestamp')
                if t:
                    last_ts = t
            except Exception:
                pass
    if not last_ts:
        continue
    # Python 3.9+ 前提。Z サフィックスのみ除去して naive な UTC datetime を得る（rstrip は複数文字を誤除去しうる）
    dt = datetime.fromisoformat(last_ts.removesuffix('Z'))
    epoch = calendar.timegm(dt.timetuple()) + dt.microsecond / 1e6
    os.utime(f, (epoch, epoch))
```

これは mtime のみの操作で内容には触れないため、不可逆な書き換えではなく安心して実行できる。

### 推奨：修正は別プロジェクトのセッションから実行する

リネーム対象ディレクトリに常駐するセッションは、自身の JSONL を書き込み続けるため置換対象と競合する。**修正は別ディレクトリのセッションから実行する**のが最も安全（実証で競合なく完了）。

---

## 4. やってはいけないこと（アンチパターン）

| アンチパターン | 理由 | 対処 |
|---|---|---|
| `~/.claude/history.jsonl` を書き換える | (1) resume ピッカーは参照しない（プロンプト入力履歴。上矢印・Ctrl+R・`!` 補完に使う）。(2) **全プロジェクト共通の単一ファイル**で、他プロジェクトの稼働 claude が追記中の可能性が常にある。`perl -pi` の atomic rename と書き込み中 fd の競合で、他プロジェクトの履歴末尾が欠ける原理リスクがある | 置換対象に含めない。旧パスはプロンプト履歴（Ctrl+R 検索等）に残るが resume には無関係。気になるなら全 claude 停止時に別タスクとして実施 |
| `sed -i ''` ワンライナーをそのままコピペ | BSD / GNU で `-i` 構文が非互換でハマる | `perl -pi -e` を使う |
| `pgrep -x claude` だけで安全装置を組む | プロセス名は全プロジェクト共通なので、無関係な claude を「稼働中」と誤検知して永遠に通らない | `lsof -p <PID>` で実 cwd を取って判定する（下記） |

```bash
# 安全装置: 対象プロジェクト配下で稼働中の claude だけを検出する
# step 0（リネーム前）に実行するため、稼働中セッションの cwd は $OLD。リネーム後に実行する場合に備え $NEW も併せて判定する
for pid in $(pgrep -x claude 2>/dev/null); do
  cwd=$(lsof -p "$pid" 2>/dev/null | awk '$4=="cwd"{print $NF}' | head -1)
  case "$cwd" in
    "$OLD"|"$OLD"/*|"$NEW"|"$NEW"/*) echo "ERROR: 対象プロジェクト配下に claude (PID=$pid, cwd=$cwd) が稼働中"; exit 1 ;;
  esac
done
```

---

## 5. トラブルシュート

| 症状 | 原因 | 対処 |
|---|---|---|
| リネーム後、`claude --resume` の一覧が空（ファイルは存在する） | JSONL 内の `cwd` が旧パスのまま | §3 step 4 の `perl -pi` で `cwd` を再置換。`cwd` だけ抜いて確認: `grep '"cwd"' <id>.jsonl \| head`。置換前に会話だけ取り戻したい場合は `claude --resume <transcript-path>`（`.jsonl` の絶対パス）で直接再開できる |
| `--resume <id>` 直指定は通るのにピッカーに出ない | 同上（直指定は `cwd` フィルタを迂回するため成功する） | 同上 |
| 置換後にピッカー全件が同じ `X ago` になる | 一括書き換えで mtime が統一された | §3 の mtime 復元スクリプトを実行 |
| 修正スクリプトの安全装置が永遠に通らない | `pgrep -x claude` が他プロジェクトの claude を誤検知 | §4 の `lsof` ベース判定に置き換える |
| **Zed（ACP）で開いたセッションが `--resume` に出ない** | **主因は「アクティブセッション除外」**。Zed/ACP セッションも同じストアに通常の JSONL として保存され resume 適格。ACP であること自体は無関係 | 当該 Zed スレッドを終了してから `claude --resume`、または `claude --resume <id>` で直指定。詳細は下記 |

### Zed（ACP）セッションが `--resume` に出ない件の補足

Zed は `claude` CLI を直接起動せず、ACP アダプタ（`@zed-industries/claude-agent-acp`）経由で Claude Code を動かす。ただし**実機検証では、ACP セッションも CLI セッションと同一形式の JSONL を同じ project dir に書き込んでおり、resume 適格**だった（`version` / `userType` / トップレベルキー / `cwd` が CLI セッションと一致）。

したがって「ACP だから出ない」は誤りで、出ない主因は **そのセッションが現在アクティブ（書き込み中）でピッカーから除外されている**こと。Zed の複数タブを同時に開いている場合、それら全てが候補から外れる。

> なお Zed 公式が「resuming threads from history は not yet available」と記すのは [Zed の Agent Panel（スレッド履歴 UI）](https://zed.dev/docs/ai/external-agents)の話であり、**CLI の `claude --resume` とは別レイヤー**。CLI 側のストアには正常に残る。

---

## 6. 公式仕様 vs 実証知見の対応表

本 doc の主張のうち、どこまでが公式 docs 由来で、どこからが実機検証由来かを明示する。

| 主張 | 区分 | 根拠 |
|---|---|---|
| transcript は `~/.claude/projects/<encoded>/<id>.jsonl` に保存 | 公式 | [Manage sessions](https://code.claude.com/docs/en/sessions) |
| ピッカーは現在の作業ディレクトリで絞り込む | 公式 | [Manage sessions](https://code.claude.com/docs/en/sessions) |
| 絞り込みは JSONL 内の `cwd` フィールドで行う | 公式（DeepWiki 経由で明文化） | DeepWiki `anthropics/claude-code` |
| `history.jsonl` は resume に参照されない（プロンプト入力履歴。上矢印・Ctrl+R・`!` 補完用） | 公式（DeepWiki 経由） | DeepWiki `anthropics/claude-code` |
| `cwd` 以外に絶対パスを持つフィールドは無い | 実証（**要再検証**） | 2026-06-08 実機確認（60 本の JSONL 走査）。v2.1.300 から transcript が各 API リクエストの system prompt（auto memory のパスを含む）も記録するため、v2.1.300 以降の JSONL には当てはまらない可能性が高い（2026-11-01 追記、実機での再検証は未実施）。§3 の `perl` 全置換はファイル全体を対象にするため影響を受けない |
| `X ago` 表示は mtime 起源 | 実証 | 一括書き換えで全件 "few minutes ago" に統一されたことから |
| ACP（Zed）セッションも CLI と同形式で resume 適格 | 実証 | 本セッションの JSONL を CLI セッションと構造比較（`version` 2.1.165 / `userType` external 等が一致） |
| BSD/GNU sed の `-i` 非互換で置換漏れが起きる | 実証 | 当初の `rename_jarvis_dir.sh` が GNU sed 環境で step 4 以降を実行できなかった |

---

## 関連ドキュメント

- [メモリ（CLAUDE.md）ガイド](memory.md) — `~/.claude/projects/<encoded>/memory/` の Auto Memory ストア
- [Zed エディタ活用ガイド](zed.md) — ACP ホストとしての Zed・スレッド履歴
- 実機検証: 2026-06-08、`JARVIS-aka-AIdentity` → `jarvis` ディレクトリリネーム事例（インシデント記録は `docs/report/` 配下・gitignore）
