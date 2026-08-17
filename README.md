# brixon-lead-qualifier

A lead arrives through a form, gets qualified, lands in the CRM, and triggers an
email with a human approval in the middle and a test that proves rule changes
actually reached the running system.

Built in n8n (self-hosted, Docker) against Attio and Brevo over their raw HTTP APIs.

- `rules.json`: qualification rules, versioned, deliberately **outside** the workflow
- `RUNBOOK.md`: how to change it, how it breaks, and what it does not do
- `lead-qualify-chain.json`: the chain
- `propagation-canary.json`: the test that reads the CRM back and compares
  the rules version against the source of truth
- `propagation-failed.png`: the canary catching a deliberately broken
  propagation. The chain is green end to end; only the version tag on the record
  gives it away.

The rules sit in their own file on purpose. If they lived inside the workflow,
saving an edit and shipping it would be the same single act, there would be no gap
between the two, and so nothing to check. Keeping them outside creates that gap.
The canary is what checks it.
