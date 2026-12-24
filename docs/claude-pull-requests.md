# Claude pull requests

Claude Code sessions push with a maintainer's GitHub account. A pull request
opened with that account belongs to the maintainer, and GitHub does not let
the author approve their own pull request. Repositories that need a code
owner's approval then can only merge by bypassing the rules.

The reusable workflow [`claude-pr.yml`](../.github/workflows/claude-pr.yml)
opens the pull request as a GitHub App instead. The App is the author, so a
code owner can approve it.

## How it works

1. Claude pushes a branch whose name starts with `claude/`. The workflow also
   takes two pairs without a `claude/` branch, for repositories that release
   from `main` (modelith's ADR-0022): `dev` into `main`, which starts a release
   candidate, and `main` into `dev`, which brings `main` back after a merge
   into it. Claude cannot push a branch that `main` accepts there, and the way
   back must be a merge commit of `main` itself, so these pull requests are
   opened from `dev` and `main` directly.
2. Claude starts the repository's `Claude pull request` workflow
   (`workflow_dispatch`) with the branch, base, title and body.
   GitHub only lets people with write access start it.
3. The workflow checks the branch name and the starter's access again, then
   opens the pull request with an App installation token. If a pull request
   for the branch is already open, it updates the title, body and base.
4. The body ends with a line naming who started the run, and that person is
   assigned and asked to review. The App can only read code and write pull requests: it never
   pushes.

Starting the workflow by hand from the Actions tab works the same way.

## Setting up the App (once per organization)

1. **Create the App.** Organization settings → Developer settings → GitHub
   Apps → New GitHub App.
   - Name: for example `Modelith Claude`. Homepage URL: the organization page.
   - Webhook: clear **Active**.
   - Repository permissions: **Contents: Read-only**, **Pull requests:
     Read and write** (Metadata: Read-only is added by itself). Nothing else.
   - Where can this GitHub App be installed: **Only on this account**.
2. **Keep the keys.** On the App's page, copy the **Client ID**, then
   **Generate a private key** (a `.pem` file is downloaded).
3. **Install the App** on the organization, for the repositories that use the
   workflow.
4. **Store the keys in Actions.** Organization settings → Secrets and
   variables → Actions:
   - Variable `CLAUDE_PR_APP_CLIENT_ID`: the Client ID.
   - Secret `CLAUDE_PR_APP_PRIVATE_KEY`: the whole `.pem` file.
   - Give both to the repositories that use the workflow. On the Free plan,
     organization secrets do not reach private repositories: set the same two
     in each private repository instead.
   Then delete the downloaded `.pem` file.

## Adding it to a repository

Add `.github/workflows/claude-pr.yml` to the default branch:

```yaml
name: Claude pull request
on:
  workflow_dispatch:
    inputs:
      head: { description: Branch (claude/*), required: true, type: string }
      base: { description: Base (empty = default branch), required: false, type: string, default: "" }
      title: { description: Title, required: true, type: string }
      body: { description: Body (Markdown), required: true, type: string }
      draft: { description: Draft, required: false, type: boolean, default: false }
permissions: {}
jobs:
  open:
    uses: modelith/.github/.github/workflows/claude-pr.yml@main
    with:
      head: ${{ inputs.head }}
      base: ${{ inputs.base }}
      title: ${{ inputs.title }}
      body: ${{ inputs.body }}
      draft: ${{ inputs.draft }}
      client-id: ${{ vars.CLAUDE_PR_APP_CLIENT_ID }}
    secrets:
      private-key: ${{ secrets.CLAUDE_PR_APP_PRIVATE_KEY }}
```

In modelith/.github itself, `claude-pr.yml` is both the reusable workflow and
the caller: it also runs by `workflow_dispatch`.

Claude starts it with the REST API:

```sh
jq -n --arg head claude/topic --arg title "feat(x): ..." --rawfile body body.md \
  '{ref: "main", inputs: {head: $head, title: $title, body: $body}}' \
  | gh api -X POST repos/OWNER/REPO/actions/workflows/claude-pr.yml/dispatches --input -
```

## When more people maintain a repository

The App makes the pull request approvable by anyone, including the person who
asked Claude for the change. With one maintainer that is the point. With more,
change two settings so that a second person reviews each change:

- In the branch ruleset, turn on **Require approval of the most recent
  reviewable push**. Claude pushes with the requester's account, so the
  requester can no longer approve their own request.
- Point `CODEOWNERS` at a team (for example `@modelith/maintainers`) instead
  of one person.

The workflow itself does not change.
