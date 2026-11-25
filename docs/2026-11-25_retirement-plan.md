# Retiring gmailwiz

**Status:** plan, not started (2026-11-25). **Why:** ChatGPT now does the same inbox triage better. This plan replaces the Pi migration (`docs/2026-11-25_pi-migration-plan.md`, shelved). td-eccb9c closes as won't-fix.

## What is still live (checked 2026-11-25)

| Piece | Where | Notes |
| --- | --- | --- |
| Trigger service | M2, launchd `com.gmailwiz.trigger`, running | 175 jobs `done`, 1 `auth_required`. **Last job 2026-11-14**, so it is still in use. M2 is on commit `9e1f674`. |
| Live data | M2 `~/gmailwiz/data/db/` | `state.db` (~3.2 MB: audit log, sender cache) and `trigger_jobs.db`. This is the only full copy of the audit log. |
| Public route | Cloudflare tunnel `m2-remote` (38d343a3…), remote-managed ingress, plus a DNS record for `gmailwiz.gaylon.photos` | The same ingress config also carries `m2.gaylon.photos` (VNC) and `btc.gaylon.photos`. |
| Google grant | OAuth client `493702477602-u…` in project `gaylonphotos` | Giftlist uses a **different** client (`493702477602-o…`) in the same project, and it **still uses Google** (`src/lib/server/google-auth.ts`, `contacts-import.ts`). |
| Tokens | M2 and M4 `data/token.json` | The two files differ (access token and expiry), so it's not yet known whether their refresh tokens match. |
| Secrets | M2 `.env` | `GMAILWIZ_TRIGGER_TOKEN`, `ANTHROPIC_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`. |
| Anthropic key | `.env` on M2 and `~/.zshrc` on M4 | **The same key as the shell export.** Other projects use it, so do **not** revoke it. |
| Telegram bot | M2 `.env` | Not the same bot as giftlist's. No other user of it was found. |
| Drafts | iOS/macOS action, plus Credential `gmailwiz-trigger` | Synced through iCloud. |
| M4 shell | `~/.zshrc:359-360`, `alias gmailwiz=…` | The comment at line 356 also labels the shared API key as "gmailwiz". |
| M4 backups | CCC preflight `scripts/backup-sqlite.sh` | Snapshots M4's `state.db` every night. M4's DB is a stale copy from May. |
| Gmail | Labels `gmailwiz/<category>` on messages | Archived mail stays findable through these labels. |
| GitHub | `gvorwaller/gmailwiz`, public, not archived | |
| td | td-eccb9c open, no other open tasks | |

## Decisions for Gaylon

1. **Gmail labels:** keep or delete? *Recommend keep.* Deleting a label doesn't delete mail, but it removes the only grouping of everything gmailwiz archived. Keeping them costs nothing, and you can delete them later in Gmail.
2. **Telegram bot:** delete it with BotFather `/deletebot`, or leave it unused? *Recommend delete.* Nothing else uses it, and its token sits in old `.env` backups.
3. **GitHub repo:** archive it as read-only, keep it public? *Recommend archive, keep public.* It's the portfolio copy, and unarchiving is one click.
4. **M4 working copy:** keep `~/gmailwiz`? *Recommend keep* as the archive home for the final database snapshot. Delete the secrets only.

## Phase A: stop and disconnect

Each step here can be undone. Do them in this order.

1. **Confirm no job is running.** On M2: `sqlite3 data/db/trigger_jobs.db "select id from jobs where state in ('queued','running')"` must return nothing.
2. **Stop the service so it can't come back.**
   - `launchctl bootout gui/$(id -u)/com.gmailwiz.trigger`
   - Rename the plist to `com.gmailwiz.trigger.plist.disabled`.
   - Check: `launchctl print` fails and nothing is listening on 8788 (`lsof -iTCP:8788 -sTCP:LISTEN` is empty).
   - *Undo:* rename the plist back and run `launchctl bootstrap`.
3. **Take the final database snapshot.**
   - On M2, run `sqlite3 -bail … ".backup …"` for `state.db` and `trigger_jobs.db` into `/tmp`, and `PRAGMA integrity_check` must return `ok`.
   - Copy both to M4 `~/gmailwiz/data/archive/2026-11-xx-m2/`. Check that row counts match M2: `jobs`, `audit_log`, and the sender cache.
   - CCC already backs up `~/gmailwiz`, so tonight's run takes these to the NAS. Confirm that `data/` is in the CCC source.
