# Changelog — `@upapi/sdk`

The SDK is generated from the operation catalog, so a change to an operation's input or output
schema is a change to this package's types. While the version is `0.x`, a breaking change bumps
the MINOR number (`0.2.x` → `0.3.0`); additions and fixes bump the patch number. Releases older
than 0.3.0 are recorded in `docs/history/` of the upAPI monorepo (0.2.0: 2026-09-05).

## 0.3.0 — 2026-12-15

### ⚠️ Breaking: `instagram-get-user-profile`

The operation now reads only Instagram's public profile page (`www.instagram.com/<username>/`),
with no session. Its old route, `web_profile_info`, stopped answering callers without a session
on 2026-12-09.

- **Nullable output fields.** `followers`, `following` and `postCount` are `number | null` (were
  `number`). `isBusinessAccount` and `isPrivate` are `boolean | null` (were `boolean`). `null`
  means the page did not disclose the value; it is never a made-up `0` or `false`.
- **Always `null` now:** `isBusinessAccount` and `categoryName`. The page does not carry them.
- **Approximate `postCount`** for large accounts: the page states it only as an abbreviated
  figure ("32K" → `32000`).
- **`profilePicUrl`** is the 150 px picture (was the HD one when available). **`externalUrl`** is
  the first bio link.
- **`sessionCookies` is accepted and ignored.** The session leg is gone: no request carries a
  caller's cookies, and a refused page is the operation's answer.
- **No `NOT_FOUND`.** Instagram serves the same error page for a handle that does not exist and
  for a read it declines, so that answer is `UPSTREAM_ERROR`. A login wall is
  `UPSTREAM_BLOCKED`, a 429 is `RATE_LIMITED`. None of these refusals is billed.

### ⚠️ Breaking: `instagram-get-user-posts`

- **Nullable output fields.** Each post's `likeCount` and `commentCount` are `number | null`
  (were `number`).
- **New optional input `username`.** With it, and no `maxId`, the first page comes from the same
  public profile page: at most 12 posts, newest first, `likeCount`/`commentCount` `null`,
  `takenAt` from the media id, `moreAvailable` `false` and `nextMaxId` `null` (there is no next
  page without a session). A refused page is the answer; the feed API is not tried after it. A
  private account is `FORBIDDEN`.
- **`username` must name the `userId` account**, else `INVALID_INPUT`.
- **Without `username`, or with `maxId`, and no `sessionCookies`:** when Instagram answers 404 or
  its generic 403 (every such read measured on 2026-12-15), the call answers `FORBIDDEN` (403,
  not billed) and says to pass `username`. A 401 stays `RATE_LIMITED`.
- **With `sessionCookies`** the feed API is still called, but Instagram has refused that route
  since 2026-12-09, so it answers `UPSTREAM_ERROR`.

### ⚠️ Breaking: `instagram-get-user-by-id`

- **Instagram's generic refusal answers `FORBIDDEN` (403, not billed)**, not `UPSTREAM_BLOCKED`.
  Measured on 2026-12-15, Instagram gives that refusal to every logged-out lookup by numeric id,
  for a real id and a made-up one alike, so a retry cannot help: look the account up by username
  with `instagram-get-user-profile`. Other refusals (a 404, a 429, a login wall) keep their codes.

### ⚠️ Breaking: Reddit reads without a session

- `reddit-get-trending`, `reddit-search-posts`, `reddit-scrape-post` and `reddit-subreddit-info`
  called without `sessionCookies` that meet Reddit's logged-out wall answer `AUTH_REQUIRED` (401,
  not billed) and say what to pass, instead of a billed 503 with `Retry-After`. Other refusals keep
  their codes.

### ⚠️ Breaking: upstream failures answer 503

- An upstream failure answers **503** (with `Retry-After`), never 502 or 504, so the JSON error
  body and the request id always reach the caller. Code that checks `err.status` for 502/504
  should check 503; the error `code` is unchanged, and the `X-Upapi-Upstream-Status` header
  carries the original 502 or 504.
