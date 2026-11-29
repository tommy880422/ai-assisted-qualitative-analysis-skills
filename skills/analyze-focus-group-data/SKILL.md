---
name: analyze-focus-group-data
description: Analyze, interpret, compare, and report completed focus-group data while preserving group interaction and context. Use when the user provides transcripts, recordings, chat logs, field notes, debriefs, or coded exports and needs a focus-group-specific analytic plan, coding frame, within-group summary, cross-group comparison, interaction analysis, treatment of consensus, disagreement, silence, intensity, or absences, quality audit, findings narrative, or NVivo implementation plan. Do not use as the primary workflow for recruiting or moderating future groups.
---

# Analyze Focus-Group Data

Treat focus-group data as layered interactional evidence. How far interaction itself is analysed depends on the research purpose: the sources describe low, medium, and high use of interactional data (Barbour, ch. 9). At any level, do not flatten the corpus into a bag of decontextualized quotations or participant counts.

## Workflow

1. **Inventory the corpus.** For online groups, record which kind each session was (synchronous video, synchronous text chat, asynchronous forum, or telephone) and read [online-focus-groups.md](references/online-focus-groups.md); findings about one kind do not transfer to another. List groups, dates, categories, participants, moderators, mode, recording quality, transcripts, field notes, activities, artifacts, and debriefs. Record missing or uneven material.
2. **Preserve interaction.** Retain speaker, turn, group, question or activity, overlap, pauses when relevant, laughter, visible response, and moderator intervention. Read [analytic-units-and-interaction.md](references/analytic-units-and-interaction.md).
3. **Revisit the design.** Restate research questions, group-comparison logic, sampling decisions, and claims the design can support.
4. **Familiarize group by group.** Keep a contextual note or summary for each session. This is a recommended starting point, not a gate: reading, memoing, and comparison go back and forth, and the sources set no fixed memo format.
5. **Code content and, where the question requires it, interaction.** Use substantive codes for what is discussed. Add interaction codes for how positions are formed, supported, contested, silenced, or transformed when the research question concerns interaction; they may be applied only to key or puzzling passages rather than routinely to every exchange.
6. **Build within-group accounts.** Summarize central positions, variations, episodes, language, group dynamics, moderator effects, and negative or absent evidence.
7. **Compare groups.** Follow [workflow-and-matrices.md](references/workflow-and-matrices.md). Compare within and across groups as the analysis proceeds, by planned group categories and emergent contextual differences. Do not treat groups as statistical replicates unless sampling, independence, and the analysis conditions have been argued (Fern, ch. 6).
8. **Develop interpretations.** Distinguish participant accounts, interactional accomplishments, analyst interpretations, and broader theoretical claims.
9. **Test the account.** Examine exceptions, rival explanations, group composition effects, question-order effects, moderator influence, and data-quality limitations.
10. **Report transparently.** Use [quality-and-reporting.md](references/quality-and-reporting.md). When a claim concerns interaction or group comparison, present the interaction and the comparison, not only isolated quotes.
11. **Implement in software if needed.** Read [nvivo-handoff.md](references/nvivo-handoff.md), then invoke `use-nvivo-for-qualitative-analysis` for operational steps.

## Required Output

Scale the answer to the request. A narrow question — one decision, one section, one paragraph to revise — gets a direct answer plus only the items that bear on it. Produce the full set below when the user is planning or writing up the whole study, or asks for it.

Return:

- corpus and design audit;
- declared analytic unit or units;
- code or analytic-frame proposal;
- a within-group summary template;
- a cross-group comparison matrix where group comparison is part of the design;
- candidate findings with supporting and counter-evidence;
- quality, ethics, and limitation notes;
- reporting outline and quotation plan.

Write in the user's language. When the user writes Chinese, reply in 正體中文 using Taiwanese methodological terminology, and give every method, criterion, and software term its English original in parentheses at first use — the literature, the thesis examiners, and the software interface all use the English form.

## 與 Kuckartz 流程搭配時

這份技能和總流程技能 `ai-assisted-qualitative-content-analysis` 一起用時，分析方法是 Kuckartz 與 Rädiker 的結構式質性內容分析，這份技能只補焦點團體特有的部分。順序依總流程的七個階段，不依上面「Workflow」的順序。

