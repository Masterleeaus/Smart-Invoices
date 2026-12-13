# Smart Invoices — invoicing, payments and accounts-receivable

**Repository:** `Masterleeaus/Smart-Invoices`  
**Product:** Smart Invoices WordPress plugin  
**Status:** Product plan and integration specification — implementation has not yet been established in this repository.

Smart Invoices is a modular invoicing and payments plugin for small businesses. It gives businesses a practical way to create and send invoices, record and collect payments, track what is outstanding, and automate routine accounts-receivable work.

The product follows one shared three-tier model across the ecosystem:

1. **Free — Smart Tasks:** the useful core invoicing product, with Smart Tasks that automate routine work. Tasks may be deterministic or use bounded AI where appropriate; ordinary manual invoicing and deterministic features should not be artificially restricted.
2. **Tier 1 — AI Assistant:** one reactive AI. It waits for the user to ask, then answers, analyses or performs the requested task. It does not independently monitor the business, predict needs or initiate unprompted work.
3. **Tier 2 — AI Team:** a proactive, predictive team of specialised AIs. The team monitors authorised business signals, anticipates needs and risks, shares findings, and coordinates permitted Smart Tasks within configured permissions and approval rules.

The customer-facing feature family is called **Smart Tasks**. A Smart Task may be deterministic automation, an AI-assisted action, or an AI-agent workflow. Customers should not need to understand the underlying implementation to use it.

> **Core ownership rule:** Smart Invoices is the WordPress product interface and workflow experience. **Sorted remains the canonical authority for invoices and related operational records.** Smart Invoices must not create a competing invoice, customer, job or payment ledger.

---

## 1. Product goals

1. Make professional invoicing straightforward for sole traders and small service businesses.
2. Make it easy to turn accepted quotes and completed jobs into accurate invoices.
3. Support payment links and payment-status updates through established payment providers.
4. Give businesses clear visibility of paid, partially paid, overdue and disputed invoices.
5. Automate routine reminders and reconciliation work without requiring AI for tasks ordinary code can perform.
6. Offer a consistent upgrade path from Free to AI Assistant to AI Team.
7. Integrate with Central, Sorted, Supercharged and Scheduled through explicit, tenant-scoped contracts.

## 2. Product tiers

The plugin remains one WordPress installation. Paid tiers unlock hosted capabilities; they are not separate Pro plugin packages.

### Free — Smart Tasks

The free product must be useful as a standalone invoicing tool, not merely a trial screen. Smart Tasks are the free tier's automation layer: deterministic tasks should run without AI where possible, and selected AI-assisted tasks may be offered with transparent, bounded hosted usage. Do not impose artificial limits on ordinary manual invoicing or deterministic local functionality.

Planned capabilities:

- Create, edit, preview and send invoices.
- Business details, branding, customer details and invoice numbering.
- Line items, quantities, unit prices, discounts, tax settings and totals.
- PDF or printable invoice output.
- Record full and partial payments manually.
- Track draft, sent, paid, partially paid, overdue, void and disputed states as appropriate.
- Basic customer invoice history and outstanding balance views.
- Payment instructions and supported payment links.
- Basic recurring invoice configuration where supported by the canonical data model.
- Basic email notifications and reminder schedules.
- A useful set of Smart Tasks for routine invoicing work.

Free Smart Tasks should prioritise low-cost, useful actions:

| Smart Task | Implementation | AI usage |
| --- | --- | --- |
| Calculate tax and invoice totals | Deterministic calculation | None |
| Detect overdue invoices | Date/status rule | None |
| Calculate outstanding balances | Deterministic calculation | None |
| Flag missing invoice details | Validation rules | None |
| Detect likely duplicate invoice numbers | Database constraint/check | None |
| Schedule standard payment reminders | Scheduler and rules | None |
| Polish an invoice description | Short, bounded text generation | Small |
| Improve a payment reminder's wording | Short, bounded text generation | Small |

Any hosted AI used by a Free Smart Task must be task-specific, explicitly initiated, context-minimised and metered server-side. Do not send full customer histories or entire invoice databases for simple writing tasks. Free Smart Tasks do not become a general conversational assistant or a proactive autonomous team.

### Tier 1 — AI Assistant (hosted upgrade)

