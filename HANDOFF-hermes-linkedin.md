# Handoff: Hermes LinkedIn agent and cleanup

Use this to pick up work on the Hermes host `root@HermesAgent` (Debian, Hermes Agent 0.21.4 as of the last doctor output). Read it fully before running anything. Items marked **unverified** were not checked on the host.

## Rules
- **Do not publish to LinkedIn** unless the owner explicitly asks in that message. Never run `linkedin-agent.py auto` or `post` as a test.
- **Do not print secrets.** Never display `~/.hermes/.env` or `~/.hermes/linkedin/config.json` values. Redact `api_key` and token fields when sharing config.
- **Do not edit `~/.hermes/cron/jobs.json` by hand.** Use `hermes cron edit`.
- **Do not run `npm audit fix` locally.** The vulnerabilities are upstream; wait for a lockfile fix.

## Current state

### LinkedIn agent
- Script: `~/.hermes/scripts/linkedin-agent.py`. A backup of the original is at `linkedin-agent.py.bak`. The owner opened the file in nano after the last test; **unknown whether it was changed**. Check with `python3 -m py_compile ~/.hermes/scripts/linkedin-agent.py`.
- Auth: API mode. `status` reports token valid, about 48 days left. Config lives in `~/.hermes/linkedin/config.json` (contains the token; do not print).
- The OAuth scopes are `openid profile w_member_social`. Earlier scope lists caused `unauthorized_scope_error`.
- **Live post to remove or keep:** URN `urn:li:share:7541548818568437760`, published by the `auto` command on 2026-12-23. The text was unreviewed and contained an unsupported forecast ("18-24 months"). **Owner has not decided whether to delete it.** Deletion needs the owner's go-ahead.

### Scheduled job
- Name: LinkedIn Daily Tech Post. ID: `0cb97423c14e`. Schedule `0 9 * * *`.
- **Status: paused.** Keep it paused until the new prompt is tested.
- Attached skills: `linkedin-tech-poster`, `abyssale-automation`. **Unknown what these contain.** The old skill may include the `auto` fallback, which would override a prompt edit. Inspect them before removing anything.
- The new prompt was written but **not yet applied** (or applied, unverified). The text is in `~/.hermes/linkedin-prompt.txt` if it was saved. Apply with:
  ```bash
  hermes cron edit 0cb97423c14e --prompt "$(cat ~/.hermes/linkedin-prompt.txt)"
  ```
- The new prompt: check status, search for news from the last 48 hours, post only if a story is sourced and dated, save to `/tmp/linkedin-daily-post.txt`, stop if the file is under 100 characters, and post with `echo "y" | ... post "$(cat ...)"`. It never uses `auto`.

### Known gaps
- The earlier attempt failed with "Post text is empty" because `/tmp/linkedin-daily-post.txt` did not exist. The generator in the script is unclear; **locate the function that writes post text** before trusting the script: `grep -n 'def \|template\|topic' ~/.hermes/scripts/linkedin-agent.py`.
- `/tmp` is cleared on reboot. Consider a durable path such as `~/.hermes/linkedin/drafts/`.

## Doctor issues still open (owner runs these)
1. `state.db` is large. Check `hermes sessions --help` before running any optimize command, and stop the gateway first.
2. `GOOGLE_API_KEY` in `.env` is invalid. Replace it or remove it and the `gemini` entry in `fallback_providers`.
3. `GITHUB_TOKEN` in the environment is expired. Remove it so the `gh` login is used.
4. Missing API keys. Run `hermes setup` interactively.
5. and 6. npm vulnerabilities in the `web` and `ui-tui` workspaces. Wait for upstream fixes.

## Commands to verify on the host
```bash
hermes cron list                     # job 0cb97423c14e should show [paused]
hermes cron edit --help              # confirmed options: --prompt, --remove-skill, --add-skill, --pause not available here
hermes cron --help                   # confirmed: pause, resume, run, runs, incidents, doctor
python3 ~/.hermes/scripts/linkedin-agent.py status
python3 ~/.hermes/scripts/linkedin-agent.py help
```

## Test plan (not yet run)
1. Confirm the job is paused.
2. Run the new prompt manually with step 6 removed, so nothing posts. Read the draft.
3. Only if the draft is sourced and correct, decide whether to allow a real post. The owner decides.
4. Resume the job only after a clean test and an explicit owner decision.

## Decisions waiting on the owner
- Delete the live post `urn:li:share:7541548818568437760`, or keep it?
- Remove the skills `linkedin-tech-poster` and `abyssale-automation`, or keep them?
- Resume the job after the test, or keep it paused?

## Side task: ComfyUI video (separate, not started)
Hermes has a ComfyUI skill (`hermes skills install official/creative/comfyui`, optional). It asks whether to use Comfy Cloud or a local install. Workflows must be exported in API format. Paid runs need the owner's confirmation. Check the Hermes version first; the Comfy Recipe plugin needs 0.23.1 or later.
