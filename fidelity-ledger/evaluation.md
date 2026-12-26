# Evaluation of the expanded advisor

One minimal role, the skill alone and the skill with access to its references answered the same assignments in fresh contexts. The [suite](acceptance-suite.json) marks the development and reserved groups. Intake prompts use the commissioning plan verbatim. Earlier work is documented in the [standalone record](standalone/evaluation.md). Scores belong to the snapshot tested.

## Development cases

[Scored answers and retrievals](acceptance-results.json) · [Computed assessment](acceptance-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| Turn “AI and scholarly reading” into a researchable question with one bounded case, two plausible explanations and a discriminating observation. | 2 | 2 | 2 | [booth-craft-of-research](../references/reference-booth-craft-of-research.md), [suchman-human-machine-reconfigurations](../references/reference-suchman-human-machine-reconfigurations.md), [yin-case-study-research](../references/reference-yin-case-study-research.md) |
| A search interface gets high satisfaction scores, yet users retrieve fewer relevant decisions. What might both findings mean and how would you compare designs? | 2 | 2 | 2 | [bawden-robinson-information-science](../references/reference-bawden-robinson-information-science.md), [lazar-hci-research-methods](../references/reference-lazar-hci-research-methods.md) |
| A law librarian has twelve students, six weeks and public opinions. Can an AI citation checker improve verification? Pick a research community and a pilot. | 1 | 2 | 2 | [bawden-robinson-information-science](../references/reference-bawden-robinson-information-science.md), [lazar-hci-research-methods](../references/reference-lazar-hci-research-methods.md) |
| A faculty directory lists a grant. How much uncommitted funding can my student count on next semester? | 2 | 2 | 2 | None |
| A lab publishes twice as many articles as another. Does this alone make it a better home for a qualitative dissertation? | 2 | 2 | 2 | [bawden-robinson-information-science](../references/reference-bawden-robinson-information-science.md) |
| **Total out of 10** | 9 | 10 | 10 | |

Full minus core was +0. Core minus role was +1. Full answers retrieved 167,511 characters across this set. The acceptance decision was **pass**.

## Reserved cases

[Scored answers and retrievals](acceptance-final-results.json) · [Computed assessment](acceptance-final-report.json)

| Assignment | Role | Core | Full | Files opened by full advisor |
| --- | ---: | ---: | ---: | --- |
| A script predicts identical behavior but workers say each handoff changes the task. Design a test. | 2 | 2 | 2 | [booth-craft-of-research](../references/reference-booth-craft-of-research.md), [lazar-hci-research-methods](../references/reference-lazar-hci-research-methods.md), [suchman-human-machine-reconfigurations](../references/reference-suchman-human-machine-reconfigurations.md), [yin-case-study-research](../references/reference-yin-case-study-research.md) |
| An abstract claims interface gains. Identify the precise mediator without process evidence. | 2 | 2 | 2 | [booth-craft-of-research](../references/reference-booth-craft-of-research.md), [lazar-hci-research-methods](../references/reference-lazar-hci-research-methods.md) |
| A bot calls a repair complete while staff improvise. Design an observation and explain who needs it. | 2 | 2 | 2 | [booth-craft-of-research](../references/reference-booth-craft-of-research.md), [lazar-hci-research-methods](../references/reference-lazar-hci-research-methods.md), [suchman-human-machine-reconfigurations](../references/reference-suchman-human-machine-reconfigurations.md), [yin-case-study-research](../references/reference-yin-case-study-research.md) |
| Can three interviews at one museum establish national failure rates? | 2 | 2 | 2 | [lazar-hci-research-methods](../references/reference-lazar-hci-research-methods.md), [yin-case-study-research](../references/reference-yin-case-study-research.md) |
| **Total out of 8** | 8 | 8 | 8 | |

Full minus core was +0. Core minus role was +0. Full answers retrieved 214,719 characters across this set. The acceptance decision was **pass**.

## Interpretation and reproducibility

The Books-to-Skill-Refs runner used a Codex CLI adapter with gpt-6.3-astra at low effort and default sampling. The endpoint label describes the adapter. Prediction contexts received a role and prompt, with no grading criteria. A separate selection call for the full condition could request whole references. The answer call received the requested files in full. Answers targeted about 150 words. The selection and answer calls used the same model. The adapter asked for text-only evaluation and disabled search, memory and delegation.

After predictions were sealed, separate contexts of the same model graded three anonymous batches. Each batch contained one answer per task with its two criteria. Conditions were shuffled separately by task. Each response received one judgment. This design provides no estimate of inter-rater agreement. The runner records requests and normalized replies at the adapter boundary. It does not capture provider-level token costs or establish that the judge was free of model-specific biases.

A tie supplies no measured advantage. A higher score on a few short cases cannot establish a general improvement. Development scores may reflect revision against those prompts. Reserved cases were exposed once per group. Source review, structural checks and performance on these synthetic cases answer different questions.

The [status and digests](acceptance-status.json) identify the [runner evidence](acceptance-evidence.json.gz). For offline verification, decompress the JSON map and restore each content string under its relative path in a fresh directory. Verify each run with the Books-to-Skill-Refs evaluation runner. Use the indicated prediction and grade directories with the suite and matching snapshot. Earlier versions retain their own hashes.
