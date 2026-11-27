> Key takeaway: Reusable AI components help teams upgrade legacy PHP faster, preserve domain knowledge, improve code quality, reduce security risks, and keep business systems stable during modernization.

## Modernize PHP without risking the business.

![PHP5 to 8 upgrade workflow screenshot](assets/screen008-20261118a.jpg)

> [PHP2Shell](https://en.wikipedia.org/wiki/PHP2Shell) security risks are driving companies to upgrade, and [php5-to-8-upgrade](https://github.com/kenny-chen/php5-to-8-upgrade) makes framework modernization as easy as a software update.

## Beneficiaries

![php5-to-8-upgrade GitHub repository](assets/github-20261119a.jpg)

[php5-to-8-upgrade](https://github.com/kenny-chen/php5-to-8-upgrade) helps financial firms upgrade important old PHP systems in 3 days. Subagents provide 3× engineering capacity while keeping 100% of domain knowledge and systems stable.

## Build Reusable Business AI with AWS Kiro: A 7-Step Plan

### ① Structure knowledge for secure reuse

![Step 1: Structure knowledge for secure reuse](assets/kiro-01-command-skills-rules-20261119a.jpg)

First, write industry workflows in `./command.md`, industry knowledge in `./skills.md`, industry principles in `./rules.md`, and reusable industry workflows in `./subagent.md`. Split industry knowledge across these four components to remove sensitive data and support reuse.

### ② Templates keep AI output consistent

![Step 2: Templates keep AI output consistent](assets/kiro-02-templates-consistent-output-20261119a.jpg)

Second, prompt engineering skills should generate templates for these four components. The five most important template elements are: (1) professional role, (2) expected goal, (3) execution process, (4) good vs. bad examples, and (5) quality checks.

### ③ Shared tools produce stable code

![Step 3: Shared tools produce stable code](assets/kiro-03-shared-tools-stable-code-20261119a.jpg)

Third, build the AI tool library in `.script/tool.py`. The AI must use this library instead of creating `_temp.py` files during development. This helps the AI deliver stable, high-quality code.

1. Design workflows and calling methods that AI can easily understand. Do not force the AI to use complex parameters it handles poorly. Human preferences vary and may lead to poor workflow design.

2. Use the existing tool library first. Do not let the AI create its own tools. This improves stability and saves tokens for high-value business goals.

### ④ Domain documents connect business workflows

![Step 4: Domain documents connect business workflows](assets/kiro-04-domain-docs-ddd-mcp-20261126a.jpg)

Fourth, write business domain-driven `.md` documents in `.docs/`. Use `MCP` to select database tables and map them to business constants and workflows. The goal is to capture domain knowledge during development by using Domain-Driven Design (`DDD`) templates.

1. Request: Say what you needed to finish.

2. Investigated: List what you opened, ran, or read to find the cause.

3. Learned: Write the facts, rules, and limits you now know.

4. Completed: Say what you changed, ran, and what passed or failed.

5. Next Steps: List what is still open, or write None.

6. Notes: Add risks, guesses, security items, or write None.

### ⑤ Prompt standards align different models

![Step 5: Prompt standards align different models](assets/kiro-05-writing-cursor-components-20261119a.jpg)

Fifth, `.skills/writing-cursor-components.mdc` contains the distilled prompt engineering standards. You must use these standards when running `/modify-rules`, `/modify-skills`, `/modify-workflows`, and `/modify-sub-agent`. The goal is to create general-purpose components that deliver the same quality across different base models.

### ⑥ Goal-based rules simplify AI guidance

![Step 6: Goal-based rules simplify AI guidance](assets/kiro-06-modify-rules-by-goal-20261119a.jpg)

Sixth, organize the `/modify-rules` architecture by goal. For example, distill high-quality coding standards into `./rules/code-reference.md`. Distill code audit standards into `./rules/code-diff-validation.md`. Organize rules by goal, not by system feature or business workflow.

### ⑦ LLM tools strengthen engineering results

```json
{
  "name": "php5-to-8-upgrade",
  "description": "scans your old PHP code and helps you fix it so it runs on PHP 8.0+",
  "scripts": {
    "compat:report": "php tools/generate-compat-reports.php",
    "compat:phpcbf": "php tools/generate-phpcbf-reports.php",
    "rector:report": "php tools/generate-rector-reports.php",
    "stan:report": "php tools/generate-stan-reports.php",
    "stan:batch": "php tools/read-stan-batch-slice.php",
    "codegraph:init": "codegraph init --local-only",
    "codegraph:sync": "codegraph sync"
  }
}
```

Seventh, let the AI use LLM-specific tools. The goal is to achieve: **Engineering + LLM > 2**. For example:

1. Use `CodeGraph` to understand call relationships.

2. Use Abstract Syntax Trees (`ASTs`) to check code quality.

3. Use codebase `RAG` to compare multiple projects.

4. Use Cline’s `referenceMap` to load `.md` skills reliably.

## Setup Checklist

```mermaid
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Arial, Helvetica, sans-serif",
    "fontSize": "14px",
    "primaryTextColor": "#142638",
    "lineColor": "#607386",
    "clusterBkg": "#F4F6F8",
    "clusterBorder": "#9AA8B5"
  },
  "flowchart": {
    "curve": "linear",
    "nodeSpacing": 24,
    "rankSpacing": 50,
    "padding": 14
  }
}}%%
flowchart LR
    subgraph S1["1. DEFINE AI STANDARDS"]
        direction TB
        A1["AI Components"]
        A2["Templates"]
        A3["Prompt Standards"]
        A1 --> A2 --> A3
    end

    subgraph S2["2. ORGANIZE KNOWLEDGE"]
        direction TB
        B1["Shared Tools"]
        B2["Domain Documents"]
        B3["Goal-Based Rules"]
        B1 --> B2 --> B3
    end

    subgraph S3["3. INSTALL TOOLS"]
        direction TB
        C1["PHP Upgrade Tools"]
        C2["AI Engineering Tools"]
        C1 --> C2
    end

    subgraph S4["4. ADD COMMANDS"]
        direction TB
        D1["Compatibility"]
        D2["Rector"]
        D3["PHPStan"]
        D4["CodeGraph"]
        D1 --> D2 --> D3 --> D4
    end

    S1 ==> S2 ==> S3 ==> S4

    classDef start fill:#163A5F,stroke:#163A5F,color:#FFFFFF,stroke-width:1.5px;
    classDef task fill:#FFFFFF,stroke:#9AA8B5,color:#142638,stroke-width:1px;
    classDef output fill:#E7F4EE,stroke:#28856B,color:#155946,stroke-width:1.5px;

    class A1,B1,C1,D1 start;
    class A2,B2,C2,D2,D3 task;
    class A3,B3,D4 output;

    style S1 fill:#F4F6F8,stroke:#163A5F,stroke-width:2px,color:#142638
    style S2 fill:#F4F6F8,stroke:#163A5F,stroke-width:2px,color:#142638
    style S3 fill:#F4F6F8,stroke:#163A5F,stroke-width:2px,color:#142638
    style S4 fill:#F4F6F8,stroke:#163A5F,stroke-width:2px,color:#142638

    linkStyle default stroke:#607386,stroke-width:1.5px
    linkStyle 8,9,10 stroke:#28856B,stroke-width:3px
```

- [ ] **AI components:** Add `commands`, `skills`, `rules`, `workflows`, and `subagents`.

- [ ] **Standard templates:** Each AI component must include a `role`, `goal`, `process`, `examples`, and `quality checks`.

- [ ] **Shared tools:** Store reusable tools in `.script/tool.py`. Do not create temporary or duplicate tools.

- [ ] **Domain documents:** Store business terms, rules, workflows, and database mappings in `.docs/`. Use `DDD` templates.

- [ ] **Prompt standards:** Use one prompt standard for all `rules`, `skills`, `workflows`, and `subagents`.

- [ ] **Goal-based rules:** Add `rules/code-reference.md` for coding and `rules/code-diff-validation.md` for code review.

- [ ] **PHP upgrade tools:** Install `PHP_CodeSniffer`, `PHP Code Beautifier and Fixer`, `Rector`, and `PHPStan`.

- [ ] **AI engineering tools:** Set up `CodeGraph`, `AST`, codebase `RAG`, `MCP`, and Cline `referenceMap`.

- [ ] **Project commands:** Add `compat:report`, `compat:phpcbf`, `rector:report`, `stan:report`, `stan:batch`, `codegraph:init`, and `codegraph:sync`.

- [ ] **Safety controls:** Add automated tests, security scans, backups, limited `MCP` access, secret scanning, and a rollback plan.

---

[Kenny Chan](https://www.linkedin.com/in/kennychenkk/)

SR 0.73 | SoR 3.2 | PF 1.8 | WR 58% | Skew +0.44 | 8Y Max DD 18% | Aggressive Convex Macro Alpha

Top skills: Macro Trading • Structured Brokerage & Risk • QuantAI Solutions
