# Blog: admin API Lambda and token auth

Needs merged first: "Blog: public API Lambda"

## Goal

Add the write endpoints behind the admin token.

## In scope

- `api/admin`: all admin routes from the API contract. Bearer token check, constant-time compare. The token is read from SSM at cold start, cached per environment, and keyed by `TOKEN_VERSION` (see ticket 02).
- Generic `401`. Publish needs a non-empty title and body. Body limit 100 KB.
- Infra: `admin` Lambda with read-write table access and `ssm:GetParameter` plus KMS decrypt. Routes wired in the HTTP API.
- `make secret` generates a token, stores it as a new version of an SSM `SecureString`, deploys the admin Lambda with that version as env var `TOKEN_VERSION`, and prints the token once. Run it again to rotate. A later `make deploy` reads the current parameter version itself, never from the caller's shell, so it cannot drop or change `TOKEN_VERSION`.

## Decisions (read these files)

- `docs/wayfinder/blog/tickets/02-author-auth-for-admin-writes.md`
- `docs/wayfinder/blog/tickets/04-api-contract.md`
- `docs/wayfinder/blog/tickets/03-dynamodb-data-model-and-access-patterns.md`
- `docs/wayfinder/blog/tickets/09-logging-and-alarms.md`
- `docs/wayfinder/blog/tickets/08-test-strategy.md`

Vocabulary: `GLOSSARY.md`. Map: `docs/wayfinder/blog/map.md`. Definition of done: `make ci` is green and new logic has tests at the lowest fitting layer (see the test strategy ticket).

## Acceptance

- `make ci` is green. Handler tests cover auth failure, create conflict, publish rules, and the `404` and `409` paths.

## Verify after merge (by the user)

Run `make secret` (it deploys the admin Lambda), then create, publish, and delete a post with `curl` and the token.

Rotation check: with the current token `$OLD`, `curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $OLD" <api-url>/api/admin/posts` returns `200`. Run `make secret` and note the new token `$NEW`. The same `curl` with `$NEW` returns `200`. Repeat the `curl` with `$OLD` every minute for up to 15 minutes; it must return `401` within that window. A `200` from `$OLD` before then is expected while a warm environment that cached the old token is still running, because ticket 02 sets no bound on that time. If `$OLD` still returns `200` after 15 minutes, the check fails and the rotation is not proven.
