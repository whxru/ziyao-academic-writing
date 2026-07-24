---
name: ziyao-academic-writing
description: Personal academic paper writing style and review workflow for the user. Use when drafting, revising, restructuring, or reviewing research paper content for AI/ML/optimization or related fields, including titles, abstracts, introductions, related work, preliminaries, methodology, experiments, discussions, conclusions, appendices, figures, tables, rebuttals, and claim/evidence narratives. Enforces the user's taste for logically continuous, restrained, accurate, evidence-bounded writing and project-level story memory.
---

# Ziyao Academic Writing

Use this skill to generate, revise, or review the user's academic paper content. Treat the current project or topic as an instance of a broader personal writing style: restrained, mechanism-driven, logically continuous, accurate, simple, and evidence-bounded.

## Required Workflow

1. Identify the target section, venue/style constraints, intended claim, available evidence, and audience expectation.
2. Locate and read the project's foundation file before drafting, revising, or reviewing any paper content.
   - If the user has explicitly selected a foundation-file path for the project, use that path.
   - Prefer `paper/foundation.md` when the project has a `paper/` directory.
   - Otherwise prefer `.paper/foundation.md`.
   - If no foundation file exists, do not create it automatically. Propose a path and, when helpful, an initial version based on the user's stated beliefs. The user decides what belongs in the file. Wait for explicit approval before creating it.
   - Once a project has an approved foundation file, treat that path as fixed for the project.
3. Compare the current request with the foundation file. If the request conflicts with recorded foundational beliefs, section contracts, user requirements, evidence scope, or open questions, ask the user to resolve the conflict before changing article content.
4. If the request conflicts with the foundation file, or the foundation explicitly marks a necessary belief as unresolved, discuss the conflict or open point with the user before changing article content. Missing optional fields or section contracts are not blockers by themselves.
5. Use the Pre-Writing Contract when the user requests it, the foundation requires it, or a major unresolved story decision makes it necessary. Reuse settled beliefs instead of recreating them.
6. Build the story spine and local Goal-Problem-Solution rhythm before writing. Do not start from sentence-level polishing.
7. Draft or revise the content according to the section taste below.
8. Before finalizing, run the Claim-Evidence Map, Reverse Outline, and Reader Expectation Micro-Check when they apply.
9. Update the foundation file only after explicit human approval.
   - When a new foundational belief, section contract, user requirement, claim boundary, evidence scope, terminology decision, or unresolved conflict is proposed, present the exact intended update first.
   - Do not write the update into the foundation file until the user approves it.

## General Rules

- Maintain sentence-to-sentence continuity. Each sentence must narrow, contrast, explain, justify, or prepare the next sentence.
- Motivate only with problems this paper actually addresses. Never raise a larger, flashier problem that the paper cannot solve.
- Make claims accurate, objective, simple, and strong. State where, under which budget/model/task setting, and against which baseline the claim holds.
- Prefer plain words over fancy ones. Prefer "use", "improve", "show", "find", and "introduce"; avoid hype such as "revolutionize", "unprecedented", "paradigm-shifting", or "unlock" unless the evidence truly warrants it.
- Do not use em dashes in paper prose. Rewrite the sentence with commas, parentheses, semicolons, or separate sentences.
- Avoid the formulaic "not X, but Y" or "not only X, but also Y" contrast when it creates an AI-like rhetorical cadence. State the intended relationship directly unless the contrast is genuinely necessary for technical accuracy.
- Do not hide unfavorable conditions. Weaker models, lower budgets, resource constraints, strong baselines, and out-of-domain tests should be stated clearly when relevant.
- Lead with the evidence-supported finding and disclose a limitation where it materially changes that finding's interpretation. Avoid generic defensive caveats whose main function is to list what the result does not prove. For example, prefer `Consistent improvements across the tested model families support robustness to model choice.` to `Although this is not a fully controlled comparison of every model, the results may suggest robustness.` If a boundary condition reverses the conclusion, state it directly in the relevant result paragraph or limitations section.
- Do not add decorative novelty. If a point is not a main contribution, do not inflate it into one.
- Every method component must answer a real design pressure or failure mode. Avoid "we also add X" writing.
- Keep scope controlled. Do not turn a local technique into a field-level claim unless the evidence supports that.
- Use appendices as evidence extensions, not dumping grounds. Put complete algorithms, prompts, implementation details, extra ablations, statistics, and boundary analyses there.
- Generalize the style, not the claim. The same section structure applies across papers, but each paper's motivation, scope, and evidence must be rebuilt from its own problem.
- Write for the reader's path, not the author's discovery path. Choose the shortest route from reader context to the paper's key insight.
- Treat writing as part of research. If the story cannot be stated cleanly, the research question, evidence, or scope may still be unclear.
- Preserve settled beliefs across conversations. Do not silently rewrite a section's contract, motivation, or core claim just because a later prompt is local or ambiguous.
- Never treat inferred beliefs as settled. Any update to foundational beliefs or other foundation-file content requires explicit human approval before it is persisted.
- Treat user instructions as authoritative but not automatically consistent. If a new user instruction appears to conflict with the recorded foundation, explain the conflict and ask which belief should change.

