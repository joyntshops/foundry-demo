# Foundry demo

A tiny static page that exists to be changed by a coding agent. This repository is the test bed for [Joynt Foundry](https://github.com/joyntshops/foundry), the GitHub Action that turns an issue into a verified pull request. Nothing here is a product; the point is the history.

## What you are looking at

- **`index.html`** is a one-page list of "Hello World" in several languages. It prints the pull request number and commit it was built from, so a preview can be checked against the PR that produced it. Two live copies are published on every push: <https://joyntshops.github.io/foundry-demo/> is `integration`, where task PRs land, and <https://joyntshops.github.io/foundry-demo/main/> is `main`, production.
- **[Issues](../../issues?q=is%3Aissue)** were written by a person. Each one is a task: "add a Portuguese greeting", "give the page a modern look". A comment of `@foundry go` started the agent.
- **[Pull requests](../../pulls?q=is%3Apr)** opened by `joynt-foundry[bot]` were written by the agent (the older ones carry `foundry-bot-joyntshops`, the App this repository used before the public one). Read one end to end: the claim comment on the issue, the status comment that records every transition, the PR, the preview link, the approval, and the merge Foundry performed.
- **[Actions](../../actions)** holds every run. One run is one GitHub event: a comment, a review, a merge. The agent's transcript is the job log and is uploaded as an artifact.
- **`gh-pages`** holds the previews: `previews/pr-<n>/` for each PR while it is open, torn down on merge. It also holds the published `integration` (root) and `main` (`/main/`) pages.

The labels tell you the state of a task at a glance: `state:in-progress`, `state:ready-for-human-review`, `state:waiting-for-input`, `state:done`, `state:failed`. `mode:*` labels choose how the agent works (plan first, or go straight to code).

## How it is wired

Four workflow files and one config file, all written or scaffolded by `foundry init`:

| File | Role |
|---|---|
| `.github/workflows/foundry.yml` | Runs the Foundry action on the events it acts on. The template is [documented here](https://github.com/joyntshops/foundry/blob/main/docs/foundry/github-action.md). |
| `.github/workflows/preview-up.yml`, `preview-down.yml` | Publish or remove `previews/pr-<n>/` on `gh-pages`. Foundry dispatches them; a repo with Vercel or similar would dispatch that instead. |
| `.github/workflows/publish-branch.yml` | Publishes `integration` to the Pages root and `main` to `/main/` on every push. |
| `.joynt-foundry.yml` | Branch names, verify commands, preview URL template, the `verify_preview` checks that run against the live preview before a PR is marked ready. |

Two more files tell a local Claude Code session how to work here. `.claude/skills/foundry/SKILL.md` is the Foundry skill: the general rules (changes go through issues, a person posts the `@foundry` commands, Foundry PRs are reviewed against their issue). `docs/foundry.md` holds what is particular to this repository. Both were added by hand rather than by `foundry init`; the skill is a copy of the file `foundry init` installs from `@joynt/foundry` 0.1.65.

Branch model: `integration` is the default branch and where task PRs land; `main` is production and receives promotion PRs from `integration`. Foundry brings this model to a repo; the names are configuration.

## Can I run it?

Not on this repository. Commenting `@foundry go` requires write access, and the runs act as the public Foundry GitHub App, which is installed here and hands each job a token scoped to this repository only. Forking copies the files, not the installation or the Claude token.

To run Foundry on a repository of your own:

```bash
npx @joynt/foundry init
```

and follow [Onboarding](https://github.com/joyntshops/foundry/blob/main/docs/foundry/onboarding.md). You need a Claude subscription token (`claude setup-token`) and the [public Foundry App](https://github.com/apps/joynt-foundry/installations/new) installed on the repository, so the PRs the agent opens carry the App's name and get CI. No App key to store: the workflow exchanges the job's OIDC token for an App token at a broker joyntshops runs. Prefer not to depend on that broker? `foundry setup-bot` creates an App you own instead.

## License

MIT. See [LICENSE](LICENSE).