AI Assistant is one AI. It is reactive: it responds when the user asks a question, requests help or initiates a Smart Task. It does not independently monitor the business, predict what needs doing or start work without a user request. The user remains in control of when and why the AI acts.

Planned Smart Tasks:

- Draft invoice line-item descriptions from supplied job notes.
- Suggest invoice line items from an authorised Sorted job or accepted quote.
- Prepare an invoice draft from completed job information.
- Explain invoice states and payment discrepancies.
- Identify missing information and unusual invoice details.
- Assist with matching payment records to invoices.
- Summarise outstanding invoices and accounts receivable.
- Recommend appropriate reminder wording and timing.
- Assist with recurring invoice setup.
- Provide basic cash-flow and receivables summaries from authorised records.

The owner remains in control of financial decisions and consequential actions. AI suggestions must be reviewable, traceable to their source data and editable before they are committed or sent.

### Tier 2 — AI Team (advanced hosted upgrade)

AI Team is proactive and predictive. It is a team of specialised AIs that work together, monitor authorised business activity, identify patterns and emerging needs, anticipate issues and opportunities, and initiate or coordinate useful Smart Tasks within the business's configured rules and permissions. The team does not wait for the owner to ask about every task; it can bring important work to the owner's attention and carry out pre-authorised actions.

Planned Smart Tasks:

- Monitor accounts receivable and prioritise overdue accounts.
- Coordinate staged payment reminders and escalation.
- Investigate ambiguous payment-to-invoice matches.
- Identify discrepancies and prepare resolution tasks.
- Produce cash-flow forecasts and receivables reports.
- Analyse customer payment patterns using the business's own permitted history.
- Coordinate invoice preparation from completed work.
- Route exceptions and higher-risk actions to an authorised person.
- Provide team assignment, approval and audit workflows.
- Coordinate with other enabled products when an authorised workflow spans enquiries, quotes, jobs and invoices.

AI Team is not simply a larger AI allowance or the same assistant with more tools. The distinction is the operating model: AI Assistant is one reactive AI; AI Team is a proactive, predictive team of AIs. Team members can specialise, share findings, coordinate Smart Tasks and act on emerging conditions. Financially consequential actions remain subject to configured permissions, approval thresholds and auditable controls.

### Tier design principles

- Smart Tasks are the common feature language across Free, AI Assistant and AI Team.
- A task can be automated, AI-assisted or agent-driven; the task's value to the customer matters more than its implementation type.
- AI Assistant Smart Tasks are user-initiated and reactive, powered by one AI.
- AI Team Smart Tasks can be proactive and predictive, coordinated by a team of specialised AIs that monitor authorised signals and act within configured boundaries.
- Entitlements, usage limits and provider costs are enforced by hosted services, not trusted to the WordPress client.
- Payment processing fees are separate from plugin subscription pricing.
- Avoid artificial limits on ordinary manual invoicing that make the free product unusable. Paid upgrades should sell meaningful automation and business outcomes.


### 2.1 Automated Smart Tasks — Free foundation

A Smart Task is a named, bounded unit of useful work with a trigger, clear rules, a defined outcome and an audit record. In Free, Smart Tasks are primarily **ordinary software automation, not AI agents**. They should run automatically when their trigger occurs, without consuming model tokens or requiring a hosted AI connection.

The first release should favour event-driven tasks over frequent polling. A task runs when an invoice, payment, customer preference or relevant job/quote event changes. Scheduled checks should use one efficient queue or scheduled sweep, process only records that are due, and avoid repeatedly scanning unchanged records.

