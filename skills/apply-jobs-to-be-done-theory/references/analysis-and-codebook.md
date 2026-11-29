# JTBD Analysis and Codebook

## Contents

1. Analytic stance
2. Preparation and case structure
3. First-cycle coding frame
4. Second-cycle displays
5. Deriving job statements
6. Switching-forces analysis
7. Cross-case interpretation
8. Negative cases and rival explanations
9. Team coding and reflexivity
10. Findings package

## 1. Analytic stance

Choose and state one of these stances:

- **Deductive framework analysis:** Apply pre-defined JTBD constructs while allowing an “other/emergent” channel.
- **Combined qualitative content analysis:** Begin with theory-led main categories and develop subcategories from data.
- **Abductive analysis:** Move iteratively between surprising episodes, JTBD propositions, and rival explanations.
- **Case-oriented narrative/process analysis:** Preserve temporal switching stories before comparing mechanisms.

Do not call the analysis grounded theory merely because coding is inductive. Do not call it reflexive thematic analysis if the goal is to populate a fixed JTBD codebook. Match labels to the method actually used.

Once the stance is chosen, run it with the dedicated skill rather than this file's summary: `do-qualitative-content-analysis` for Kuckartz-style QCA, `do-reflexive-thematic-analysis` for RTA, `select-and-code-qualitative-data` for coding craft generally. This file contributes the JTBD construct layer those methods will carry.

## 2. Preparation and case structure

### 2.1 Create identifiers

Use:

- `case_id`: one analytic case or participant, depending on design;
- `episode_id`: one bounded job episode;
- `source_locator`: transcript/field-note/document plus line, paragraph, timestamp, or page;
- `stakeholder_role`: the speaker's role in the episode. The checking script accepts executor, buyer, user, gatekeeper, implementer, supporter, and affected party; in a study of one group of people seeking progress, every row is `executor`;
- `evidence_type`: direct account, observed behavior, artifact/document, usage trace, researcher inference.

Keep identity keys outside the analytic file.

### 2.2 Write a case summary before fragmenting data

> 與總流程技能一起用時：這份以事件為單位的摘要含有詮釋（第 10 項），到階段 6 才做。階段 1 的個案摘要依總流程，只描述、不套用理論。

For each episode, summarize:

1. Circumstance and setting.
2. Trigger/struggling moment.
3. Prior/current approach.
4. Alternatives and non-action.
5. Decision and trade-offs.
6. First and repeated use.
7. Perceived result and unresolved struggle.
8. Functional, emotional, and social evidence.
9. Other actors and institutional constraints.
10. Candidate job and rival interpretations.

### 2.3 Preserve evidence layers

Store separately:

- concise participant wording or quotation;
- researcher paraphrase;
- code;
- higher-order interpretation;
- confidence and unresolved question.

Never replace the source excerpt with the final job statement.

## 3. First-cycle coding frame

> 與總流程技能 `ai-assisted-qualitative-content-analysis` 一起用時：這張表是理論的構念清單，不是第一輪的編碼表。研究者在階段 2 從中選定主類別，其餘留作階段 4 的候選名稱。見 `SKILL.md`「與 Kuckartz 流程搭配時」。

> Use `select-and-code-qualitative-data` for segmentation rules, memoing, recoding, and the move from codes to categories, and `use-nvivo-for-qualitative-analysis` to operationalize this frame as an NVivo project. What follows is the JTBD-specific content of the codebook, not a coding method in itself.

Use this as a starting frame, then adapt and version the codebook.

Not every code name is a term from the sources. Seventeen codes use the sources' own vocabulary (circumstance, trigger, struggle, desired progress, the three dimensions, current solution, alternative, compensating behavior, nonconsumption, push, pull, trade-off, Big Hire, Little Hire, fire). The rest are this skill's names or analytic flags: `HABIT_INERTIA` and `ANXIETY_UNCERTAINTY` combine the book's "habits of the present" and "anxiety of choosing something new" with a second word; `ADOPTION_OBSTACLE` and `USE_OBSTACLE` name the barriers the book describes around the Big Hire and the Little Hire; `SUCCESS_CRITERION` is closest to the sources' hiring criteria; `CONSEQUENCE`, `CONTRADICTION`, and `RIVAL_EXPLANATION` are research devices with no counterpart construct in the sources. When writing the thesis, attribute only the first group to Christensen.