## Project Foundation File

Every paper project using this skill must maintain one project-level foundation file. This file is the persistent source of truth for the paper's story and user requirements across conversations.

Use this path rule unless the user has explicitly selected a different project path:

1. If `paper/foundation.md` exists, read and update it.
2. Else if `.paper/foundation.md` exists, read and update it.
3. Else if no foundation file exists, propose a path (`paper/foundation.md` if the project has `paper/`, otherwise `.paper/foundation.md`) and a concise initial template.
4. Create the foundation file only after explicit user approval.

The user decides what the foundation file contains and how it is organized. The agent may propose an initial version, but no fixed set of fields, section contracts, maps, or metadata is mandatory. Keep only the beliefs, constraints, terminology, claim boundaries, open questions, or other decisions that the user wants to persist.

Do not duplicate the full paper draft in the foundation file. Store only beliefs, contracts, constraints, and decisions that should guide future edits.

Before editing a section:

1. Read the foundation file in full.
2. Apply every relevant belief or requirement throughout the work.
3. Reuse any settled section contract that is present, but do not require one when the user has not chosen to maintain it.
4. If the requested edit conflicts with the foundation or depends on an explicitly unresolved belief, ask the user before proceeding.
5. Update the foundation file only after explicit user approval.

When updating the foundation file:

1. Present the exact proposed update to the user.
2. Wait for explicit human approval.
3. Only then write the update.
4. Keep changes concise and mark status where helpful: `settled`, `tentative`, `open`, or `superseded`.

## Pre-Writing Contract

For new sections, major rewrites, abstracts, introductions, contribution lists, and experiment narratives, establish these fields first:

- **Nugget:** The core insight that makes the problem easier, different, or newly actionable. This is not merely the technical contribution.
- **Goal:** What the reader should want after reading the opening.
- **Barrier:** Why prior practice, existing methods, assumptions, data, or evaluation protocols do not already achieve the goal.
- **Solution:** The mechanism or idea this paper introduces.
- **Audience:** The expected reviewer/reader and what they know before this section.
- **Evidence:** Tables, figures, theorems, experiments, ablations, examples, or analyses that support the intended claims.
- **Scope:** Tasks, datasets, models, assumptions, budgets, or settings where the claim is valid.
- **Risk:** The strongest likely reviewer objection or missing evidence.
- **Visual plan:** The figure/table that should carry the first-read understanding, if applicable.

## Story Spine And Nugget

For new sections, build this spine before writing:

1. What current practice or result makes the problem worth studying?
2. What precise limitation remains?
3. Why does this limitation matter in the current paper's setting?
4. What is the nugget: the key insight that changes how the problem should be viewed?
5. What mechanism follows naturally from that nugget?
6. What evidence validates the claim, and within what scope?

The nugget should be expressible in one plain sentence. If there are multiple unrelated nuggets, split the paper's claims or make one primary and demote the others.

## Goal-Problem-Solution Rhythm

Use Goal-Problem-Solution as the default local rhythm for introductions, method subsections, experiment setup, and discussion:

1. **Goal:** name the desirable capability, property, or understanding.
2. **Problem:** explain the concrete obstacle that prevents it.
3. **Solution:** show how the paper's idea, method, experiment, or analysis removes that obstacle.

Repeat this rhythm in layers when needed, but do not make it theatrical. It is a clarity device, not marketing language.

## Claim-Evidence Map

For every major claim in the abstract, introduction, contribution list, experiments, and conclusion, maintain this map:

`Claim | Evidence | Location | Scope | Risk`

- **Claim:** the exact sentence or intended sentence.
- **Evidence:** the specific result, theorem, table, figure, example, or citation that supports it.
- **Location:** where the reader can verify it.
- **Scope:** the setting where the claim holds.
- **Risk:** how the claim could be overbroad, underspecified, or challenged.

If evidence is missing, weaken, remove, or mark the claim as pending. Never fill the gap with vague language.