| 總流程的階段 | 這份技能提供什麼 | 讀哪裡 |
|---|---|---|
| 開始之前 | 定個案是整場還是個人，定計數單位 | `references/analytic-units-and-interaction.md`「Declare the Unit」 |
| 0 逐字稿整理 | 轉錄要保留說話者、重疊、笑聲、主持人的介入；逐字稿能支撐到哪一層的主張。線上團體另記型態、鏡頭、文字訊息與連線中斷 | 同檔「Match the Transcript to the Declared Unit」；`references/online-focus-groups.md` 第一、三、四節 |
| 1 初步閱讀、備忘、個案摘要 | 閱讀提示單要看的項目：互動、主持人的影響、沉默、和別人不一樣的人。線上團體另看每一場要記下的事 | `references/workflow-and-matrices.md`「Group-Level Memo」的項目；`references/online-focus-groups.md` 第四節 |
| 2 發展主類別並試用 | 片段要帶上提問與前後發言；編碼表的互動欄有哪些選項 | `references/analytic-units-and-interaction.md`「Read Context Around Every Extract」「Interaction Code Families」 |
| 3 第一輪編碼 | 與互動有關的片段記下回應誰，是附和、反對、補充還是改口；看不出來的記為無法判定 | 同上 |
| 4 歸納次類別 | 看次類別是否在幾個個案中都出現時，分清楚各自提出與附和 | |
| 5 第二輪編碼 | 以整場為個案時，個案的主題摘要就是組內摘要 | 上面「Workflow」第 6 步 |
| 6 分析 | 主要進入點。組內與跨組的比較（以整場為個案時可先整理組內，再跨組對照，兩者可以來回）；互動的分析；共識、分歧與沉默怎麼解讀；不把發言人數當成盛行率 | 上面「Workflow」第 6 到 9 步；`references/workflow-and-matrices.md`；`references/analytic-units-and-interaction.md`「Interpret Silence and Absence Carefully」；線上團體的沉默與不能下的主張見 `references/online-focus-groups.md` 第三節 |
| 7 撰寫、記錄與揭露 | 引文帶上提問與多人的對話；報告準則依研究設計的層級回答；研究限制。線上團體另交代平台、設定與技術問題 | `references/quality-and-reporting.md`；`references/online-focus-groups.md` 第五節 |
| 編碼的檢視 | 不用 | |

一起使用時，下列幾處不照這份技能原本的寫法：

- **每場的備忘。**「Workflow」第 4 步與「Group-Level Memo」列的項目包含初步的詮釋。描述的部分寫進階段 1 的個案摘要與閱讀提示單，由 AI 整理；詮釋的部分是研究者的備忘，AI 不代寫。
- **互動代碼。**「Workflow」第 5 步把內容與互動一起編。一起使用時互動不另外編一輪，記在編碼表的「回應對象與互動」欄。要用到多細，依研究問題決定。
- **候選的研究結果。**「Required Output」列的候選研究結果是 AI 的提案，附支持與相反的證據，由研究者決定。
- **編碼的比對。** `references/nvivo-handoff.md` 的 coding comparison 是比人類編碼者。AI 工具之間的比較依總流程「編碼的檢視」，不稱為編碼者間一致性。
- **計數。** 依總流程：比較組別時算個案數，先說明個案是整場還是個人；同一場裡幾個人附和同一句話，不等於幾個人各自提出。

## Guardrails

- Do not report the number of speakers as population prevalence.
- Do not treat consensus as truth or disagreement as analytical failure.
- Do not infer individual silence as agreement, ignorance, or discomfort without contextual evidence.
- Do not remove moderator questions and interventions when they shaped the response.
- Do not lose group identity and context when pooling excerpts across groups; every excerpt keeps its group, speaker, and prompt.
- Do not apply what the sources say about text chat, forums, or telephone groups to video groups, and do not read online silence, a muted microphone, or a camera turned off as agreement or disengagement before ruling out technical and environmental causes.
- Do not use quotations as self-explanatory proof; describe their group and interactional context.
- When a claim rests on responses being independent, examine participant relationships, recruitment networks, and moderator influence first; otherwise report the overlaps plainly.

## Sources

Read [sources.md](references/sources.md) for the supplied-book chapter map.