Two include/exclude rules are also this skill's conventions. The book often discusses emotional and social dimensions together, so a passage may carry both codes when they are intertwined. And `NONCONSUMPTION` here is wider than the book's use, which is doing nothing because no solution satisfies the job; record which kind of non-use it is.

| Code | Include | Exclude | Key distinction |
|---|---|---|---|
| CIRCUMSTANCE | Concrete temporal, social, material, institutional, life-stage conditions | Demographics without episode relevance | Context that changes what progress/trade-offs matter |
| TRIGGER | Event or accumulation moving the issue into active consideration | General dissatisfaction with no transition | Start of a decision/change process |
| STRUGGLE | Experienced gap, friction, or unresolved tension | Proposed feature request | What makes current state no longer good enough |
| DESIRED_PROGRESS | Change the actor is trying to make, including what they are trying to avoid having to do (the book's negative jobs) | Solution or generic value | Movement from current to preferred state |
| FUNCTIONAL_DIMENSION | Practical accomplishment or performance | Feeling or reputation | What must work |
| EMOTIONAL_DIMENSION | Desired/avoided feeling or sense of self | Social perception by others | How the actor wants to feel |
| SOCIAL_DIMENSION | Desired/avoided perception, relationship, or belonging | Private emotion only | How the actor wants to be seen or relate |
| CURRENT_SOLUTION | Existing product, service, routine, person, workaround, or non-action | Hypothetical future concept | What is currently hired/tolerated |
| ALTERNATIVE | Option considered or plausible in the episode | Same solution feature | Job-defined competition |
| COMPENSATING_BEHAVIOR | Improvised combination or workaround caused by inadequate solutions | Ordinary preferred workflow | Evidence of unsatisfied job/constraint |
| NONCONSUMPTION | Deliberate, constrained, or satisfied non-use | Missing data | Distinguish reason for no adoption |
| PUSH | Force making the present situation less tolerable | Attraction to a new option | Compels change from current state |
| PULL | Attraction or expected progress offered by an alternative | Dissatisfaction with current state | Draws actor toward new state |
| HABIT_INERTIA | Familiarity, routine, sunk setup, coordination, or status quo | Fear about new solution | Favors staying because current path is established |
| ANXIETY_UNCERTAINTY | Perceived risk, unknown, learning cost, identity/reputation concern | General dislike of old solution | Opposes change because new path is uncertain |
| TRADE_OFF | Accepted loss/cost to obtain another benefit | Unprioritized wish list | Reveals decision criteria |
| BIG_HIRE | Purchase, enrollment, formal adoption, or selection | Mere awareness | Acquisition decision |
| LITTLE_HIRE | Actual, repeated, or embedded use | Ownership without use | Consumption/implementation decision |
| FIRE | Abandoned, reduced, or displaced solution/behavior | Addition with no displacement | What gives way to new solution |
| SUCCESS_CRITERION | How the actor judges satisfactory progress | Product specification stated by researcher | Basis of evaluation |
| ADOPTION_OBSTACLE | Barrier to trying, buying, approving, or enrolling | Difficulty during actual use | Pre-use barrier |
| USE_OBSTACLE | Barrier to effective or repeated use | Awareness barrier | Post-adoption barrier |
| CONSEQUENCE | Perceived or observed result after action | Desired result before action | Keep reported and measured outcomes separate |
| CONTRADICTION | Mismatch across statements, actions, sources, or times | Minor wording variation | Analytic lead, not error |
| RIVAL_EXPLANATION | Non-JTBD account that could explain behavior | Additional JTBD code | Price, access, rule, social desirability, etc. |

`assets/jtbd-codebook-template.csv` ships with all 25 codes already populated from this table, so do not retype them. It adds three things the table above does not carry:

- `definition`: a one-line operational definition per code, distinct from the include rule.
- `parent_code`: a suggested eight-group structure (CONTEXT, PROGRESS, SOLUTION_LANDSCAPE, FORCES, DECISION, EVALUATION, OBSTACLES, ANALYTIC_FLAGS). This grouping is a starting structure for import into CAQDAS, not a finding. Restructure it when the data warrant.
- `version` / `last_updated`: stamped `v1.0-seed` with a blank date. Set your own version and date the moment you change any definition.

`positive_example` and `negative_example` are deliberately blank. Fill them with real coded excerpts from your own corpus; never seed them with invented examples, which would defeat the purpose of an anchor example and violate the fabrication rule.

Add operational definitions, positive examples, negative examples, and decision rules for any study-specific subcodes.

## 4. Second-cycle displays

> 與總流程技能一起用時：這一節相當於階段 6（分析），不是書上的第二輪編碼。

> Use `analyze-qualitative-data-with-displays` for display craft, evidence linking, and cross-case comparison generally. The four displays below are the ones that are diagnostic for JTBD specifically.

### 4.1 Episode timeline

| Stage | Evidence | Interpretation | Missing evidence |
|---|---|---|---|
| Baseline/current approach | | | |
| Trigger/first thought | | | |
| Passive consideration | | | |
| Active search | | | |
| Decision/non-decision | | | |
| Big Hire | | | |
| First Little Hire | | | |
| Repeated use/abandonment | | | |
| Aftermath | | | |

Do not force absent stages.

The timeline itself, the first thought and triggers, the decision, the Big Hire, the first Little Hire, and repeated use come from *Competing Against Luck*, ch. 5. "Baseline", "Passive consideration", "Active search", and "Aftermath" are stages this skill adds; do not attribute them to Christensen.

### 4.2 Case-by-construct matrix

Use rows as episodes and columns as:

- circumstance;
- progress;
- functional/emotional/social dimensions;
- current solution and alternatives;
- push/pull/habit/anxiety;
- success criteria;
- Big/Little Hire;
- outcome;
- rival explanation;
- candidate job;
- confidence.

### 4.3 Circumstance-by-job matrix

Use to determine whether apparently identical jobs differ by context or whether varied participants share a common job in similar circumstances. Avoid averaging across circumstances prematurely.

### 4.4 Job-by-solution matrix

Place candidate jobs in rows and all hired/fired alternatives in columns. Record strengths, weaknesses, cost, accessibility, anxiety reduction, and evidence. This reveals job-defined competition.

The table in the sources is slightly different: for one job, list the competing candidates down the left and the experiences required in purchase and use across the top (Christensen et al., 2007). Use that form when the question is how well each alternative does one job.

## 5. Deriving job statements

### 5.1 Generate candidates

For each recurring pattern:

1. Identify the common circumstance or triggering structure.
2. State the desired movement without a solution.
3. Check whether the statement explains considered alternatives.
4. Check functional, emotional, and social evidence.
5. Check what the actor fired, retained, or avoided.
6. Compare with negative cases.
7. Draft a narrower and a broader alternative.
8. Select the level that best explains decisions without losing context.

### 5.2 Score analytic confidence qualitatively

Use:

Use exactly three tiers, recorded in the `confidence` column as `high`, `moderate`, or `low`:

- **High:** repeated across independent episodes; direct and behavioral/documentary evidence; alternatives fit; negative cases addressed.
- **Moderate:** repeated direct accounts but limited triangulation or boundary evidence.
- **Low:** single episode, interviewer-shaped answer, abstract opinion, or unresolved rival explanation. Do not use "provisional" for confidence: that word is reserved for statement status in `theory-and-variants.md` section 5.2, which is a different axis.

Do not turn this into a false numerical precision unless the study predefines and validates a rating procedure.

`assets/jtbd-worked-example.md` section 4 shows this generate-and-choose step on one constructed episode, including the narrower and broader versions that were rejected and why. Read it if candidate generation is producing either solutions or platitudes.

### 5.3 Reject weak statements

The book gives two tests of its own (*Competing Against Luck*, ch. 10). A job is expressed in verbs and nouns; if it is described in adjectives and adverbs, such as "convenience", it is not a job, though it may describe an experience the person needs. And the level of abstraction must be right: if only products in the same class can solve the problem, a job has not yet been uncovered. Apply these first, then the screens below, which are this skill's additions.

Reject if the candidate:

- names the focal product, feature, or channel;
- is only an activity with no sought progress;
- is so abstract that every case fits;
- combines several unrelated jobs;
- has no circumstance where context is theoretically central;
- explains no actual alternatives or trade-offs;
- comes only from researcher intuition.

## 6. Switching-forces analysis

For each episode, write evidence-based statements for:

- `PUSH`: Why the present became insufficient.
- `PULL`: Why the alternative promised progress.
- `HABIT/INERTIA`: What made the present easy to continue.
- `ANXIETY`: What made the alternative risky or uncertain.

Then examine:

- whether push and pull were both required;
- which force changed immediately before the decision;
- which experience reduced anxiety;
- whether habit explains non-switching better than satisfaction;
- whether a Big Hire occurred without Little Hire because use-stage anxiety or friction remained;

Use a force diagram as a display, not as proof. Retain quotations/locators behind each arrow.

## 7. Cross-case interpretation

Move through:

1. Within-case summaries.
2. Pattern coding within circumstance groups.
3. Comparison across theoretically selected contrasts.
4. Candidate mechanisms and boundary conditions.
5. Negative-case revision.
6. Relationship to the selected JTBD formulation.
7. Rival theory or non-JTBD explanation.
8. Practical implication only after the analytic claim is stable.

Use wording that matches evidence:

- “Participants described…” for reported experience.
- “Observed episodes showed…” for observation.
- “The pattern is consistent with…” for theoretical interpretation.
- “This suggests…” for cautious inference.
- “The data do not establish…” for limits.

## 8. Negative cases and rival explanations

Search for:

- the same circumstance with a different job;
- the same proposed job with a different choice;
- strong push/pull but no switch;
- switching without a clear struggle;
- adoption without use;
- successful use despite predicted anxiety;
- workarounds that are preferred, not merely compensatory;
- nonconsumption caused by irrelevance rather than constraint;
- behavior explained by price, access, mandate, default, social desirability, or recall bias.

Revise the job statement, add a boundary condition, split the pattern, or downgrade confidence. Do not hide the case.

## 9. Team coding and reflexivity

> Use `select-and-code-qualitative-data` for team-coding procedure and intercoder work, including whether an agreement metric is appropriate at all. The reflexive memo prompts below are the JTBD-specific additions.

If using a structured codebook:

- train on the same small set of episodes;
- compare segmentation as well as code labels;
- discuss disagreements with source context visible;
- revise definitions and log decisions;
- double-code a purposeful subset if required by the methodology;
- use agreement metrics only when the analytic tradition and study purpose justify them.

Keep reflexive memos on:

- prior product or theory commitments;
- participant/researcher role asymmetry;
- assumptions about “progress” and rational choice;
- commercial language imported into academic analysis;
- translation choices;
- which cases feel persuasive and why;
- how solution exposure may have shaped accounts.

## 10. Findings package

For each main job or mechanism, provide:

1. Concise analytic claim.
2. Circumstances and boundary conditions.
3. Functional, emotional, and social dimensions where evidenced.
4. Timeline or current approach.
5. Alternatives, workaround, and nonconsumption.
6. Forces and success criteria.
7. Cross-case pattern and variation.
8. Negative/deviant case.
9. Evidence excerpts with anonymized locators.
10. Confidence and rival explanation.
11. Theoretical implication.
12. Applied implication, clearly separated.

Validate the structured evidence CSV with `scripts/validate_evidence_table.py` before drafting the narrative:

```bash
python3 scripts/validate_evidence_table.py case-evidence.csv
```

Blank required cells fail the run. While the table is still being filled, use `--allow-drafts` to downgrade those failures to warnings; never use it on the version behind reported findings. The solution-neutrality and statement-length screens run over both English and Traditional Chinese wording, but they are keyword screens, not a substitute for reading the statement.
