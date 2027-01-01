# Turbo Forms — Audit Workflow Automation

**Functional solution design · Process improvement · AI-assisted development · Quality assurance**

Turbo Forms is a professional workflow improvement project I designed to reduce repetitive administrative work during quality evaluations. It evolved from a feasibility experiment into a functional tool that supported auditing and reporting.

This public case study uses conceptual diagrams. It does not contain corporate source code, actual records, proprietary evaluation criteria, internal system configurations or production security details.

## 1. Before and after

The original workflow involved repetitive manual entry and questions that remained visible even when their answers could be inferred from an earlier response. I identified opportunities to reuse existing information and remove unnecessary interaction.

~~~mermaid
flowchart TB
    subgraph BEFORE["Before: manual process"]
        direction LR
        A1["Enter available information"] --> A2["Complete questionnaire"]
        A2 --> A3["Mark irrelevant fields"]
        A3 --> A4["Repeat reporting inputs"]
    end
    subgraph AFTER["After: streamlined process"]
        direction LR
        B1["Identify evaluation context"] --> B2["Reuse available information"]
        B2 --> B3["Answer applicable questions"]
        B3 --> B4["Prepare reporting outputs"]
    end
~~~

The goal was to preserve the evaluation's purpose while reducing the number of actions required from an auditor.

## 2. Feasibility and technology selection

I started without formal programming, HTML or AI training and without dedicated development time. I used small experiments to determine what was practically achievable alongside my existing responsibilities.

| Approach | Design assessment |
| --- | --- |
| Spreadsheet formulas | Useful for transformations and validation; scaling a formula-heavy implementation presented practical resource limitations. |
| Slack workflows | Familiar from my earlier SME experience; building the entire solution through workflows alone would have required substantial development effort. |
| Apps Script and AI-assisted HTML | Small prototypes established feasibility and made it possible to design a consolidated interface. |

~~~mermaid
flowchart LR
    A["Explore available tools"] --> B["Test small prototypes"]
    B --> C["Promising results<br/>Week 1"]
    C --> D["Develop functional model"]
    D --> E["First functional model<br/>Week 3"]
    E --> F["Iterate and improve"]
~~~

## 3. Functional architecture

At a conceptual level, the design combines a conditional audit interface, reusable reference information, structured records and reporting automation. The diagram illustrates functional components rather than production infrastructure.

~~~mermaid
flowchart TD
    U["Auditor"] --> I["Dynamic evaluation interface"]
    R["Authorized reference information"] --> I
    I --> G{"Applicable requirement?"}
    G -->|Yes| Q["Request necessary input"]
    G -->|No| S["Skip unnecessary input"]
    Q --> V["Validate evaluation"]
    S --> V
    V --> D["Structured evaluation record"]
    D --> P["Reporting views"]
    D --> W["Reporting automation"]
    D --> T["Adaptable reporting outputs"]
~~~

I designed the interface around relevance and consistency. An earlier answer determines whether a subsequent question is needed. Information already available through an authorized source can be reused rather than entered again. Common information supports distinct reporting purposes, with adaptability built into the design.

## 4. Data quality and exception handling

~~~mermaid
flowchart LR
    A["Evaluation input"] --> B{"Complete and valid?"}
    B -->|No| C["Identify missing information"]
    C --> D["Request correction"]
    D --> A
    B -->|Yes| E["Accept record"]
    E --> F["Check data consistency"]
    F --> G["Prepare reporting information"]
~~~

Design considerations included the following.

| Concern | Functional requirement |
| --- | --- |
| Repeated input | Reuse relevant information where appropriate. |
| Conditional questions | Avoid unnecessary prompts when an earlier answer makes them irrelevant. |
| Incomplete data | Surface the issue and prevent incomplete information from proceeding unchecked. |
| Duplicate records | Support detection and reconciliation. |
| Access | Respect existing authorization and applicable security requirements. |
| Maintainability | Account for changing reference values and reporting needs. |

These are high-level design requirements; the private implementation and its operational controls are outside the scope of this portfolio.

## 5. AI-assisted development and regression prevention

I independently built the Slack workflows and most of the spreadsheet logic. I used AI to implement the HTML interface based on my own functional design.

Early AI-generated iterations changed unrelated code or renamed existing elements. I introduced a more controlled approach based on exact replacement blocks, checking that the proposed changes matched the existing implementation before applying them.

~~~mermaid
flowchart TD
    A["Last stable version"] --> B["Define targeted change"]
    B --> C["Request exact replacement"]
    C --> D{"Original block matches?"}
    D -->|No| E["Review mismatch"]
    E --> C
    D -->|Yes| F["Apply targeted change"]
    F --> G["Test in development"]
    G --> H{"Expected behavior preserved?"}
    H -->|No| A
    H -->|Yes| I["Accept new stable version"]
~~~

I preserved backups of stable versions and used a development environment to validate changes. The process also helped me become more familiar with reading and reviewing generated code.

## 6. Measured improvement

I compared evaluation timestamps for two months before and two months after implementation. Based on that comparison, the observed audit processing time was reduced by approximately half.

```text
Relative audit processing time

Before  | ████████████████████ | 100%
After   | ██████████           | ~50%
```

This increased the team's capacity for evaluations and freed time for coaching and other quality-related responsibilities. Underlying employer measurement records remain private; the chart uses normalized relative values, not raw data.

## 7. Constraints and operational learning

- I was the primary maintainer. Limited feedback and shared ownership made ongoing development dependent on one person.
- Automation was adjusted in response to user behavior and management requirements. Some interactions needed to remain explicit to support reliable data collection.
- The interface prioritized concentration, consistency and efficiency over extensive visual personalization.
- My design incorporated future maintenance and adaptability throughout development.

Turbo Forms illustrates my progression from operational subject matter expertise toward functional solution design, process automation and increasingly disciplined AI-assisted implementation.