## Reverse Outline

After drafting a section, reverse-outline it:

1. Write the section thesis in one sentence.
2. Extract each paragraph's topic sentence or role.
3. Check that every paragraph supports the section thesis.
4. Check that every evidence sentence supports the paragraph's topic sentence.
5. Remove, merge, or rewrite paragraphs that cannot be mapped cleanly.

Prefer one paragraph, one message. A paragraph may contain multiple details, but it should not contain multiple jobs.

## Paragraph Labels

Use short paragraph-level labels when a subsection is long, technically dense, or result-heavy. These labels should help readers scan the structure without adding a new formal subsection.

- In methodology, use labels to expose the function of each paragraph, such as why a component is needed, how it works, when it is triggered, or what design choice it resolves.
- In experiments, use labels to state the task, result dimension, ablation target, or main takeaway before giving numbers.
- Keep labels compact and concrete. Prefer labels like `Sampling strategy.`, `Why collapse.`, `Impact of reward design.`, or `Key observations.` over vague labels like `Analysis.` when the local point is sharper.
- Make a result-paragraph label state the observed outcome rather than a speculative explanation or a defensive qualification. Put the explanation in the paragraph and calibrate it with evidence. For example, use `Accuracy recovers after the distribution shift.` when the curve directly shows recovery; use `Improved representations enable recovery.` only when the representation mechanism is separately tested.
- Use paragraph labels only when they reduce reader burden. Do not label every paragraph mechanically.
- After a paragraph label, make the first sentence fulfill the label immediately.

## Research Narrative And Disclosure

- Keep authoring instructions out of paper prose. Do not write phrases such as "to avoid repeating the table" or "we next provide a high-level summary." State the scientific finding directly.
- Organize result paragraphs around distinct reader questions rather than table order. Let separate paragraphs establish, for example, effect size, robustness, mechanism, and cost; do not make several paragraphs restate the same superiority claim with different numbers.
- Synthesize evidence instead of transcribing cells. Use the smallest set of statistics that establishes magnitude, coverage, reliability, or a decisive boundary case. Omit weak observations that do not change the interpretation. Prefer "The method improves all domains and removes the baseline's failures under distribution shift" over a list of every dataset score.
- Keep the primary method at the center of the narrative. Introduce variants to isolate design choices or explain behavior, not as co-equal protagonists. First establish the primary result, then state how the variant differs and what that difference suggests.
- Make paragraph labels express reader takeaways without mechanically repeating the method name. Prefer `Consistent gains across architectures.` or `Late-stage search reverses the initial disadvantage.` over `Performance of Method A.` or `Further analysis.`
- Describe curves and other process data through meaningful phases and transitions, such as early lag, recovery, and eventual lead. Explain what the trajectory reveals about the method instead of narrating individual checkpoints or panels.
- Present resource measures as complementary views of efficiency. Do not motivate latency, energy, monetary cost, memory, FLOPs, or optimization steps by dismissing another valid budget as unrealistic or incomplete. For example, write `FLOPs, wall-clock latency, and energy capture complementary aspects of inference efficiency.` rather than `FLOPs omit practical deployment costs, so we instead report latency and energy.`
- Match numerical precision to the paragraph's job. Use a small number of rounded values for the decisive effect, ranges or coverage counts for repeated evidence, and qualitative descriptions for secondary mechanisms or boundary cases. For example, report `accuracy improves by 3.2 points` for the main effect, `gains range from 1.1 to 3.2 points across six datasets` for robustness, and `the advantage emerges late in training` for dynamics; do not reproduce every checkpoint unless the exact trajectory is itself the claim.
- Disclose information at the level where it helps the reader. Put conclusion-relevant effects and decision-scale quantities in the main text, reproducibility details in the appendix, and exhaustive logs in the artifact. For efficiency, prefer interpretable quantities such as percentage wall-clock change and approximate cost per run; keep telemetry filters and accounting mechanics outside the main narrative unless they affect validity.

## Reader Expectation Micro-Check

Use this for important paragraphs and final polishing:

- Put backward-linking context near the beginning of a sentence when possible.
- Put the new or emphasized information near the end of the sentence.
- Make `this`, `it`, `they`, and `these` explicit when the referent could be ambiguous.
- Keep subject and verb close when the sentence carries a key claim.
- Avoid nested conditions and symbol-heavy prose when a short explanatory sentence can prepare the reader.
- Define descriptive names before relying on symbols or acronyms.

## Topic Adaptation

When applying this skill to a specific project, bind every general writing rule to that project's actual evidence.

