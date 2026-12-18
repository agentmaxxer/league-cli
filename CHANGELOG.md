# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0+kc.4] - 2026-12-18 (fork)

- A visible (non-headless) Chrome window now keeps Chrome's own user-agent.
  The pinned user-agent went stale when Chrome updated itself, and Cloudflare
  answered every call with 403 because it no longer matched the browser's
  client hints. Headless runs still swap in a normal user-agent, and
  `LOCG_USER_AGENT` still overrides both.
- `add` treats League's own `{"type": "error"}` reply as a failure: exit code 1,
  and `batch` marks the line `"ok": false`. Before, a refused add (for example
  "Something went wrong" from a dead session) was reported as `"ok": true`.
- `add` logs in again once from the saved credentials and retries when the
  list move is refused, since a session cookie that is present but dead
  server-side passes the local login check.

## [0.2.0+kc.3] - 2026-11-02 (fork)

- `check` and `comic` on a variant id now report that variant's own `id` and
  `name` (the matched find row's full title), not the standard cover's id and
  name from the /comic page. If the id is missing from the find rows, the find
  is retried with the variant words from the page `<title>`; if still missing,
  `lists_source` is `comic-page` with a `warning` instead of a silent swap.

## [0.2.0+kc.2] - 2026-10-29 (fork)

- `comic <id>` and `check <ids>` resolve `lists` from the series `find` rows,
  so variant ids report correct collection/read/pull/wish flags. New
  `lists_source` field (`find-row` or `comic-page`) and `requested_id`, since
  `id` is the page's canonical id and differs from the variant id asked for.

## [0.2.0+kc.1] - 2026-10-23 (fork)

See "Fork changes (kc-fixes)" in README.md: Cloudflare in-page fetch and
challenge detection, numeric-title search, full variant lists in `find`,
`--printing`, `batch` mode, TBD dates, Windows support, credentials.env.

## [0.1.0] - 2026-05-19

### Added

- `search` — search for comic series by title
- `series` — list all issues in a series
- `find` — find a specific issue within a series by number and optional variant
- `comic` — get full details for a specific comic (creators, price, description)
- `releases` — view new releases for the current or a specific week
- `lookup` — batch-resolve series:issue specs to LOCG IDs with on-disk caching
- `cache` — inspect or clear the lookup ID cache
- `collection`, `pull-list`, `wish-list`, `read-list` — view your lists (requires login)
- `add`, `remove` — add or remove comics from any list
- `update` — update grade, price, or condition on a collection item
- `check` — check which lists a comic belongs to
- `login` — interactive and non-interactive login; auto-login from `~/.config/locg/.env`
- Playwright-based HTTP client using real Chrome to bypass Cloudflare TLS fingerprinting
- JSON output on stdout; errors as JSON on stderr
- `--pretty`, `--fields`, `--debug`, `--version` global flags
