## 🏗️ Contribute

The full branching and release flow is in
[docs/git-flow.md](https://github.com/sandrosmarzaro/resenhazord2/blob/develop/docs/git-flow.md),
and the coding standards are in
[CLAUDE.md](https://github.com/sandrosmarzaro/resenhazord2/blob/develop/CLAUDE.md) and
[.claude/rules/](https://github.com/sandrosmarzaro/resenhazord2/tree/develop/.claude/rules).
This page summarizes the day-to-day part.

### Create a branch

Branch from `develop`, which is the default branch, using a prefix that matches the type of
change.

```bash
git switch develop && git pull
git switch -c feat/short-description
```

Urgent production fixes are the exception and branch from `main` as `hotfix/short-description`.

### Commit

Commits follow [Conventional Commits](https://www.conventionalcommits.org/) with a required scope,
an imperative lowercase subject and no trailing period, for example
`fix(gateway): drop null send options before calling baileys`. Commitizen reads these subjects to
pick the next version, so the type matters.

| Type | Use it for |
|:----:|:-----------|
| feat | A new feature |
| fix | A bug fix |
| docs | Documentation only |
| style | Formatting with no change in meaning |
| refactor | A change that neither fixes a bug nor adds a feature |
| perf | A performance improvement |
| test | Adding or correcting tests |
| chore | Build, CI, dependencies and tooling |
| revert | Reverting an earlier commit |

Keep each commit to one logical change and stage files explicitly with `git add <file>`.

### Test

New behavior comes with tests written before or alongside the code. The core uses pytest with
anyio and the factories in `tests/factories/`, and the gateway uses Vitest with the fixtures in
`gateway/tests/fixtures/`. Every changed line needs a test, because CI requires 100% patch coverage
including both sides of each branch. The pre-push hook checks the same thing locally.

```bash
uv run pre-commit run --hook-stage pre-push --from-ref origin/develop --to-ref HEAD
```

### Open a pull request

Push the branch and open the pull request against `develop`. CI runs the Python and gateway jobs
only for the side your change touches. When a change depends on another open pull request, branch
from that branch and open yours with it as the base. GitHub moves it to `develop` once the parent
merges, as described under Stacked PRs in the git flow document.

A maintainer reviews the pull request and merges it once CI is green.
