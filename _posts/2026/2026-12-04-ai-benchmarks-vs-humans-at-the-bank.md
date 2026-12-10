---
layout: post
title: AI Benchmarks vs. Humans at the Bank
subtitle: What AI agents can't do in investment banking yet
tags: ai
description: |
  AI agents can now draft most of a banking deliverable in minutes, but when 502 investment bankers built a benchmark from the work junior bankers do, none of the best model's outputs was rated client-ready. This post reads the latest finance benchmarks as a map of what agents handle today and what they don't, explains why the gap sits where it does, proposes a taxonomy of AI use cases in investment banking (with a test for telling suitable cases from vague promises), and shows how to build an internal evaluation set from your own deals.
keywords:
  - AI agents
  - Investment banking
  - AI benchmarks
  - BankerToolBenchu
  - Finance Agent benchmark
  - AI use cases
  - Evaluation sets
  - Agent washing
image: /img/posts/2026/2026-12-04/humans-at-work-and-some-robots_squared.jpg
share-img: /img/posts/2026/2026-12-04/humans-at-work-and-some-robots.jpg
show-avatar: false
toc: true
mathjax: true
date: 2026/12/04
author: cesarsotovalero
published: true
---

In January 2025, Goldman Sachs CEO [David Solomon](https://sv.wikipedia.org/wiki/David_M._Solomon) said that AI could draft 95% of an IPO prospectus in a few minutes.[^1]
His conclusion was the interesting part: _"The last 5% now matters because the rest is now a commodity."_

Fifteen months later, a team at Handshake AI and McGill worked with 502 investment bankers to build a benchmark from the work junior bankers do, and graded nine frontier models on it.[^2]
The best one failed nearly half of the rubric criteria, and the bankers rated none of its outputs as client-ready.

Both statements are true, and this post is about the distance between them.

<aside class="quote">
    <em>“Drafting got cheaper, client-ready didn’t.”</em>
</aside>

For context, [I currently work on applied AI for investment banking](https://www.linkedin.com/in/cesarsotovalero/), which means living in between the AI agents and the human decision makers.
This post is my attempt at a sober map of it.

I'll cover:

- What the public benchmarks say AI can do now (and what they can't)
- Why agents fail where they fail
- A taxonomy of AI use cases with a test for telling suitable cases from vague promises
- How to build an internal evaluation set

The last part matters most, because the only benchmark that can tell you what works at your bank is one built from your own bank's work.

<figure class="jb_picture">
  {% responsive_image width: "100%" border: "0px solid #808080" path: img/posts/2026/2026-12-04/humans-at-work-and-some-robots.jpg alt: "Handwritten sign that reads: Humans (and some robots) at work" %}
  <figcaption class="stroke">
   &#169; I took this picture from a note posted on one of my PhD lab's doors in 2018, before generative AI became widespread: "Humans (and some robots) at work." That's the honest order for AI in banking today: the robots draft, and the humans decide what's client-ready.
  </figcaption>
</figure>

# What the Benchmarks Actually Say

Three public benchmarks now come close enough to banking work to take seriously.
The difference that matters between them is the _unit of work_: a question, a spreadsheet, or the full set of deliverables a deal team sends out (Figure 1).

<figure class="jb_picture">
  <img src="/img/posts/2026/2026-12-04/01-benchmark-ladder.drawio.svg" alt="Three public benchmarks ordered by unit of work. Finance Agent v2.1 (one question): best accuracy 69.5%, with the best score per category ranging from 93% for earnings analysis to 49% for precedent transactions. EMB v1.1 (one spreadsheet): best accuracy 77.4%, with scores from scratch of 90 for formulas, 80 for presentation, and 67 for the numbers. BankerToolBench (a deal deliverable set of model, deck, and memo, about 5 hours of banker time on average and up to 21): best rubric score 58.1 out of 100, 16% of tasks passed, 2% passed every critical criterion, and 0% rated sendable as-is by bankers." width="100%" style="border: 1px solid #808080;">
  <figcaption class="stroke">
    Figure 1. Three public benchmarks, ordered by the unit of work they grade. The scores aren't comparable across benchmarks, but the direction is clear: the closer the task gets to what a client receives, the lower the numbers.
  </figcaption>
</figure>

[**Finance Agent v2.1**](https://www.vals.ai/benchmarks/fabv2-1), from Vals AI, asks the kind of questions an entry-level analyst answers from public filings.[^3]
The agent gets six tools (EDGAR search, web search, page parsing, retrieval, a calculator, and price history) and two hours per task.
A jury of three LLM judges scores each answer against weighted checks, and some checks are "dealbreakers" that zero out the score.
As of the November 19 update, the leader is Claude Fable 5.2 at 69.47%, and the top five models are within two points of each other (the 67.85% that topped the board until recently now ranks third).

The useful part is the breakdown by category:

| Finance Agent v2.1 category | Best score (any model) |
| --------------------------- | ---------------------: |
| Earnings analysis           |                  93.0% |
| General quantitative        |                  87.8% |
| Disclosure analysis         |                  85.2% |
| General qualitative         |                  84.1% |
| Market analysis             |                  78.6% |
| Adjustments                 |                  74.7% |
| Comparables                 |                  65.0% |
| Financial modeling          |                  57.0% |
| Precedents                  |                  49.3% |

These are ceilings: each row shows the best model for that category, and no model leads them all.
Reading and summarizing what a company disclosed is close to solved.
Building something (a comps set, a model, a list of precedent transactions) is not.

[**EMB v1.1**](https://www.vals.ai/benchmarks/emb-v1-1), Vals' Excel Modeling Benchmark, moves from questions to spreadsheets: LBOs, DCFs, merger models, operating models, and comps spreads, built from a template or from scratch.[^4]
The best model (Claude Fable 5.2 again) scores 77.38%.
The part I'd show any managing director is the from-scratch breakdown: 90 for formulas, 80 for presentation, and 67 for the numbers themselves.
Vals' explanation is that a formula can reference the right cells even when the values in those cells are wrong.
In banking terms, the model looks right and the numbers are wrong, which is the most expensive kind of wrong because it survives a quick review.

**BankerToolBench**, from Handshake AI and McGill, is the closest thing we have to the actual job.[^2]
Its 100 tasks were built with 502 investment bankers from leading firms and took the bankers 5 hours on average (up to 21).
Each one asks for the actual deliverables (Excel models, slide decks, memos), graded against detailed rubrics.
The best of the nine models tested, GPT-5.4, scored 58.1 out of 100 on the rubrics,[^5] passed 16% of the tasks, and passed every critical criterion on only 2% of them.
When bankers reviewed the agents' deliverables, 0% were rated sendable as-is.

Since the paper came out in April, model vendors have started quoting BankerToolBench in their launch tables, with the newest models reported at up to about 82.[^6]
That's real progress, but read it with care: the scores are self-reported, run with a different agent harness, and not verified by the benchmark's authors, and nobody repeated the banker review.
And a rubric score of 80 still misses a fifth of the rubric, on a deliverable where one wrong number is the whole problem.

A fourth benchmark, FrontierFinance, points the same way.[^7]
On 25 modeling tasks that take a skilled professional more than 18 hours on average, human experts scored higher than the best AI systems and were more likely to produce client-ready work.

The pattern is consistent.
Agents are good at units of work that are short, bounded, and easy to check, and the numbers fall as the unit of work grows toward what a client actually receives.

# Why the Gap Is Where It Is

BankerToolBench breaks down the failures in GPT-5.4's runs: 41% come from code and formula generation, 27% from reasoning and logic, 18% from retrieval and persistence, and 13% from grounding and fabrication.[^2]

Behind those categories, I see five reasons:

1. **Long tasks compound small errors.** METR measures the length of tasks (in human time) that agents can complete, and that horizon has doubled roughly every seven months since 2019.[^8]
But the headline horizon is where agents succeed _half_ of the time, and the horizon at 80% reliability is about five times shorter. METR also warns that its tasks are mostly software engineering, and that a long horizon doesn't mean an agent can do that much of a high-context professional's daily work.[^9] A banking deliverable chains dozens of dependent steps, and reliability multiplies: 50 steps that are each 99% right give a chain that's right only about 60% of the time ($$0.99^{50} \approx 0.61$$). That's why a 16% pass rate on five-hour tasks doesn't contradict a 93% on earnings questions.

2. **Nothing keeps the artifacts consistent.**
The most telling failure in the BankerToolBench paper isn't exotic.
In a generated CIM, the same metric appears on two consecutive slides with conflicting values: revenue of USD 189.5bn in the key stats panel and USD 201.0bn in the financial statistics table.[^2]
Bankers call the fix _tick and tie_: every number in a deck is traced back to the model before anything leaves the building, and it's one of the first habits a junior analyst learns.
When an agent writes the model, the deck, and the memo in separate steps, each step can restate a number differently, and nothing forces them to share one source of truth.
Better models make this rarer, not impossible, so the fix belongs in the workflow.

3. **Spreadsheets full of typed-in numbers.**
In banking, a model that isn't formula-driven isn't a model: you can't flex an assumption, run a sensitivity, or audit where a number came from.
BankerToolBench found that most key values in Claude Opus 4.6's spreadsheets were hard-coded rather than formula-backed (Opus 4.5 had the same problem), which cost both models heavily on the rubrics.[^2]
EMB shows the mirror image: formulas wired to the right cells that still produce wrong numbers.
Both failures look fine in a screenshot, which is exactly why demos don't catch them.

4. **House standards nobody wrote down.**
Every bank has conventions that live in people's heads and in last year's decks: how to calendarize fiscal years, which adjustments go into EBITDA, which multiples to show, how to footnote a source, and what blue and black font mean in a model.
Benchmarks grade against generic rubrics, and your managing director grades against yours.
Even the public version of one of these skills, the adjustments category in Finance Agent, tops out at 74.7%.

5. **Data and judgment live outside the benchmark.**
Benchmarks use public filings and the open web.
Real deliverables use licensed market data, internal deal archives, and non-public information behind information barriers, so an agent at your bank has different tools, permissions, and ways to fail.
And some of the work is judgment that no rubric fully captures: which companies belong in the comps set, which deals count as precedents, what the valuation range should be, and which buyers to call first.
The lowest category in Finance Agent, precedents at 49.3%, is exactly where retrieval turns into judgment.

# A Taxonomy of AI Use Cases in Investment Banking

Most lists of AI use cases for banks are organized by workflow stage: coverage and origination, pitching, execution, due diligence, and the control functions around them.
That's how a bank is organized, but it's a poor predictor of what AI can do, because every stage mixes easy and hard work.
Execution includes reading a data room (feasible today) and producing the CIM, the model, and the management presentation as one consistent package (not feasible end to end).

A better axis is the _verb_, meaning what the AI actually does:

```mermaid
%%{init: {'theme':'base'}}%%
flowchart TB;

F["Find: search and retrieve filings, transcripts, and past deal materials"] --> R["Read: extract and summarize"]
R --> W["Write: draft text"]
W --> C["Calculate: spread financials and build or update models"]
C --> K["Check: review, tie out, and audit"]
K --> A["Assemble: combine pieces into a deliverable"]
A --> D["Decide (the banker)"]
style D fill:#ffe200,stroke:#333,stroke-width:2px
```

A seventh verb, _decide_, stays with the banker.
Cross the verbs with four levels of readiness and you get Figure 2: _ready with checks_ (usable after a light, systematic check), _assisted_ (a first draft that a banker reworks), _not yet_ (end to end, it costs more to fix than to make), and _vague promise_ (there's no task to specify or measure).

<figure class="jb_picture">
  <img src="/img/posts/2026/2026-12-04/02-use-case-taxonomy.drawio.svg" alt="Matrix of AI use cases in investment banking. Rows are verbs: find, read, write, calculate, check, and assemble. Columns are readiness: ready with checks, assisted, not yet, and vague promise. Ready with checks: cited answers from filings, transcripts, and the deal archive, earnings summaries and clause extraction, meeting prep from approved facts, spreading financials into a house template, tie-outs and hard-code audits, house-style formatting and refreshing a deck from a locked model. Assisted: comps and precedent long-lists, data room first passes, first drafts of CIM sections and memos, comps tables and model roll-forwards, model review comments, and pitch book first drafts from an approved model. Not yet: the final precedent set unsupervised, diligence sign-off, anything sent to a client unreviewed, an LBO or merger model from scratch, final reviewer sign-off, and model, deck, and memo end to end. Vague promises: AI finds the next deal, AI that understands the client, AI writes the pitch, autonomous valuation, zero-error guarantee, and an agent runs the deal process. A bottom row says decisions stay with the banker." width="100%" style="border: 1px solid #808080;">
  <figcaption class="stroke">
    Figure 2. A taxonomy of AI use cases in investment banking: what the AI does (rows) against how ready it is today (columns). The workflow stage matters less than the verb, because every stage mixes easy and hard verbs.
  </figcaption>
</figure>

A few notes on reading it:

**Find and Read are the safest place to start.**
They're where the benchmarks are strongest (84% to 93% for the best model in each of Finance Agent's top four categories), and their output is cheap to verify if every answer cites the page or the cell it came from.
That was the core design principle in [my post on reading financial documents](/blog/reading-financial-documents-with-ai): no value without a source.

**Write is safe when it doesn't create facts.**
A drafting agent should never introduce a number.
Numbers come from the model or the data, with references, and the agent writes around them.
Grounding and fabrication caused 13% of GPT-5.4's failures in BankerToolBench, and those are the hardest failures to explain to a client.

**Calculate works inside a template, not on a blank sheet.**
Spreading financials into a house template is bounded and checkable.
Building an LBO from scratch isn't (yet), as EMB's numerical scores and FrontierFinance show.

**Check is the most underrated verb.**
Flip the roles: the banker makes, and the AI reviews.
A false alarm costs the banker a minute, and a missed error leaves you where you'd be without AI, so mistakes are cheap in both directions (as long as nobody skips their own review because the checker exists).
Many of the best checks (tie-outs, hard-coded values, broken links between sheets) don't even need a language model, which I count as a feature.

**Assemble is where agents fail today**, and BankerToolBench is the evidence.
The version that works is narrow: lock the model, populate the deck from it, and tie out everything with code before a human looks at it.

**Vague promises aren't tasks.**
"AI finds the next deal" has no input, no output, and no way to check it.
More on spotting those below.

# How to Tackle the Suitable Cases

The business case for any use case fits in one line:

$$\text{T}_{\text{saved}} = T_{\text{manual}} - \left(T_{\text{AI}} + T_{\text{review}} + p_{\text{miss}} \cdot C_{\text{miss}}\right)$$

Here $$T_{\text{manual}}$$ is the banker's time without AI, $$T_{\text{AI}}$$ is the time to run the agent, $$T_{\text{review}}$$ is the time to verify its output, and $$p_{\text{miss}} \cdot C_{\text{miss}}$$ is the expected cost of an error that gets past the review.
Demos optimize the second term ("ten minutes instead of ten hours").
Projects die on the third: if checking an AI-built comps table takes as long as building one, you've saved nothing and added risk.
And reputations are lost on the fourth.

So the useful question isn't "can the AI do it?" but "how cheap is the check, and how bad is a miss?"
Figure 3 turns that question into four quadrants.

<figure class="jb_picture">
  <img src="/img/posts/2026/2026-12-04/03-triage-matrix.drawio.svg" alt="Two-by-two matrix. Horizontal axis: cost to verify the output, from cheap to expensive. Vertical axis: cost of an undetected error, from low to high. Cheap to verify and high error cost: automate the check, then use it (cited figures in client materials, tie-outs, model refreshes with a diff). Expensive to verify and high error cost: keep it human-led (valuation ranges, diligence sign-off, full deliverable sets, advice). Cheap to verify and low error cost: automate, then spot-check (meeting prep, internal search, company profiles). Expensive to verify and low error cost: use it as a draft, not an answer (buyer long-lists, first-draft CIM sections, idea generation). A dashed arrow from right to left reads make checking cheap. A side note says that a use case nobody can describe by its input, output, and check is a vague promise." width="100%" style="border: 1px solid #808080;">
  <figcaption class="stroke">
    Figure 3. Triage for AI use cases: how cheap the check is against how bad a miss is. Most of the engineering that makes AI useful in a bank moves work to the left, by making verification cheap.
  </figcaption>
</figure>

The top-right quadrant is where the BankerToolBench tasks live, and where I'd keep bankers in charge for now.
The interesting move is horizontal: most of the engineering that makes AI useful in a bank is engineering that makes checking cheap.
In practice, that comes down to five habits:

1. **Shrink the unit of work.** Prefer tasks under an hour of banker time that produce one artifact. Short tasks fail less often and are faster to check.
2. **Make every number traceable.** Each figure links to the page, table, or cell it came from, so verifying it is a click and not a re-derivation.
3. **Keep one source of truth.** The model drives the deck and the memo, never the other way around, and a tie-out script runs before anything is shared.
4. **Start internal.** Meeting prep, internal memos, and model reviews forgive mistakes that a client deck doesn't.
5. **Let the agent say "I don't know."** An agent that flags what it couldn't verify is worth more than one that's right slightly more often and silent about the rest (I wrote [a whole post](/blog/teaching-financial-ai-to-say-i-dont-know) about this).

Then measure the whole equation, not the demo: banker time per task before and after, review time, and the errors caught later.

# How to Recognize a Vague Promise

In June 2025, Gartner predicted that over 40% of agentic AI projects will be canceled by the end of 2027, because of escalating costs, unclear business value, or inadequate risk controls.[^10]
It also named a pattern: _agent washing_, the rebranding of assistants, chatbots, and RPA tools as agents without substantial agentic capabilities.
By Gartner's estimate, only about 130 of the thousands of vendors selling agentic AI are real.

A real use case has three things: a _unit of work_ (what goes in and what comes out), a _check_ (who or what verifies the output, and how long it takes), and an _owner_ (who answers when it's wrong).
A vague promise is missing at least one, and it usually describes an outcome instead of a task.
Here's how I translate the usual pitches:

| If you hear                               | Ask                                                                  |
| ----------------------------------------- | -------------------------------------------------------------------- |
| "It builds the pitch book in ten minutes" | How long until it's client-ready, and who checks the numbers?        |
| "95% accurate"                            | On which tasks, graded by whom, against which gold answers?          |
| "Fully autonomous"                        | What happens when it's wrong, and who finds out?                     |
| "AI-driven origination"                   | What's the unit of work, and what does the output look like?         |
| "Works on any company"                    | Show me a private company, a scanned data room, and our template.    |
| "It learns your house style"              | From which documents, and how do we test that it did?                |
| "Top of the leaderboard"                  | Which benchmark, which unit of work, and how does it do on our work? |

Solomon's own framing is the right filter.
Drafting is the commodity, so a pitch that only sells drafting speed is selling the 95%.
The use cases worth paying for are the ones that make the last 5% faster or safer.

# Build Your Own Evaluation Set

Public benchmarks tell you where the frontier is, but not where your desk is.
Your data, tools, templates, and house standards are different, and public benchmarks wear out: once one appears in launch tables it becomes a target, and its public tasks can leak into training data.
An internal evaluation set is the only measurement that both represents your work and stays private enough that nobody can train on it.

It's the same idea as the gold set from [my post on reading financial documents](/blog/reading-financial-documents-with-ai), scaled up from values to deliverables.
Here's how I'd build one:

1. **Harvest real tasks.** Collect requests from recent deals (the ones that actually reached analysts), and sanitize them with compliance: client names, codenames, and anything non-public.
2. **Write a task card for each.** The instruction, the inputs, a gold deliverable prepared and reviewed by bankers, and a weighted rubric (Figure 4).
3. **Mark the critical criteria.** BankerToolBench weights some criteria as critical, and Finance Agent has dealbreakers that zero out an answer. Do the same, because a wrong multiple in a comps table isn't a 5% deduction.
4. **Grade in layers.** Code first (tie-outs, hard-coded values, snapshot matches), then an LLM judge for what code can't check, calibrated against banker grades, then bankers on a sample, answering the only question that matters: would you send it?
5. **Run every task several times.** Agents aren't deterministic, so report pass rates with their spread and list every regression by name, exactly like the upgrade gate in [my last post](/blog/your-model-is-a-dependency).
6. **Keep it alive.** Retire tasks that every model passes, add new ones every quarter, and never hand the set to vendors (run their agents on it yourself).

<figure class="jb_picture">
  <img src="/img/posts/2026/2026-12-04/04-eval-task-card.drawio.svg" alt="An illustrative task card for an internal evaluation set: task IB-COMPS-014, version 3, pitching stage, verbs calculate and assemble. The instruction asks to refresh a trading comps page for a mid-cap industrial client. Inputs are a comps template, last quarter&#x27;s page, a peer list, and a market data snapshot locked to one date. The gold deliverable is prepared by one banker and reviewed by another. The rubric has three critical criteria graded by code (every multiple matches the snapshot, workbook and page show the same values, outputs are formulas and not hard-coded values) and three weighted criteria graded by a judge (calendarization, outlier flags, house style). The pass rule requires every critical criterion and a weighted score of at least 80%. A side panel shows grading in three layers: code checks on every attempt, an LLM judge calibrated against banker grades, and banker review on a sample, plus running each task five times per model version." width="100%" style="border: 1px solid #808080;">
  <figcaption class="stroke">
    Figure 4. One task from an internal evaluation set (illustrative), and how each attempt is graded. Critical criteria are checked by code, the rest by a calibrated judge, and a sample by bankers.
  </figcaption>
</figure>

How many tasks?
Start with 30 to 50, spread over the cells of Figure 2 that you care about.
That's enough to see big gaps, not small ones: with 40 tasks and a true pass rate of 50%, the 95% confidence interval is about ±15 points.
So use it to answer "is this ready for that cell?" rather than "is model A one point better than model B?"

There's a side effect I like even more.
Writing rubrics forces senior bankers to write down the house standards that agents (and new analysts) currently have to guess.

# Conclusion

The benchmarks show agents improving quickly, and they show with unusual precision where the work still breaks: long chains, consistency across artifacts, formulas, house standards, and judgment.
That's Solomon's last 5%, and in banking it's the part clients pay for.

Here are the 5 core lessons from this post:

1. **Read benchmarks as a ladder, not a league table.** Scores fall as the unit of work grows from a question to a spreadsheet to a deal deliverable.
2. **The gap is in the last 5%.** What breaks first is consistency across artifacts, formulas, house standards, and judgment, not reading or drafting.
3. **Classify use cases by verb, not by stage.** Find, read, and check are ready today (with verification built in), while assemble and decide are not.
4. **Make checking cheap.** Citations, one source of truth, and tie-out scripts move work out of the human-led quadrant.
5. **Measure on your own work.** A private evaluation set built from your deals beats any leaderboard.

The leaderboards will keep climbing, and some cells in Figure 2 will change color within a year.
Your evaluation set is how you'll know which ones before your clients do.

# Footnotes

[^1]: Paolo Confino, [_Goldman Sachs CEO Says That AI Can Draft 95% of an IPO Prospectus in Minutes_](https://fortune.com/2025/01/17/goldman-sachs-ceo-david-solomon-ai-tasks-ipo-prospectus-s1-filing-sec) (Fortune, 2025).

[^2]: Elaine Lau et al., [_BankerToolBench: Evaluating AI Agents in End-to-End Investment Banking Workflows_](https://arxiv.org/abs/2604.11304) (arXiv, 2026).

[^3]: Vals AI, [_Finance Agent Benchmark v2.1_](https://www.vals.ai/benchmarks/fabv2-1) (leaderboard, accessed December 2026).

[^4]: Vals AI, [_EMB v1.1: Excel Modeling Benchmark_](https://www.vals.ai/benchmarks/emb-v1-1) (leaderboard, accessed December 2026).

[^5]: Handshake AI, [_BankerToolBench: Evaluating AI Agents in End-to-End Investment Banking Workflows (Slides)_](https://neurips.cc/media/neurips-2026/Slides/139094_T3hlnTt.pdf) (NeurIPS, 2026).

[^6]: BenchmarkList, [_BankerToolBench Results_](https://benchmarklist.com/benchmarks/bankertoolbench/) (vendor-reported scores collected from launch materials, accessed December 2026).

[^7]: Michael Krumdick et al., [_FrontierFinance: A Long-Horizon Computer-Use Benchmark of Real-World Financial Tasks_](https://arxiv.org/abs/2604.05912) (arXiv, 2026).

[^8]: Thomas Kwa et al., [_Measuring AI Ability to Complete Long Tasks_](https://arxiv.org/abs/2503.14499v1) (arXiv, 2025).

[^9]: METR, [_Task-Completion Time Horizons of Frontier AI Models_](https://metr.org/time-horizons/) (accessed December 2026).

[^10]: Gartner, [_Gartner Predicts Over 40% of Agentic AI Projects Will Be Canceled by End of 2027_](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) (press release, 2025).