| Smart Task ID | Trigger | Automated behaviour | Default execution |
| --- | --- | --- | --- |
| `invoice.readiness_check` | Invoice draft saved or user selects Send | Check customer details, invoice number, dates, line items, tax configuration, totals and required fields; return precise errors before issue | Local validation; zero tokens |
| `invoice.from_accepted_quote` | Accepted quote becomes invoice-ready, or user selects Create invoice | Copy the accepted quote revision and authorised customer details into an invoice draft; preserve source IDs and quantities; recalculate and validate totals | Sorted data + deterministic code; zero tokens |
| `invoice.from_completed_job` | Job marked complete, or user requests invoice draft | Prepare a draft from approved job/quote records, flag unpriced or unapproved work, and never invent labour, materials or rates | Sorted data + deterministic code; zero tokens |
| `invoice.recurring_generation` | Configured recurring date arrives | Create the next draft from the approved recurring template, advance the schedule idempotently and flag changed customer/tax details | Local scheduler; zero tokens |
| `invoice.duplicate_guard` | Draft saved or invoice prepared | Detect duplicate invoice numbers and likely duplicate invoices using customer, source job, date and amount; block exact conflicts and flag uncertain matches | Database constraints + rules; zero tokens |
| `invoice.payment_state` | Verified payment event or manual payment entry | Recalculate paid amount, balance and paid/partial/overdue state from canonical payment records | Sorted contract + deterministic arithmetic; zero tokens |
| `invoice.reminder_schedule` | Invoice approaches or passes its due date | Queue the configured reminder using an approved template; stop or defer when paid, disputed, void, suppressed, opted out or recently contacted | Date rules + template merge; zero tokens |
| `invoice.overdue_escalation` | Configured overdue threshold reached | Flag the account, create an owner follow-up task and apply the business's escalation schedule; do not make legal threats or add fees automatically | Rules + notification; zero tokens |
| `payment.exact_match` | New verified payment or reconciliation import | Match only when a unique exact reference and amount (plus applicable currency/account checks) identify one invoice; otherwise create a review suggestion | Deterministic matching; zero tokens |
| `payment.match_review` | No unique exact match exists | Rank possible invoice matches using transparent amount, reference, customer and date signals; show reasons and confidence; never allocate an ambiguous payment automatically | Deterministic scoring; zero tokens |
| `invoice.missing_information` | Draft validation fails or required source data changes | List missing fields and create a task or approved templated request to obtain them | Rules + template; zero tokens |
| `receivables.digest` | User requests a report or configured weekly schedule | Aggregate totals, ageing buckets, due-soon and overdue counts, recent payments and exceptions from canonical records | SQL/domain aggregation + fixed template; zero tokens |
| `invoice.change_watch` | Relevant customer, quote, job or tax details change before issue | Mark affected drafts for revalidation and show which source fields changed | Event comparison; zero tokens |

**Important execution rules**

- An automated task is not permission to make every possible change. Each task has a defined read/write scope and risk level.
- Free may automatically perform reversible, low-risk actions such as validation, draft preparation, reminders already authorised by the business, status calculation and task creation.
- Creating or sending an invoice, changing an issued invoice, allocating an uncertain payment, issuing a refund, applying a fee, writing off a balance or changing bank/payment details must follow the relevant approval and canonical-service rules.
- Reminder schedules must respect customer communication preferences, suppression lists, disputes, payment events, business hours and frequency limits.
- Exact payment matches may be applied only where the canonical payment contract explicitly permits it and the match is unique. All uncertain matches remain suggestions for a person.
- Every run must be idempotent: the same event or scheduled window must not create duplicate invoices, reminders, allocations or notifications.
- Store a compact receipt: task ID/version, trigger, canonical record IDs, actor or system identity, decision, outcome, timestamp and any approval. Do not store full AI prompts or customer records in routine task logs.
- Sorted remains authoritative for invoices, payments, balances and state transitions. A WordPress screen or task result cannot declare a financial change successful until Sorted confirms it.

### 2.2 Minimal-token intelligence design

The goal is not to make every Smart Task "AI-powered". The goal is to deliver the outcome with the least expensive reliable method.

**Execution ladder — stop as soon as the task is solved:**

1. **Event and state check:** use the event payload, record version and idempotency key. If nothing relevant changed, do nothing.
2. **Deterministic rules:** validate fields, calculate amounts, compare dates, apply thresholds, classify known states and match exact references in ordinary code.
3. **Cached result:** reuse a still-valid result for the same record version, task version and relevant inputs. Invalidate it only when those inputs change.
4. **Compact AI request, only if needed:** send a short, structured summary of the specific exception or text to improve — never the whole invoice database or full customer history.
5. **Human approval or deterministic commit:** AI may explain, draft or rank. Domain code validates the result; the authorised user approves consequential actions; Sorted commits canonical financial changes.

**Token-saving design requirements**

