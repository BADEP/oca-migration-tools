# For any agent working in this repository

This repo is self-contained: everything an agent needs to run or help with BADEP's OCA
migration process is here. Read in this order before acting:

1. `docs/PROCESS.md` — what the process is, the branch model, statuses, the manual gate.
2. `docs/GUIDELINES.md` — the OCA rules and tools we follow (migration wiki, AI policy).
3. `config.yaml` — target/source versions, caps, policies, which model does what.
4. `docs/CLAUDE-TASK.md` — the exact weekly prompt; a one-off run follows the same steps.

Hard rules, whatever the request:

- Scripts first. `scripts/` does everything deterministic; AI is for relevancy verdicts,
  the post-migration diff review (bloat detection) and CI-failure repair only. Do not
  re-implement a script's job by hand.
- OCA wins every conflict in the forks' target branch.
- Unattended runs (the weekly task, any scheduled job) never open, review or comment on
  anything in the OCA organisation, and never claim a module on OCA's migration issue.
- In a conversation, an agent may act in OCA as kh-badep (push to the branch behind one of
  Khalid's OCA PRs, comment, edit a PR title or description, link a PR on a migration
  issue) only after Khalid approves a full description of that exact action: the PR or
  issue, the diff and old and new head for a push, the exact text for a post or edit. One
  action at a time, posting only the text he saw; run it yourself rather than handing him
  commands. Opening an OCA PR stays his decision. Source: Odoo Knowledge "AI Guidelines ·
  Development & Git" (https://www.badep.ca/odoo/knowledge/232), section 1.
- Never work on a module that is `claimed-by-others` in `reports/<target>/`.
- Respect `overrides.csv`; never edit it, humans own it.
- Disclose AI assistance with the `Assisted-by:` trailer (`config.migrate.ai_trailer`).
- The CSVs in `reports/<target>/` are the state. Update them through the scripts
  (`scan.py`, `select_candidates.py set-relevancy`), commit them, and keep `summary.md`
  current via `report.py`.

Local setup: `bash bootstrap.sh`, a GitHub token in `GH_TOKEN` with access to the forks.
Odoo is not needed locally; tests run in the forks' CI on each PR.

Directories (all default to `.work/`, which is what the Actions workflow uses):

- `OCA_WORK_DIR`: clones of the BADEP forks (`origin` = BADEP, `upstream` = OCA), one
  per repo. The scripts switch branches, rebase and push there.
- `OCA_SCRATCH_DIR`: generated files (`sync-<repo>.json`, `oca-port-*.txt`,
  `core-<target>.json`, the minimal `odoo-core` clone). Keep it out of your own repos.
- `ODOO_CORE_DIR`: optional existing odoo/odoo clone; read only (no fetch, no checkout)
  to list core addons instead of cloning `odoo-core`.

On a workstation whose clones follow `<org>/<repo>`, for example:
`OCA_WORK_DIR=~/Odoo/repos/BADEP/OCA OCA_SCRATCH_DIR=~/oca-migration-tools/.work
ODOO_CORE_DIR=~/Odoo/repos/odoo/odoo`.
