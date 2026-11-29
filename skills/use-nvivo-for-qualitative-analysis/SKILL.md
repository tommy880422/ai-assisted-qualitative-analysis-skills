---
name: use-nvivo-for-qualitative-analysis
description: Translate an established qualitative analytic design into an auditable NVivo project and operational workflow. Use when the user needs project setup, folder and naming conventions, import or transcription planning, memos and annotations, codes, cases, file or case classifications, attributes, relationships, sets, framework matrices, queries, crosstabs, visualizations, reports, exports, focus-group, multimedia, social-media, mixed-methods, literature-review, team, AI-assisted, backup, repair, or REFI-QDA workflows. Do not let NVivo choose the methodology or interpretation.
---

# Use NVivo for Qualitative Analysis

Implement a declared analytic method in NVivo while preserving source context, case structure, decisions, and recoverability. Confirm the installed NVivo version and interface before giving click-by-click instructions because labels and locations can change.

## Workflow

1. **Confirm the method.** State the methodology, analytic approach, data types, cases, units, comparisons, and intended outputs. Invoke the appropriate design or analysis skill first if these are unsettled.
2. **Design the project before importing.** Read [project-architecture.md](references/project-architecture.md). Define folders, naming, IDs, classifications, attributes, memos, versioning, and backups.
3. **Import and verify.** Import files, datasets, transcripts, media, notes, and bibliographic material; check completeness, encoding, speaker structure, timestamps, and anonymization.
4. **Create analytic structure.** Read [coding-cases-classifications.md](references/coding-cases-classifications.md). Distinguish files, codes, cases, classifications, attributes, sets, relationships, and links.
5. **Code and memo iteratively.** Keep method decisions outside the software's default behavior. Revise codes and cases with documented consequences.
6. **Explore and query.** Read [queries-matrices-visualizations.md](references/queries-matrices-visualizations.md). Use queries to answer declared analytic questions and inspect returned source context.
7. **Use special workflows selectively.** Read [special-workflows.md](references/special-workflows.md) for focus groups, multimedia, social media, surveys, mixed methods, and literature reviews.
8. **Manage teamwork and AI.** Read [team-ai-and-audit.md](references/team-ai-and-audit.md). Protect privacy, document automation, reconcile project copies, and preserve an audit trail.
9. **Export and archive.** Export evidence tables, reports, codebooks, classifications, memos, visuals, and a recoverable project package. Test backups and, when needed, REFI-QDA exchange.

## Required Output

Scale the answer to the request. A narrow question — one decision, one section, one paragraph to revise — gets a direct answer plus only the items that bear on it. Produce the full set below when the user is planning or writing up the whole study, or asks for it.

Return:

- method-to-NVivo mapping;
- project architecture and naming convention;
- import and verification checklist;
- case, classification, attribute, code, memo, and relationship plan;
- query plan tied to research questions;
- backup, version, collaboration, privacy, and AI controls;
- export and audit package.

Write in the user's language. When the user writes Chinese, reply in 正體中文 using Taiwanese methodological terminology, and give every method, criterion, and software term its English original in parentheses at first use — the literature, the thesis examiners, and the software interface all use the English form.

## 與 Kuckartz 流程搭配時

這份技能和總流程技能 `ai-assisted-qualitative-content-analysis` 一起用時，分析方法與順序已經由總流程定好，這份技能只負責把各階段的產出放進 NVivo。各階段能用軟體做什麼，書上列在表 8.2（Kuckartz 與 Rädiker，2023，pp. 175–176）。