- Prefer webhooks/domain events and change detection to repeated AI polling.
- Batch independent low-risk text tasks into one bounded request where latency and privacy permit; do not create one model call per invoice line or customer.
- Use templates for routine reminders and receipts. Call AI only when a user asks for custom wording or a genuinely unusual case needs explanation.
- Use structured outputs with short field limits, fixed enums and concise reasons. Do not ask a model to reproduce data already held in the application.
- Send IDs plus only the minimum authorised facts needed; fetch detailed records through the approved service only when a task genuinely requires them.
- Cache by canonical record revision and task/prompt version. Never reuse a result after relevant source data, permissions or policy changes.
- Avoid embeddings for exact invoice lookup, invoice-number search, arithmetic, date checks and payment matching. Indexed database queries and deterministic scoring are cheaper and more explainable.
- Use one bounded analysis for a batch or period, not an autonomous chain of repeated model calls. Escalate when confidence is insufficient instead of asking the model to keep trying.
- Enforce per-task input/output ceilings, tenant budgets, concurrency limits and server-side metering in Supercharged. Do not rely on WordPress UI limits.
- If AI is unavailable, complete the deterministic portion and leave a clear review task. Never block invoicing or payment recording because an AI service is offline.

### 2.3 How Smart Tasks differ by tier

| Task behaviour | Free — Smart Tasks | Tier 1 — AI Assistant | Tier 2 — AI Team |
| --- | --- | --- | --- |
| Routine validation, calculations, reminders and recurring drafts | Runs automatically under configured rules | Included | Included |
| User-requested explanation or custom wording | Templates and fixed explanations | One AI responds when asked | Team can delegate when appropriate |
| Draft from a quote or completed job | Copies approved source data into a draft | Can interpret supplied notes and suggest missing line items for review | Can monitor eligible completed work and coordinate draft preparation |
| Payment matching | Exact match and deterministic suggestions | Explains a selected ambiguous match when asked | Monitors exceptions and coordinates resolution |
| Receivables reporting | Fixed factual digest | Answers questions and explains trends on request | Proactively identifies emerging risks and prepares forecasts |
| Follow-up | Sends only pre-authorised rule/template reminders | Drafts or sends only when explicitly requested and permitted | Monitors and coordinates a policy-based sequence, escalating exceptions |
| Initiation | Event or schedule rules only | User-initiated | Proactive within explicit permissions and approval policy |

Free automation does not mean a free autonomous AI agent. Tier 1 adds one reactive intelligence layer; Tier 2 adds proactive monitoring, prediction, specialist coordination and controlled task initiation. The underlying deterministic Smart Task engine is shared across all three tiers.

**Illustrative low-token example — overdue invoice:** a scheduled rule checks due date and canonical payment status (zero tokens), applies suppression and reminder history (zero tokens), then sends the approved reminder template (zero tokens). Only if the customer replies with an unusual message does an entitled AI service interpret that short message. A payment event then updates the canonical balance through deterministic code (zero tokens).

**Status:** this catalogue defines the planned product behaviour. It does not claim these tasks are already implemented or that every cross-repository API is production-ready. Each task must be mapped to an implemented contract and pass its acceptance tests before being advertised as available.

---

## 3. Platform architecture and repository responsibilities

The integrated platform has five core applications: Central, Scheduled, Sorted, Skilled and Supercharged. Smart Invoices is an additional WordPress product interface, not a new core data authority.

### Central — identity, company and entitlements