4. **Remove the public route.** Cloudflare API, using an API token with *Cloudflare Tunnel: Edit* and *DNS: Edit*. Ask Gaylon where the token rolled on 2026-05-16 is kept, or make a new token scoped to just those.
   - `GET …/cfd_tunnel/38d343a3…/configurations` and save the JSON to the scratchpad as a rollback copy.
   - Remove **only** the `gmailwiz.gaylon.photos` rule, then `PUT` the config back. Diff it first: the only change must be that one rule.
   - Delete the `gmailwiz` DNS record in the `gaylon.photos` zone.
   - Check:
     - `gmailwiz.gaylon.photos` no longer resolves or no longer reaches M2.
     - **`btc.gaylon.photos` still loads.**
     - **`m2ssr` VNC still connects.**
     - The cloudflared log on M2 shows the new config version.
   - *Undo:* `PUT` the saved JSON back and run `cloudflared tunnel route dns m2-remote gmailwiz.gaylon.photos`.
5. **Drafts (Gaylon, on the phone).** Delete the gmailwiz action and the `gmailwiz-trigger` Credential.

## Phase B: revoke and delete

About a week after Phase A, once nothing has been missed.

6. **Revoke the Google grant for gmailwiz only.** Do *not* use "Remove access" in the Google account: it removes the whole `gaylonphotos` project, and that would cut off giftlist.
   - `curl -d token=<M2 refresh_token> https://oauth2.googleapis.com/revoke` and expect HTTP 200.
   - Then try refreshing M4's token. If it still works, the refresh tokens were different; revoke M4's too.
   - Check that a refresh now fails with `invalid_grant`.
   - **Then check that giftlist's Google connection still works.** Use its sign-in or contacts import, the path in `google-auth.ts`.
   - Caveat: Google's revoke endpoint should only cancel the grant for *this* client. That is the documented rule in the 2026-11-07 devlog, but it has never been tested here, which is why the giftlist check is required. If giftlist breaks, re-authenticate it through its own flow.
   - *Undo:* re-auth on M4 (menu 5).
7. **Optional: delete the OAuth client `493702477602-u…`** in Google Cloud Console → `gaylonphotos` → Credentials. Leave giftlist's `-o…` client alone. Google lets you restore a deleted client for a while (check the console's wording). This step makes the leaked-credential risk zero.
8. **Delete the secrets and the M2 copy.**
   - On M2: delete `~/gmailwiz` entirely (`.env`, token, credentials, venv), `~/logs/gmailwiz-trigger/`, and the `.disabled` plist.
   - On M4: delete `credentials.json` and `data/token.json`.
   - The Anthropic key stays (it's shared).
   - If decided: delete the Telegram bot.
9. **M4 tidy-up.**
   - Remove the `alias gmailwiz` lines from `~/.zshrc`.
   - Relabel the comment on line 356 so it no longer says "gmailwiz", because other projects use that key.
   - Leave the CCC preflight alone while `~/gmailwiz` exists. If the repo is ever deleted, take the preflight out of the CCC task first, or CCC will report errors.

## Phase C: close the books

10. **Repo.**
    - README: add a "Retired 2026-11-xx" banner at the top saying why and where the archive is.
    - `cs.md` / `CLAUDE.md`: a one-line retirement note. Ask before editing `CLAUDE.md`.
    - Devlog entry via `/nn`.
    - Commit and push, then `gh repo archive gvorwaller/gmailwiz` if decided.
11. **td:** `td close td-eccb9c` with reason "won't do; app retired".
12. **Memory:** update `shared_google_oauth_project.md`. The giftlist-side warning still matters, so add only that gmailwiz's client is retired.

## Done when

- Nothing on M2 listens on 8788, and the service can't restart.
- `gmailwiz.gaylon.photos` is gone, while `btc` and `m2` VNC still work.
- The final DB snapshot passes `integrity_check`, is on M4, and is in the next CCC run.
- The gmailwiz refresh token(s) fail with `invalid_grant`, and giftlist's Google features still work.
- No gmailwiz secrets remain on M2 or M4.
- The repo has a retired banner, td-eccb9c is closed, and the devlog is written.
