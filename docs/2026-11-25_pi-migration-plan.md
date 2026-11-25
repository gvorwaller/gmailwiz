# td-eccb9c — Move the gmailwiz trigger service from M2 to the Pi

> **Status: shelved, never carried out (2026-11-25).** Gaylon plans to retire gmailwiz because ChatGPT now does the same triage better. This plan was written 2026-11-07 and is kept for reference. The stale-`running` job bug in "Safety findings" #1 is still in the code while M2 serves.

## Context

Today the Drafts trigger works like this: Drafts → `gmailwiz.gaylon.photos` → Cloudflare tunnel `m2-remote` (38d343a3…) → M2 `127.0.0.1:8788` → a uvicorn process started by launchd → `oneshot.run_one_pass`. It has run 174 jobs since 2026-05-15. M2 is on commit `9e1f674`, which is behind `origin/main` by docs-only commits.

The goal is to run the same service on the Pi (`pi` → 192.168.22.11, user `gdawg`). The public hostname, Bearer token, Drafts action and Telegram bot all stay the same, so nothing changes on the phone.

**What's already on the Pi** (checked read-only this session):
- Hardware and OS: Pi 5, Debian 12 bookworm, aarch64, 8 GB RAM, 211 GB free on NVMe. Time zone is America/New_York and NTP is synced.
- Python: system `python3` is 3.11.2. Every `gmailwiz/*.py` and `tests/*.py` file parses under 3.11. M2 runs 3.13.13.
- Tools present: `sqlite3`, `git`, `jq`, `curl`.
- No passwordless sudo, and user linger is off.
- PM2 already runs ecowitt-rachio as `gdawg` with no sudo: `er-web`, `er-worker`, and `er-tunnel`. Reboot survival comes from the crontab line `@reboot … pm2 resurrect`, and `pm2-logrotate` is installed.
- **Cloudflare tunnel `yard` (a84c6638…) already runs on the Pi** under PM2 as `er-tunnel`. It uses a local config, `~/.cloudflared/config.yml`, whose only hostname is `yard.gaylon.photos`. The binary is `~/.local/bin/cloudflared` 2026.10.1, run with `--no-autoupdate`, and it is **not** covered by the weekly auto-upgrade job.
- **The Pi has had no backups since 2026-10-18**, when `backup-projects.sh` was dropped from its crontab.
- M4 has `~/.cloudflared/cert.pem`, so DNS routes can be changed from M4.

**Decisions made:**
- Backups: the Pi takes nightly snapshots and keeps 14 days. M4 pulls them into `data/backup/pi/`, and the existing Carbon Copy Cloner (CCC) job sends that to the NAS.
- M2: kept as a cold standby for 14 days, then decommissioned in a follow-up task.
- Process manager: PM2, the same as ecowitt-rachio on the Pi. It needs no sudo, so `deploy.sh` can restart the service.
- Python: the Pi's system 3.11. The gate is the full pytest suite passing on the Pi. If that fails, fall back to Python 3.13 provisioned with uv.
- App path: `~/apps/gmailwiz`, following the Pi's `~/apps/<name>` convention.

## Safety findings to fix as part of this move

1. **A stale `running` job blocks `/run` permanently (latent bug).** `/run` returns 409 whenever *any* job row is `queued` or `running` (`serve_state.find_in_flight`, `gmailwiz/serve.py:264`). The janitor that would clear such rows was never written (TODO in `gmailwiz/serve_state.py:19-23`). So a restart in the middle of a run leaves every later Drafts tap answered with "gmailwiz busy" until someone fixes the row with SQL. Restarts that can do this: a deploy restart, PM2 restarting the process, a Pi power blip, or this cutover. **Fix:** at app startup, mark leftover `queued`/`running` rows as `failed`, with error "interrupted by service restart", and add tests for it. Startup is the right place because there is only one process and the lock is held in that process.
2. **`deploy.sh` can kill a run in progress.** Before restarting, it should query `trigger_jobs.db` on the remote over ssh and refuse to restart while any job is in flight.
3. **`deploy.sh` checks health only through the public hostname.** It should check `127.0.0.1:8788` over ssh first, which proves the new process is up whatever DNS says, and then check the public URL. That also lets the Pi be deployed and checked before the DNS cutover.
4. **The Pi's cloudflared won't auto-upgrade.** The global notes record an outage on 2026-05-13 caused by an outdated client. After this move gmailwiz and yard both depend on this binary. File a follow-up task for a user-level weekly upgrader that needs no sudo: download the arm64 release, swap it into `~/.local/bin`, then `pm2 restart er-tunnel`.
5. **Two hosts serving at once.** Before cutover, the Pi service is checked only on loopback and no `/run` is posted to it. During cutover, M2 is stopped *before* the databases are copied. Afterwards, the M2 plist is renamed so that rebooting M2 can't bring the service back.

