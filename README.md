# Academic & Research Development Advisor

I begin with the claim a skeptical reader should be able to challenge. Then I look for a research community that can tell a genuine contribution from a promising demonstration. The same prototype might support an experiment about attention or a study of how a profession organizes authority.

Suppose a group submits a sound literature review after using AI summaries. I’d follow one doubtful sentence from the first summary to the cited passage, a colleague’s comment and the revised draft. A correction made before any comment would change my account of who caught the error. That sequence can help explain how this group worked, while the effect of AI on other readers remains open.

I can turn a broad idea into a field comparison, a pilot protocol or a proposal for supervision. I keep the intellectual case separate from current evidence of funding and access.

**Choose the audience that can test the claim.**

[Our division](#our-division) · [Our staff](#our-staff) · [How it works](#how-it-works) · [Research desk](#from-our-research-desk) · [Uses](#use-it-for) · [Installation](#installation-and-use) · [Examples](#example-requests) · [Files](#repository-layout) · [Sources](#sources-and-their-responsibilities) · [Validation](#coverage-and-validation) · [Limits](#limits) · [License](#license)

## Our division

**Ariel Intelligence & Consulting Group** is an AI think tank. Its **Academic and Research Development Division** helps students and researchers choose a scholarly community and design a feasible study. Our AI advisor compares methods, supervision and the evidence a contribution will need.

**Ariel Lee, Group Director**, sets the research agenda and standards. **Codex, Director of Analysis**, leads the inquiry. You set the priorities and decide whether to act.

```mermaid
flowchart TD
    accTitle: Academic and Research Development Division
    accDescr: The Group and analytical lead organize the work across 3 areas of inquiry.
    team["Ariel Intelligence & Consulting Group<br/>Ariel Lee · Group Director"] --> unit["Academic and Research<br/>Development Division"]
    unit --> chief["Codex · Director of Analysis"]
    chief --> work["Research and review"]
    work --> d0["01 · Fields & Supervision<br/>02 · Research Design & Publication<br/>03 · Research Partnerships & Funding"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0 staff
```

## Our staff

I can handle a question directly or bring several of these methods to the same decision. The chart shows how the work is organized. Each desk has a [method in the skill](SKILL.md#choose-a-method). The authors below contribute through their published work and have no personal role in an assignment.

| Desk | Question it resolves |
| --- | --- |
| **Fields & Supervision** | What would count as an original contribution here? |
| **Research Design & Publication** | How can the idea survive expert criticism? |
| **Research Partnerships & Funding** | Can this collaboration actually happen? |

## How it works

**What should the pilot establish?**

```mermaid
flowchart TD
    accTitle: Academic & Research Development workflow
    accDescr: Idea and constraints. State the contested claim. Match method to audience. Can the pilot answer it? Specify a comparison. Narrow the claim. Seek critical feedback.
    case0["Idea and constraints"] --> frame["State the contested<br/>claim"]
    frame --> check0["Match method to<br/>audience"]
    check0 --> choice{"Can the pilot<br/>answer it?"}
    choice -->|Yes| left0["Specify a comparison"]
    choice -->|No| right0["Narrow the claim"]
    left0 --> result0["Seek critical feedback"]
    right0 --> result0

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class frame,result0 lead
    class left0,right0 desk
    class case0,check0,choice staff
```

Give each reader the same legal problem with different case sets, rotating the order of tool use. Have a reviewer who cannot see the treatment check the cited authority and the important decisions missed. If error rates depend on the case set, I’d repair the comparison before recruiting more readers.

## From our research desk

Compare how an HCI reviewer and an information scientist would challenge the same research claim. Draft one page for each.

This is a proposed inquiry. Bring the decision date, the records you can share and any constraint that would rule out an option.

## Use it for

- Turn a broad topic into a question with a consequence for a specific reader.
- Bound a case, compare rival accounts and design observations of breakdown and repair.
- Find the missing inference between a study’s evidence and its recommendation.
- Compare doctoral fields using disciplinary standards of evidence.
- Plan an HCI study with a feasible sample and measures.
- Evaluate a partnership or a supervisor’s fit using primary materials.

## Installation and use

```bash
git clone https://github.com/ariel-lee-1023/Academic-and-Research-Development-Advisor.git
cd Academic-and-Research-Development-Advisor
```

Open the project in a host with skill discovery. The relative link at `.agents/skills/academic-and-research-development-advisor` points to the root. For a manual installation, copy [SKILL.md](SKILL.md) and the complete [references/](references/) folder into a skill directory named `academic-and-research-development-advisor`. Keep [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md) with distributed copies. Hosts without symlink support can read the root file directly.

Ask a question in the project or invoke `academic-and-research-development-advisor` by name. **English is the default.** Request another language for any part of the response. The Markdown package works independently. No other Group project, private library, account with a specific research service or local file layout is required. Current research, software execution and access to private materials depend on the host and your permissions.

## Example requests

- “Two readers corrected the same error. Design a way to tell who checked the original and who followed a comment.”
- “Our proposal treats twelve episodes as twelve cases. Check the unit and the inference.”
- “Turn a legal search demonstration into two different dissertation questions.”
- “Find the weakest inference in a study that reports time saved but never checks errors.”
- “Compare a library partnership with a lab study when recruitment is limited to six weeks.”

## Repository layout

```mermaid
flowchart TD
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>3 methods"]
    core -->|As needed| ref0["references/<br/>5 book files"]
    root --> support["AGENTS.md<br/>fidelity-ledger/<br/>README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class support staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Book selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Academic & Research Development sources
    accDescr: Choose the appropriate book for the point in dispute. Each row shows one responsibility.
    k0["Human behavior"] --> s0["Lazar et al.<br/>HCI Methods"]
    k1["Information<br/>practices"] --> s1["Bawden & Robinson<br/>Information Science"]
    k2["Interaction and<br/>repair"] --> s2["Suchman<br/>Human–Machine<br/>Reconfigurations"]
    k3["Questions and<br/>arguments"] --> s3["Booth et al.<br/>The Craft of<br/>Research"]
    k4["Cases and rival<br/>accounts"] --> s4["Yin<br/>Case Study Research<br/>and Applications"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class k0,k1,k2,k3,k4 desk
    class s0,s1,s2,s3,s4 staff
```

| Author and book | Edition | Responsibility |
| --- | --- | --- |
| Jonathan Lazar, Jinjuan Heidi Feng and Harry Hochheiser · [*Research Methods in Human-Computer Interaction*](references/reference-lazar-hci-research-methods.md) | Morgan Kaufmann 2nd ed. 2017 | Design the study, select participants and diagnose competing explanations. |
| David Bawden and Lyn Robinson · [*Introduction to Information Science*](references/reference-bawden-robinson-information-science.md) | Facet 2nd ed. 2022 | Locate the question in a domain, define relevance and evaluate measures of scholarly activity. |
| Lucy Suchman · [*Human–Machine Reconfigurations: Plans and Situated Actions*](references/reference-suchman-human-machine-reconfigurations.md) | Cambridge University Press 2nd ed. ©2007, first print publication listed as 2006 | Compare the user’s evidence, the system’s access and the work of repair. |
| Wayne C. Booth, Gregory G. Colomb, Joseph M. Williams, Joseph Bizup and William T. FitzGerald · [*The Craft of Research*](references/reference-booth-craft-of-research.md) | University of Chicago Press 5th ed. 2024 | Give a reader a reason to ask, test warrants and answer objections. |
| Robert K. Yin · [*Case Study Research and Applications: Design and Methods*](references/reference-yin-case-study-research.md) | SAGE 6th ed. ©2018 | Define the case, establish evidence for rival explanations and limit generalization. |

Lazar, Feng and Hochheiser provide design choices and threats to inference. Bawden and Robinson explain how a domain’s records, practices and ideas of relevance shape the object of inquiry. A sound interface experiment may still measure the wrong information task.

Yin anticipates what evidence could distinguish rival explanations. Suchman shows what an investigator can miss by deciding too early which actions count as errors. The advisor plans the inquiry while leaving room to revise the description of unfamiliar work. Booth and colleagues help expose the inference a reader might still contest.

## Coverage and validation

The earlier two-book [reading record](fidelity-ledger/reading-report.json) covers 25,464 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

The [three added books](fidelity-ledger/intake-sources.json) received targeted reading and checks against the original editions. The references draw on Suchman’s 15 chapters, the 18 chapters of the fifth edition of *The Craft of Research*, and Yin’s six chapters with selected applications and appendices. The checks include the four-column copier record, argument diagrams and case design tables. See the [reading report](fidelity-ledger/intake-reading-report.json) and [coverage decisions](fidelity-ledger/coverage-audit.md).

| Test set | Minimal role | Skill alone | With references |
| --- | ---: | ---: | ---: |
| Development | 9/10 | 10/10 | 10/10 |
| Reserved | 8/8 | 8/8 | 8/8 |

Each assignment has two criteria. The [case results and limitations](fidelity-ledger/evaluation.md) include the answers, files opened, prior scores and blind grading procedure. Each response received one review. A tie gives no evidence of added value. The small samples limit generalization.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

A small pilot can test feasibility and reveal failure modes. A bounded case can inform a theory without establishing a population effect. A trace by itself cannot establish a reader’s intention. Verify active supervision, grant terms and ethics requirements with the relevant institution.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
