# Skills の Progressive Disclosure（段階的開示）パターン

> この doc は、公式の説明は公式のドキュメントに任せ、自分の判断・実測・運用だけを書く。公式: [Claude をスキルで拡張する](https://code.claude.com/docs/ja/skills)
> 最終更新: 2026-12-13

Progressive Disclosure の仕組みと SKILL.md の書き方は公式に任せる。公式は SKILL.md を 500 行未満に保つよう勧め、[anthropics/claude-plugins-official の plugin-dev スキル](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/plugin-dev/skills/skill-development/SKILL.md) は英語で 1,500〜2,000 words を勧めている。この doc には、それを日本語のスキルに当てはめるときの目安と、分割するかどうかの判断、本リポジトリでの実践例を書く。

---

## 日本語での目安

英語の 1,500〜2,000 words は日本語に換算すると概ね **150〜250 行**程度に相当する（日本語はスペース区切りでないため、行数で管理する方が実用的である）。Progressive Disclosure パターンを適用する場合は **200 行以下** を目安とする。

| パターン | SKILL.md の目安 |
|---------|----------------|
| 単一ファイル（小規模スキル） | 500 行以下 |
| Progressive Disclosure 適用 | **200 行以下** |

### references/ のファイルサイズ

references/ 内の個々のファイルにも上限の意識は必要である。1 ファイルあたり **500 行以下** を目安にする。それを超える場合はさらにファイルを分割する。

---

## 分割するときに守ること

- **情報を重複させない**: SKILL.md と references/ に同じ情報を書かない。1 箇所にだけ置く（SKILL.md にテンプレートの要約、references/ に全文、のように分けると同期がずれる）。迷ったら references/ に置き、SKILL.md には「〜は references/xxx.md を参照」の一文だけを書く
- **分けてもコンテキストは減らない**: 分割で軽くなるのは初期ロードだけで、Claude が references/ を読んだ時点でその分は消費される。利点は、読まずに済む場合があること、SKILL.md の手順が見通しやすくなること、ファイル単位で保守できること

## 適用判断フローチャート

すべてのスキルに Progressive Disclosure を適用する必要はない。

```
SKILL.md の行数が 200 行を超えそうか？
├─ No → 単一ファイルで十分
└─ Yes → 以下を確認
    ├─ テンプレート・出力形式の定義が含まれるか？
    │   └─ Yes → references/template.md に分離
    ├─ 詳細なリファレンス・仕様書が含まれるか？
    │   └─ Yes → references/ に分離
    ├─ 出力品質を安定させたいか？
    │   └─ Yes → examples/ に出力例を追加
    └─ 上記すべて No → SKILL.md を簡潔に書き直せないか検討
```

### Progressive Disclosure が有効なスキルの種別

| スキル種別 | Progressive Disclosure | 理由 |
|-----------|:---:|------|
| リファレンス型（小規模） | 不要 | SKILL.md 自体が短い |
| リファレンス型（大規模） | **有効** | API 仕様・パターン集を references/ に分離 |
| タスク型（出力テンプレートあり） | **有効** | テンプレートを references/ に分離 |
| タスク型（シンプル） | 不要 | 手順だけなら SKILL.md で完結 |
| ガードレール型 | 不要 | 判定ルールは SKILL.md に直接書く方が明確 |
| ビジュアル出力型 | **有効** | スクリプト・テンプレートを scripts/ と references/ に分離 |

---

## 実践例: report-session スキル

本リポジトリの `report-session` スキルを例に、単一ファイルから Progressive Disclosure への変換を示す。

### Before（単一ファイル）

```
report-session/
└── SKILL.md    ← 284 行（手順 + テンプレート + エラーハンドリングが混在）
```

テンプレート部分（約 130 行）が SKILL.md の半分近くを占め、手順の見通しが悪い。

### After（Progressive Disclosure 適用）

```
report-session/
├── SKILL.md                  ← 約 150 行（手順の核心のみ）
│   ├── frontmatter
│   ├── Absolute Rules
│   ├── 引数の解釈
│   ├── Phase 1: 情報収集（git コマンド手順）
│   ├── Phase 2: 差分分析
│   ├── Phase 3: レポート生成（ファイル命名 + template への参照）
│   └── エラーハンドリング
├── references/
│   └── report-template.md    ← 出力テンプレート全文（セクション 0〜9）
└── examples/
    └── sample-report.md      ← ダミーデータによるレポート出力例
```

SKILL.md 内のテンプレート参照箇所:

```markdown
## Phase 3: レポート生成

[references/report-template.md](references/report-template.md) のテンプレートに従ってレポートを生成する。
出力例は [examples/sample-report.md](examples/sample-report.md) を参考にする。
```

---

## 関連ドキュメント

- [ClaudeCode SubAgents ガイド](sub-agents.md) — サブエージェントの設計
- [ClaudeCode のベストプラクティス](best-practices.md) — 公式ベストプラクティス
- [Claude をスキルで拡張する](https://code.claude.com/docs/ja/skills) — 公式 Skills ドキュメント
- [プラグインの概要](https://code.claude.com/docs/ja/plugins) — Skills のパッケージング・配布（公式）