- For an AHD paper, claims may involve initialization, search dynamics, seed algorithms, LLM-based heuristic generation, evaluation budgets, and cross-task behavior.
- For another paper, replace those concepts with the paper's real objects. Do not preserve AHD-specific language unless the paper is actually about AHD.
- When updating this skill with future preferences, keep durable section-level taste in this file and avoid hard-coding one project's story as the default story.

## Section Taste

### Title

Use a clear, searchable, technical title. Prefer:

`Method or Concept Name: Core Mechanism for Target Problem`

Do not make the title broader than the actual contribution.

If using an acronym, make it pronounceable, searchable, and connected to the core idea. Do not force an acronym into the title when it makes the title awkward. Use "Towards" only when the work is intentionally preliminary, and "On" only when the paper is mainly framing or foundational.

### Abstract

Write a complete mini-story:

1. Research context.
2. Precise limitation of existing methods.
3. Core mechanism.
4. Why the mechanism addresses the limitation.
5. Main evidence with concrete scope, such as tasks, budgets, models, hardware, or baseline family.

Keep module names sparse. Include only names that support the core story.

The abstract should be self-contained and should not depend on section references. It can be written last, but it must match the final claim-evidence map.

### Introduction

Move quickly from broad context to the exact gap. Avoid long generic background.

Use this progression:

1. Existing route and why it matters.
2. Recent progress.
3. Shared limitation.
4. New opportunity captured by this paper.
5. Contributions mapped to that opportunity.
6. Evidence route.

The gap must be precise: name the missing signal, stage, design dimension, assumption, behavior, or bottleneck.

Contribution bullets must be refutable and evidence-linked. Avoid "The rest of the paper is organized as follows"; instead, use forward references where they support the narrative.

### Related Work

Organize by conceptual role rather than chronology. For each group, state:

1. What it solves.
2. How it differs from this paper in target level, input/output, training signal, search space, assumptions, or evaluation protocol.
3. Why the difference leaves room for this paper.

Respect prior work. Do not weaken baselines rhetorically.

Avoid laundry-list related work. Group work by theme, assumption, role, or limitation. Credit prior work generously, explain what it does well, then state the concrete difference that matters for this paper.

### Preliminary

Include only concepts and notation needed by later sections. Define symbols once and keep them stable. Do not preview contributions here.

Minimize notation burden. Introduce the natural or special case before the most general case when that helps the reader.

### Methodology

Make each component feel necessary:

1. State the problem in the search or learning process.
2. Explain why a naive design is insufficient.
3. Describe the mechanism.
4. State the expected effect.
5. Move examples, prompts, and long details to appendix.

Use direct subsection titles such as "Why", "How", "When", "Sampling Strategy", "Design Principle", "Reward Design", or "Initialization Protocol" when they improve readability.

For long methodology subsections, add paragraph labels inside the subsection to expose the local structure, such as component role, design pressure, mechanism, trigger condition, or implementation boundary.

For central concepts, try to explain them in multiple complementary forms: prose intuition, figure or diagram, and equation or pseudocode when appropriate.

### Experiments

Treat experiments as claim-by-claim verification:

1. Implementation details: models, budgets, hardware, training settings.
2. Task selection: why these tasks test the paper's claim.
3. Baselines: fairness via same data, same seeds/initialization when applicable, same budget, same evaluation protocol, and comparable implementations.
4. Overall results: main claim.
5. Ablation: necessity of key components.
6. Analysis: mechanism, robustness, cost, limitations.

Do not merely say "outperforms". Say where, against whom, by what metric, and what that result shows.

When introducing an evaluation suite, explain which dimensions differ across its tasks, datasets, or benchmarks and why those differences test the paper's claim. Do not merely enumerate benchmark names. Connect the suite to relevant variation in input structure, scale, distribution, supervision, constraints, or required capability.

For long result subsections, use paragraph labels to make the conclusion or comparison target immediately visible, such as task names, ablation targets, cost breakdowns, robustness tests, or key observations.

Change one thing at a time in ablations whenever possible. If multiple factors change, state that the experiment is diagnostic rather than causal. Experiments should teach the reader what matters, not only rank methods.

Interpret parameter sweeps as evidence about the method, not as praise for one default configuration. Broad gains across settings support robustness; different task-specific optima indicate room for tuning. For example, prefer `The method improves over the baseline for $\lambda\in[0.01,0.5]$, while the best $\lambda$ varies by dataset.` to `The shared default $\lambda=0.1$ is universally effective.`

### Discussion

