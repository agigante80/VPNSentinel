# 0003. Keep the maintainer's fine-grained PAT for release tags, held in the protected `auto-release` environment

- Status: accepted
- Date: 2026-12-02

## Context

- `.github/workflows/auto-release.yml` runs on `workflow_run` after CI succeeds on `main`, and
  `scripts/release-run.sh` creates and pushes the `v*` tag itself.
- A tag pushed with `GITHUB_TOKEN` does not trigger the tag-based publish workflows, so the push needs
  a personal access token or a GitHub App token.
- The rulesets `protect-main-develop` and `protect-release-tags` (created 2026-12-01, #152) bypass only
  the `RepositoryRole` admin. The only collaborator is the owner.
- The secret `ACTIONS_PUSH_TOKEN` is currently repository scoped, so a workflow on any branch can read it
  (issue #155).

## Options considered

### A. Keep the maintainer PAT (chosen)

- Pros: smallest change; the ruleset bypass is unchanged; after #155 it is readable only from `main`;
  it is fine-grained, limited to one repository, with `contents: write`.
- Cons: tied to the owner's account; expiry silently stops releases (mitigated by recording the expiry
  and a reminder two weeks before); the exemption belongs to the person, so a leaked token acts as the
  owner.

### B. Dedicated GitHub App via `actions/create-github-app-token`

- The App sits in the bypass list and its private key is an environment secret (forge-kit-review
  coderabbit-config `references/outside-the-file.md`, 0.13.5).
- Pros: one-hour tokens; not tied to a person; no expiry; a narrow bypass actor.
- Cons: App setup plus workflow and ruleset changes; the App private key becomes the long-lived secret
  (a lateral move for a single-maintainer repository). An App in the bypass list would carry the same
  reach as the admin bypass, so it narrows who holds the exemption, not what a leak can do.

## Decision

The auto-release lane keeps the maintainer's fine-grained personal access token (`ACTIONS_PUSH_TOKEN`)
to push release tags, exempted from the `protect-release-tags` ruleset by the repository admin role,
instead of a dedicated GitHub App. The token moves into the protected environment `auto-release`
(Selected branches and tags: `main` only), per issue #155.

## Consequences

- The secret is readable only by workflow runs on `main`, not by any branch.
- The token's expiry must be recorded, with a reminder two weeks before it, or releases stop silently.
- A leaked token acts with the owner's admin bypass, which covers every ruleset in the repository, not
  only tags: it could push to or force-update `main` and `develop` and delete or move `v*` tags. The
  fine-grained scope (one repository, `contents: write`) limits it to this repository, so the
  environment and the expiry are the real controls.
- The lane checks out `workflow_run.head_sha`, not the tip of `main`. This is safe only because the job's
  `if:` admits a `push` from this repository on `main`, so that commit is already on protected `main` and
  is the exact commit CI passed; the HEAD equals head_sha assertion fails closed otherwise.
- The bypass stays tied to the owner's account.

## Sources

- https://docs.github.com/actions/using-workflows/triggering-a-workflow (checked 2026-12-01)
- https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions (checked 2026-12-01)
- https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/making-authenticated-api-requests-with-a-github-app-in-a-github-actions-workflow (checked 2026-12-01)
- .github/workflows/auto-release.yml
- scripts/release-run.sh
- issue #155
- issue #152

## Revisit when

- A second maintainer joins.
- The repository moves to an organization.
- Rotating the PAT before expiry becomes a burden.

In any of these cases, switch to option B.
