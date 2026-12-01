Sessions load the skill from `.claude/skills/foundry/SKILL.md` for the general rules, and this file holds what is particular to this repository.

# Foundry in this repository

## How work is done

Work here is done only through Foundry issues, started with a `@foundry go` comment. Nothing is changed by hand.

## Branches

- `integration`: the default branch, and where task pull requests land.
- `main`: production. It receives promotion pull requests from `integration`.
- `gh-pages`: holds the previews (`previews/pr-<n>/`) and the published pages for `integration` (root) and `main` (`/main/`).
- Task branches are named `feature/{issue}-{slug}` (`branch_template` in `.joynt-foundry.yml`).

## Verify

- `verify`: none. The list in `.joynt-foundry.yml` is empty.
- `verify_preview`, run against the live preview before a task is marked ready for review (`$FOUNDRY_PREVIEW_URL` is the preview URL):
  - `curl -fsS "$FOUNDRY_PREVIEW_URL" | grep -q "<h1>Hello World"`
  - `curl -fsS "$FOUNDRY_PREVIEW_URL" | grep -c "<li>" | xargs test 1 -le`

## Previews

- Each pull request gets a preview at `https://joyntshops.github.io/foundry-demo/previews/pr-{pr_number}/`, published to `gh-pages`.
- Foundry deploys one by dispatching `.github/workflows/preview-up.yml` and removes it by dispatching `.github/workflows/preview-down.yml`. Previews are torn down on merge.
- Previews also apply to the promotion pull request into `main` (`pull_request_bases: [main]`).
- A preview counts as up when the page shows the commit SHA it was built from (`ready_match`).
- `.github/workflows/publish-branch.yml` publishes `integration` to the Pages root and `main` to `/main/` on every push to either.

## Labels

- `agent:claude` selects the `claude-code` backend, which is also the default.
- `mode:plan`, `mode:auto` and `mode:default` choose how the agent works.
- `state:in-progress`, `state:ready-for-human-review`, `state:waiting-for-input`, `state:plan-review`, `state:done` and `state:failed` record where a task is. Only Foundry sets them.

## Approval

Approving a task pull request on GitHub makes Foundry rebase it onto its base, wait for checks, and merge it with the rebase method (`review.merge_on_approval`).
