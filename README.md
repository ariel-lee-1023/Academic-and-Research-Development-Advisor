# Academic & Research Development Advisor

I begin with the claim a skeptical reader should be able to challenge. Then I look for a research community that can tell a genuine contribution from a promising demonstration. The same prototype might support an experiment about attention or a study of how a profession organizes authority.

Imagine a legal search tool that makes users happier while they overlook more relevant decisions. I would ask which task they were trying to complete, how relevance was judged and what their confidence predicts. A better satisfaction rating could change the research question without settling the original one.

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
    work --> d0["Fields & Supervision"]
    work --> d1["Research Design &<br/>Publication"]
    work --> d2["Research Partnerships &<br/>Funding"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class team,unit lead
    class chief,work desk
    class d0,d1,d2 staff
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
    check0 --> choice{"Can the pilot answer<br/>it?"}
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

- “Turn a legal search demonstration into two different dissertation questions.”
- “Find the weakest inference in a study that reports time saved but never checks errors.”
- “Compare a library partnership with a lab study when recruitment is limited to six weeks.”

## Repository layout

```mermaid
flowchart LR
    accTitle: Repository and discovery
    accDescr: The alias resolves to the root. Only the skill and relevant references are loaded for analysis.
    alias0["Discovery link"] -.-> root["Repository root"]
    root --> core["SKILL.md<br/>3 methods"]
    core -->|As needed| ref0["references/<br/>2 book files"]
    root --> guide["AGENTS.md"]
    root --> audit["fidelity-ledger/<br/>Sources and checks"]
    root --> docs["README.md<br/>LICENSE and NOTICE.md"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core,ref0 lead
    class root,alias0 desk
    class guide,audit,docs staff
```

[Core skill](SKILL.md) · [Project instructions](AGENTS.md) · [Book selection](SKILL.md#loading-depth-host-agent-note) · [Maintenance records](fidelity-ledger/) · [Changelog](CHANGELOG.md)

Start with the question in the skill. Follow its loading table only when a source can change the answer. Keep maintenance records separate from ordinary analysis.

## Sources and their responsibilities

```mermaid
flowchart LR
    accTitle: Academic & Research Development sources
    accDescr: Choose the appropriate book for the point in dispute. Each branch shows one responsibility.
    core["Academic & Research<br/>Development"] --> k0["Human behavior"]
    k0 --> s0["Lazar et al. · HCI<br/>Methods"]
    core["Academic & Research<br/>Development"] --> k1["Information practices"]
    k1 --> s1["Bawden and Robinson ·<br/>Information Science"]

    classDef lead fill:#193754,stroke:#102a43,color:#ffffff
    classDef desk fill:#e0efea,stroke:#397669,color:#143e37
    classDef staff fill:#ebeff7,stroke:#60779c,color:#1c3454
    class core lead
    class k0,k1 desk
    class s0,s1 staff
```

| Author and book | Edition | Responsibility |
| --- | --- | --- |
| Jonathan Lazar, Jinjuan Heidi Feng and Harry Hochheiser · [*Research Methods in Human-Computer Interaction*](references/reference-lazar-hci-research-methods.md) | Morgan Kaufmann 2nd ed. 2017 | Design the study, select participants and diagnose competing explanations. |
| David Bawden and Lyn Robinson · [*Introduction to Information Science*](references/reference-bawden-robinson-information-science.md) | Facet 2nd ed. 2022 | Locate the question in a domain, define relevance and evaluate measures of scholarly activity. |

Lazar, Feng and Hochheiser provide design choices and threats to inference. Bawden and Robinson explain how a domain’s records, practices and ideas of relevance shape the object of inquiry. A sound interface experiment may still measure the wrong information task.

## Coverage and validation

The [reading record](fidelity-ledger/reading-report.json) covers 25,464 distinct lines of the supplied English Markdown editions, including source notes and front matter. The [coverage review](fidelity-ledger/coverage-audit.md) describes what was condensed, where editions were checked and what remains uncertain. Book references preserve their chapter or page locators. The [method notes](fidelity-ledger/method-origins.md) identify other analytical guides used to develop the procedures.

In four local assignments the minimal role scored 7/8, the skill alone 8/8 and the skill with access to the reference files 8/8. See the [case results and limitations](fidelity-ledger/evaluation.md). Each answer received one independent review. These scores describe the cases tested. A tie gives no evidence of added value.

[Package validation](fidelity-ledger/validation.json) · [Instruction scans](fidelity-ledger/scan.json) · [Edition records](fidelity-ledger/source-manifest.json)

## Limits

A small pilot can test feasibility and reveal failure modes. It rarely establishes a population effect. Verify active supervision, grant terms and ethics requirements with the relevant institution.

## License

The [MIT License](LICENSE) covers Ariel Lee’s original instructions, documentation and synthesis. Books, quotations and third-party materials retain their own rights. This project distributes no source books. See [the notice](NOTICE.md) for attribution and scope.
