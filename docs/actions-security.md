# GitHub Actions security policy

This is the baseline for every repository in the `modelith` and
`modelith-dev` organizations. It keeps pull request code away from write
access and secrets. Repository documents may add stricter rules, but not
looser ones.

## Rules

### A. Do not use `pull_request_target`

A workflow started by `pull_request_target` runs with the base repository's
token and secrets, so one mistake lets pull request code use them. Since
2026-12-02 GitHub blocks it by default in public repositories.

If a workflow really needs it, write the reason and an end date in
[Exceptions](#exceptions), and allow only that workflow file in the
organization's Actions event policy. Remove the exception by its end date.

### B. Checks that judge a pull request run in two stages

A check that must not be changed by the pull request it judges (for
example, "only the owner may change this entry") runs in two workflows:

1. **Collect** (`pull_request`, `permissions: {}`). Saves only the pull
   request number as an artifact. The pull request can rewrite this
   workflow, so nothing in it is trusted.
2. **Judge** (`workflow_run`, runs the default branch's file). Reads the
   pull request again through the API by number, runs the default branch's
   check code, and reads the pull request's files only as data.
3. **Report**. A dedicated GitHub App, with only **Commit statuses: Read and
   write**, sets a commit status on the pull request's head SHA. The
   branch ruleset requires that status from that App.

Requiring the App, not "GitHub Actions", matters: any workflow in a pull
request can add a job with the same name as a required check and turn it
green. Do not reuse the App that opens Claude pull requests, or it could
pass the checks on its own pull requests.

A judge run that follows a Dependabot pull request only gets Dependabot
secrets, so store the App's private key as a Dependabot secret too.

Ordinary CI (build, tests, lint) stays on `pull_request`. Reviewers read
changes to the CI itself.

### C. Privileged workflows never run pull request code

In `workflow_run`, `workflow_call`, `release`, `schedule` and
`workflow_dispatch` workflows:

- Do not check out or run code from a pull request. Check out the default
  branch (or a fixed ref) only.
- Treat artifacts from a pull request run as untrusted. Copy them; do not
  execute or `source` them.
- Do not put untrusted strings (branch names, titles, labels, bodies) into
  `${{ }}` inside `run:`. Pass them through `env:` and quote them, or fetch
  them again from the API by ID.

### D. Least-privilege tokens

- Every workflow starts with `permissions: {}` or `permissions:
  contents: read`.
- Grant write scopes per job, with a short comment saying why.
- Pass `persist-credentials: false` to `actions/checkout` unless a later
  step pushes.

### E. Pin actions

- Pin every action from outside the organization to a full commit SHA, with
  the version in a comment: `uses: actions/checkout@<sha> # v7.0.1`.
- Dependabot updates the pins (`package-ecosystem: github-actions`).
- Reusable workflows in `modelith/.github` may be called with `@main`,
  because its `main` is protected and reviewed.

### F. Keep secrets few and short-lived

- Write to other repositories or open pull requests with a GitHub App
  installation token, not a personal access token.
- Publish packages with trusted publishing (OIDC: `id-token: write`), not
  stored registry tokens.
- Give a secret only to the step that needs it, through `env:`.

### G. Organization settings

Set in both organizations (Settings → Actions → General):

| Setting | Value |
| --- | --- |
| Allowed actions | GitHub-created actions, actions in the organization, and this list: `dtolnay/rust-toolchain@*`, `Swatinem/rust-cache@*`, `rustsec/audit-check@*`, `rust-lang/crates-io-auth-action@*` |
| Require actions to be pinned to a full-length commit SHA | On |
| Workflow permissions | Read repository contents and packages permissions |
| Allow GitHub Actions to create and approve pull requests | Off |
| Approval for fork pull request workflows | Require approval for all external contributors |
| Event policy for `pull_request_target` | Blocked (GitHub's default), except the files in [Exceptions](#exceptions) |

Adding an action to the allowed list needs a pull request to this file.

### H. Check it automatically

Every repository with workflows runs the reusable workflow
[`workflow-lint.yml`](../.github/workflows/workflow-lint.yml) on pull
requests and pushes to its default branch:

```yaml
jobs:
  workflows:
    permissions:
      contents: read
    uses: modelith/.github/.github/workflows/workflow-lint.yml@main
```

It runs `actionlint` and `zizmor`, so CI fails on a broken rule above. When a
finding is something this policy accepts (for example the `workflow_run`
judge stage of rule B), silence it on that line with
`# zizmor: ignore[<audit>]` and say why.

## Exceptions

None. The `pull_request_target` allowance for `modelith/plugin-registry`
`registry.yml` was removed on 2026-12-09, when that check moved to the
two-stage form.

## References

- [GitHub changelog: pull_request_target blocked by default (2026-12-02)](https://blog.github.com/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/)
- `modelith/modelith` `docs/development/testing.md`, "安全の考え方": a
  `workflow_run` workflow that follows rule C.
- [Claude pull requests](claude-pull-requests.md)
