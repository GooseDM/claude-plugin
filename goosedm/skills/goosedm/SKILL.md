---
name: goosedm
description: Set up and manage GooseDM comment-to-DM automations for Instagram and Facebook Pages, read the numbers, answer the Inbox, check failed DMs and use test mode. Use when the user mentions GooseDM, Instagram or Facebook auto-DMs, comment-to-DM, keyword replies on posts, or wants code that calls the GooseDM API.
---

# GooseDM

GooseDM sends a DM to people who comment on a post, on Instagram and on Facebook Pages. A person comments a keyword,
gets a first DM with a button, taps it, and gets the link. Automations can also start in DMs. This plugin connects
GooseDM's MCP server (`https://goosedm.com/mcp`). The first time a tool is used, Claude Code opens "Sign in with
GooseDM" in the browser. Run `/mcp` if it needs signing in again.

## Doing things for the user

Use the `goosedm` MCP tools. Always start with `list_accounts` to get an `account_id`. Each account's `platform` is
`instagram` or `facebook`.

- **New automation:** `list_recent_posts` to find the post the user means, then `create_automation`. Required fields:
  `opening_text`, `opening_button` (20 characters max), `link_text`, `link_button` (20 max) and `link_url`.
  Left without a `name`, it's named from its words and post. `keywords` is comma separated, whole words, any case;
  empty means every comment. Send `media_id` for one post, `post_target: "next"` for the next post published, or neither for every post.
  Write `{username}` in `opening_text` to include their username. It replies straight away: send `enabled: false`
  to make it switched off, or turn test mode on first.
- **What starts it (`trigger`):** `comment` (the default), `live`, `dm_keyword`, `story_reply`, `share`, `starter`
  (a starter question, set with `set_starter_questions`) or `welcome` (someone's first message). A Facebook Page can
  use `comment`, `dm_keyword`, `starter` and `welcome`.
- **Changing one:** `update_automation` with only the fields to change. Everything else stays as it is.
- **People who already commented:** `preview_rewind` counts them and sends nothing; `rewind_automation` messages them.
- **Is it working?** `list_activity` shows what happened to each matching comment. Failed and skipped ones carry the
  reason in plain words. `retry_dm` queues a failed first DM again while `can_retry` is true. `get_queue` shows
  what's waiting to send.
- **Numbers:** `get_analytics` (totals, the funnel, best times, posts and automations ranked, and Instagram's own
  reach and followers), `get_post_stats` (per post) and `get_daily_stats` (last 90 days). All on every plan.
  A Facebook Page has no Instagram numbers; its comments, DMs, taps and clicks are all counted.
- **Inbox:** `list_conversations` (filter by `unread`, `hot_lead`, `got_link` or `archived`), `get_conversation`
  (reading it marks it read), `tag_conversation` and `reply_to_conversation`, which only works within 24 hours of the
  person's last message (`can_reply`). `list_emails` lists emails people gave when an automation asked.
- **Try before going live:** `set_test_mode` with `test_mode: true` records who would be messaged and sends nothing.
  `list_test_runs` shows them. Turning it off sends what was held.
- **Plan and limits:** `get_usage`.

Ask before anything that messages people or can't be undone: `rewind_automation`, `reply_to_conversation`, turning
test mode off, `delete_automation`, `delete_email` and `disconnect_account`. Disconnecting deletes the account's
automations and records for good.

## Rules GooseDM keeps (don't try to work around them)

- One reply per person per post; their later comments on it are skipped. Anything that starts in DMs reaches each
  person at most once a day.
- The hourly limit is never passed; extra DMs wait in a queue, so "queued" isn't an error.
- Instagram and Facebook only allow a private reply within 7 days of a comment, so GooseDM only retries within 6
  (23 hours when it started from a DM).
- The Free plan sends 300 first DMs a month and adds "Sent with GooseDM". Reminders (`followup_text`) and per-post stats are on every plan.

## Writing code against the API

- REST base: `https://goosedm.com/api/v1`, header `Authorization: Bearer gdm_...` (keys from https://goosedm.com/app/keys).
- Full reference: https://goosedm.com/docs/api.md (Markdown, best for reading) and https://goosedm.com/openapi.json.
- SDKs: `npm install goosedm` and `pip install goosedm`. `new GooseDM().listAccounts()` in
  JavaScript, `GooseDM().list_accounts()` in Python. Method names are the MCP tool names, camelCase in JavaScript.
- Errors come back as `{ "error": { "code", "message" } }`. 429 `slow_down` means over 120 requests a minute: wait and retry.