| 總流程的階段 | 在 NVivo 做什麼 | 讀哪裡 |
|---|---|---|
| 開始之前 | 定 NVivo 的角色：直接在 NVivo 裡編，或在編碼表編完、研究者確認後才放進去；確認所用版本有哪些功能 | 上面「Workflow」第 1、2 步；`references/project-architecture.md` |
| 0 逐字稿整理 | 逐字稿的格式要讓軟體認得說話者：說話者代號前加符號（例如 `#`）、代號在各場之間不重複、主持人的發言也標；匯入後檢查有沒有缺漏與殘留的姓名 | `references/project-architecture.md`「Import Checklist」；`references/special-workflows.md`「Focus Groups」 |
| 1 初步閱讀、備忘、個案摘要 | 個案摘要與備忘存成與逐字稿連結的備忘；組別這類背景資料記成個案的屬性，不逐段編碼。焦點團體要建兩層個案：整場與個別參與者 | `references/coding-cases-classifications.md`「Case Setup」 |
| 2 發展主類別並試用 | 把主類別建成代碼，定義與例句寫在代碼的說明裡；手冊每一版匯出留存 | `references/coding-cases-classifications.md`「Coding Workflow」 |
| 3 第一輪編碼 | 把主類別的編碼放進去；研究者確認過的才放 | 同上 |
| 4 歸納次類別 | 把同一個主類別的片段全部調出來，匯出成清單 | `references/queries-matrices-visualizations.md` 的 coding query |
| 5 第二輪編碼 | 次類別建在主類別底下；個案的主題摘要 | `references/coding-cases-classifications.md`；`references/queries-matrices-visualizations.md` 的 framework matrix |
| 6 分析 | 類別與組別的交叉查詢、類別同時出現的情形、依個案屬性比較 | `references/queries-matrices-visualizations.md` |
| 7 撰寫、記錄與揭露 | 匯出手冊、編碼報告與備忘當查核紀錄；匯出前再檢查有沒有可辨識的內容 | `references/team-ai-and-audit.md`「Audit Package」 |
| 編碼的檢視 | 不用 | |

一起使用時要注意：

- **自動編碼與 AI 主題建議。** `references/team-ai-and-audit.md` 列的 NVivo 自動編碼功能，總流程不使用。工具書列出情緒與主題自動編碼支援的語言只有七種，其中的中文是簡體，正體中文不在清單裡（Mortelmans，2025，pp. 240、242）。依說話者名稱的自動編碼是格式上的對應，不是內容判斷，可以用來把發言歸到參與者的個案。由外部 AI 工具提出的初步編碼，要研究者確認後才放進專案；尚未確認的另外存放並標明。
- **編碼比對。** coding comparison 是比人類編碼者，輸出 Kappa 與相同比例。工具書說這個查詢在許多質性分析裡意義不大，比較適合量化的內容分析，質性研究者不如和同事討論彼此的編碼；也指出文獻對 Kappa 要多高才算可靠沒有一致的門檻（Mortelmans，2025，pp. 154、157–158）。AI 工具之間的比較依總流程「編碼的檢視」，不用這個功能，也不稱為編碼者間一致性。
- **主類別與次類別。** 次類別建成主類別的子代碼。第一輪編在主類別上的片段，第二輪分到次類別後，查詢主類別時要先確認彙總（aggregation）的設定，才不會漏算或重複算。
- **備忘的類型。** 依總流程分三種（描述、詮釋、與後續分析有關的安排），這是 Kuckartz 的分法。工具書另有自己的分法：理論的、反思或方法的、評論的（Mortelmans，2025，第 7 章）。兩者不同，備忘的類型欄依總流程填。`references/project-architecture.md` 依對象分的幾種備忘是存放的位置，不取代這三種類型。研究者的話與 AI 整理的內容在備忘裡分開標示。
- **版本的功能不同。** 工具書（Mortelmans，2025）註明 Mac 版沒有架構矩陣（Framework Matrix，p. 118）、動態集合（p. 129）、複合查詢（p. 157）、群組查詢（p. 161），詞頻查詢也沒有群集分析的分頁（p. 156）；另有匯入、查詢與存檔上的差異。完整清單見 `references/project-architecture.md`「Mac Version Limits」。所用的版本沒有架構矩陣時，個案的主題摘要改用備忘或試算表做。實際情形以所裝的版本為準。
- **查詢的數字。** 只用來找資料。計數的單位與能宣稱到什麼程度，依總流程階段 6。

## Guardrails

- Do not use word frequency, autocoding, sentiment, or AI themes as findings without contextual human analysis.
- Do not create a case for every file automatically; define the analytic unit first.
- Do not encode demographic attributes repeatedly as text codes when classifications are the correct structure.
- Do not infer relationships from code co-occurrence alone.
- Do not allow software hierarchies to become theoretical hierarchies by accident.
- Do not overwrite the only project copy or rely on an untested backup.
- Do not merge team projects without compatible structure, IDs, and version control.
- Do not provide version-specific menu paths without verifying the user's installed version or current official documentation.

## Sources

Read [sources.md](references/sources.md) for the supplied NVivo book chapter map.
