### Hi, I'm George 👋

**I turn AI from pilots into measurable P&L impact, with the governance, compliance and security that let it scale.**

I'm a product leader with an engineering background: 14 years in product management, eight of them leading product organisations for consumer brands, their apps and e-commerce. I started as a developer and have led development teams and partners ever since. My focus today is **AI value creation**: choosing the use cases that move net sales and EBITDA, building the product and delivery model around them, and designing controls in from day one instead of bolting them on afterwards. I work where AI meets the organisation: taking tools from pilot into daily use, with the stakeholders, training and adoption metrics that make them stick.

[![Website](https://img.shields.io/badge/Website-georgepapadongonas.com-111827?logo=googlechrome&logoColor=white)](https://georgepapadongonas.com) [![LinkedIn](https://img.shields.io/badge/LinkedIn-George%20Papadongonas-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/georgepapadongonas/)

**Track record**

- Relaunched a consumer cooking app as freemium with a premium subscription: **600% more monthly active users and 4× revenue**
- Scaled a global e-commerce business from **low seven to high eight figures** in annual revenue across markets
- Built and led a **product and engineering organisation of 15+** (product managers, developers, UX, data, digital marketing)
- Led **multiple agile engineering teams** that built and ran business-critical e-commerce platforms across markets, together with internal developers, external development partners and IT agencies
- Owned **budgets, supplier contracts, SLAs and service management** for those platforms, from release planning to stable operations
- Introduced an **AI-native delivery model**: an agentic development team with independent review and release discipline

---

### Featured: product and AI life cycle, in five working projects

The projects below are working proof of how I approach AI. Each one starts from a business problem and keeps people in charge of decisions. Each one shows its controls openly. Together they cover the life cycle: *set the product strategy* → *decide which AI use cases to pursue* → *fund, govern and track the value* → *build with AI-native delivery* → *prove it works and is safe*.

#### 1 · [Product Strategy Cockpit](https://github.com/geopap/product-strategy-cockpit): set the product strategy

**From company strategy to an outcome roadmap, with the evidence behind every bet: a driver tree, AI-assisted discovery, bets ranked by expected value, experiments with guardrails, and a quarterly strategy review.**

[**▶ Live demo**](https://geopap.github.io/product-strategy-cockpit/) · [Method](https://github.com/geopap/product-strategy-cockpit/blob/main/docs/METHOD.md)

[![Product Strategy Cockpit](https://raw.githubusercontent.com/geopap/product-strategy-cockpit/main/docs/screenshots/overview.png)](https://geopap.github.io/product-strategy-cockpit/)

- **Strategy you can calculate:** company goals → north star → driver tree, with a what-if simulator for subscription and partner revenue, retention and the north star.
- **Discovery with evidence:** AI groups customer feedback into themes and must cite it; a person confirms each theme before it can carry a bet.
- **Honest decisions:** product policy as code ("the first saving is always free"), guardrails that stop a commercial win that costs trust, and experiment readouts that catch broken tests.
- **A plan that adds up:** an outcome roadmap within capacity that shows how much of the target it really covers, and a signed quarterly review.

<sub>**Product lens:** strategy into roadmap, OKRs, discovery, freemium and monetisation, experimentation. **Technology lens:** capacity planning, dependencies on platform initiatives, hand-over to portfolio governance.</sub>

#### 2 · [AI Use-Case Intake](https://github.com/geopap/ai-use-case-intake): decide which AI use cases to pursue

**The front door for enterprise AI: one intake that decides what is worth doing, what the EU AI Act and GDPR require, and who has to approve it, before anyone builds or buys.**

[**▶ Live demo**](https://geopap.github.io/ai-use-case-intake/) · [Method](https://github.com/geopap/ai-use-case-intake/blob/main/docs/METHOD.md)

[![AI Use-Case Intake](https://raw.githubusercontent.com/geopap/ai-use-case-intake/main/docs/screenshots/register.png)](https://geopap.github.io/ai-use-case-intake/)

- **Decide what to do:** value, cost, payback and feasibility for every AI idea, with a clear *pursue now / invest to enable / quick experiment / park* call.
- **Explainable risk classification:** prohibited practices, Annex III high-risk areas, the Art. 6(3) exceptions and transparency duties, with the article cited for every result.
- **Proportionate governance:** a three-day fast track for minimal-risk tools, enhanced review for high-risk systems, and prohibited practices stopped at intake.

<sub>**Product lens:** discovery and prioritisation, business cases. **Technology lens:** demand management, build vs buy, vendor choice.</sub>

#### 3 · [AI Portfolio Office](https://github.com/geopap/ai-portfolio-office): fund, govern and prove the value

**An AI-enabled Strategic Portfolio Office: value-driven portfolio governance, a human-in-the-loop PMO agent, and AI controls mapped to the EU AI Act, ISO/IEC 42001 and NIST AI RMF.**

[**▶ Live demo**](https://geopap.github.io/ai-portfolio-office/) · [Operating model](https://github.com/geopap/ai-portfolio-office/blob/main/docs/FRAMEWORK.md) · [AI governance](https://github.com/geopap/ai-portfolio-office/blob/main/docs/AI-GOVERNANCE.md)

[![AI Portfolio Office](https://raw.githubusercontent.com/geopap/ai-portfolio-office/main/docs/screenshots/overview.png)](https://geopap.github.io/ai-portfolio-office/)

- **Value:** every initiative carries a P&L story, from approved business case to confirmed EBITDA, with clear **SCALE / CONTINUE / REVISE / STOP** calls.
- **AI where it removes work:** an agent runs the monthly collect → review → consolidate loop. It catches what people miss, such as a status reported green while finance actuals show a 19% overrun.
- **Governance by design:** a named human signs off before anything circulates, the audit trail is tamper-evident, and the AI only ever sees pseudonymised data.

<sub>**Product lens:** portfolio and roadmap governance, outcome KPIs. **Technology lens:** PMO and delivery operating model, budget control.</sub>

#### 4 · [Claude Code SDLC](https://github.com/geopap/claude-code-sdlc): build it with AI-native delivery

**A Claude Code plugin for AI-native software delivery: one issue → small pull requests → continuous delivery, with independent AI review and people in control of merges and data. Version 2 rebuilds the sprint-based v1 (17 agents, 8 quality gates, refined over 100+ production sprints) around the pull request.**

[**Pipeline**](https://github.com/geopap/claude-code-sdlc#the-pipeline) · [What changed from v1](https://github.com/geopap/claude-code-sdlc#what-changed-from-v1-and-why) · [Install](https://github.com/geopap/claude-code-sdlc#install)

[![Claude Code SDLC v2 pipeline](https://raw.githubusercontent.com/geopap/claude-code-sdlc/main/docs/pipeline.svg)](https://github.com/geopap/claude-code-sdlc#the-pipeline)

- **Separation of duties:** the agents that write code never approve it. Reviewers are read-only because they have no edit tool, not because a prompt asks them to be.
- **Gates that cannot be skipped:** hooks, required CI checks and CODEOWNERS enforce the rules, so the model isn't simply asked to follow them.
- **People stay accountable:** a person merges every change and approves high-risk paths. Database migrations need a label that only a person can add.

<sub>**Product lens:** issue to release in one flow, with acceptance criteria defined before build and delivery metrics from real PR data. **Technology lens:** SDLC design, code and security review, CI, release automation, cost-aware model routing.</sub>

#### 5 · [AI Eval Workbench](https://github.com/geopap/ai-eval-workbench): prove it works and is safe

**From AI failures to fixes, release decisions and audit-ready evidence. Evals that product teams use and AI governance can trust.**

[**▶ Live demo**](https://geopap.github.io/ai-eval-workbench/) · [Method](https://github.com/geopap/ai-eval-workbench/blob/main/docs/METHOD.md) · [Architecture](https://github.com/geopap/ai-eval-workbench/blob/main/docs/ARCHITECTURE.md)

[![AI Eval Workbench](https://raw.githubusercontent.com/geopap/ai-eval-workbench/main/docs/screenshots/failures.png)](https://geopap.github.io/ai-eval-workbench/)

- **Error analysis that leads somewhere:** blind human review, with notes grouped into failure modes, ranked by risk and sent to **Jira** with examples and a definition of done.
- **Judges you can trust:** each AI judge is calibrated against human labels before its scores count.
- **A real release decision:** a gate that recommends ship or no-ship, with must-never criteria, a named person's sign-off and an EU AI Act Art. 15 evidence pack.

<sub>**Product lens:** product-owned quality specs, release decisions. **Technology lens:** quality gates, regression testing, release management, tool-neutral integration.</sub>

---

### More projects and tools

| Project | What it shows |
|---|---|
| [**EU AI Act Register**](https://github.com/geopap/eu-ai-act-register) | A free Claude skill for leaders: turns a plain list of AI tools into an EU AI Act register (role, risk class, deadline, obligations and next action, each with its article), an AI-literacy plan by role and questions for legal counsel. Up to date with the Digital Omnibus, with a tested deterministic classifier. |
| [**TravelPlanner**](https://github.com/geopap/travelplanner) | A full-stack product delivered with the Claude Code SDLC model: Next.js, strict TypeScript, Postgres with row-level security, migrations with rollbacks, and automated tests. |
| [**Shopify CRO Agent Swarm**](https://github.com/geopap/shopify-cro-swarm) | AI tied directly to revenue. Agents find funnel leaks, rank hypotheses, propose changes as pull requests and verify results statistically, with a human approving every change. |

---

### What I work on

| | |
|---|---|
| **AI value creation** | Use-case portfolios, business cases, benefits tracking: AI judged by P&L impact, not by demos |
| **Product leadership** | Strategy into roadmap, OKRs and KPIs, freemium and subscription models, user research, leading and coaching product teams |
| **AI deployment & adoption** | Taking AI from pilot to daily use: stakeholder mapping, use-case fit, training, change management and adoption metrics |
| **Technology & delivery leadership** | Development teams and partners, AI-native software delivery, quality gates, budgets, vendors and service management |
| **Governance, security & compliance** | EU AI Act, ISO/IEC 42001, NIST AI RMF, GDPR, data minimisation, prompt-injection containment, audit trails |
| **Digital transformation** | Direct-to-consumer, e-commerce, CRM and data platforms across multi-country organisations |

### How I work

- **Start from the business problem.** The technology comes second.
- **Teams own the how.** I set clear goals and priorities, then the team owns the outcome.
- **The agent prepares, a person decides.** AI should take on the repeatable work, never the accountability.
- **Make controls visible.** If a control can't be shown working, it isn't really in place.
- **Prove the value.** Every initiative needs a number it's measured against.

---

<sub>All portfolio projects use synthetic data and fictional companies.</sub>
