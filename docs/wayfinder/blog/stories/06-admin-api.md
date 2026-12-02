# Blog: admin API Lambda and token auth

Needs merged first: "Blog: public API Lambda"

## Goal

Add the write endpoints behind the admin token.

## In scope

- `api/admin`: all admin routes from the API contract. Bearer token check, constant-time compare. The token is read from SSM on every admin request and never cached (see ticket 02).
- Generic `401`. Publish needs a non-empty title and body. Body limit 100 KB.
- Infra: `admin` Lambda with read-write table access and `ssm:GetParameter` plus KMS decrypt. Routes wired in the HTTP API.
- `make secret` generates a token, stores it as a new version of an SSM `SecureString`, and prints the token once. It deploys nothing. Run it again to rotate; the admin Lambda uses the new value on its next request.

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

Run `make deploy` (it deploys the admin Lambda), run `make secret`, then create, publish, and delete a post with `curl` and the token.

Rotation check: with the current token `$OLD`, `curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $OLD" <api-url>/api/admin/posts` returns `200`. Run `make secret` and note the new token `$NEW`. The same `curl` with `$NEW` returns `200`. The `curl` with `$OLD` must return `401` on the first call after `make secret` returns. If it returns `200`, the rotation is not proven.