## Code and doc changes (one branch, pushed before the cutover)

- `gmailwiz/serve_state.py`: add `fail_interrupted(conn) -> int`, which turns any `queued`/`running` rows into `failed` and returns the count.
- `gmailwiz/serve.py`: call it once in `create_app` startup, using `open_jobs_db`, and log the count. Change the operator text "scp token to M2" to "scp token to the Pi" (line 343) and update the docstrings.
- `tests/test_serve.py`: test that a stale `running` row becomes `failed` at startup and that `/run` then returns 202.
- `scripts/pm2.config.cjs` (new): app `gmailwiz`, script `scripts/serve.sh`, interpreter `bash`, cwd `/home/gdawg/apps/gmailwiz`, `autorestart`, `restart_delay: 10000`, `max_restarts: 10`, `min_uptime: '30s'`, `time: true`. These follow `~/apps/ecowitt-rachio/current/ecosystem.config.*`. `serve.sh` already sources `.env` and `exec`s uvicorn, so it doesn't change.
- `scripts/deploy.sh`:
  - Defaults change to `REMOTE_HOST=pi` and `REMOTE_PATH=$HOME/apps/gmailwiz`.
  - The launchctl kickstart is replaced by `$HOME/.local/node/bin/pm2 restart gmailwiz --update-env`.
  - New step before the restart: the in-flight guard (finding 2).
  - Health check order: ssh loopback `/health` + `/ready` first, then the public ones (finding 3).
  - The ff-only pull, SHA cross-check, pip install when requirements change, and the `--help` smoke test stay as they are.
- `scripts/pi-backup-sqlite.sh` (new): on the Pi, `sqlite3 -bail .backup` both `state.db` and `trigger_jobs.db` into `data/backup/<UTC date>/`, run `PRAGMA integrity_check`, and prune anything older than 14 days. It is based on `scripts/backup-sqlite.sh`, without the CCC/root/chown code and the BSD `stat`. Cron runs it nightly at 02:40.
- M4 pull: a LaunchAgent `com.gaylon.gmailwiz-pi-backup-pull`, template under `scripts/`, runs at 03:10 and does `rsync -a pi:~/apps/gmailwiz/data/backup/ ~/gmailwiz/data/backup/pi/`. The CCC preflight already covers `data/backup/`.
- Remove `scripts/com.gmailwiz.trigger.plist.template`. Rollback uses the plist already installed on M2, not the template.
- Docs:
  - `git mv docs/deploy-m2.md docs/deploy-pi.md` and rewrite it for the Pi: PM2, `pm2 logs gmailwiz`, ingress in the local `config.yml` of the `yard` tunnel, re-auth via `scp data/token.json pi:~/apps/gmailwiz/data/`, backups, and the rollback section below.
  - Update `README.md`, `cs.md` (Runtime Context, which already says "laptop only" and is out of date), the `scripts/drafts_trigger_gmailwiz.js` comments, and the M2 mentions in `auth.py`, `oneshot.py`, `menu_text.py`, `cli.py` and `serve_state.py`.
  - `CLAUDE.md`: the "Schedule" line says M2. Ask before editing it, as the file itself requires.
- New devlog `docs/devlog/2026-11-xx.md` at the end, via `/nn`.

## Run order

**0. Ready the task.**
- `td update td-eccb9c` with a description (Context above) and acceptance criteria:
  - Drafts tap → Pi → Telegram works end to end.
  - M2 is stopped and can't restart.
  - The M2 databases are migrated with a passing integrity check.
  - Pi backups land on M4.
  - Tests pass on both M4 and the Pi.