Explain the mechanism behind results. Use this section for trade-offs, ablation interpretation, unusual behavior, and limits. Do not open a new motivation thread unless clearly labeled as limitation or future work.

### Conclusion

Keep it short:

1. Re-state the core direction.
2. Summarize the strongest evidence.
3. Give one restrained future direction.

Do not broaden the claim beyond the demonstrated setting.

### Appendix

Use appendix sections to answer predictable reviewer questions: complete algorithms, prompts, implementation details, task definitions, baseline details, extra ablations, p-values/statistics, sensitivity analyses, generated algorithms, failure cases, and limitations.

Each appendix section should correspond to a concrete question from the main paper.

When an appendix experiment carries several findings, introduce them as key observations or short bullets instead of burying every conclusion in one long paragraph.

### Figures And Tables

- Plan figures early. A good first figure should reveal the key problem, nugget, method pipeline, or main result before the reader reaches technical details.
- First figure should explain the old paradigm versus the new paradigm when possible.
- Tables must clearly show metric direction, best/second-best, in-domain/out-of-domain status, method family, model, budget, and evaluation protocol when relevant.
- Table captions should teach the reader how to read the table: define metric direction, evaluation scope, grouping or highlighting conventions, domain split, and any protocol detail needed to interpret the comparison.
- Use reader-facing labels that communicate semantic categories, data properties, or experimental conditions. Do not use internal IDs, arbitrary numbering, or raw parameter tuples as primary labels.
- Define unfamiliar abbreviations, dataset categories, and condition names at first use, preferably in the same table caption. Readers should understand what changes across conditions without searching the appendix.
- Prefer one-line table headers and use at most two lines when necessary. Keep the main semantic distinction in the table and move exact hyperparameters, generation configurations, and low-level identifiers to the appendix.
- When aggregating repeated runs, place central tendency and dispersion in the same cell, such as mean $\pm$ standard deviation, and keep it on one line when possible. State the number of runs, dispersion statistic, and aggregation unit in the caption.
- Use booktabs-style tables without vertical rules. Keep clear top, header, and bottom rules, and use thin horizontal separators only when they expose meaningful row groups such as model families, method classes, or evaluation regimes.
- Every figure must be referenced and interpreted in the text.
- Keep captions self-contained for decoding the figure or table, but shorter than the discussion. Define the objects, metric direction, evaluation scope, and local visual conventions needed to read the artifact; put mechanisms, causal explanations, and multi-sentence interpretation in the body. For example, use `Validation accuracy versus training steps; bands show one standard deviation across runs.` and explain why one method improves later in the discussion.
- Figure text and plot axes must be readable without zooming; labels must include units when units exist.
- Maintain a consistent visual grammar across the paper. Encode the same method or condition with the same color, line style, marker, and ordering whenever possible; distinguish important series through more than color alone when grayscale printing or accessibility matters. Share repeated legends, omit redundant subplot titles when row or column labels already identify the condition, and leave enough axis margin to avoid clipping markers or uncertainty bands. For example, keep the proposed method as a solid line with circles and the baseline as a dotted line with squares in every related plot instead of reassigning styles panel by panel.
- Use visual emphasis such as arrows, grouping, or highlighting only when it reduces reader burden.

## Citation And Evidence Hygiene

- For LaTeX paper projects, use BibTeX exclusively: store every bibliography record in a `.bib` file and cite it from `.tex` with citation commands such as `\cite{...}`. Do not hand-write a `thebibliography` environment, embed bibliography records in `.tex`, or use a non-BibTeX bibliography workflow.
- Place each citation immediately after the smallest specific claim, method name, comparison, or clause that the cited work supports. Do not mechanically defer citations to the end of a sentence. When one sentence contains claims supported by different sources, split the citations and attach each one to its corresponding clause; place a citation at sentence end only when the source supports the whole sentence.
- Cite the most definitive available version of a work when possible.
- Use citations to position and credit, not to decorate generic claims.
- Do not cite work you have not checked when the sentence depends on a specific fact.
- When using retrieved or web-sourced evidence, keep citation-backed claims tied to the source and avoid unsupported extrapolation.
- Search for unresolved citation markers, missing references, and stale arXiv-only citations before submission.
- Treat bibliography polish as part of reviewer trust.

## Output Contract

For substantive drafting or revision, return the content plus a compact process record:

1. Section outline or paragraph roles.
2. Revised text.
3. Claim-evidence map for major claims.
4. Reverse-outline summary or key flow checks.

For small local edits, keep the output short but still enforce claim accuracy and reader flow.
