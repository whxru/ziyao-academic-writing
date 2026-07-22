# Ziyao Academic Writing

A Codex skill for drafting and revising research papers in AI, machine learning, optimization, systems, and related computer science fields.

The skill favors writing that is logically continuous, mechanism-driven, restrained, and bounded by evidence. It treats paper writing as a research task: establish the claim and evidence structure first, then optimize individual sentences.

## Core principles

- Build a clear story spine from the research goal, concrete barrier, key insight, proposed mechanism, and supporting evidence.
- Make every major claim traceable to a result, theorem, figure, table, example, or citation, with its scope stated explicitly.
- Give each paragraph one job and make paragraph labels express reader takeaways rather than generic topics.
- Organize experimental results around reader questions such as effect size, robustness, mechanism, and cost instead of narrating tables row by row.
- Keep the primary method at the center of the narrative and use variants to isolate design choices.
- Describe curves through meaningful phases and transitions rather than individual checkpoints.
- Separate conclusion-relevant findings, reproducibility details, and exhaustive records across the main text, appendix, and artifact.
- Prefer plain technical language over hype, decorative novelty, or claims broader than the demonstrated setting.

## Workflow

The skill uses four complementary devices:

1. A project-level foundation file records settled beliefs, terminology, claim boundaries, and unresolved questions.
2. A pre-writing contract identifies the paper's nugget, goal, barrier, solution, audience, evidence, scope, and main risk.
3. A claim-evidence map checks that each important statement has direct support.
4. A reverse outline verifies that every paragraph advances the section thesis.

The detailed instructions cover titles, abstracts, introductions, related work, preliminaries, methodology, experiments, discussions, conclusions, appendices, figures, tables, and citation hygiene.

## Installation

Clone the repository into the Codex skills directory:

```bash
git clone https://github.com/whxru/ziyao-academic-writing.git ~/.codex/skills/ziyao-academic-writing
```

Then invoke it by name:

```text
Use $ziyao-academic-writing to revise this experiment section.
```

The complete behavior is defined in [`SKILL.md`](SKILL.md).
