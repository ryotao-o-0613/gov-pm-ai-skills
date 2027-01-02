# スケジュール＆スコープの5ステップ整理
## Schedule and scope in five steps

| 項目 / Overview | 内容 / Details |
| --- | --- |
| 対象業務 / Use case | 庁内研修や地域イベントなど、複数の担当が関わる準備作業 / Planning work across teams, such as staff training or community events |
| 対象AI / Tools | 無料版 Copilot / ChatGPT / Gemini（所属先で利用可能なもの） / Free versions approved by your organization |
| 所要時間 / Time | 初回の整理は約10分が目安。関係者への確認は別途。 / Allow about 10 minutes for a first draft, plus follow-up. |
| 出典 / Source | PMI日本支部 行政コミュニティ「[５分でプロマネ（４）～スケジュールマネジメント～](https://note.com/pmi_government/n/n503f4d1ae16f)」マガジン「行政ツールボックス」2025年4月3日公開 / PMI Japan Chapter, Government Community, April 3, 2025 |

**まず、誰の何の決定を待っているかを見えるようにします。** 原記事の5ステップを行政業務向けに整理しました。入力時の安全策と架空の研修例は本リポジトリで加えたものです。

Start by identifying whose decision is needed and what it blocks. This adaptation adds safety checks and a fictional exercise to the article's five steps.

## 入力禁止・マスキングチェック / Before you paste

組織の規程を確認し、手元で次の項目をすべて確認してから、公開できるメモだけを使います。元の資料をAIに渡して匿名化させないでください。

- [ ] 氏名は「担当A」「庶務」など個人を特定できない表記に置き換えた。
- [ ] 個人番号（マイナンバー）、連絡先、内部管理番号を削除した。
- [ ] 非公開の調達額・業者名を削除した。
- [ ] 庁内固有URLを削除した。
- [ ] 未公開政策メモやその要約を含めていない。

Check local policy. Use only shareable notes. Replace names with roles and remove personal IDs, contact details, internal identifiers and URLs, nonpublic procurement amounts and vendor names, and unpublished policy notes before using any tool.

## 使い方 / How to use

[コピペ用の依頼文と架空例](references/copy-paste-prompt.md)から日本語か英語を選び、メモと一緒に貼り付けます。追加質問への回答も同じ安全基準で確認します。

Choose one [prompt and sample](references/copy-paste-prompt.md). Paste it with your notes. Apply the same checks to follow-up answers.

**準備｜責任範囲（スコープ）**　「やること」「やらないこと」を一行ずつ書きます。例えば研修の準備までを担当し、当日の運営は含めません。境界が曖昧なら関係者に確認します。

**Before step 1** List what your team will and will not do. Confirm unclear boundaries with the people involved.

### 1. 開始から完了までを大きく分類する / Group the work

立ち上げ、計画、予算確定、実行、運用など、業務に合う段階に分けます。該当しない段階を追加する必要はありません。

Group the work into relevant stages from start to finish, such as planning, budget approval and delivery.

### 2. タスク・担当・期限と未確定要素を洗い出す / Identify tasks and pending decisions

分類ごとに作業を一行ずつ書き、担当（役割）と完了予定日（期限）を確認します。自分だけで決められないことは「確認先・何の決定待ちか・止まる作業」を分けて記録します。

例：庶務が会場を決めるまで、開催案内を送れない。庶務は確認先であり、送信担当は別途確認します。

List each task, its owner by role and its due date. Record who must decide what and which task is blocked. A decision maker is not necessarily the task owner.

### 3. 週ごとの帯を描く / Draw a weekly Gantt chart

行にタスク、列に週（月曜〜日曜）を置き、開始予定日から完了予定日までの両端を含め、期間がかかる各週に「■」を一つ付けます。片方でも日付が不明なら別欄に残します。

Use one row per task and one column per Monday–Sunday week. Mark each week touched by the inclusive date range once. List tasks missing either date separately.

### 4. 前の作業が終わるまで始められないものを確認する / Check dependencies

前の作業の完了日と次の作業の開始日を比べます。順序が逆なら、開始を遅らせるなどの案を出し、次の期限に間に合うか確認します。同日の前後関係や決裁に必要な日数が不明なら担当に確認します。

Compare each predecessor's finish with the next start. Flag conflicts, check same-day timing and approval lead times, and review proposed changes against deadlines.

### 5. ピーク週を見つけて調整する / Review peak weeks

週ごとに「■」を縦に数え、最多の週をすべて挙げます。動かせる作業の前倒し・後ろ倒しを検討し、調整後も依存関係と期限を確認して数え直します。件数だけでは作業の重さは分かりません。

Count marks down each column and include all ties. Consider moving flexible tasks earlier or later, then recheck dependencies, deadlines and totals. Counts alone do not measure effort.

## AIへの厳守事項 / Mandatory AI rules

- 未指定の日付・担当者・決定事項は絶対に補わず「要確認（未確定要素）」と明記する。変更案と元の予定を分ける。
- 不明点があれば最初は確認質問を最大3点だけ返し、表を作らず回答を待つ。「未定」の回答はそのまま残して進める。
- 表の末尾に必ず「週別件数とピーク週は人が目視または表計算で再確認してください」と書く。

Never invent dates, owners or decisions. Mark missing values “要確認（未確定要素）” (pending confirmation). Keep proposals separate. If unclear, ask up to three questions and wait before drafting. Preserve unresolved items. Always remind the reader to verify weekly totals and peak weeks visually or in a spreadsheet.

**仕上げ**　[出力チェックリストと研修例の答え合わせ / Verify the draft and sample counts](references/eval-and-checks.md)
