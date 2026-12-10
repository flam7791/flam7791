# Flavio

I run AI transformation in regulated organisations, from the first discovery workshop to adoption that shows up in the KPIs. That means finding and prioritising use cases with the people who do the work, building the business case and the KPI framework, delivering copilots and agents with the data, risk, compliance, legal and cyber teams, and putting responsible-AI and model governance into the delivery process. I started in financial services as a portfolio manager in investment funds, then worked in consulting and in data, information and AI governance. I work in English, Spanish, Italian and French.

Every repository here is built the same way: a deterministic core with tests in CI, an agent only where language helps, acceptance criteria written before the code, red-team and injection cases in the evals, and synthetic data so everything can be public.

> **En español.** Dirijo la transformación con IA en organizaciones reguladas, desde el primer taller de descubrimiento hasta una adopción que se refleja en los KPI: identificar y priorizar casos de uso con quienes hacen el trabajo, construir el business case y el marco de KPI, desplegar copilotos y agentes con los equipos de datos, riesgos, cumplimiento, asesoría jurídica y ciberseguridad, e integrar la IA responsable y el gobierno de modelos en la entrega. Empecé en servicios financieros como gestor de carteras en fondos de inversión, y después trabajé en consultoría y en gobierno del dato, de la información y de la IA. Trabajo en inglés, español, italiano y francés.
>
> **Por dónde empezar:** transformación y cartera de IA, [ai-value-realisation](https://github.com/flam7791/ai-value-realisation); gobierno del dato y de la IA, [policy-controls-lifecycle](https://github.com/flam7791/policy-controls-lifecycle); banca y seguros, [bank-agent-control-tower](https://github.com/flam7791/bank-agent-control-tower) y [bank-knowledge-assistant](https://github.com/flam7791/bank-knowledge-assistant). Estos cuatro repositorios incluyen un resumen en español.

## Start here

| If you are looking for | Open these first |
|---|---|
| AI transformation, portfolio or programme leadership | [ai-value-realisation](https://github.com/flam7791/ai-value-realisation), [ai-adoption-tracker](https://github.com/flam7791/ai-adoption-tracker) |
| Data and AI governance: policy, controls, ownership | [policy-controls-lifecycle](https://github.com/flam7791/policy-controls-lifecycle), [data-governance-stewardship-kit](https://github.com/flam7791/data-governance-stewardship-kit) |
| AI in banking and insurance | [bank-agent-control-tower](https://github.com/flam7791/bank-agent-control-tower), [bank-knowledge-assistant](https://github.com/flam7791/bank-knowledge-assistant) |
| AI product management | [feedback-to-roadmap](https://github.com/flam7791/feedback-to-roadmap), [agent-deployment-engagement-kit](https://github.com/flam7791/agent-deployment-engagement-kit) |
| AI platforms and engineering | [governed-llm-gateway](https://github.com/flam7791/governed-llm-gateway), [governed-agents](https://github.com/flam7791/governed-agents) |

## How I run an AI transformation, and where to see it

| Stage | What it takes | Repositories |
|---|---|---|
| **Discover** | Redesign the process before automating it; turn pain points into ranked use cases | [process-mining-to-ai-redesign](https://github.com/flam7791/process-mining-to-ai-redesign), [feedback-to-roadmap](https://github.com/flam7791/feedback-to-roadmap) |
| **Make the case** | Business cases under labelled assumptions; unit costs and KPIs for efficiency, risk and adoption | [knowledge-base-readiness](https://github.com/flam7791/knowledge-base-readiness), [ai-cost-benchmark](https://github.com/flam7791/ai-cost-benchmark) |
| **Deliver copilots and agents** | Staff assistants and customer-facing agents that cite their sources, escalate what needs a person, and pass offline and red-team gates before a pilot | [bank-knowledge-assistant](https://github.com/flam7791/bank-knowledge-assistant), [copilot-team-knowledge](https://github.com/flam7791/copilot-team-knowledge), [agent-deployment-engagement-kit](https://github.com/flam7791/agent-deployment-engagement-kit), [agentic-procurement-intake](https://github.com/flam7791/agentic-procurement-intake) |
| **Scale or stop** | Evidence for the board on which pilots to scale, iterate or stop: whether they are used, and what they are worth in figures Finance will sign | [ai-value-realisation](https://github.com/flam7791/ai-value-realisation), [ai-adoption-tracker](https://github.com/flam7791/ai-adoption-tracker) |
| **Govern** | Policies and controls tested on evidence, model-risk tiers, EU AI Act and DORA, agent permissions, third-party concentration, data quality with named owners | [policy-controls-lifecycle](https://github.com/flam7791/policy-controls-lifecycle), [bank-agent-control-tower](https://github.com/flam7791/bank-agent-control-tower), [ai-act-readiness](https://github.com/flam7791/ai-act-readiness), [data-governance-stewardship-kit](https://github.com/flam7791/data-governance-stewardship-kit), [obligations-register](https://github.com/flam7791/obligations-register) |
| **Run safely** | A governed platform the use cases run on: gateway, policy engine, cited evidence, standards as CI checks | [governed-llm-gateway](https://github.com/flam7791/governed-llm-gateway), [governed-agents](https://github.com/flam7791/governed-agents), [policy-evidence-mcp](https://github.com/flam7791/policy-evidence-mcp), [governed-ai-platform](https://github.com/flam7791/governed-ai-platform), [ai-engineering-framework](https://github.com/flam7791/ai-engineering-framework) |

## Financial services

- **[bank-agent-control-tower](https://github.com/flam7791/bank-agent-control-tower)**: one register for a bank's AI models, assistants and agents. It covers risk tiers, proposed EU AI Act categories, controls sourced to SS1/23, DORA and GDPR, what each agent may do without a human, and provider concentration. An agent drafts the AI risk committee paper, listing every decision with its options and choosing none.
- **[bank-knowledge-assistant](https://github.com/flam7791/bank-knowledge-assistant)**: a staff assistant that answers only from in-force procedures, with a citation for every step. Customer data is redacted, conduct-risk cases go to the right team, and a weekly knowledge-management report goes to procedure owners. Conduct handling was measured on staff wording the rules had never seen: the phrase rules alone caught 1 of 10 cases; with the agent's own check, 10 of 10.
- **[ai-cost-benchmark](https://github.com/flam7791/ai-cost-benchmark)**: comparable AI unit costs across peer organisations without exposing any of them. It uses a seven-tower cost taxonomy, eight KPIs, and quartiles published only above a minimum number of contributors.

## Other projects

- **[policy-controls-lifecycle](https://github.com/flam7791/policy-controls-lifecycle)**: a data and AI governance framework that runs on evidence. Each policy's review cycle, each requirement's controls and their test results, exceptions with their expiry, and attestation by business unit go into one run. The governance council gets its decisions, and the paper never calls anything "compliant".
- **[ai-value-realisation](https://github.com/flam7791/ai-value-realisation)**: what an AI portfolio is actually worth. It keeps claimed, measured and Finance-validated value apart, counts hours freed as capacity rather than cash, nets out what a control group would have done anyway, catches two use cases claiming the same saving, and gives the portfolio board its decisions: scale, fix or stop.
- **[knowledge-base-readiness](https://github.com/flam7791/knowledge-base-readiness)**: before a knowledge agent is built, it shows which articles the agent can safely answer from, which demand has no article, what to fix first, and whether the business case holds.
- **[copilot-team-knowledge](https://github.com/flam7791/copilot-team-knowledge)**: makes Microsoft 365 Copilot answer from what a team has actually agreed, using curated knowledge cards published to SharePoint.
- **[agent-deployment-engagement-kit](https://github.com/flam7791/agent-deployment-engagement-kit)**: takes a customer-facing AI agent from discovery to the sponsor's widen decision in 12 weeks, with an escalation policy, red-team gates and pilot metrics.
- **[process-mining-to-ai-redesign](https://github.com/flam7791/process-mining-to-ai-redesign)**: goes from an event log to an AI-first redesign proposal, with hard autonomy caps and an explicit value case.
- **[governed-llm-gateway](https://github.com/flam7791/governed-llm-gateway)**: an OpenAI-compatible gateway that routes each request to the lowest-cost suitable model (Azure OpenAI, Claude, Mistral AI or local open-weight), masks personal data, enforces team budgets and reports chargeback.
- **[governed-agents](https://github.com/flam7791/governed-agents)**: a multi-agent runtime where a policy engine decides every tool call, external actions wait for a named approver, and every step is audited.
