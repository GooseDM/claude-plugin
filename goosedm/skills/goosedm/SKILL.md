---
name: goosedm
description: Set up and manage GooseDM Instagram comment-to-DM automations, read per-post stats, check failed DMs and use test mode. Use when the user mentions GooseDM, Instagram auto-DMs, comment-to-DM, keyword replies on Instagram posts, or wants code that calls the GooseDM API.
---

# GooseDM

GooseDM sends an Instagram DM to people who comment on a post. A person comments a keyword, gets a first DM with a
button, taps it, and gets the link. This plugin connects GooseDM's MCP server (`https://goosedm.com/mcp`). The first
time a tool is used, Claude Code opens "Sign in with GooseDM" in the browser. Run `/mcp` if it needs signing in again.

## Doing things for the user

Use the `goosedm` MCP tools. Always start with `list_accounts` to get an `account_id`.

- **New automation:** `list_recent_posts` to find the post the user means, then `create_automation`. Required fields:
  `name`, `opening_text`, `opening_button` (20 characters max), `link_text`, `link_button` (20 max), `link_url`
  (must start `https://`). `keywords` is comma separated, whole words, any case; empty means every comment.
  `media_id` null means every post. Write `{username}` in `opening_text` to include their username.
- **Is it working?** `list_activity` shows what happened to each matching comment. Failed and skipped ones carry the
  reason in plain words. `retry_dm` queues a failed first DM again while `can_retry` is true.
- **Numbers:** `get_post_stats` (per post, every plan) and `get_daily_stats` (last 90 days, every plan).
- **Try before going live:** `set_test_mode` with `test_mode: true` records who would be messaged and sends nothing.
  `list_test_runs` shows them. Turning it off sends what was held.
- **Plan and limits:** `get_usage`.

Ask before `delete_automation` or `disconnect_account`. Disconnecting deletes the account's automations and records
and can't be undone.

## Rules GooseDM keeps (don't try to work around them)

- One reply per person per post; their later comments on it are skipped.
- Instagram's hourly limit is never passed; extra DMs wait in a queue, so "queued" isn't an error.
- Instagram only allows a private reply within 7 days of a comment, so GooseDM only retries within 6.
- The Free plan sends 300 first DMs a month and adds "Sent with GooseDM". Reminders (`followup_text`) and per-post stats are on every plan.

## Writing code against the API

- REST base: `https://goosedm.com/api/v1`, header `Authorization: Bearer gdm_...` (keys from https://goosedm.com/app/keys).
- Full reference: https://goosedm.com/docs/api.md (Markdown, best for reading) and https://goosedm.com/openapi.json.
- SDKs: `npm install goosedm` and `pip install goosedm`. `new GooseDM().listAccounts()` in
  JavaScript, `GooseDM().list_accounts()` in Python. Method names are the MCP tool names, camelCase in JavaScript.
- Errors come back as `{ "error": { "code", "message" } }`. 429 `slow_down` means over 120 requests a minute: wait and retry.