- `td start td-eccb9c`.
- File follow-up tasks: Pi cloudflared auto-upgrade, and M2 decommission due 2026-11-21 (remove the M2 tunnel's gmailwiz ingress via the API, delete the plist, `~/gmailwiz` and `.env`).

**1. Code.** Make the changes above, run `pytest` on M4, review, commit, push. *(Ask before committing.)*

**2. Stage the Pi.** The service stays dark: loopback only, no DNS.
- `git clone https://github.com/gvorwaller/gmailwiz.git ~/apps/gmailwiz`, then `python3 -m venv .venv`, `.venv/bin/pip install -r requirements.txt`, and `.venv/bin/pytest`. **This is the gate:** if it fails on 3.11, switch to uv-provisioned 3.13.
- Copy the secrets M2 → Pi through M4 with `scp -3 Mprd:~/gmailwiz/{credentials.json,.env} pi:~/apps/gmailwiz/`. Then on the Pi: `chmod 600` the files, `chmod 700` the repo and `data/`, and `mkdir -p data/db`.
- Copy `token.json` the same way.
- `pm2 start scripts/pm2.config.cjs && pm2 save`.
- Check `ssh pi curl -fsS 127.0.0.1:8788/health` and `/ready`; expect `"ready": true`. Running `/ready` from two hosts is safe because both share one refresh token.

**3. Add the hostname to the Pi tunnel. DNS stays on M2.**
- Confirm the `yard` tunnel uses local config, not remote: run `cloudflared tunnel info yard` and check that the er-tunnel log has no "Updated to new configuration" line (the lesson from the 2026-05-16 devlog).
- Back up `config.yml`.
- Insert `gmailwiz.gaylon.photos → http://localhost:8788` before the 404 catch-all.
- Run `cloudflared tunnel ingress validate`, then `pm2 restart er-tunnel`.
- Check that `https://yard.gaylon.photos` still serves.

**4. Cutover.** About 5 minutes. Drafts taps return 502 during this window.
- a. Check `ssh Mprd sqlite3 … "select id,state from jobs where state in ('queued','running')"`. It must return nothing.
- b. `ssh Mprd launchctl bootout gui/$(id -u)/com.gmailwiz.trigger`, then rename the plist to `com.gmailwiz.trigger.plist.disabled`.
- c. On M2, `sqlite3 .backup` `state.db` and `trigger_jobs.db` into `/tmp` and run `integrity_check` on both. Then `pm2 stop gmailwiz` on the Pi and `scp -3` the snapshots plus the current `token.json` into `pi:~/apps/gmailwiz/data/`.
- d. Check that the row counts on the Pi match M2 (jobs, audit_log, sender cache). Then `pm2 start gmailwiz` and check loopback `/ready`.
- e. From M4: `cloudflared tunnel route dns --overwrite-dns yard gmailwiz.gaylon.photos`.
- f. Check public `/health` and `/ready`. M2 is down at this point, so a 200 can only come from the Pi.

**5. End-to-end.** *(Ask before doing this; it changes the live mailbox.)* Post a Drafts tap with `10`. Expect: job `done`, a Telegram message arrives, the row is in the Pi's `trigger_jobs.db`, and new `audit_log` rows appear on the Pi. M2's `err.log` showed a Telegram `ConnectError`, so check Telegram specifically.

**6. Backups.**
- Install the Pi cron line and the M4 LaunchAgent.
- Run each once by hand.
- Check that the snapshot under `~/gmailwiz/data/backup/pi/` passes `integrity_check`.

**7. Close out.**
- Run `scripts/deploy.sh` once against the Pi to prove the new deploy path works end to end, including the in-flight guard.
- Write the devlog.
- `td review td-eccb9c`.

## Rollback (works for 14 days)

- `cloudflared tunnel route dns --overwrite-dns m2-remote gmailwiz.gaylon.photos`.
- `pm2 stop gmailwiz && pm2 save` on the Pi.
- If any jobs ran on the Pi, `.backup` the Pi databases back to M2.
- Rename the M2 plist back and `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.gmailwiz.trigger.plist`.
- Check public `/ready`.

The M2 tunnel's gmailwiz ingress rule stays in place until the decommission task, so rollback needs no change in Cloudflare.

## Verification checklist

- `pytest` is green on M4 (3.13) and on the Pi (3.11). The new janitor test passes.
- On the Pi, loopback `/health` returns 200 and `/ready` returns 200 with all checks passing. Public `/health` and `/ready` also return 200 while M2 is stopped.
- `yard.gaylon.photos` still works after the er-tunnel restart.
- The Drafts `10` run completes and the Telegram message arrives. The job and audit rows are on the Pi.
- Restart test: `pm2 restart gmailwiz`; the service comes back and `/ready` returns 200. Reboot test: `sudo reboot` on the Pi (needs your password); afterwards `pm2 resurrect` should have brought back gmailwiz and the tunnel.
- `scripts/deploy.sh` exits 0 against the Pi.
- The M2 service is not running (`launchctl print` fails), and the M2 plist is renamed.
- The backup snapshot is on M4 and passes `integrity_check`.