Repository: [Masterleeaus/Central](https://github.com/Masterleeaus/Central)

Central is the shared control plane. Smart Invoices should use Central for:

- Logto-backed identity and authentication in integrated mode.
- Canonical company identity and membership context.
- Company roles and access decisions.
- Product registration and service identity.
- Subscription and entitlement decisions for Free, AI Assistant and AI Team.
- Tenant-aware audit and signed cross-product handoffs.
- Coordinated shared-database and migration governance.

The plugin must not invent its own cross-product company identity or treat an email address as proof of company membership. Every hosted request must be authenticated, company-scoped and authorised.

The Free plugin should remain useful without a paid hosted AI subscription. Integrated sign-in and standalone operation must follow the ecosystem's approved deployment and identity contracts; do not create a second integrated-mode identity authority.

### Sorted — canonical operational and financial records

Repository: [Masterleeaus/Sorted](https://github.com/Masterleeaus/Sorted)

Sorted owns the authoritative business records that Smart Invoices presents and operates on, including:

- Customers and relevant customer/property history.
- Jobs and completed work.
- Quotes and accepted quote revisions.
- Invoices and invoice line items.
- Payment records and payment allocation/reconciliation state, according to the agreed domain contract.
- Operational provenance linking a quote, job, invoice and payment.

Smart Invoices provides the invoicing-focused WordPress experience. It must use Sorted's supported interfaces and canonical records in integrated mode rather than creating a second invoice database or independently writable ledger.

Key workflows:

1. An accepted quote in Sorted can be used to prepare an invoice draft.
2. A completed job in Sorted can supply authorised work details for invoice preparation.
3. Smart Invoices can submit invoice changes through the agreed Sorted contract.
4. Payment-provider events are verified and then reflected in the canonical payment record through the designated integration path.
5. Invoice and payment status changes are available to other authorised products without duplicating ownership.

Preserve the relationship between quote, job, invoice and payment. Keep source references, revisions, timestamps and audit provenance. AI-generated invoice content remains a draft until approved and committed through the canonical path.

**Important:** Sorted's current README identifies invoices as part of Sorted's ownership, while also documenting unresolved product-identity and shared-database migration work. Smart Invoices integration must therefore be contract-first. Do not assume a production API, shared schema or completed migration exists merely because the repositories are connected.

### Supercharged — hosted AI, Smart Tasks and communications

Repository: [Masterleeaus/Supercharged](https://github.com/Masterleeaus/Supercharged)

Supercharged supplies hosted AI and governed workflow execution. Smart Invoices should call Supercharged for entitled hosted capabilities such as:

- AI Assistant and AI Team execution.
- AI-generated descriptions, summaries and explanations.
- Invoice preparation assistance and exception investigation.
- Smart Task orchestration and scheduled workflow execution.
- Customer communications and reminder assistance.
- Multi-agent accounts-receivable workflows.
- Connector orchestration where a supported, authorised connector exists.

Supercharged is not the invoice ledger, payment processor or source of truth for customer/job records. It receives only the minimum authorised context required for a task and references canonical records by stable IDs.

Every executable Smart Task must have a defined contract:

- Stable task ID and product ownership.
- Tier entitlement and usage budget.
- Trigger type: manual, event-driven or scheduled.
- Input/output schema and version.
- Company and user scope.
- Permission and consent requirements.
- Risk classification and approval policy.
- Idempotency and retry behaviour.
- Audit receipt and outcome.
- Failure and escalation behaviour.

AI must not invent amounts, tax treatment, payment status or bank reconciliation results. Financial arithmetic, tax calculations, invoice numbering, balance calculations and payment-state transitions must be deterministic and validated by the authoritative domain service.

Supercharged's connector and agent capabilities must be checked for actual implementation and end-to-end readiness before a Smart Task is advertised as available. A planned connector, UI or agent definition is not proof of a working production integration.

### Scheduled — booking authority and time-based workflows

Repository: [Masterleeaus/Scheduled](https://github.com/Masterleeaus/Scheduled)

Scheduled owns booking, availability, calendar and booking lifecycle authority. Smart Invoices integrates with Scheduled where invoicing workflows depend on bookings or scheduled services.

Planned integration points:

- Reference a completed booking or service appointment when preparing an invoice, through an authorised Sorted job/invoice relationship.
- Receive relevant booking or service lifecycle events through versioned, authenticated integration contracts.
- Support recurring service context where the business workflow and canonical records require it.
- Use approved scheduling/event infrastructure for time-based workflow triggers where appropriate.

Scheduled does **not** become the invoice authority. Smart Invoices must not independently change booking availability, confirm bookings or maintain a competing booking calendar. AI may recommend or prepare actions, but only Scheduled's deterministic booking authority can commit booking changes.

Do not confuse Scheduled's booking/calendar responsibility with a generic permission to run arbitrary invoice automations. Time-based Smart Tasks must have an explicit owner, trigger contract and execution path.

### Responsibility summary

| Responsibility | Owner |
| --- | --- |
| Identity, company, membership and entitlements | Central |
| Jobs, quotes, invoices and canonical operational records | Sorted |
| Hosted AI, agent execution and communications workflows | Supercharged |
| Bookings, availability and calendar lifecycle | Scheduled |
| Invoicing-focused WordPress interface and user experience | Smart Invoices |
| Payment execution and custody of funds | External payment provider |
| Smart Task presentation and configuration | Smart Invoices UI, governed by Central/Supercharged contracts |

---

## 4. Payment processing

Smart Invoices should integrate with established payment providers rather than attempt to become a payment processor or hold customer funds.

Potential provider integrations include Stripe and Square, subject to supported-country, account, product and API verification. Provider selection is a business configuration and connector concern, not a hard-coded assumption.

Planned capabilities:

- Generate or associate a provider-hosted payment link with an invoice.
- Display payment instructions and provider checkout options.
- Receive signed provider webhooks.
- Verify webhook signatures and event authenticity.
- Enforce idempotency and replay protection.
- Record provider references and transaction status.
- Support partial payments and multiple payments against one invoice where the canonical model allows.
- Handle refunds, chargebacks and failed payments through explicit states and provider-supported workflows.
- Reconcile provider events against canonical Sorted records.
- Never store raw card details or sensitive payment credentials in WordPress options, logs or source control.

Provider credentials belong in approved secure server-side storage. WordPress should not be trusted to verify a payment solely because a browser returns to a success URL. A verified provider event and canonical reconciliation are required.

Payment provider integration, refunds, reconciliation and webhook handling require security and sandbox acceptance before production claims.

---

## 5. Smart Task framework

Smart Tasks should be a shared ecosystem concept rather than a one-off invoicing feature.

A Smart Task is a customer-facing unit of useful work. Its internal execution may be:

- **Automation:** deterministic rules, calculations, event handlers or scheduled jobs.
- **AI-assisted:** a bounded model call that drafts, classifies, summarises or recommends.
- **AI-agent:** a governed workflow in which one or more agents coordinate tools and actions.

The interface should show what a task does, when it runs, what access it needs, which tier includes it, its usage allowance and whether it requires approval.

### Example Smart Task catalogue

| Smart Task | Free | AI Assistant | AI Team |
| --- |:---:|:---:|:---:|
| Calculate totals and tax | Yes | Yes | Yes |
| Detect overdue invoices | Yes | Yes | Yes |
| Schedule standard reminders | Yes | Yes | Yes |
| Flag missing invoice details | Yes | Yes | Yes |
| Polish invoice descriptions | Limited | Yes | Yes |
| Improve reminder wording | Limited | Yes | Yes |
| Draft invoice from a completed job | — | Yes | Yes |
| Suggest invoice line items | — | Yes | Yes |
| Assist payment matching | — | Yes | Yes |
| Summarise receivables | — | Yes | Yes |
| Investigate payment discrepancies | — | Assisted | Coordinated |
| Prioritise overdue accounts | — | Basic | Advanced |
| Coordinate payment escalation | — | — | Yes |
| Cash-flow forecasting | — | Basic | Advanced |
| Autonomous accounts-receivable workflows | — | — | Yes |

This is a proposed entitlement map, not a claim that every task is implemented. Exact availability, usage budgets and approval rules must be defined in the task registry and product entitlement configuration.

### Smart Task execution requirements

- Prefer deterministic code over AI whenever it can reliably perform the task.
- Use the smallest necessary input context.
- Bound input and output sizes for AI tasks.
- Do not include full invoice or customer records when a status, amount or short description is sufficient.
- Meter model usage and external service costs.
- Enforce quotas and entitlements server-side.
- Make manual, scheduled and event-driven triggers explicit.
- Make retries safe through idempotency keys.
- Record who or what initiated a task and what it changed.
- Require approval for consequential financial communications or record changes according to risk.
- Provide a clear failure state and human handoff.

---

## 6. Main user workflows

### A. Create and send an invoice

1. User creates an invoice manually or starts from a Sorted quote/job.
2. Smart Invoices loads authorised customer and work context.
3. Deterministic validation checks required fields, tax configuration, totals and numbering.
4. Optional Smart Tasks help draft descriptions or identify missing details.
5. User reviews and approves the invoice.
6. The invoice is committed to Sorted's canonical record.
7. The invoice is sent through the configured communication path.
8. Delivery and invoice status are recorded.

### B. Collect a payment

1. Customer opens the invoice.
2. Customer chooses an available payment method.
3. The provider processes payment on its hosted or approved checkout surface.
4. Provider sends a signed event.
5. The integration verifies authenticity, replay safety and idempotency.
6. The canonical payment record is updated through the authorised Sorted path.
7. Invoice balance and status are recalculated deterministically.
8. The customer and business receive the appropriate confirmation.

### C. Follow up an overdue invoice

1. A deterministic rule identifies an invoice as overdue.
2. The configured Smart Task checks suppression, communication preferences, invoice status and reminder history.
3. Free tier sends an approved standard reminder according to configured rules.
4. AI Assistant may prepare a context-aware draft for review or use within approved limits.
5. AI Assistant can prepare a follow-up when the user requests it. AI Team can proactively monitor overdue accounts, predict which need attention and coordinate a staged follow-up workflow under the business's explicit policy.
6. Payments, disputes, customer replies and manual intervention stop or redirect the workflow as appropriate.
7. Every action is recorded with an audit receipt.

### D. Turn completed work into an invoice

1. Sorted records a job as completed.
2. An authorised event or user action makes the job eligible for invoicing.
3. Smart Invoices requests the relevant canonical job and quote data.
4. A Smart Task prepares a draft invoice from approved source records.
5. Deterministic checks validate quantities, prices, tax and totals.
6. An authorised user reviews and approves.
7. Sorted stores the canonical invoice and its source relationship.
8. The invoice is sent and tracked.

---

## 7. Security, privacy and financial controls

Financial workflows require stricter controls than ordinary content generation.

- Enforce company isolation on every request and record access.
- Use Central identity, membership and entitlements in integrated mode.
- Use least-privilege service identities and scoped credentials.
- Verify provider webhooks cryptographically and reject replayed events.
- Use idempotency for payment events, invoice creation and automated actions.
- Never treat a client-side success redirect as proof of payment.
- Never expose provider secrets, AI keys or service credentials to the browser.
- Do not store raw card details.
- Keep an auditable link between source quote/job, invoice, payment and refund.
- Separate draft, approved, sent, paid, disputed and void states.
- Require explicit authority for refunds, write-offs, invoice voiding and other high-impact actions.
- Keep AI suggestions distinguishable from committed financial records.
- Minimise the customer data sent to AI providers and retain only what approved policy requires.
- Respect communication consent, suppression and opt-out rules.
- Provide human review and escalation for ambiguous or high-risk cases.
- Do not claim tax or accounting compliance without jurisdiction-specific verification.

For Australian businesses, GST and tax behaviour must be configurable and validated against current requirements. The plugin must not assume every business is GST-registered or that one tax treatment applies to every invoice.

---

## 8. Integration and delivery principles

1. **Contract first:** identify and version the Central, Sorted, Supercharged and Scheduled interfaces before implementing cross-repository calls.
2. **One authority per domain:** no second invoice ledger, job system, customer authority or booking calendar.
3. **Standalone utility:** the free WordPress plugin should provide useful local functionality where the approved architecture permits; integrated mode must not silently create dual-write authorities.
4. **Tenant safety:** all cross-product requests and events carry verified company scope and actor/service identity.
5. **Event safety:** use signed/versioned events, idempotency, bounded retries, replay protection and reconciliation.
6. **AI boundaries:** AI drafts, explains and recommends; deterministic domain logic validates and commits financial outcomes.
7. **Graceful degradation:** if Central, Sorted, Supercharged, Scheduled or a payment provider is unavailable, show an honest state and preserve safe local work without inventing successful transactions.
8. **Evidence-based readiness:** a route, UI, adapter, schema or passing unit test alone does not prove end-to-end production readiness.

The target shared-platform architecture described by Central is one physical PostgreSQL database with centrally governed migrations and separate least-privilege product identities. That target must not be represented as a completed production cutover until the relevant staging and migration evidence exists. Smart Invoices must join the approved architecture through coordinated schema and service contracts rather than introduce an independent production database authority.

---

## 9. Suggested implementation phases

### Phase 0 — Repository and contract foundation

- Establish plugin structure, coding standards, test harness and documentation.
- Audit Sorted's existing invoice, payment and customer domain models.
- Identify existing invoice/payment APIs, events and schema ownership.
- Map Central authentication, company context and entitlement contracts.
- Map Supercharged Smart Task execution and usage-metering contracts.
- Map Scheduled events and any relevant booking references.
- Record gaps explicitly; do not create duplicate schemas to work around unknown contracts.

### Phase 1 — Free invoicing foundation

- Build the WordPress invoice interface and core manual workflow.
- Integrate with Sorted's canonical invoice records through an approved contract.
- Implement deterministic totals, tax configuration and invoice validation.
- Implement customer-facing invoice presentation and sending.
- Add payment-provider abstraction and sandbox-only integration.
- Add payment status, webhook verification and idempotent event handling.
- Implement the first zero-token Smart Tasks and tightly bounded free AI writing tasks.

### Phase 2 — AI Assistant

- Connect Central entitlements and Supercharged hosted execution.
- Deliver one reactive AI that acts in response to user requests and explicitly initiated Smart Tasks.
- Add job/quote-to-invoice drafting.
- Add invoice explanation, description assistance and payment matching assistance.
- Add receivables summaries and exception detection.
- Implement approvals, task receipts, usage metering and tenant-isolation tests.

### Phase 3 — AI Team

- Add a proactive, predictive team of specialised accounts-receivable agents.
- Add authorised monitoring, signal detection and anticipation of overdue-payment risks and workflow needs.
- Enable agents to share findings and coordinate Smart Tasks without waiting for an individual user prompt.
- Add coordinated accounts-receivable agents.
- Add configurable follow-up and escalation policies.
- Add discrepancy investigation and cash-flow intelligence.
- Add team assignment, approval and exception handling.
- Prove safe execution, idempotency, auditability and recovery under failure.

### Phase 4 — Ecosystem workflows

- Complete cross-product invoice lifecycle with Front Desk, Quoting, Sorted and Scheduled.
- Verify customer, quote, job, invoice and payment provenance end to end.
- Validate provider sandbox and staging flows.
- Complete tenant-isolation, security, migration, backup and rollback acceptance.
- Publish only capabilities that have passed their relevant acceptance gates.

---

## 10. Definition of done

A Smart Invoices feature is not complete merely because its screen or endpoint exists.

Release evidence should include:

- Fresh installation and upgrade tests.
- Canonical Sorted invoice and payment contract tests.
- Central authentication, membership and entitlement tests.
- Two-company tenant-isolation tests, including negative access cases.
- Tax, rounding, partial-payment and balance calculation tests.
- Invoice numbering, duplicate prevention and state-transition tests.
- Payment-provider signature, replay and idempotency tests.
- Refund, failed-payment and reconciliation scenarios where supported.
- Smart Task quota, usage, approval and audit tests.
- Supercharged failure, timeout and retry tests.
- Scheduled trigger and duplicate-execution tests where used.
- WordPress admin, customer invoice and mobile usability tests.
- Staging evidence for the complete quote/job → invoice → payment lifecycle.
- Documented rollback and recovery procedures.

Do not mark a task complete or advertise it as production-ready without the corresponding implementation and test evidence.

---

## 11. Related repositories

- [Central — identity, company and entitlements](https://github.com/Masterleeaus/Central)
- [Sorted — jobs, quotes, invoices and operational records](https://github.com/Masterleeaus/Sorted)
- [Supercharged — hosted AI, agents and Smart Task execution](https://github.com/Masterleeaus/Supercharged)
- [Scheduled — bookings, availability and calendar authority](https://github.com/Masterleeaus/Scheduled)

## 12. Product positioning

**Smart Invoices helps small businesses invoice accurately, get paid sooner and spend less time chasing money.**

The Free plugin provides the essential invoicing workflow and useful Smart Tasks. AI Assistant helps the owner handle more work. AI Team coordinates approved workflows across the business.

The long-term value is not another isolated invoicing tool. It is a connected part of the small-business operating system: enquiries become quotes, quotes become jobs, jobs become invoices, and invoices become payments — with each platform component respecting the same source of truth and authority boundaries.
