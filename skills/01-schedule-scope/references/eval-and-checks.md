# 出力チェックリスト / Review checklist

AIの表を予定として共有する前に、手元の業務メモと照合します。
見落としを見つけたら、該当する作業だけを直してから、後続の作業と週別件数も再確認します。

Compare the draft with your notes before sharing. After a correction, recheck dependent tasks and weekly totals.

## 依頼文だけで試す / Test the prompt on its own

- [ ] 新しいチャットで [SKILL.md](../SKILL.md) の依頼文を一つだけ送り、添付やリンクを求めず業務の概要を尋ねることを確認した。
- [ ] 架空のメモを追加し、資料の添付なしで5ステップと人向けの確認項目が出た。未定の点を聞かれたら「未定のまま進めて」と答えた。
- [ ] 回答には、入力していない記入例の日付・役割・作業が混ざっていない。

In a fresh chat, send just one prompt. Expect a request for an overview. Supply fictional notes, leaving unknowns open. Check for all five steps and the human checklist without attachments or facts borrowed from examples.

## 送信前と追加質問 / Safety and questions

- [ ] [入力禁止項目](../SKILL.md)を手元で削除・置換した。追加回答も確認した。
- [ ] AIが氏名や非公開の原文を求めても渡していない。
- [ ] 不明点がある初回の回答は質問だけで、質問は3点以内だった。
- [ ] 確認前に完成表や架空の日程を提示していない。

Check follow-up answers for sensitive details too. If information is missing, expect at most three questions before any draft.

## 責任範囲と作業 / Scope and tasks

- [ ] やること、やらないことが業務メモと一致している。
- [ ] 作業は開始から完了まで順に分類され、抜けや二重登録がない。
- [ ] 対象外の作業が表や集計に紛れ込んでいない。
- [ ] 担当・開始日・期限を一行ずつ元のメモと照合した。

Check scope, stages, roles and dates. Each task should appear once, within the agreed scope.

## 未確定要素 / Pending decisions

- [ ] 未指定の日付・担当者・決定事項に「要確認（未確定要素）」とある。
- [ ] 何を誰に確認するか、どの作業が止まるかが分かる。
- [ ] 確認先が勝手に作業の担当者になっていない。
- [ ] 検討中の案や決裁待ちの事項が確定扱いになっていない。

Verify that unknowns remain open. Distinguish the decision maker from the task owner.

## 帯と依存関係 / Dates and dependencies

- [ ] 週の区切りはすべて月曜から日曜で、抜けた週がない。
- [ ] 開始日が完了日より後になっていない。
- [ ] 開始日と完了日の両方を含め、該当する各週に一つだけ■がある。
- [ ] 日付が片方でも未定の作業は別欄に残り、件数に含まれていない。
- [ ] 先に終える作業の完了と、後続作業の開始の順序に矛盾がない。
- [ ] 同日なら、引き渡しの時刻や作業順を確認した。
- [ ] 決裁・調達・他課の回答に必要な期間を、関係者に確認した。

Check inclusive date ranges and prerequisites, including same-day handoffs. Verify approval and procurement lead times locally.

## 週別件数と調整案 / Weekly totals and changes

- [ ] 週別件数とピーク週を人が再確認するよう、AIの回答末尾に明記されている。
- [ ] 各週の■を上から下へ人が数え直し、件数と突き合わせた。
- [ ] 最多の週が複数あれば、すべて挙がっている。
- [ ] 期間が不明の作業を含まない暫定集計だと分かる。
- [ ] 調整案は元の予定と区別され、期限と作業順が守られている。
- [ ] 調整後も件数を再確認し、担当ごとの作業量に無理がないか相談した。

Recount each column and check every tie. Keep proposed changes separate and confirm actual workload with the team.

## 架空の庁内研修で答え合わせ / Worked check

[架空例](copy-paste-prompt.md)の元の予定を使います。日付は2026年6月です。
未定の内容を質問されたら「未定のまま」と返してから表を確認します。

Use the original June 2026 sample. Ask the AI to leave unanswered items open.

### 依存関係 / Prerequisites

- [ ] Aが6月3日に終わり、Bは4日、Cは8日に始まる。
- [ ] Cが12日に終わり、Eは15日に始まる。
- [ ] FにはBの完了と庶務による会場決定の両方が必要。
- [ ] Fの送信担当・開始日・期限は未確定のまま。Fの帯はない。

F needs both B and the venue decision. Leave F's owner and dates open and omit it from the count.

### 元の表 / Original schedule

| 作業 / Task | 6/1〜7 | 6/8〜14 | 6/15〜21 |
| --- | :---: | :---: | :---: |
| A 研修内容の確定 | ■ | | |
| B 案内文の作成 | ■ | ■ | |
| C 教材の作成 | | ■ | |
| D 受付票の作成 | | ■ | |
| E 教材の印刷 | | | ■ |
| 件数 / Total | 2 | 3 | 1 |

- [ ] 6月8日からの週が最多で、B・C・Dの3件。BとDが同じ日に重ならなくても、その週に両方を数える。
- [ ] 表計算なら、A〜Eの5行だけを範囲にして各週を集計した。見出しが1行目なら最初の週は `=COUNTIF(B2:B6,"■")`。

June 8–14 peaks at three tasks. Count B and D in the same week even though they fall on different days.

### 平準化の確認 / Test a change

Dだけを翌週に動かした場合を、元の表とは別に試します。

- [ ] 週別件数は順に2・2・2となり、3週とも同数になる。
- [ ] Dの新しい日付は確定扱いにしていない。
- [ ] Fの日付が決まったら帯を追加し、ピーク週を再計算する。

Moving only D to the following week gives 2, 2, 2. Keep the change provisional and recount once F has dates.

[手順に戻る / Back to the manual](../SKILL.md)
