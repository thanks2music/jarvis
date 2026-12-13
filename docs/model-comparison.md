# Claude モデル別トークン消費とプラン制限

> この doc は、公式の説明は公式の日本語版に任せ、自分の判断・実測・運用だけを書く。公式: [モデル概要](https://platform.claude.com/docs/ja/about-claude/models/overview) / [料金](https://platform.claude.com/docs/ja/about-claude/pricing) / [モデル設定](https://code.claude.com/docs/ja/model-config) / [コストを効果的に管理する](https://code.claude.com/docs/ja/costs)
>
> 最終更新: 2026-12-13

## 1. サブスクプランでの weekly limit の消費速度

公式のサポート記事 [Claude Fable 5 promotional access](https://support.claude.com/en/articles/15424964-claude-fable-5-promotional-access) は、Fable 5 が weekly limit を他のモデルより速く消費すると書いている（「uses it faster than other Claude models」）。

### 1.1 「速く消費する」の内訳(推測)

公式は倍率を明示していないが、tokenizer 世代差・per-token 単価・thinking の量の 3 つの軸を組み合わせると次のように分解できる。

```
Fable 5 の 1 リクエスト当たりの weekly-limit 消費量 ≒
   トークン数(tokenizer 世代差で +30%)
 × 単価係数(Opus 4.8 の 2 倍相当)
 × 思考量(Adaptive thinking always on による思考トークン増)
```

Sonnet 5 と比べれば、単価差だけで **入力 5.0 倍・出力 5.0 倍** の消費速度差が生じる（$10 / $50 対 $2 / $10。2026-09-03 訂正: 旧記述の 3.3 倍は実施されなかった値上げ後の $3 / $15 を基準にした誤りだった）。ここに tokenizer と思考トークンが加わるため、公式が「uses it faster」と一言で片付けているのは妥当である。

## 2. Claude Code での実務上の使い分け

### 2.1 モデル選択の指針

| 用途 | 推奨モデル | 理由 |
|---|---|---|
| 通常のコーディング / 小規模 PR / コードレビュー | **Opus 5.5** | 公式の第一候補(Models overview「If you're unsure which model to use, start with Claude Opus 5.5 for most workloads」)。Opus 5 より per-token で 20% 安く、既定 effort `medium` で Opus 5 の `high` と同等以上の結果を出すと公式 model-config は述べる。2026-10-11 更新: 以前は Opus 5 を推奨し、当時の公式文言「start with Claude Opus 5 for complex agentic coding and enterprise work」を引用していた |
| 長時間の自律エージェンティックタスク(数時間〜、大規模 migration) | **Opus 5.5** または **Fable 5.2** | 公式 overview は「Use Claude Fable 5.2 for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.5 at higher effort still fall short」とする。Opus 5.5($4 / $20)は Fable 5.2($8 / $40)の 0.5 倍の per-token 料金で済むため、まず Opus 5.5 を試すのが合理的。2026-12-13 更新: Fable 5.2(2026-11-09)を反映した。以前は Fable 5.1 を挙げ、当時の公式文言「Use Claude Fable 5.1 for demanding reasoning…」を引用し、0.4 倍としていた。さらに前は同じ理由で「まず Opus 5、足りなければ Fable 5」としていた |
| 高速レスポンスが必要なドラフト生成 / スニペット拡張 | **Sonnet 5.5** | $2 / $10 で Opus 5.5 の 0.5 倍。cache read は 2026-10-07 に $0.10 へ値下げされた。以前は Sonnet 5 を推奨していた(Sonnet 5 の $2 / $10 は恒久価格化済みで、9/1 の値上げは中止) |
| バッチ処理・簡易分類 / メタデータ抽出 | **Haiku 5.5** | prompt 100K 以下なら $0.10 / $0.50 で Haiku 4.5 の 10 分の 1。Haiku として初めて effort に対応した。100K 超は割増料金になる(公式: [料金](https://platform.claude.com/docs/ja/about-claude/pricing))。以前は Haiku 4.5($1 / $5、Extended thinking で複雑推論を部分的にカバー)を推奨していた |
| サイバー系の専門ワークロード | **Opus 4.8** 直接指定、または Cyber Verification Program / Project Glasswing 経由のアクセス | cybersecurity フラグで **Fable 5.1 / Fable 5 / Opus 5.5 / Opus 5 は Opus 4.8 に、Sonnet 5.5 は Sonnet 5 に fallback** される(公式: [拒否とフォールバック](https://platform.claude.com/docs/ja/build-with-claude/refusals-and-fallback))。公式は一般提供モデル(Opus 5.5 / Fable 5.1 / Sonnet 5.5)の cyber safeguard を「block most cyber work」と説明しており、検証済みの組織は 3 tier の CVP を申請できる([Expanding the Cyber Verification Program](https://www.anthropic.com/news/cyber-verification-program))。2026-10-11 更新: 以前は対象を「Fable 5 / Opus 5」とだけ書いていた。公式ベンチでは Opus 5 は cybersecurity exploitation で Mythos 5 に劣る(Opus 5 GA 時点の記録) |
| 生物・化学の専門ワークロード | Life Sciences Verification Program 経由のアクセス、または Mythos(Anthropic の verification programs(CVP など)で検証された組織のみ。2026-11-01 更新: 以前は「Project Glasswing 適格者のみ」と書いていた) | biology フラグで Fable 5.1 / Fable 5 / Opus 5.5 は Opus 5 に fallback されるが、**Opus 5 と Sonnet 5.5 は fallback されず refusal が確定する**(公式: [拒否とフォールバック](https://platform.claude.com/docs/ja/build-with-claude/refusals-and-fallback))。検証済みの life science 組織は LSVP を申請できる([Introducing the Life Sciences Verification Program](https://www.anthropic.com/news/life-sciences-verification-program)) |
| ZDR(zero data retention)下 | Opus 5.5 / Sonnet 5.5 / Opus 5 / Sonnet 5 / Opus 4.8 等 | Fable 5.1 / Fable 5 は **ZDR 非対応**(30-day retention。Anthropic が明示的に認めた場合を除く)。Opus 5.5 / Sonnet 5.5 / Sonnet 5 の ZDR 対応は公式アナウンスに明記がある([Introducing Claude Sonnet 5.5](https://www.anthropic.com/claude-sonnet-5-5) の「As with Opus 5.5 and Sonnet 5, Claude Sonnet 5.5 is available with zero data retention」) |

> **未確認(2026-12-13)**: 上の表のサイバー・生物・ZDR の行と、2.2 の Fable の利用枠は Fable 5.1 時点の記述のままで、Fable 5.2 での扱いはまだ確かめていない。

### 2.2 promotion 終了後(2026-07-20 以降)の運用

promotion が終了したため、Fable 5 の 50% 枠を前提とした運用は **Max / Ultra / Team premium seat** に限られる(公式: [Claude Fable 5 promotional access](https://support.claude.com/en/articles/15424964-claude-fable-5-promotional-access)。Ultra は 2026-10-30 に Max 20x から改称。それ以前の表記は「Max / Team premium seat のみ」)。

1. **既定は Opus 5.5** に置く(v2.1.280 以降は全プランの `default`)。Opus 5 より安く、Fable 5.2 の 0.5 倍(Fable 5.1 の 0.4 倍)の per-token 料金であるため、まず Opus 5.5 で足りるかを試す。
2. Fable(5.1 / 5)は「Opus 5.5 で足りなかった長時間タスク」に限定して投入する。Max / Ultra / Team premium seat なら weekly limit の 50% まで無償、Pro / Team standard seat は usage credits が必要。
3. 定型作業や lint 対応など軽量タスクは **Sonnet 5.5 / Haiku 5.5** に切替える。Opus 5.5 は既定が `medium` なので、さらに **effort を `low` に下げる**のも有効な節約手段になる(公式: [モデル設定](https://code.claude.com/docs/ja/model-config))。
4. **auto mode を併用する**(自分の運用)。長時間セッションで確認プロンプトが挟まると思考トークンを無駄にしがち。ただし公式は「Auto mode reduces permission prompts but does not guarantee safety」としており、安全性の保証ではない(公式: [権限モード](https://code.claude.com/docs/ja/permission-modes)。`docs/best-practices.md` §4「auto mode 詳細」も参照)。

> **履歴**: promotion 期間中(2026-07-01 〜 07-19)は「weekly limit の前半 50% を Fable 5 に振り分け、軽量タスクは Sonnet 5 / Haiku 4.5 に流す」という運用が推奨されていた。終了後も Max / Team premium seat では同じ配分が使えるが、Opus 5 の登場により「まず Opus 5」が先に来る点が変わった。
>
> **2026-10-11 更新**: 5.5 世代の登場に合わせて 1〜3 を書き換えた。以前は「既定は Opus 5 / Fable 5 は Opus 5 で足りないタスクに限定 / 軽量タスクは Sonnet 5・Haiku 4.5、Opus 5 は effort を `low` / `medium` に下げる」としていた。

## 関連ドキュメント

- [ClaudeCode のベストプラクティス](best-practices.md) — 世代別のプロンプト作法
- [harness.md](harness.md) — モデル世代によるハーネス設計の変化
- [llm-api-pricing-comparison.md](llm-api-pricing-comparison.md) — 3 社横断の API 料金比較
