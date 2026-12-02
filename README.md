# Lead Qualifier

An automated lead-intake pipeline that **qualifies inbound leads, writes them to a CRM, and sends a follow-up email only after a human approves it**, plus a **canary test that proves a rules change actually reached the running system**.

Built with [n8n](https://n8n.io) (self-hosted, Docker), [Attio](https://attio.com) (CRM), [Brevo](https://brevo.com) (email) and Gemini (LLM fallback), all over raw HTTP APIs, with no vendor SDKs or prebuilt nodes for the integrations.

![The propagation canary catching a deliberately broken rules update](docs/images/propagation-failed.png)

*The canary catching a deliberately broken rules update. Every node in the chain is green. Only the `rules_version` written on the CRM record shows that the update never arrived.*

## The problem

Inbound forms collect a mix of real prospects, job seekers, vendors and spam. Reading each one by hand is slow. Handing it all to an LLM is non-deterministic, hard to audit and costs money on obvious cases. And a pipeline that "looks green" can still be losing leads or running stale rules, without anyone noticing.

## How it works

```
Form ─► Fetch rules.json ─► Deterministic rules ──► decided? ─► CRM upsert (Attio)
                                   │ ambiguous                       │
                                   ▼                                 ▼
                          LLM + schema validation         qualified? ─► reviewer email
                          (unsure/failed ► needs_review)                    │
                                                                   human approval form
                                                              approve ─► follow-up email
                                                              reject  ─► CRM marked rejected
```

1. **Rules first.** Free-email domains and too-short messages are rejected, and large agencies/accounting/marketing firms are accepted, all without a model call.
2. **LLM only for the ambiguous middle**, at temperature 0 with a strict JSON schema. If the call fails, the output is invalid, or the model says `unclear`, the lead goes to `needs_review`. **The model never guesses.**
3. **Idempotent CRM write.** The upsert is keyed on email, so there are no duplicates. Each record stores `rules_version` and `decided_by` (`rules` / `llm` / `llm_fallback`).
4. **Human in the loop.** Nobody is emailed without an explicit approval, and the approval step cannot be skipped.
5. **Dead letter.** If the CRM write fails, the lead is kept as a structured record with its status, rules version and HTTP error.

## Key technical decisions

| Decision | Why |
| --- | --- |
| `rules.json` lives **outside** the workflow, fetched at run time | Editing rules and deploying them become two separate acts, so there is a gap that can be tested. See the canary. |
| A **propagation canary** submits a real lead and reads the CRM record back | It verifies that the running system uses the rules in source control, which a green run can't tell you. |
| Deterministic rules before the LLM | Cheaper, auditable and predictable, and the model's blast radius stays small. |
| Fail towards a human (`needs_review`), never towards a guess | A wrong auto-decision costs more than a manual look. |
| Every record is stamped with `rules_version` + `decided_by` | Any decision can be traced to the logic that made it. |
| User-supplied text is HTML-escaped before it enters an email | The form is public, so the `message` field is treated as hostile. |

## What it demonstrates

- **Automation / integration engineering:** a 21-node n8n workflow driving three third-party REST APIs directly, with idempotent writes, a human-approval wait state and a dead-letter path.
- **Reliability engineering:** six real production failures are documented in [docs/RUNBOOK.md](docs/RUNBOOK.md). The most important finding is that **the chain can lose a lead without turning a single node red.**
- **Applied AI:** LLM used as a bounded fallback, with schema validation, `temperature: 0`, and a defined behaviour for every failure mode. Switching model providers after three outages changed the decision logic by **zero lines**.
- **Testing:** an end-to-end canary that asserts on observable system state rather than on node status.

## Repository layout

```
.
├── README.md
├── rules.json                    Qualification rules (versioned). Fetched live by the workflow.
├── workflows/
│   ├── lead-qualify-chain.json   The pipeline (n8n export)
│   └── propagation-canary.json   The test that verifies rule changes reached production
├── docs/
│   ├── RUNBOOK.md                Operating guide, known failures, explicit non-goals
│   └── images/
└── LICENSE
```

`rules.json` stays at the repo root on purpose. The workflows fetch it from its raw GitHub URL, so moving it would break a running deployment.

## My role

Sole designer and builder: pipeline design, rules model, LLM prompt and validation, API integrations, the canary test, and the runbook, including diagnosing each of the failures it documents.

## Running it

**Prerequisites:** Docker, an n8n instance, and accounts for Attio, Brevo and Google AI (Gemini).

1. Start n8n: `docker run -it --rm -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`
2. In n8n, import both files from `workflows/`.
3. Create the credentials the HTTP nodes reference (header-auth credentials holding your own API keys for Attio, Brevo and Gemini, and basic auth for the approval form). **No keys are stored in this repo.**
4. Replace the placeholders in the workflow code nodes with your own values: `leads@example.com` (verified Brevo sender), `reviewer@example.com` (who approves leads), and the sender name in *Build Followup Email*.
5. Point the `Fetch Rules` node (in the chain) and `Read Expected Version` node (in the canary) at the raw URL of **your** copy of `rules.json`.
6. Update the form URL in the canary's `Submit Canary Lead` node to your instance, then run the canary.

To change qualification behaviour, edit `rules.json`, bump `rules_version`, and run the canary. See the [runbook](docs/RUNBOOK.md#changing-the-rules).

## Known limits

Documented in the [runbook](docs/RUNBOOK.md): no company enrichment, no deleting or merging CRM records, and form field order is a dependency.

## License

[MIT](LICENSE)
