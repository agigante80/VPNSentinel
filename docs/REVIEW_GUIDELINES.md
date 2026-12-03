# Review Guidelines

The rules reviewers (people and the CodeRabbit app) apply to pull requests. Each entry gives the
rule, why it exists, and where it lives. For setup and commands see the Contributing section of the
[README](../README.md).

CodeRabbit reviews in an advisory role: its status is not a required check and it never blocks a merge.

**Start the review by hand.** CodeRabbit's free open-source plan does not review a repository with
fewer than 10 stars automatically, so whoever opens a pull request into `develop` comments
`@coderabbitai review` straight after opening it, as their first comment (the CodeRabbit bot may
have posted a skip notice before it; that is expected) (decided 2026-12-03, #160). Until someone
asks, the pull request has no CodeRabbit review. A forgotten request can be made at any later point
with the same comment or the **Trigger review** box in the bot's skip notice.

## Shared state and concurrency

- **Read-modify-write on `client_status` happens under `client_status_lock`.** Keepalive handlers,
  the dashboard and the stale-client cleanup thread all touch the dict at once; an unlocked update
  loses writes or reads a half-built entry. Lives in `src/vpn_sentinel/common/api_routes.py`.
- **No network call while `client_status_lock` is held.** `send_telegram_message` can sleep on a
  bounded 429 retry, and it is reached from the Flask keepalive handler, so a send under the lock
  stalls every client keepalive. Take what you need under the lock, release it, then send.
- **In-memory state is lost on restart.** `client_status` is a plain dict, so a server restart drops
  all history until clients re-register. Flag any feature that depends on history, and document new
  state added to that dict.

## Routes

- **Derive route paths from `API_PATH`, never a hardcoded `/api/v1`.** The prefix comes from
  `VPN_SENTINEL_API_PATH` and must match on the client and the server. The local test stack runs on
  `/test/v1`, so a hardcoded path passes unit tests and then fails `bin/local-env verify`. On the
  server, `src/vpn_sentinel/common/api_routes.py` builds `API_PATH` from the variable. On the client,
  `src/vpn_sentinel/common/payload.py` reads `VPN_SENTINEL_API_PATH` from the environment directly
  and does not use `API_PATH`.
- **A new route module is imported in `src/vpn_sentinel/server/__main__.py`.** Handlers register by
  import side effect, so a module that is not imported is dead. Add its handler names to
  `.vulture_allowlist.py`, because static analysis sees them as unused.

## External calls and notifications

- **External HTTP calls need retry and a fallback.** One provider failing must not break the flow.
  Geolocation uses a three-provider cascade; when every provider fails,
  `src/vpn_sentinel/common/geolocation.py` returns an empty dict, never `"Unknown"`. The caller turns
  the gap into a display value: `src/vpn_sentinel/client/__main__.py` defaults each missing field to
  `"Unknown"`.
- **Telegram messages must not burst.** Reuse `send_telegram_message` (bounded 429 retry) and
  `notify_clients_silent` (one batched, chunked message per sweep) rather than adding a new send
  path. Lives in `src/vpn_sentinel/common/telegram.py`.

## Guard tests

- **A guard test is proven red by mutation.** Break the invariant in a fixture copy and assert the
  guard rejects it; a guard never seen failing protects nothing.
- **It is also proven not over-broad.** Use `assert_only_guard_fails` so every other guard still
  passes on that mutation, and assert each selector selects something. Lives in
  `tests/unit/test_release_workflow_guards.py`.

## Portability and style

- **No home-directory absolute paths and no private IP addresses** in any committed file, including
  docs and test fixtures; use relative paths or documentation-range addresses. The pre-commit hook in
  `.githooks/pre-commit` rejects them.
- **Format with `black --line-length 120` and lint with `flake8 --max-line-length=120`.** CI fails on
  both, and `black --check` is easy to forget.

## Tests

- **New behaviour comes with tests, including error paths.** Unit tests for functions and classes,
  integration tests for endpoints.
- **Coverage on `vpn_sentinel.common` stays at or above 80%.** CI enforces it in the unit job with
  `--cov-fail-under=80`.
