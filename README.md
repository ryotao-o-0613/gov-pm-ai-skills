# gov-pm-ai-skills

無料版の Copilot / ChatGPT / Gemini で、行政のプロジェクト管理（PM）を小さな作業に分け、人が確かめながらAIに任せられます。  
Delegate small public-sector project management tasks to free Copilot, ChatGPT or Gemini and verify each result.

> [!IMPORTANT]
> **個別相談・個別カスタム・1対1サポートは行いません。質問・要望・自組織アレンジ・バグ報告はすべて公開の Issue / PR へお寄せください（それが次の現場を助けます）。**  
> We do not offer private consultations, custom work or one-on-one support. Share questions, requests, local adaptations and bugs in public issues or pull requests so other teams can learn from them.

## SKILL とは / What is a SKILL?

SKILL は、AIに特定の仕事を上手に進めてもらう作業マニュアルです。例えば、会議メモから決定事項と未決事項を分け、原文と照合する手順を示します。

A SKILL is a step-by-step manual for helping AI do a specific job. For example, it can show how to separate decisions from open questions in meeting notes and check both against the source.

**重要インフラ・行政の現場で、安全に検証しながら任せるための型をつくる。**  
We develop repeatable ways to delegate work safely and verify results in critical infrastructure and public administration.

ここが唯一の正本です。予算や専門人材が限られた自治体でも使えるよう、運営側が汎用15本を整備し、現場固有の35本超を Issue / PR で共創することを目指します。国内外で使えるよう日英併記で育てます。

This repository is the single source of truth. Our goal is 15 core SKILLs from maintainers and over 35 specialized SKILLs co-created through issues and PRs, in Japanese and English, for teams worldwide with limited budgets or staff.

## 公開Skill一覧 / Published skills

| Skill | できること / What it does | 出典 / Source |
| --- | --- | --- |
| [01-schedule-scope](skills/01-schedule-scope/SKILL.md) | スケジュール＆スコープの5ステップ整理。責任範囲、他課の決定待ち、作業の順序と繁忙週を確認します。 / Check scope, pending decisions, dependencies and peak weeks in five steps. | PMI日本支部 行政コミュニティ「[５分でプロマネ（４）～スケジュールマネジメント～](https://note.com/pmi_government/n/n503f4d1ae16f)」（行政ツールボックス、2025年4月3日） |

## 無料版AIに貼り付ける / Paste into a free AI chat

1. [SKILL.md](skills/01-schedule-scope/SKILL.md) を開き、入力禁止項目を確認します。 / Open the manual and check what to remove before pasting.
2. 日本語か英語の依頼文を一つコピーし、利用が認められたAIに貼り付けます。末尾に公開できるメモを添えて送ります。 / Copy one language block into an approved chat and append shareable notes before sending.
3. 回答末尾の確認項目を使い、元のメモと照合します。 / Use the closing checklist to verify the answer against your notes.

**この手順は SKILL.md だけで完結します。** 無料版のチャットには隣の `references/` フォルダが自動で渡らないため、必要な手順は依頼文に含めています。 / The prompt includes all required steps. The chat does not automatically receive neighboring files.

任意の補足資料 / Optional resources · [庁内研修の架空例 / Training example](skills/01-schedule-scope/references/copy-paste-prompt.md) · [詳しい検証表 / Detailed checklist](skills/01-schedule-scope/references/eval-and-checks.md)

## 画面から試す / Try the local tool

1. 組織の利用規程を確認し、公開可能な架空のメモを用意します。 / Check local policy and prepare fictional notes suitable for publication.
2. [app/index.html](app/index.html) を保存し、ブラウザで開きます。テンプレートを選び、メモだけを入力します。入力は送信されません。検出漏れがあるため必ず目視確認してください。 / Download the HTML file and open it locally. Choose a template and paste only the notes. It sends nothing. Review every line because detection can miss sensitive details.
3. 依頼文をコピーして、利用が認められたAIに貼り付けます。送信先には文面が渡ります。出力は原文と照合し、判断は人が行います。 / Paste the reviewed prompt into an approved AI service. Submitting shares it with that service. Verify results against the source and make decisions yourself.

[任せてはいけないこと / Limits](IMPOSSIBLE.md) · [公開投稿のひな形 / Feedback template](.github/ISSUE_TEMPLATE/new-skill-or-feedback.md)

特定組織の公式見解を示すものではなく、非公開情報は含みません。 / This material contains no nonpublic information and represents no organization's official position.
