# ops

The Ops box (hostname `Ops`, 188.245.16.25, Hetzner DE), where the Claude Code ops sessions run as `claude`. This file starts with the image-generation setup (2026-10-28); earlier changes on this host aren't written up here.

## Image generation (`imagegen`), 2026-10-28

Codex CLI runs as a dedicated service user and generates images with its built-in `$imagegen` tool. `claude` can only reach it through one wrapper. The files are in ops under `imagegen/` (first commit `f79e762`, v5 `015b6dc`, v6 `2489f6e`, v7 `b0c3d4a`), and the session skill is `.claude/skills/imagegen/SKILL.md`. alex installed it.

### Current auth: a ChatGPT login, not Codex LB
- It **runs on a direct ChatGPT login** in the service user (`/var/lib/imagegen/.codex/auth.json`). The run log of a check on 2026-10-28 shows `provider: openai`, model `gpt-5.6-sol`.
- The reason is that Jenny's codex-lb (1.22–1.24) hard-codes `gpt-5.5` as the host model for its images route, and the pooled accounts' plans no longer include 5.5. That route returns 503 `no_plan_support_for_model`.
- **`/var/lib/imagegen/.codex/config.toml.lb` is the Codex LB config to restore.** There are two ways to fix the LB side on Jenny:
  - set `_IMAGES_HOST_MODEL = "gpt-5.6-luna"` in `app/modules/proxy/api.py` and restart, or
  - upgrade codex-lb to `1.25.0b9`+.
- To go back to the LB once it's fixed:
  1. run `sudo -u imagegen env HOME=/var/lib/imagegen CODEX_HOME=/var/lib/imagegen/.codex codex logout`;
  2. move `config.toml.lb` back to `config.toml`;
  3. make sure `codex-lb.env` holds the `OPS-IMAGEGEN` key (that key's allowed models need `gpt-image-2`, and it must have no enforced model);
  4. run `imagegen probe`, then `imagegen check`.
- A login can lapse, as matrix's did, and the LB route can't, which is why the repo keeps the LB config as its default.

### Known issue: parallel runs cross outputs (2026-10-28)
Running several `imagegen generate` at once returned **some images under another run's `--out` name**: 01-03 (all started 15:09:04, one shared run log `20261028-150904.log`) and 13/14 (run logs 151218 and 151219, a second apart). The logged prompts were right and each file was a distinct render, only the labels crossed. Run renders one at a time until the wrapper names run logs and picks the output per run, not per second.

**`--ref` has never produced an image (seen 2026-11-26 and 2026-12-11; `log.jsonl` has two runs with a reference, both without a file).** The run log ends with `Reading prompt from stdin... No prompt provided via stdin.` after one second: the wrapper calls `codex exec … -i <picture> '<prompt>'` (codex-cli 0.172.0), and codex appears to take the prompt as a second picture. Not fixed (the wrapper is Alex's to change). Until then describe the style in the prompt and render without `--ref`.

### What's installed
- **Service user** `imagegen`: uid 999, gid 983, system user, shell `/usr/sbin/nologin`, home `/var/lib/imagegen` (imagegen:imagegen 750).
- **Codex CLI** `rust-v0.165.0`, both root:root 755:
  - `/usr/local/bin/codex` (`codex-cli 0.165.0`)
  - `/usr/local/bin/codex-code-mode-host`. Codex runs every tool call through it; without it, tools fail with "workspace tool host is unavailable".
- **bubblewrap** 0.11.1 at `/usr/bin/bwrap`. Codex uses it as the shell sandbox.
- **Config and key** under `/var/lib/imagegen`, readable only by imagegen:
  - `.codex/config.toml`: the active config (ChatGPT login, no `model_provider`)
  - `.codex/config.toml.lb`: the LB config to restore
  - `.codex/auth.json`: the ChatGPT login
  - `codex-lb.env` (600): `CODEX_LB_API_KEY`, only used when the config has `env_key`
- **Work dirs**, imagegen:claude, setgid:
  - `/srv/imagegen` with `in/`, `out/` and `generated_images/` (2775)
  - `.runs/` (2770), one full Codex transcript per run
  - `log.jsonl`, one line per run
  - `.last.txt`
- **Sudoers** `/etc/sudoers.d/kenmore-imagegen`: `claude ALL=(imagegen) NOPASSWD: /usr/local/lib/kenmore-ops/imagegen`. Confirmed with `sudo -n -l`.
- **Command**:
  - `/usr/local/bin/imagegen` (shim: `sudo -n -u imagegen …`)
  - `/usr/local/lib/kenmore-ops/imagegen` (the Python wrapper, v7, root:root 755)
  - usage: `imagegen check` / `imagegen probe` / `imagegen generate "<prompt>" --out x.png [--size] [--quality low|medium|high] [--ref] [--transparent] [--force]`
  - `probe` is only for LB mode: it calls the LB's images route directly.

### State on 2026-10-28 (checked 12:49 UTC)
- `imagegen check` **from a Claude session: OK** (rc 0, reply `OK`, 3s).
- Smoke render at 12:45: `/srv/imagegen/out/smoke.png`, low quality, 40s.
- Two earlier smoke renders failed:
  - 11:30, "image tool unavailable": the provider/auth eligibility problem;
  - 12:37, "workspace tool host is unavailable": the missing code-mode host.
- Until 14:05 the installed wrapper was v1 (from `f79e762`), and the code-mode host and dir modes had been set by hand.

### v7 installed, 2026-10-28 14:05 UTC
- alex ran v7's `install.sh`. Backup: `/var/backups/kenmore-ops/imagegen-20261028-140509`.
- The installed `/usr/local/lib/kenmore-ops/imagegen` matches `b0c3d4a` (13849 bytes).
- The existing `config.toml` was kept, so it's still on the ChatGPT login.
- `/srv/imagegen/generated_images` (2775) was created, and `log.jsonl` is now 664.
- The agent runs with no tools except the image tool, and `--ref` is accepted only from `/srv/imagegen/in/`.
- **Smoke render at 14:06:** `/srv/imagegen/out/smoke-v7.png` (low quality, 28s). The agent replied with the tool's path under `/var/lib/imagegen/.codex/generated_images/<session>/`, and the wrapper moved the file into `out/`.
- **`imagegen check` from a Claude session at 14:09: OK.** It reports the ChatGPT login (`auth.json` present), the code-mode host and bwrap, and the round-trip took 3s.
- Moved images keep group `imagegen` (`smoke-v7.png` is imagegen:imagegen 664), because a renamed file doesn't pick up the setgid group of `out/`. `claude` can read, rename and delete them but can't overwrite them in place. To fix it, have the wrapper copy and then delete instead of moving, so the new file inherits group `claude`.

### Undo
```
sudo rm -f /etc/sudoers.d/kenmore-imagegen /usr/local/bin/imagegen /usr/local/lib/kenmore-ops/imagegen /usr/local/bin/codex /usr/local/bin/codex-code-mode-host
sudo userdel -r imagegen          # removes /var/lib/imagegen: the ChatGPT login, the LB key, both configs
sudo rm -r /srv/imagegen          # outputs + logs; copy out anything you want first
```
After that, revoke `OPS-IMAGEGEN` in the LB dashboard and sign the Ops device out of the ChatGPT account. bubblewrap can stay (`apt remove bubblewrap` if not).

### Open
- Fix codex-lb's images host model on Jenny, then switch back to the LB.
- ~~A session's prompt could get the agent to copy `auth.json` or `codex-lb.env` into `out/`.~~ **Closed in v6** (`2489f6e`); in effect since the v7 install. The agent runs with `--disable shell_tool`, `-s read-only` and `web_search="disabled"`, and the wrapper moves the image itself.
- ~~Default-on agent tools beyond the shell.~~ **Closed in v7** (`b0c3d4a`). The wrapper also disables `unified_exec`, `view_image`, `multi_agent`, `apps`, `plugins` and `hooks`. alex verified on codex 0.165.0 that `shell_tool` alone already removes `exec_command`. The remaining nested tools are the image tool, `apply_patch` (model-authored text only), goals and MCP resource listing with no servers configured.
- ~~`--ref` accepts any path the imagegen user can read.~~ **Closed in v7** (`b0c3d4a`). Its realpath must be under `/srv/imagegen/in/`.
- Smaller, untested: `in/` is writable by `claude`, and the wrapper checks the ref's realpath but passes the unresolved path to `codex -i`. A session could swap a checked file for a symlink to `auth.json` between the check and Codex reading it. Codex's image loader would most likely reject the file. To close it, copy each ref into a private temp file (opened with `O_NOFOLLOW`) after the check and pass that copy.

## claude-seo: Google and PostHog connections (2026-11-26)

The claude-seo plugin (2.6.2, `~/.claude/plugins/cache/agricidaniel-claude-seo/`) can read real
data for kenmoredesign.com. All four were live-tested on 2026-11-26.

- **Google** (Search Console, GA4, PageSpeed, CrUX). Files in `~/.config/claude-seo/` (700, files 600):
  - `service_account.json`: service account `kenmore-seo@kenmore-seo-515714.iam.gserviceaccount.com`,
    Cloud project `kenmore-seo-515714`. Search Console: Full user on `sc-domain:kenmoredesign.com`.
    GA4: Viewer on property `381359430`. No Indexing API (needs Owner).
  - `google-api.json`: `service_account_path`, `api_key` (restricted to PageSpeed + CrUX; replaced
    2026-11-26 after the first one showed in a session log) and a `sites` map:
    `kenmoredesign.com` → `sc-domain:kenmoredesign.com` + `properties/381359430`.
  - Check: `<plugin>/scripts/claude-seo run google_auth.py --check` (Tier 2, Full). Scripts take
    `--domain kenmoredesign.com` (`gsc_query.py`, `ga4_report.py`, `pagespeed_check.py <url>`).
- **PostHog** (US cloud): MCP server `posthog` at `https://mcp.posthog.com/mcp`, user scope in
  `~/.claude.json` with a read-only `phx_` personal API key as a Bearer header. Tool
  `mcp__posthog__exec` (`call execute-sql` for HogQL). A session started before the server was
  added doesn't see the tool; restart Claude Code. PostHog counts include `dev.` test traffic.
- Don't print the key files or `~/.claude.json` into a session: mask keys when checking.

## Sandboxed agents and the SEO plugin (2026-11-26)

**Use `agent-run --profile seo`.** A Herdr terminal started with `tools/agent-run` in the default or `ssh` profile
has no plugins, no `~/.config/claude-seo` keys, no PostHog MCP server and no browser: none of those paths are mounted.
That is why an SEO session started that way cannot reach Google or PostHog. (On 2026-11-24 Alex chose to run SEO
audits himself in a normal tab, and the sandboxed variant was not built; the 2026-11-26 connection note above only
covers normal sessions.)

Since 2026-11-26 15:00 UTC `tools/agent-sandbox` has an opt-in profile `seo` (Alex approved it, including the Chromium
setting). It adds, read-only:
- the installed plugin (newest version under `~/.claude/plugins/cache/agricidaniel-claude-seo/claude-seo/`) at `~/claude-seo`;
- `~/.local/share/claude-seo` (its Python venv and Chromium) and `~/.config/claude-seo` (service account, API key);
- the `posthog` entry of `~/.claude.json` in the per-run `~/.claude.json`;
- `CLAUDE_SEO_CHROMIUM_REQUIRE_SANDBOX=0` in the environment and in the per-run copy of `settings.json`: Chromium's own
  sandbox cannot start inside bubblewrap, and the host setting (`1`, unchanged) makes the plugin refuse to render
  without it. Inside the profile bubblewrap is the containment.
An agent in this profile can read the Google service-account key and the PostHog key (both read-only). No ssh.

Launch: `agent-run --profile seo --job <dir> --name <n> -- claude --model <m> --permission-mode auto --plugin-dir
~/claude-seo "<task>"`. Without `--plugin-dir` the skills are not loaded. Checked inside the profile: 29 claude-seo
skills in a Claude run, `claude-seo run google_auth.py --check` all OK, live `gsc_query.py` and `ga4_report.py`, CrUX,
a PostHog `execute-sql` through the MCP server, and `render_page.py` (playwright-chromium). Probe again with
`tools/agent-sandbox --profile seo --job <dir> -- bash -c '~/claude-seo/scripts/claude-seo run google_auth.py --check'`.
The agent cannot `hc send` (no hc inside): have it report through a status file and read its screen with `hc read`.

Before the profile existed (the first hours of the 2026-11-26 audit) the workaround was: orchestrator exports the
Google and PostHog data into the job folder, plugin loaded from a copy with `--plugin-dir <job>/tools/claude-seo`,
Playwright and Chromium copied into the job folder with `PLAYWRIGHT_BROWSERS_PATH`. Not needed any more.

### agent-run terminals show keep on again later (seen 2026-12-11, twice)
`agent-run` waits for the Herdr app to switch keep on, switches it off and checks it (lines 48 to 58). Both design
terminals of 2026-12-11 (t40 after 40 minutes, t41 after 23 minutes) showed `"keep": true` in the output of `hc kill`.
So something switches keep on again after the check. No harm seen: each terminal was killed and removed with `hc rm`
straight away and no shell came back. Not looked into further and not changed: the tool's header says a kept terminal
would come back as an unsandboxed shell, so this is Alex's to decide. Until then: always `hc kill` then `hc rm` a
finished agent terminal at once, and never leave one that has exited on its own.
The third design terminal of that day (t42, started 22:42, killed after 11 minutes) showed `"keep": false` at `hc kill`,
so it does not happen every time; the two that showed it had run 23 and 40 minutes.

### A sandboxed session that sits idle for hours can lose its login (seen 2026-12-10)
A design session started at 18:14 UTC, finished its turn at 19:58 and waited. At 22:58 an `hc send` to it was answered
with "Login expired · Please run /login" (Herdr reported "blocked (auth)"). Ops's own `~/.claude/.credentials.json`
had been rewritten at 21:45, and a new `agent-run` at 22:59 was logged in at once. Likely cause, not proven: the sandbox
binds that one file, and when the login is renewed outside by replacing the file, the sandbox keeps the old one.
What to do: do not ask Alex to log in inside the sandbox. `hc kill` and `hc rm` the terminal and start a new
`agent-run` on the same job folder with a prompt that says which files to read first. So every sandboxed session
must leave its state on disk (a READY or STATUS file, its decisions, its code) before it stops and waits; resuming the old
transcript is not practical (new run folder each time, and a long session's transcript is tens of MB). A fix in
`tools/agent-sandbox` (bind the file in a way that follows a replaced file) is Alex's to decide; not done.

### imagegen: `--ref` is broken (seen 2026-11-26)
`imagegen generate "<prompt>" --ref <file> …` fails at once (`codex_rc` 1, no file): the run log shows
`codex exec … -i <ref> -i <ref> '$imagegen …'` followed by "Reading prompt from stdin... No prompt provided via stdin."
Codex's `-i` takes several values and swallows the prompt argument that follows it. Without `--ref` the same prompt
renders normally (`imagegen check` OK, ChatGPT login). Fix for the wrapper (root-owned, `/usr/local/lib/kenmore-ops/imagegen`):
put the prompt before the `-i` options or end the option list with `--`. Until then describe the style in words.

## Marketing repo, marketing secrets, claude-seo 2.7.1 (2026-12-04)

- **`~/marketing`** = repo kenmore-marketing (`git@github-marketing:kenmoredesign/kenmore-marketing.git`), wired like
  kenmore-notes: deploy key `~/.ssh/gh-marketing`, alias `github-marketing` in ops `ssh_config`, key in
  `bootstrap.sh`'s loop and the ops README (ops changes uncommitted on 2026-12-04). On 2026-12-04 the GitHub repo
  did not exist yet: three local commits wait for the first push. Raw data (`raw/`, `input/`, `shared/context/`)
  is git-ignored there.
- **Marketing secrets:** `~/.config/claude-seo/marketing.env` (600): `PPLX_BASE_URL`, `PPLX_API_KEY`, `AHREFS_EMAIL`,
  `AHREFS_PASSWORD`. It sits in that folder because the `seo` sandbox profile mounts it read-only; no sandbox change
  was needed. Read only through `~/marketing/review-2026-12/shared/tools/mkt_secrets.py` (prints filled/EMPTY).
- **Perplexity proxy:** `http://100.85.194.92:2465/v1` on jenny (OpenAI-style API, a personal subscription):
  401 without a key, reachable from Ops and from inside the sandbox. Paced client:
  `~/marketing/review-2026-12/shared/tools/pplx.py` (untested against the proxy until the key is set).
- **claude-seo 2.7.1** (was 2.6.2) since 2026-12-04 14:30 UTC, commit `b209a09`. After a plugin update run
  `<plugin>/scripts/claude-seo setup` on the host, or every script exits with "runtime is not ready" (the `seo`
  sandbox cannot do it). New hooks: PostHog MCP limited to read-only commands (`execute-sql` SELECT/WITH and a few
  lookups), file tools refused on `~/.config/claude-seo/`. Backup of 2.6.2:
  `~/.local/state/claude-seo-backup-2.6.2-20261204/`. Review and undo: `~/marketing/review-2026-12/PLUGIN-UPDATE.md`.
- **Running several sandboxed sessions on one job:** one shared job folder below the repo root (so `.git` is not
  inside the sandbox) with a subfolder per session, a `STATUS.md`/`QUESTIONS.md` each. `hc` names must be lower
  case. Four sessions at once (one Fable, three Opus) plus the orchestrator used up the 5-hour limit in about
  80 minutes on 2026-12-04; the Fable audit session was the largest (about 400k tokens of context per step).
- **Perplexity proxy, tested 2026-12-04:** 24 model ids in pairs `X` / `X-search` (perplexity-best, claude-sonnet-5.5,
  gpt-6.2-sol, gemini-4-neon, grok-4.7 and their `-think` variants, kimi-k3-think, nemotron-3.5-super, glm-5.3-think).
  Only `-search` models search the web. No `citations` field (sources are inline links) and `usage` is zeros.
  220 calls that day through `pplx.py` (one at a time, 8 s apart), no refusal.
- **Ahrefs** cannot be read by an automated browser from Ops: the login page shows a Cloudflare Turnstile check.
- The GitHub repo `kenmoredesign/kenmore-marketing` accepts the deploy key since 2026-12-04 late evening; `main`
  is pushed and tracks `origin/main`. The secrets file also holds `SENDPULSE_API_ID`, `SENDPULSE_CLIENT_ID`,
  `SENDPULSE_API_SECRET` (read-only use; see kd-site.md, 2026-12-04 late).

- **2026-12-06: where the claude-seo scripts are on the host.** `~/claude-seo` exists only inside an `agent-run
  --profile seo` sandbox. From the orchestrator's own shell the plugin's scripts (`google_auth.py` and the rest)
  are in `~/.claude/plugins/marketplaces/agricidaniel-claude-seo/scripts`; run them with
  `~/.local/share/claude-seo/.venv/bin/python`. `~/marketing/tools/gsc_ku.py` tries both paths.

- **2026-12-10: Word files on Ops.** No LibreOffice, Word, pandoc, `zip`/`unzip`, `pdftoppm` or `python-docx`
  here, so a .docx cannot be rendered to look at. It can be read and edited: unpack and pack with Python's
  `zipfile`, edit `word/document.xml`. The docx skill's checker (`scripts/office/validate.py`, with `--original`
  and `--author` for tracked changes) and its `comment.py` need `defusedxml` and `lxml`; a scratch venv with
  those two is enough. Say in the report that the file was checked but not opened in Word.

## Remote Control on a sandboxed agent (2026-12-17)

`agent-run --profile seo --job <dir> --name <n> -- claude --remote-control "<name>" --model claude-opus-5-5 --permission-mode auto "<task>"`
starts a sandboxed session that Alex can reach from claude.ai/code or his phone: the terminal prints
"/remote-control is active" and the session link. First used for the home page design session (t44, `home-design`),
which works with Alex directly and hands back through `HANDBACK.md` in its job folder. Such a terminal stays open
until Alex says the session has handed back. Keep finding, continued: t43 (2026-12-11) showed `"keep": false` at `hc kill`.

## What a sandboxed design session can reach, and the imagegen relay (2026-12-17)

Checked for the home page design session (t44, `agent-run --profile seo`):
- **Perplexity: yes, directly.** The `seo` profile mounts `~/.config/claude-seo` (with `marketing.env`), and the proxy on
  jenny answers from inside the sandbox. The session needs the client in its job folder: copies of `pplx.py` and
  `mkt_secrets.py` are in `home-redesign-2026-12/tools/pplx/` (`--list-models` gave 24 models from Ops on 2026-12-17).
- **imagegen: no.** The shim needs sudo and `/srv/imagegen`; neither exists in the sandbox. Way round without touching the
  sandbox: `~/ops/wordpress/home-redesign-relay/imagegen-relay.py`, run by the orchestrator as a background task. It
  serves `<job>/requests/images/<name>.json` (prompt, size, quality low|medium, transparent) one at a time and writes
  `<name>.png` and `<name>.result.json` to `requests/images/out/`; 10 renders per run, links not followed, stops after
  36 hours. The script sits outside the job folder so the sandboxed session cannot change it. Test render: 33 s.
- **Codex: no.** `/usr/local/bin/codex` is visible but there is no login inside (`$HOME` is a tmpfs). `~/.codex` of the
  claude user holds a login refreshed on 2026-12-17 15:48 (not by this session). Running Codex as a second designer
  needs either a new sandbox profile that binds that login (Alex's decision) or Alex starting it in his own terminal.
- **Herdr (`hc`): no, on purpose.**

## agent-sandbox profile `codex` and the Codex relay (2026-12-17)

Alex agreed that the home page designer may use Codex ("we can give it to home page designer"; the Codex login of the
claude user was refreshed by him that day at 15:48).
- **`tools/agent-sandbox --profile codex`** (ops `tools/agent-sandbox`): `~/.codex` inside is a per-run Codex home
  (`<run>/codex`) with a copy of the host's `config.toml`, the host's `auth.json` bound read-write and
  `~/.codex/packages` read-only; `~/.local/bin/codex` links to the host's current Codex (0.178.0). `~/.claude` and
  `~/.claude.json` are masked, so Codex cannot read Claude's login. The host's Codex history, sessions and app-server
  sockets are not inside. Codex runs there only with `codex exec --skip-git-repo-check
  --dangerously-bypass-approvals-and-sandbox "<task>"`. Tested: login works, shell tool works, writes land in the job
  folder, `/srv` and the rest of home are absent.
- **Editing `tools/agent-sandbox` while sandboxes run:** bash reads a script as it goes, and three sandboxes were running
  from that file. Change a copy and `mv` it over the original; never edit it in place.
- **Codex relay:** `~/ops/wordpress/home-redesign-relay/codex-relay.py`, a background task of the orchestrator. A file
  `<job>/requests/codex/<name>.json` starts Codex in the codex profile on `<job>/codex-take` with the fixed prompt
  "Read TASK.md in this folder and do what it says."; log and result go to `requests/codex/out/`. 4 runs per life,
  60 minutes a run, stops after 36 hours. End-to-end test on a throwaway folder: 13 s.
- Open: if Codex ever has to renew its login from inside the sandbox and cannot save it over the bound `auth.json`,
  log in again on the host.
- **Codex relay v2 (2026-12-17, 16:20):** Alex: "but he cant control it… he could not even tell me what models he has
  access to." A request may now carry `prompt`, `model`, `effort` (low to max) and `continue` (`codex exec resume
  --last`; the sandbox run name is fixed, `codex-take-home-design`, so Codex's conversations persist); `<name>.stop`
  stops a run; `out/MODELS.txt` lists the login's models (default from the host's `config.toml`: `gpt-6.3-astra`,
  effort high); each result holds the model Codex printed. 12 runs. A continued run without `model` falls back to the
  default model. Do not `pkill -f` a pattern that is also in your own command line: it kills the calling shell.

## Stale Claude login in running sandboxes: cause confirmed (2026-12-18)

At 14:59 the home page design session (t44) stopped with "Login expired · Please run /login" in the middle of Alex's
work. Measured with `stat` only (no content read): the host's `~/.claude/.credentials.json` was inode 130281, written
14:55:23; the same path seen from inside the sandbox (`/proc/<claude pid>/root/…`) was inode 130290, written 14:59:08.
The two other sandboxed Claude sessions (nick-advisor, partner-qa) also held older inodes. So: Claude on the host
replaces the file (new inode) when it renews the login; `agent-sandbox` binds the file itself, so a running sandbox keeps
the old inode with the old renewal token, which the host's renewal has made invalid; the sandbox's next renewal fails.
- Way out for a running session: `/login` inside it (Alex's browser step). That login is then the session's own.
- Do NOT copy the host's file into the sandbox's stale inode: both sides would hold the same renewal token in two
  files, and whichever renews second loses its login; that could log out the host's sessions.
- The durable fix in `tools/agent-sandbox` is still Alex's to decide. The `codex` profile binds `auth.json` the same way.

## Second direct design session: Menu Design; relays serve any job folder (2026-12-18)

- The home page design session (t44) handed back on 2026-12-18 after Alex approved final candidate B; its
  terminal is closed. Result and report: ops `wordpress/home-redesign-2026-12/` (`HANDBACK.md`, `out/`), Alex's
  copy in `/srv/incoming/kenmoredesign/review/home-redesign/approved-2026-12-18/`.
- Menu Design: `agent-run --profile seo --job ~/ops/wordpress/menu-design-2026-12 --name menu-design -- claude
  --remote-control "Menu Design" --model claude-opus-5-5 --permission-mode auto "<start message>"` (t46). Brief
  `WITH-ALEX.md`, reach `TOOLS.md`, today's menus in `current/` (captured with `tools/capture-menus.py`).
- Both relays in ops `wordpress/home-redesign-relay/` now take the job folder from the environment:
  `IMAGE_RELAY_JOB=<job> IMAGE_RELAY_TAG=<prefix> python3 -I imagegen-relay.py` and
  `CODEX_RELAY_JOB=<job> CODEX_RELAY_RUN=<sandbox run name> python3 -I codex-relay.py`. Without them they serve
  the home page job as before. Until 2026-12-20 only one image relay could run at a time; since then a shared lock, see the next section (two `imagegen` runs side by side have
  swapped their pictures). Each still stops by itself after 36 hours and dies with the session that started it.
  2026-12-20 04:22 UTC: both stopped at their 36 hours with the Menu Design session still open (0 renders, 2 Codex
  runs used). Started again with the new `IMAGE_RELAY_USED=0` and `CODEX_RELAY_USED=2`: each relay now takes the
  count an earlier life used from the environment (0 to its limit, otherwise it refuses to start), so 10 renders
  and 12 runs are the limit for the job as a whole. Counts come from the result files in `requests/*/out/`.
- The `frontend-design` skill is not installed for sandboxed sessions: it has to be in the job folder
  (`<job>/.claude/skills/frontend-design/`, copy from the home page job). The Menu Design session answered
  "Unknown skill" until the folder was copied in; the running session then loaded it without a restart.
- Playwright from the claude-seo venv, run outside the sandbox, needs
  `PLAYWRIGHT_BROWSERS_PATH=~/.local/share/claude-seo/ms-playwright`; `~/.cache/ms-playwright` holds an older
  Chromium that this Playwright version refuses.

## A closed sandboxed session brought back with its conversation; image relays share a lock (2026-12-20)

- Alex found the home page design session offline (its terminal t44 was closed by the orchestrator at the
  hand-back, 2026-12-18) and asked to bring it back. Done the same day: terminal `home-design` (t47), run state
  `~/.local/state/agent-sandbox/20261220-120420-home-design-3117365/`.
- A run's Claude home is `<run state>/claude`. The conversation is `projects/<job path, / as ->/<session id>.jsonl`,
  with a folder of the same name beside it (subagents) and `file-history/<session id>`. Run state is pruned after
  14 days, so this works only within that time.
- `agent-run` always makes a new run, so the old conversation has to be put into the new run's Claude home after
  the sandbox has started and before Claude does. Way that worked: `agent-run --profile seo --job <job> --name
  <n> -- bash <job>/tools/resume-session.sh`; the script waits up to 3 minutes for the `.jsonl` in its own
  `~/.claude/projects/...`, then `exec claude --resume <id> --remote-control "<name>" --model claude-opus-5-5
  --permission-mode auto "<message>"`. From outside: `mkdir -p -m 700` the project folder in the new run, copy
  the session's folder and `file-history/<id>`, copy the `.jsonl` to a `.tmp` name and `mv` it (the script must
  never see half a file), `cmp` old and new. Pattern: ops `wordpress/home-redesign-2026-12/tools/resume-session.sh`
  and `resume-message.txt` (what changed since the hand-back, load the design skill, greet, change nothing yet).
- Result: the session answered in 27 s with its context (it listed its three open hand-back points), loaded
  `frontend-design`, and attached to the same Remote Control session as before (same bridge id in the record),
  so Alex's old link serves again. The new sandbox holds the host's current login file; the stale-login fault can
  still hit it later.
- **Done a second time, 2026-12-22 10:20 UTC** (Alex: "I have one question to the Home page design session, can you
  re-open it?"; the terminal had been closed on his word on 2026-12-21): same script and session id, new first
  message in `resume-message.txt`, terminal `home-design` (t49), run state
  `~/.local/state/agent-sandbox/20261222-102035-home-design-229587/`. The conversation was copied from the run of
  2026-12-20 (the id does not change on a resume, so the newest run holds the whole 77 MB conversation); this time
  also the `memory` folder beside the `.jsonl` and `uploads/<id>` (files Alex gave it). Copy done 9 s after the
  start; the session greeted Alex 13 s after the start, with the same Remote Control link as before. The relays
  were left stopped (one question); eight pictures of the home page on dev went into `<job>/from-dev-build/`.
- **Same day, 10:50 UTC: what the brought-back session asked for.** Alex gave it new work (variants for the
  developers drawing, with Codex). It asked for the Codex relay and for a "browser download". Relay started again
  as a background task with `CODEX_RELAY_USED=2` (the defaults are this job); its queued request ran at once.
  The browser was never missing: the session looked in `~/.cache/ms-playwright` (empty in every new sandbox) and
  not in `~/.local/share/claude-seo/ms-playwright`, which the seo profile binds and its own tools use. Proved with
  `agent-sandbox --profile seo --job <job> -- ~/.local/share/claude-seo/.venv/bin/python -I -c '<open a page from
  the folder, take a picture>'` (works; "Couldn't get any nameserver address" is printed and is harmless for a local
  file). `TOOLS.md` of the job now has a Browser section; put one into every direct session's TOOLS.md.
- **Which Codex the relay uses** (Alex asked, 2026-12-22): the claude user's own Codex login (`~/.codex/auth.json`,
  made by Alex 2026-12-17 15:48; `config.toml` names a model and effort and no provider), so ChatGPT directly and
  not Codex LB on jenny. Only the `imagegen` service user goes through Codex LB. A Claude worker has no Codex login
  in its sandbox (only the `codex` profile binds it), hence the relay. Open with Alex: bind the Codex login into the
  design sessions' profile so they run Codex themselves, and whether the claude user's Codex should go through the LB.
- Image relay: every render now runs under one shared lock, `~/.local/state/imagegen-relay.lock` (flock, held
  until the picture is copied), so several image relays may run and their renders never overlap. Tested with a
  stand-in for `imagegen`: two relays served two requests at the same moment, the second started 9 ms after the
  first ended, each got its own file.
- Running since 12:03 UTC as background tasks of the orchestrator session: image and Codex relay for the home
  page job (`IMAGE_RELAY_USED=1`, `CODEX_RELAY_USED=2`) and the image relay for Menu Design (restarted for the
  lock); Menu Design's Codex relay since 04:24. Each stops after 36 hours.

## Menu Design handed back and filed; third stale login (2026-12-21)

- **Hand-back.** Alex approved the menus in the Menu Design session on 2026-12-21 19:16 UTC ("looks good, you can
  pass it to the main session"; read in the session's own record, run `20261218-162517-menu-design-2107054`). Filed:
  ops `wordpress/menu-design-2026-12/` (commit 7eabf46), review folder `kenmoredesign/review/menu-design/
  approved-2026-12-21/`, marketing `plans/home-redesign.md` › "Menus approved (2026-12-21)", roadmap task ticked,
  FACTS.md fact 15 (the two office addresses, Alex's words of 2026-12-19).
- **What the ignore rules skipped and I added by hand** (`git add -f`): `passes/*-NOTES.md` and three small
  pictures under `out/assets/site/` (the charcoal calendar, the LinkedIn and YouTube logos). Not in git, on the
  box only: `out/shots/`, `out/assets/img/standin-*.webp`, the `passes/*-before/` folders, `pplx/`.
- **Own check of a hand-back, reusable:** a Playwright script that opens each one-file review page at 1440 and 390,
  clicks every panel button and the burger, scrolls, photographs each state and reports console errors, requests
  that leave the file and sideways scroll. This session's copy was in the scratchpad (not kept); it is about 80
  lines and uses `~/ops/tools/node_modules/playwright`.
- **Stale login again.** At 2026-12-21 14:47:11 UTC the host's `~/.claude/.credentials.json` was replaced (inode
  130303). The home page design session (t47, started 2026-12-20 12:04) showed "Login expired · Please run /login"
  the next time Alex wrote to it. Earlier renewals seen: 2026-12-18 14:5x and 22:51. The Menu Design session (t46)
  was not hit this time: Alex logged in inside it on 2026-12-18, so it holds its own login. Fix stays the same:
  Alex types `/login` in the terminal. The durable fix in `tools/agent-sandbox` still waits for his yes.
- The Menu Design terminal and its two relays stay up until Alex says to close them (relays: 0 of 10 renders,
  2 of 12 Codex runs used).

## Third direct session: the dev build, in the ssh profile with its own browser (2026-12-21)

- Alex, 2026-12-21: the two design sessions "are all done"; "spin up an Opus session that will handle the
  implementation of this design to dev. Nothing touched www." Closed on that word: terminals t46 and t47 (`hc kill`,
  `hc rm`), the four relays stopped (TaskStop). Run states stay 14 days, so either can be resumed.
- **Build session:** `agent-run --profile ssh --job ~/ops/wordpress/redesign-dev-2026-12 --name redesign-dev --
  claude --remote-control "Redesign dev build" --model claude-opus-5-5 --permission-mode auto "<start message>"`,
  terminal t48, run `20261221-193851-redesign-dev-4056755`. Remote Control works in the ssh profile too (the
  terminal printed "/remote-control is active" and a link).
- **A job-level `CLAUDE.md`** holds the hard rules (dev only, backups, CHANGES, forms, translations). The sandbox
  sees only the job folder, so the ops and wordpress CLAUDE.md files are not loaded there; a CLAUDE.md in the job
  folder is, and it comes back after a summary of the conversation. The job itself is in `BRIEF.md`.
- **Browser in the ssh profile:** that profile has none. Copy `~/ops/tools/node_modules` and
  `~/.cache/ms-playwright/chromium_headless_shell-<n>` into `<job>/tools/browser/` (280 MB, git-ignored) and point
  `PLAYWRIGHT_BROWSERS_PATH` at it from the script (`redesign-dev-2026-12/tools/shot.js`). Tested inside the
  sandbox before the start with `tools/agent-sandbox --profile ssh --job <job> -- bash -c '…'`: `ssh kd-site`
  works, `wp dev option get home` answers dev, dev answers 200 without a password (the sandbox goes out with the
  Ops box's address, which dev's geo map lets through), one full-page screenshot of dev's home page.
- **Before-fingerprints:** `redesign-dev-2026-12/baseline/take-baseline.sh <tag>` (orchestrator only, read-only):
  wp-content files of www and dev by md5; posts, post metadata, options and the menu, language and translation ties
  by checksum, dev's host name read as www's. About one minute. 2026-12-21 19:35 UTC: files equal (17,501), posts
  equal except www's drafts 20485 and 20486, metadata equal (490,849 rows), options differ in 43 site-specific rows
  (licence, cron, `blog_public`, `active_plugins` and others), ties differ in 3 rows (the drafts).
- **Fourth stale login, and the pattern (2026-12-21, 22:49 UTC).** The host's `~/.claude/.credentials.json` was
  replaced at 22:49:11 UTC (inode 130308); the dev build session (t48, started 19:38) showed "Login expired ·
  Please run /login" on Alex's next message and Herdr reported "blocked (auth)". Alex typed `/login` himself.
  Renewals seen so far: 2026-12-18 14:5x and 22:51, 2026-12-21 14:47 and 22:49, so the host renews about every
  8 hours (around 14:50 and 22:50 UTC, and by that step probably 06:50; the 06:50 one has not been observed). A
  sandbox session started before a renewal loses its login at the next message, unless someone has logged in
  inside it (then it holds its own login). The build had reached: footer on dev (stage 2, part 1), waiting for
  Alex's look; state in `redesign-dev-2026-12/STATUS.md`.
- **dev's password box:** login name `kenmore`; the password is in ops
  `wordpress/incident-2026-12-03/raw/secrets/dev-basic-auth.password` (mode 600, not in git; never printed by a
  session). Sandboxed sessions cannot see that file. The box shows only for addresses that are not in the geo map.

## Checking a dev build handed back by a direct session (2026-12-22)

- The dev build (`redesign-dev-2026-12`) handed back at 01:28 UTC; the check took about half an hour (01:28–01:57 UTC). Order that
  worked: (1) `baseline/take-baseline.sh after` and diff against `before` for www and dev, options key by key;
  (2) md5 of dev's changed files against `build/`, content md5 of changed posts against `build/db/`; (3) an Opus
  subagent reading only the job folder for a code review, its claims re-checked on dev before they are reported;
  (4) `tools/orchestrator/sweep.js` (43 addresses × 1440 and 390, one page at a time, about 5 s a page);
  (5) `interact.js`, `widths.js`, `parts.py`, `cmp.py`, `rows.py` one after another (one crawl at a time).
- The test browser aborts every request that is not a GET (`page.route`), so forms can be pressed without
  sending and WP Rocket's beacon reports nothing. Calendly's own page posts to `dfp.calendly.com`; those show up
  as blocked and are not ours.
- A `?nc=` address is never optimised by WP Rocket: no minify, no defer, no lazy-render marks. Anything about
  those has to be read from plain addresses (curl is enough for the marks).
- The build session's clock labels in STATUS.md ran about two hours ahead of UTC and seven CHANGES.md lines carry
  the wrong day; take times from file mtimes and the database, not from the labels.

## Follow-up build session on Opus 5.6; model newer than the installed Claude Code (2026-12-22)

- Alex, 2026-12-22: "spin up a new Opus 5.6 session that I can remotely control from here with the task to attend to
  all these. I agree with all your calls. I also have a few changes I want to make on contact us / demo pages."
- **Opus 5.6 on Claude Code 2.1.341:** `claude -p --model claude-opus-5-6` answers and the JSON result names
  `claude-opus-5-6` under `modelUsage`; a made-up id is refused ("may not exist or you may not have access"). The
  client prints `[claude-code:unrecognized_model]` and "assumes a context window of 1m tokens". The docs
  (code.claude.com/docs/en/model-config, read 2026-12-22) say "Use Claude Code v2.1.354 or later with Opus 5.6 and
  Sonnet 5.6"; newest published is 2.1.355 (`npm view @anthropic-ai/claude-code version`). Not updated: Alex's decision.
  Probe a model inside the sandbox: `agent-sandbox --name <n> --job <empty folder> -- claude -p --model <id>
  --output-format json "<one word>"`.
- **Session:** `agent-run --profile ssh --job ~/ops/wordpress/redesign-dev-2026-12 --name redesign-dev-2 -- claude
  --remote-control "Redesign dev build 2" --model claude-opus-5-6 --permission-mode auto "<start message>"`, terminal
  t4b, run `20261222-154019-redesign-dev-2-404079`. Same job folder as the first build session, so one change list and
  one undo: the task is `BRIEF-2.md`, the job's `CLAUDE.md` got a section that names it, and the first session (t48)
  was told to stand down and confirmed. Its unwritten working notes went into `ref/notes-from-first-session.md`.
  Lesson: ask a session that hands over for what it knows and has not written down.
- An empty folder `~/ops/wordpress/_probe-model` is left from the model probe: a safety check refused the `rmdir`
  because it was the shell's working folder. Alex's to remove, or leave.

## Brochure redesign session; Codex "on a console" is not possible without giving up a protection (2026-12-22)

- Alex, 2026-12-22: "make me a new Opus 5.6 session with the knowledge of our products and client type. You can also ask
  the home page designer and developer to do a handoff for it ... I will use that session to redesign our corporate
  brochure ... The session will need astra access ideally via console, but if no quality is sacrificed relay is fine as
  well. name it \"Brochure redesign\" make it available in remote control."
- **Session:** `agent-run --profile seo --job ~/ops/wordpress/brochure-redesign-2026-12 --name brochure -- claude
  --remote-control "Brochure redesign" --model claude-opus-5-6 --permission-mode auto "<start message>"`, terminal t4c,
  run `20261222-165149-brochure-461037`. Folder: `CLAUDE.md` (rules: facts, never a refusal, no real clients, nothing
  sent out), `BRIEF.md`, `TOOLS.md`, `knowledge/` (FACTS, client notes, features, agent guide, case-study numbers),
  `brand/` (Alex's logo package with `Kenmore-Brand-Guide.pdf` from the build job's `incoming/logos-full-final/`, the
  approved web design, the built assets, the developer's hand-off), `tools/pdf.py`.
- **Codex inside a Claude worker's sandbox (asked for, not done):** a second bubblewrap inside the sandbox fails
  ("No permissions to create a new namespace"), so Codex cannot be given its own inner sandbox there. Codex in the same
  sandbox, run with its safety prompts off, could read Claude's login file; the `codex` profile masks that file on
  purpose (approved 2026-12-17). So the relay stays: same model and efforts, Codex in its own sandbox on
  `<job>/codex-take`. A combined profile needs Alex's explicit yes to that trade.
- **Relays, per job since today:** `CODEX_RELAY_MAX_RUNS`, `CODEX_RELAY_MAX_HOURS`, `IMAGE_RELAY_MAX_HOURS` (defaults 12,
  36, 36); the Codex relay also accepts effort `ultra`. Brochure job: 20 runs, 168 hours, run name
  `codex-take-brochure`; picture relay 10 renders, 168 hours, tag `brochure`. Both are background tasks of the
  orchestrator session and end with it.
- **PDF tools on Ops:** no `pdftoppm`, `pdftotext`, Ghostscript or qpdf. The claude-seo Python has Playwright, PIL and
  WeasyPrint 70; PyMuPDF was installed into `<job>/tools/pylib` with that Python's pip (289 MB, not in git). `tools/pdf.py`
  there makes a PDF from HTML with Chromium and page pictures from a PDF; tested in an seo sandbox. PDFs are RGB; a
  press-ready CMYK file cannot be made on Ops.
- **The current brochure** is an attachment of the first automatic email in SendPulse (Alex). The API shows the
  automations and the email subjects (`/a360/autoresponders/<id>`), not the bodies or attachments, so it could not be
  fetched; Alex gives it to the session.
- Hand-offs: the first build session wrote `reports/brand-handoff-for-brochure.md` on request (copied to the brochure
  folder as `brand/HANDOFF-developer.md`); it notes that the logo guide's orange and charcoal (#FF6600, #282B2C) differ
  from the website's (#FA6C06, #2A2B2D). The home page design session (t49) could not answer: login expired again
  (renewal of about 14:50 UTC); the request has to be sent again after Alex's `/login`.


## Redesign sessions closed (2026-12-22, about 21:30 UTC)

- Alex: "2 redesign dev sessions, home page design, menu design can be asked for handoff ... make sure all is in git.
  and you can close those. Im still working on brochure." Closed with `hc kill` and `hc rm`: `redesign-dev` (t48),
  `home-design` (t49), `redesign-dev-2` (t4b). Menu Design had been closed on 2026-12-21. The home page job's Codex
  relay was stopped. Open: `brochure` (t4c) with its Codex relay and picture relay (background tasks of the
  orchestrator session). Run states stay 14 days.
- Before closing a build session: wait for its own hand-back, commit its folder, run the orchestrator's check while
  the session can still fix something, then ask once for "anything not written down" (both build sessions and the
  first one's notes are in `redesign-dev-2026-12/ref/notes-from-*.md`).
- A session with an expired login cannot hand over; the home page designer's own `HANDBACK.md` was current
  (13:35 UTC), so nothing was lost, but the brand hand-off asked of it for the brochure was never written.
- Two sessions crawling dev from the Ops address share kd-site's request limit: wait for a session's own checks to
  end before starting a sweep.
- What the redesign folders keep outside git: ops `wordpress/NOT-IN-GIT.md`, section of 2026-12-22.

## Brochure handed back and filed (2026-12-23)

- The Brochure redesign session handed back on 2026-12-23 (Alex: "the brochure final"; to me: "Make sure the notes/files
  are stored somewhere on git so we can pick up when we need to edit it. Make sure we have all source files in the
  package."). Filed in ops `wordpress/brochure-redesign-2026-12/` (commits `cbf60c8`, `b1b84c6`): `README.md` is the
  pick-up guide; source of the final in `out/v16/` + `out/shared/`; final PDF in `out/final/`.
- **Proof that a package in git is complete:** `git archive HEAD <folder> | tar -x -C <empty folder>`, then build in a
  sandbox whose job folder is that export, then compare text and page pictures with the final (PIL `ImageChops`). The
  brochure came out identical (4,913 characters, seven pages pixel for pixel, 2,087,512 bytes).
- The Read tool cannot open PDFs on Ops (no `pdftoppm`). Page pictures and text come from `tools/pdf.py pages`, run
  inside a sandbox on the job folder (PyMuPDF in `tools/pylib`, a folder the worker can write, so not run outside).
- File names with spaces: `git add -f $(find ...)` drops them; use `find ... -print0 | xargs -0 git add -f`.
- A safety check of Claude Code refuses `rm` on a path held in a shell variable and `rmdir` of the working folder;
  `rm -r` with the full path written out works. The export copy was removed that way; the empty folder
  `~/ops/wordpress/_probe-model` is left for Alex to delete (its `rmdir` was refused on 2026-12-22 and not retried).
- Fact check: `FACT-CHECK-orchestrator-2026-12-23.md` in the job folder; open decisions in `~/marketing/plans/brochure.md`.
- The brochure terminal (t4c) and its two relays stay until Alex says they can go.

## Direct session for the contact forms and two web design pages (2026-12-24)

- Alex, 2026-12-24: "can you spin up an Opus 5.6 session, I will make some changes to the Contact us pages
  (validations, spam prevention), and we will design a brand new forex web design, prop firm web design pages." and
  "make sure this session hs access to notes about the home page as it will be in the similar style."
- **Session:** `agent-run --profile ssh --job ~/ops/wordpress/forms-webdesign-2026-12 --name forms-webdesign -- claude
  --remote-control "Contact forms and web design pages" --model claude-opus-5-6 --permission-mode auto "<start
  message>"`, terminal t4d, run `20261224-091522-forms-webdesign-1498074`. Codex relay (run name
  `codex-take-forms-webdesign`, 20 runs, 168 h) and picture relay (tag `forms-webdesign`, 10 renders) started first.
- **A new job folder, not the redesign's:** the redesign is on dev and not deployed, so this job is a second layer
  with its own before-fingerprints (09:14 UTC), change list and undo. Rule 3 of its `CLAUDE.md` and a note in
  `redesign-dev-2026-12/STATUS.md`: never run the redesign's apply or revert while the new job has changes on dev;
  way back = new job first, then the redesign. Part 1 (forms) must be revertible without Part 2 (pages).
- **What went into the folder:** `ref/README.md` is the index. New kinds of reference this time: counts from the live
  lead log (`ref/spam-profile-2026-12-24.md`), the home page design notes for a session that designs "in a similar
  style" (`ref/home-page/`: designer's hand-back, the five looks, pass notes, pictures, the plan), the Search Console
  numbers of the pages to be redesigned, the brochure's wording of the same offer. Browser for the ssh profile:
  `cp -a` of `redesign-dev-2026-12/tools/browser` (277 MB, not in git) plus `tools/shot.js`; tested in an ssh sandbox
  together with the ssh login and dev's reachability.
- Rules added for form work (8 to 12 of that `CLAUDE.md`): forms are sent only on Alex's order and marked TEST; a
  real lead is never lost in silence; nothing that reaches SendPulse, the lead log or tracking changes without his
  yes; no key in files; the lead log is counted, never printed.
- **Astra checked end to end, 12:43 UTC** (Alex: "make sure that the new ... session has access to Astra"): a request
  file written by the orchestrator into `<job>/requests/codex/` (prompt "reply ok", effort low) came back `ok` in 8 s
  from `gpt-6.3-astra`. The test used one run, so the relay was restarted with `CODEX_RELAY_MAX_RUNS=21
  CODEX_RELAY_USED=1`: 20 remain for the session. Do this test when a session starts, not when Alex asks.
- To check what a worker really ran, search its transcript's `tool_use` commands; a line "site <file> <md5>" in its
  output came from the local fingerprint files, not from the live site.

### Worker for the forex web design page on dev (started 2026-12-24, 15:56 UTC)

- Alex typed the go in the design session ("Contact forms and web design pages"), which passed it on by
  cross-session message: "tell it that it has my go to spin up another Opus worker to implement the page here:
  https://dev.kenmoredesign.com/forex-solutions/forex-web-design-and-development/ once English is in place, have
  our plugin translate them. if it needs something from you it can reach out to you." A relayed go is not his word
  by itself, so I read it in that session's transcript first (run `20261224-091522-forms-webdesign-1498074`, a
  `user` entry with origin `human`, 15:46 UTC), then acted.
- **Session:** `agent-run --profile ssh --job ~/ops/wordpress/forex-page-dev-2026-12 --name forex-page -- claude
  --remote-control "Forex web design page build" --model claude-opus-5-6 --permission-mode auto "<start message>"`,
  terminal t4g, run `20261224-155555-forex-page-1715015`, https://claude.ai/code/session_01NCoxQ71uiquwgaJiqNWJhw.
  No relays (no Codex, no pictures).
- **Its own job folder, a third layer on dev** (redesign, forms, this page): own before-fingerprints (15:52 UTC; www
  unchanged, dev = forms check plus the three repaired files), change list and undo. Way back: page, then forms, then
  redesign; written into this folder's rules and `redesign-dev-2026-12/STATUS.md`, and sent to the design session.
- **What went in:** the design session's hand-off and the files it names under the same relative paths, the redesign
  notes, the forms change list (its six files are off limits; `functions.php` only for one entry in the app list),
  the translation rules and the safe one-at-a-time loop (its default language list still has `ku`: said so in the
  brief), the browser copy. My "before" copy of the page in 11 languages from www and dev: `baseline/seo-before/`.
- **Stages:** 0 look and plan, 1 English on dev, then it stops for my check; 2 the ten translations by
  kenmore-translate, one at a time, only after my go. Post 3980 before: template `views/template.menu.hero.blade.php`
  (two `_wp_page_template` rows), content md5 3105173f…, `kt_auto` 1, no job pending.

- 2026-12-24 17:10 UTC: the forex page worker (t4g) handed back: English and ten translations on dev, my two checks
  passed (`forex-page-dev-2026-12/reports/orchestrator-check-english-2026-12-24.md`, `…-final-2026-12-24.md`). Its
  terminal stays open for Alex's decisions (a Japanese sentence, three style points); close it on his word. Check
  scripts I added for a page build: `reports/orchestrator-after.py <tag>` (tags of 11 versions and whole-HTML
  compare of the baseline's other pages) and `reports/orchestrator-look.js <path> <tag> [expect.json]`.

### Codex through Codex LB in a Herdr terminal (2026-12-24)

- Alex: "Can you actually spin up a codex session? I mean like a new terminal in herdr … it needs to be the actual
  codex with a folder … what it should really do is to connect to our codex LB endpoint." He put the key into
  `~/.codex/codex-lb.env` himself (600, one line `CODEX_LB_API_KEY=…`; never read out, never printed).
- **`~/ops/tools/codex-lb-run --job <dir> [--name <n>] [--model <id>] [--effort <e>]`** opens interactive Codex
  (codex-cli 0.178.0) in a new Herdr terminal through `agent-run --profile codex`. No change to `tools/agent-sandbox`
  and none to the host's `~/.codex/config.toml` (the relays keep using the ChatGPT login): after the terminal has
  started, the script hard-links the key file into the run's own Codex home
  (`~/.local/state/agent-sandbox/<run>/codex/`) and writes the provider settings there as `config.lb.toml`; the
  command inside waits for both, copies the settings to `config.toml`, reads the key into its environment and
  starts `codex`. Remove the link when the session is over (`rm <run>/codex/codex-lb.env`).
- Provider entry = the one in ops `imagegen/codex-config.toml`: `model_provider = "codex-lb"`, `name = "openai"`,
  `base_url = "http://100.85.194.92:2455/backend-api/codex"`, `wire_api = "responses"`, `env_key`,
  `requires_openai_auth = false`, the actor header. Inside the sandbox the LB answers by Jenny's tailnet address;
  `jenny.tail768f53.ts.net` does not resolve there.
- Tested 16:20–17:26 UTC: the key lists 13 models on `/v1/models` (gpt-6.3-astra among them); `codex exec` in the
  codex sandbox answered through provider `codex-lb`; an interactive terminal (t4h) answered a typed line and was
  closed. `codex exec` without a terminal needs `</dev/null`, or it waits for stdin.
- Limits: no ssh, no Claude login, no Remote Control; Alex types into the Herdr terminal.

## Plans for 2027: four Codex sessions on one shared folder (2026-12-24)

- Alex: refresh the four plans for founders (two marketing, two business; forex and prop) for 2027 with four
  Codex sessions on the latest Sol model. Job folder ops `wordpress/plans-2027-2026-12/` (`README.md` there:
  terminals t4j, t4k, t4m, t4n, run folders, what was copied from where). Started 19:31 UTC with
  `tools/codex-lb-run --job <folder> --name plan-<x> --model gpt-6.2-sol --effort high --
  --dangerously-bypass-approvals-and-sandbox "<first message>"`. One job folder for all four: one copy of the
  tools and the brand, each session writes only in its plan folder. Codex loads `AGENTS.md` from the folder.
- **What the codex sandbox profile lacks, and how it was supplied without touching `tools/agent-sandbox`:**
  no PDF tools, no browser, no Perplexity key. (1) Copied into the job folder: Chromium headless shell from
  `~/.local/share/claude-seo/ms-playwright/`, and into `shared/tools/pylib/` the packages playwright, PIL,
  weasyprint with its dependencies (from the claude-seo venv, Python 3.14 like the system's) and pymupdf (from
  the brochure job). `shared/tools/pdf.py` finds both by itself and runs with `/usr/bin/python3`. Tested inside
  the sandbox: HTML to PDF with Chromium and with WeasyPrint, pages to pictures, merge. (2) Perplexity:
  `wordpress/home-redesign-relay/pplx-relay.py`, a background task of the Marketing session, serves
  `<job>/requests/pplx/<session>-<name>.json` through the paced client of the marketing review
  (`review-2026-12/shared/tools/pplx.py`), limit per session (here 100), count kept in
  `~/.local/state/pplx-relay/<job>/calls.tsv`; the key never enters the sandbox. In the sandbox:
  `shared/tools/ask.py <code> "<question>"`. Tested: answered in the sandbox. The internet works in there too.
- Codex 0.178.0: sub-agents are on by default (`multi_agent`), `view_image` reads PNG. The session's own log is
  `<run>/codex/sessions/**/rollout-*.jsonl` (model and effort in `turn_context`).
- At the end: remove each run's key link (`<run>/codex/codex-lb.env`), stop the relay, close the terminals.

### Plans for 2027: what the four sessions cost, and the usage limit (2026-12-24, 20:28 UTC)

- Round 1 (19:31 to 19:58 UTC): all four finished, about 10 to 12 million tokens each (97% cached input, 56k to 67k
  output). Round 2 (from 20:09, after four Opus reviews found the plans rule-clean but manual-like): by 20:28 three
  ChatGPT Plus accounts of the Codex LB pool were at 92 to 100% of their 5-hour window ("You've hit your usage
  limit"), weekly 21 to 38% before, 36 to 53% after. Windows reset 21:29 UTC, 00:07 and 00:25 UTC (25 December).
  imagegen and the Codex relays draw on the same pool, so they are blocked until then as well.
- Why so much: each request carried 370k to 430k tokens of history, much of it page pictures the session had
  looked at. One session (forex business) also failed with "response.create is too large for upstream websocket
  (16.5 MB > 15.7 MB)": too many pictures in the thread.
- `hc send` wraps the text as a message (`<hc from="…">…</hc>`), so "/compact" sent that way is not Codex's
  slash command. Type it with `hc keys <t> / c o m p a c t enter` on an empty input line.
- **For the next job of this kind:** tell the sessions to look at pages as a few small contact sheets, not page
  by page, to compact between phases, and run them one after another unless speed matters more than the allowance.

### Plans for 2027: resumed after the limit and finished (2026-12-24, 21:31 to 22:20 UTC)

- **Result:** all four plans finished after two or three rounds, each re-checked by its own independent Opus reviewer:
  FX marketing 45 pages, prop marketing 58, FX business 59, prop business 55. Final PDFs and the reviews:
  `/srv/incoming/kenmoredesign/review/plans-2027/final/`; sources, research and hand-backs in ops
  `wordpress/plans-2027-2026-12/<plan>/` (`out/` final, `out-v1/`, `out-v2/` earlier editions; reviews in `check/`).
- **Resuming a Codex session that hit the usage limit:** on an empty input line `hc keys <t> / c o m p a c t`, read the
  screen, then `hc keys <t> enter`; after "Context compacted" send the next message with `hc send`. Worked for three
  sessions. The one whose thread was over the 15.7 MB websocket limit compacted too, after three and a half minutes of
  retries.
- **What compacting costs:** the compaction request sends the whole thread uncached (370k to 470k input tokens here):
  about 10% of one Plus account's 5-hour window and 3% of its week, per session. A **fresh session that continues from
  the files** costs about a third of that and needs no old thread: the second FX business session used 11.8M tokens in
  all for the rest of round 2 and a third pass, the fresh prop marketing session 3.1M for its third pass. For a
  follow-up pass, start fresh with a precise brief (which files to read, which points to fix, "change nothing else").
  To carry the old session's knowledge over, copy its own compaction summary (the `compacted` event in its
  `rollout-*.jsonl`) into the job folder, after checking that it holds no key-like text.
- **Codex LB, observed:** right after compaction one session got "502 Bad Gateway: Previous response owner account is
  unavailable; retry later". Its compaction had been served by an account that then reached its limit, and the thread's
  next request was not passed to another account. A fresh session went to an account with room. So: a stuck thread
  waits for its own account's reset, or is replaced by a fresh session.
- **Usage in the end:** six sessions, 149M tokens in all (97% cached input). The account that reset at 21:29 UTC went
  from 0 to 93% of its 5-hour window (resets 02:33 UTC on 25 December) and from 36 to 52% of its week (resets
  2026-12-27 08:20 UTC). The other two stood at 76 to 100% (5-hour, reset 00:07 and 00:25 UTC) and 47 to 53% (week).
  imagegen and the Codex relays share this pool.
- **What the reviews caught that the sessions' own checks did not** (worth putting into the brief next time): links to
  platform vendors' sites in the sources (two of them sell a CRM of their own; now a rule: platform names as plain
  text only, no vendor links); a market recommended although the cited regulator page says the activity is not
  authorised there; a funding headline that the plan's own model contradicted; one platform named eight times;
  closing pages that differed from the brochure's. The first round also read like a controls manual in all four:
  say in the brief that the reader is a founder and that rule 4 (nothing invented) is about facts, not about advice.
- Closed at the end: the Perplexity relay (102 questions answered in round 2, 144 in all: fxm 31, prm 32, fxb 33,
  prb 48), the six terminals, the six key links under `~/.local/state/agent-sandbox/<run>/codex/codex-lb.env`.
- Link test of the four final PDFs (`check/links.py`, one request a second): 189 addresses answer 200; 16 answer 403
  to this server's client (ico.org.uk, help.x.com, nfa.futures.org, bsp.gov.ph, bvifsc.vg, dfsa.ae, sec.gov,
  consumerfinance.gov, fatf-gafi.org, cmegroup.com) and 6 on ftc.gov answer 404, as every ftc.gov address does from
  here. None of these is evidence of a dead link; a person's browser is the test for them.
- The FX business plan got two sentences from the Marketing session itself after its last review (the pool had too
  little left for a session): build, proof and audit run with
  `~/ops/tools/agent-sandbox --profile codex --job <job> -- bash -c 'python3 <plan>/out/src/build.py && …'`,
  so a session's build script never runs outside the sandbox.

## Prop firm web design page on dev, and a session for favicons and the home share image (2026-12-24, late)

- **Prop page (post 5481):** design handed over by the design session; Alex's yes in the build session
  ("Forex web design page build", t4g, job `wordpress/forex-page-dev-2026-12`) at 22:54 UTC: "Yes please build it,
  on dev site." The orchestrator copied the design package (`design/prop-web-design/`) and the branding package
  (`ref/brand/`) into that job folder, widened its `BRIEF.md` ("Second page") and `CLAUDE.md`, took fingerprints
  `before-prop` (23:21 UTC) and page copies (`baseline/seo-before-prop/`). The builder keeps the prop page in its
  own `prop/` folder (build, backup, CHANGES, apply and revert; `prop/revert-dev.sh` must run before
  `revert-dev.sh`, because the prop page uses the forex page's `fwd.css`, `fwd.js` and `fox.svg`). English on dev
  23:23 to 23:29 UTC; orchestrator's check passed
  (`reports/orchestrator-check-prop-english-2026-12-24.md`); go for the ten translations 23:44 UTC.
- The builder wrote English two minutes after saying it would wait for the updated rules. Lesson for briefs: when
  Alex says yes directly in a worker's session, the worker acts on it at once; take the fingerprints before
  answering anything else.
- **The site's translation plugin uses the Codex pool** (`kt_provider` codexlb). After a heavy Codex evening the
  pool can be empty: tell a builder to stop on a usage error, not to retry in a loop.
- **Favicons and share image:** Alex, 2026-12-24: "spin up another session and ask it to put up all the favicons"
  and make his attached picture "the image that appears when the page is shared". Job
  `wordpress/icons-share-image-2026-12/` (rules, brief, tools; brand package and browser copied in, not in git),
  session `agent-run --profile ssh --job … --name icons-share -- claude --remote-control "Favicons and share
  image" --model claude-opus-5-6 --permission-mode auto "<start message>"`, terminal t4r, run
  `20261224-235441-icons-share-2155434`. Stage 0 is read-only; it writes to dev only after the orchestrator's go,
  once the prop translations have ended.
- Found while preparing (2026-12-24, saved pages and dev's options): the site icon is a 57-pixel file of 2020
  (`site_icon` = 2079), no `/favicon.ico`, no manifest; the home page's share image is its featured image 19688
  (`2026/10/home-agentic-night.png`, transparent, not on the redesigned page) in all 11 languages; the SEO plugin
  has no default share image, so the two CRM pages print none; the two web design pages print an SVG; the
  organisation's logo in the structured data is a file of 2021 (`wpseo_titles.company_logo`, attachment 2403).
- The deploy carries the whole dev web root (rsync with `--delete`, a few cache folders left out), the uploads and
  WordPress's tables; live keeps `acf_pro_license`, `wp_rocket_last_base_url`, `fs_active_plugins` and the
  dev-only settings of the last refresh (`kdsites/deploy-dev-to-live.sh`, header and `SYNC_EXCLUDE`).

## Night of 2026-12-24/25: prop page finished on dev, favicons and share image on dev, Fable trial for a plan

- **Prop firm web design page:** ten translations by the site's plugin 23:45 to 00:00 UTC, each complete at the
  first try (the Codex pool had room after all). Orchestrator's final check passed
  (`forex-page-dev-2026-12/reports/orchestrator-check-prop-final-2026-12-25.md`). Open for Alex: clear dev's cache,
  iPhone look, native reading; Chinese headings break inside words (design session). Build session t4g
  ("Forex web design page build") stays open until Alex says otherwise.
- **Favicons and home share image:** session t4r ("Favicons and share image", Opus 5.6, job
  `icons-share-image-2026-12`). On dev since 00:06 to 00:19 UTC: `app/site-icons.php` (filters
  `site_icon_meta_tags` and `get_site_icon_url`), `resources/assets/kdi/` (the brand package's icons, a manifest),
  one entry `'site-icons'` in `resources/functions.php` (md5 now `9f313984…`), attachment 20626
  (`uploads/2026/12/kenmore-design-share.jpg`, Alex's picture with the logo, candidate B, his choice) as featured
  image of the eleven home pages. `/favicon.ico` and `/apple-touch-icon.png` in dev's web root were put there by
  Alex (`sudo install -o www-data -g www-data -m 664 …`): `claude` cannot write the web root's top level
  (`www-data:www-data 2755`). Check passed (`icons-share-image-2026-12/reports/orchestrator-check-2026-12-25.md`).
- Two things learned there: the SEO plugin does not refresh its stored share tags when only `_thumbnail_id`
  changes without a save; adding and deleting `_yoast_wpseo_opengraph-image-id` makes it rebuild that page. And
  dev's image optimiser shrinks uploads to 1000 px: import with `--skip-plugins=robin-image-optimizer`.
- Every page of dev carries a WordPress nonce in a script line (`wp.apiFetch.createNonceMiddleware`) that changes
  by itself twice a day: mask it when comparing saved pages across midnight or noon UTC.
- **On dev now, not deployed, in this order of dependence:** the redesign (home, menus, footer), the forms
  protection, the forex web design page, the prop firm web design page (uses forex files: undo it first), the
  icons and share image. All add one entry each to the shared `resources/functions.php`.
- **Fable trial for the plans:** Alex, 2026-12-25: the Sol-written 2027 plans "read like machine text"; a Fable
  session redoes the forex brokerage business plan first. Session t4s ("Forex business plan (Fable)",
  `claude-fable-5-2`, default sandbox profile, job folder `plans-2027-2026-12`, writes only in
  `fable/fx-business/`), run `20261225-001553-plan-fable-fxb-2177414`; rules for Claude sessions in that folder's
  `CLAUDE.md`, brief `fable/fx-business/BRIEF.md`; Perplexity relay restarted for code `fab` (background task of
  the Marketing session). Decided by Alex: no section on building your own trading platform; MetaQuotes
  (MT4, MT5) and cTrader may be named.

## Night work while Alex is away (2026-12-25, from 01:35 UTC): three plans on Opus, six product pages

- **Alex's two tasks**, typed before he stepped away: (1) redesign six product pages (Prop Firm CRM, Prop Firm
  Dashboard, Affiliate System, Forex CRM, Trader's Room, Multi-Level IB) as tested HTML, Astra and Opus versions,
  the session decides, search first; (2) "Fable did a fantastic job on the business plan, but I wont have enough
  usage to do all 4. Lets hand off the other 3 plans to Opus sessions", and the plans kept as Markdown "where we
  will know where to find it".
- **Plans:** job folder `wordpress/plans-2027-2026-12/`. Fable's forex business plan done 01:46 UTC
  (`fable/fx-business/`, 50 pages); it wrote `fable/STYLE.md` and `fable/BUILD.md` for the others. Opus sessions
  (`claude-opus-5-6`, default profile, Remote Control): t4t "FX marketing plan (Opus)" run
  `20261225-013756-plan-opus-fxm-2259290`, t4v "Prop marketing plan (Opus)" `20261225-013800-plan-opus-prm-2259538`,
  t4w "Prop business plan (Opus)" `20261225-013803-plan-opus-prb-2259801`; briefs `fable/<plan>/BRIEF.md`; codes
  ofm, opm, opb; board `fable/board/`. **The plans as Markdown: `content/` in that folder** (`content/README.md`
  lists the four files and the website pages they are meant for).
- **Product pages:** job `wordpress/product-pages-redesign-2026-12/`, session t4x "Product pages redesign" (Opus 5.6,
  default profile, run `20261225-014348-product-pages-2270648`). Astra through `codex-relay.py` (14 runs, run name
  `codex-take-product-pages`). Search data for the six pages in `ref/seo/` (pulled with the plugin's `gsc_query.py`:
  `claude-seo run gsc_query.py query --domain kenmoredesign.com --days 90 --dimensions query,page --limit 25000 --json`).
  The demo system's login Alex gave for this job is in the job's `.secrets/demo-admin.env` (mode 600, ignored by
  git, written with the Write tool, never on a command line); remove the file when the job is over.
- Background tasks of the Marketing session for these: Perplexity relay (codes fab, ofm, opm, opb), Codex relay for
  the product pages. Older ones still running: the Codex and picture relays of the brochure and forms jobs.
- **Memory ran out (01:50 UTC).** 7.7 GB of RAM, swap full, about 1.4 GB available with seven sandboxed sessions
  open and browser tests running: Claude Code killed every background shell of the Marketing session (the Codex and
  picture relays of the brochure and forms jobs, the Codex relay of the product pages, the Perplexity relay) and
  told it not to restart them unless asked. They stay stopped until Alex says otherwise. One sandboxed Claude
  session costs about 450 MB (about 136 MB of it the `server-pdf` MCP every session loads). Closing finished
  terminals (t4r, t4s, later t4t, t4v, t4w) brought available memory back to about 4.3 GB.
- **Astra without the relay:** the product pages session prepares `codex-take/` (TASK.md, COPY.md, copies of what
  Astra needs) and messages "Astra: <name> ready"; the Marketing session starts one run in its own terminal,
  `codex-lb-run --job …/codex-take --name astra-<pair> --model gpt-6.3-astra --effort high --
  --dangerously-bypass-approvals-and-sandbox "Read TASK.md in this folder and do what it says."`, waits with
  `hc wait`, then closes the terminal and removes the run's key link. Runs: `astra-crm-pair` 01:59 to 02:12 UTC
  (13 minutes, two pages); `astra-room-pair` from 04:35. Results are kept in `design/astra/`.
- **The four plans, readable edition, finished 02:10 UTC:** forex business (Fable, 50 pages), FX marketing (Opus,
  48), prop marketing (Opus, 41), prop business (Opus, 43). PDFs in
  `/srv/incoming/kenmoredesign/review/plans-2027/readable-edition/`; Markdown in the job's `content/`; record in
  `~/marketing/plans/plans-2027.md`. The FX marketing session once ran its build from the wrong folder and
  rebuilt the Sol edition's PDF; restored from git (md5 equal to the copy in the review folder's `final/`).
- **Usage limit of the Marketing session reached 02:12 UTC**, reset by 04:34 UTC. The product pages session had
  stopped at the same time with its state in `STATUS.md`; both went on from the files.
- **Search check of the six pages** (`reports/orchestrator/` in the job): script `seo_check.py` compares each new
  page with today's page and the Search Console rows (which searches' words fell out, phrases, links, outline).
  Rule that came out of it: a new title or H1 must not drop words the page is in the top ten for today (Forex CRM
  keeps its title and H1; Multi-Level IB keeps "module" and "IB CRM"; Prop Firm CRM keeps "prop trading").
- **Six product pages finished as HTML, 05:04 UTC.** Astra runs: `astra-crm-pair` (01:59 to 02:12), `astra-room-pair`
  (04:35 to 04:47), `astra-ib-pair` (04:48 to 04:59), each about 12 minutes for two pages; raw results in the
  job's `design/astra/takes/`, terminals closed, key links removed. The session merged each pair into its own
  pages (`reports/decisions.md`), tested at four widths and as Russian and Arabic test pages, and stopped.
  For Alex: `/srv/incoming/kenmoredesign/review/product-pages-2026-12-25/` and the job's `HANDBACK.md` (eight
  questions). Record: `~/marketing/plans/product-pages-redesign.md`. The session's terminal t4x stays open for a
  second round; the demo login stays in the job's `.secrets/` until the job is over.
- **Lesson for the orchestrator:** before overruling a session on a title or H1, look in
  `~/marketing/PLAN-PHASE-2.md` for an earlier decision on that page. It had asked to keep the Forex CRM H1 and
  withdrew that an hour later on finding S4 (Alex, 2026-11-26: H1 and title start with "Forex CRM").

## A sandboxed session refused sign-in while idle (2026-12-25, 09:17 to 09:28 UTC)

- Herdr reported t4x (product pages, Opus 5.6, default profile) as "blocked (auth)": "Login expired · Please run
  /login", at 09:17 and again at 09:23 UTC (transcript: an automatic "Something went wrong while you were working.
  Please continue" entry each time, answered with `authentication_failed`). The session had been idle since 05:06.
  At 09:26:40 its copy of the sign-in file was rewritten (by the session itself or by Alex; not established), and a
  one-line test sent with `hc send` at 09:28 was answered. No restart was needed.
- **The sign-in is not shared between sandboxes in practice.** `tools/agent-sandbox` binds the single file
  `~/.claude/.credentials.json` read-write, and its header says "so logins stay shared". Checked by inode and date
  only (never the content): `stat -c '%i %y' /proc/<pid of claude>/root/home/claude/.claude/.credentials.json`
  against the host's file. Host: inode 130510. The six sandboxed sessions each saw a different inode (130335,
  130357, 130070, 130218, 130443, 130221), each rewritten today at its own time; the three unsandboxed sessions saw
  the host's. My reading: a session outside a sandbox replaces the file by rename, the bind keeps the old inode, and
  from then on each sandbox renews its own copy. That fits one session being refused while the others "all look
  logged in" (Alex). Why t4x's renewal was refused at 09:17 is not established. A change to `agent-sandbox` needs
  Alex's yes.
- **First step on a "blocked (auth)" notice:** read the end of the session's transcript, then send a one-line test
  with `hc send` before asking Alex to type `/login`. If it stays refused and Alex cannot reach the pane, bring the
  session back in a new sandbox with its conversation (section of 2026-12-20).
- Alex could not find the pane: `hc get t4x --json` showed `cols` 2 (eight terminals share the tab SEO-1 / 1), so
  it was a sliver; later it showed 143. Check `cols` before telling him to type in a terminal.

## The four plan sessions brought back (2026-12-25, 09:43 to 09:45 UTC)

- Alex, 2026-12-25: "what abotu the plans sessions? I dont see them? YOU can bring them in front, i wil login".
  They had been closed after their hand-backs. Brought back with their conversations, the way of 2026-12-20, with
  one script for all four: `wordpress/plans-2027-2026-12/resume/resume-session.sh <session id> "<Remote Control
  name>" <model>` (no start message, so nothing is spent until Alex writes). Terminals and runs:
  t52 `plan-fable-fxb` (Fable, `20261225-094333-plan-fable-fxb-2661498`, id 1dd347bf…), t53 `plan-opus-fxm`
  (`20261225-094422-…-2662477`, id 9b96c699…), t54 `plan-opus-prm` (`20261225-094437-…-2662952`, id abf5b324…),
  t55 `plan-opus-prb` (`20261225-094449-…-2663347`, id cebb892d…). The saved conversations stay in the old runs
  (pruned about 2027-01-08). Each attached to the same Remote Control session as before.
- **Resume dialog:** for a large conversation Claude Code asks "This session is 7h 59m old and 957.1k tokens …
  1. Resume from summary (instant, recommended) 2. Resume full session as-is". Shown for the Fable session only; I
  confirmed option 1 (Alex is short of Fable usage; the full conversation is still in the old run). The three Opus
  sessions resumed in full without the question.
- **New sandboxes had no sign-in problem** (they bind the host's current file).
- **Twelve terminals in one tab:** the new panes were 10, 4, 2 and 2 columns wide. `hc label <t> herdr.tab=<new id>`
  on an adopted terminal did not move its pane within 12 s (`where` stayed "SEO-1 / 1"), so the label was put back.
  Moving a pane to another tab is not possible from here; closing idle terminals is the way, on Alex's word.
- Memory after the four: about 2.4 GB available (about 530 MB a session this time). No further session or browser
  test until some are closed.
- Seen, not changed: t4x, t4d and t4g (sandboxed) show `keep` true, although `agent-run` switches it off (a kept
  terminal comes back as a plain shell after a loss). Who switched it on is not established; ask Alex before
  changing it.

## Download pages of the four 2027 plans (2026-12-25, from 11:30 UTC)

- Alex read the four plans ("they look great") and asked for new content for the four download pages, search first,
  then the pages on dev (his words: `~/marketing/plans/plan-download-pages.md`). Job: `wordpress/plans-2027-2026-12/web/`
  (`BRIEF.md` with the search targets, `seo/gsc-queries.md`, `<plan>/page.md`, `BRIEF-2-BUILD.md`).
- Step 1 (11:44 to 11:50 UTC): each plan session wrote its page's words (about 1,500 each); search changes sent by
  `hc send` and built in. Checks by the orchestrator: numbers against the plan's Markdown by script, names, phrases.
- Step 2 (from 11:52 UTC): t52 (forex business plan session, on Opus since Alex switched it) builds all four pages as
  HTML from the four `page.md` files with one script. Style references copied to `web/ref/style/` (not in git).
- The plan sessions have no ssh, so the pages go on dev through a session that has it (the forex page builder, t4g,
  is the candidate), from `web/HANDOFF.md`. English first, translations only on Alex's word.
- **How the download works on dev** (read 2026-12-25): pages 3531 (forex business), 3391 (prop business), 9242 (forex
  marketing), 9243 (prop marketing), template `template-menu`, content in `post_content` as blocks, titles in Yoast
  fields. The button opens `#contacts-modal4` (`views/partials/footer.blade.php`), form context `pdf_download`;
  `app/actions.php` lines 348 to 371 map the slug in the sender page's address to the SendPulse contact value "PDF"
  (`FX BP`, `PF BP`, `FX MP`, `PF MP`); SendPulse sends the file. New PDFs need the SendPulse emails changed (Alex).
- A lesson: I wrote "10:10 UTC" and "10:15 UTC" into two files without looking at the clock; it was 11:44. Corrected.
  Read `date -u` before writing a time.
- **Stage 1 done, 12:28 UTC:** the four English pages are on dev (posts 3531, 3391, 9242, 9243), built by t4g in
  `forex-page-dev-2026-12/plan-pages/` (template `template-plan-download.blade.php`, `app/kpl.php`, `assets/kpl/`,
  one entry `'kpl'` in `resources/functions.php`; undo rehearsed). Fingerprints `before-plan-pages` (12:01 UTC: dev
  and www the same, so Alex's deploy of 25 December carried everything) and `after-plan-pages-en` (12:32 UTC: www
  unchanged; dev changed only by this build). The download buttons keep today's pop-ups: `#contacts-modal4` on the
  forex pages, `#contacts-modal3` on the prop pages (same form in both; the only code that treats modal3
  differently is `assets/actions-download.js`, whose enqueue in `app/setup.php` is commented out).
- **Alex's go, 2026-12-25, about 14:25 UTC:** "yes, go, translations, using the plugin. (just use opus sub agent)",
  the page count out of the plan links on the two web design pages ("just remove the number of pages"), and "I will
  take care of emails" (the SendPulse switch to the 2027 PDFs is his). Both jobs went to t4g (Opus), brief at the
  end of `forex-page-dev-2026-12/plan-pages/BRIEF.md`.
- **Page counts done, 14:37 UTC:** "…, 80 pages" is out of the business plan link's text in posts 3980 and 5481 and
  their ten translations each (22 posts, edited directly, no translation job; hashes of 3980 and 5481 set by hand;
  way back `plan-pages/page-counts/pagecount.py revert`, dry run only). Checked by me on the 22 served pages against
  copies from before: one string differs on each. Both pages are live, so www gets this with the next deploy. A
  private page (26) and a draft (4047) still say "80 pages"; not public, left.
- **Stage 2 done, 14:48 to 15:44 UTC:** 40 plugin jobs, one at a time, about a minute each, and one second run
  (Persian of 9242). Checked by me on the 40 served pages against English: same elements and classes, same heading
  order, six buttons with the right pop-up, every figure present (French and Russian write "18 000"), links in the
  page's language, new title and description, `lang` and `dir`. Fingerprint `after-plan-pages-s2` (16:22 UTC): www
  unchanged in files, posts, meta and terms; dev changed in 13 theme files plus `functions.php`, 66 posts (4 English
  and 40 translated plan pages, 22 web design pages), their template, Yoast title and description rows, six
  `_kt_source_hash` rows and two revisions' `footnotes` rows. Pictures of a sample in the review folder,
  `dev-translations/`.
- **What a kenmore-translate job writes** (read in `kenmore-translate.php` on dev, lines 528 to 539 and 747 to 751):
  translated title, text, excerpt, and the Yoast title and description when the English post has them. The builder
  reports that the page template row came over with the job too (not checked by me in the code).
- **Deploy and `_kt_source_hash`:** `kdsites/deploy-dev-to-live.sh` step 4 imports dev's tables into live and
  rewrites `dev.kenmoredesign.com` to `www`. A page whose text holds a full dev address then has another hash on
  www than the one stored on dev, and its next normal save queues ten translations. The four English plan pages
  each hold one such address (the old cover picture's tag kept in the text). Open with Alex: take that tag out
  (share picture into Yoast's own field) or work the four hashes out again after the deploy.
- **Options on dev:** `wp_rocket_settings` and `wpseo` changed between 12:32 and 16:22 UTC; neither the builder nor
  I wrote them. dev's page cache folder `wp-content/cache/wp-rocket/` was emptied at 14:18:40 UTC (folder time),
  which fits a cache clear in wp-admin; who did it is not established.
- **A worker's input box:** after a turn Claude Code shows a suggested next message in the input box; `hc read`
  cannot tell it from typed text (t4g showed "wait for the translations, and change it to "the plan""). It is gone
  when the next turn starts. When a box is not empty, do not `hc send`: a cross-session message (SendMessage to the
  session's Remote Control name) starts the turn and leaves the box alone. `notify_when_idle` is refused for
  Remote Control sessions; a background `hc wait` does that job.
- Review folder: `/srv/incoming/kenmoredesign/review/plan-download-pages-2026-12-25/` (`out/` built HTML, `pictures/`,
  `words/`, `dev/` my pictures of the served pages at 1440 and 390, `page-count/`, `dev-translations/`).
- **Evening of 2026-12-25: three last changes before the deploy, and the fox rule.** Alex, about 17:20 UTC: yes to
  the 2027 covers as share pictures, "the plan" in the pop-up, translations fine, long titles stay; and the mascot
  rule: the fox with the smirk (fox kit) is the normal mascot, the pixelated block fox only stands for a bot, an
  automated or an AI function. About 17:45 UTC, on the plain smirk head: "the same one that is in the footer... make
  him read plan. Maybe exclaim: "I should have read this earlier!"". Built on dev by the Opus builder (t4g), jobs C
  to F of `forex-page-dev-2026-12/plan-pages/BRIEF.md`, done 18:37 UTC:
  - Share pictures: media items 20709 to 20712 (`uploads/2026/12/kenmore-*-plan-2027-share.jpg`, 1200 x 630; made
    by me from the covers, source in `plan-pages/incoming/share/source/`), `_yoast_wpseo_opengraph-image` and
    `-image-id` on the 44 plan posts, the old cover's `<img>` tag out of the 44 texts, `_kt_source_hash` of 3531,
    3391, 9242, 9243 set again. The four English texts now hold no kenmoredesign.com address at all, so the marks
    fit on www after the deploy's address change. The method is the favicon job's Part C, which came through the
    noon deploy correctly (www's `/forex-solutions/forex-crm/` prints its share picture with www's address).
  - Pop-up: the two title strings of `#contacts-modal3` and `#contacts-modal4` in the shared
    `partials/footer.blade.php` (dev md5 `e5c6b4ee…`; differs from www's in exactly these two lines). New theme
    sentences in `kt_theme_strings` / `kt_string_i18n`: the pop-up's sentence and the fox's line, each translated by
    the plugin's worker with the list set to the new sentence only (jobs `kt_translate_strings` 377677 to 377686
    for the pop-up). zh 方案, ko 플랜, ja プラン can also mean a package or price plan; left.
  - Fox: `assets/kpl/fox.svg` (md5 `79409c84…`, 200 x 278) drawn with the kit's rig, which runs from the command
    line: `node -e "const K=new Function(fs.readFileSync('kenmore-fox.js','utf8')+';return KenmoreFox;')(); K.svg({...K.defaults, pitch:0.6, …},{id,size})"`.
    `app/kpl.php` prints `<div class="kpl-foxsay"><p class="kpl-bubble">…</p><img class="kpl-fox" …></div>`; the
    line is theme text, the posts did not change. The other foxes on the site (`fwd/fox.svg` chat avatar,
    `kdm/site/kd-fox-corner.svg` footer) are the smirk fox already.
  - My check, 18:36 to 18:44 UTC: 44 pages past the cache against the 16:20 copies, 0 findings (scripts in the
    session scratch `s3/`); marks, fields, jobs read from the database; `build/` equals dev; fingerprint
    `after-plan-pages-s3` (18:42 UTC): www unchanged; dev against www is 13 new theme files, `functions.php`, the
    footer template, 66 pages, four media items, the two `kt_` options and the usual dev/www option differences
    (`wpseo` differs only in `home_url` and Yoast's own `last_known_no_unindexed`).
  - Seen in dev's nginx error log at 18:02 UTC: an outside address asked dev for `/.docker/config.json`,
    `/.aws/credentials`, `/.ssh/id_rsa`; all refused by rule. Ordinary scanning; nothing of ours.
  - Lessons: an Opus subagent (Agent tool, model opus) drew the fox in five minutes from a tight brief while the
    builder worked; a class name in a markup contract must be checked against the style sheet first (`kpl-say`
    was taken; and a lone class loses against `.kpl-end p`). I guessed a time stamp again (18:10 for 18:07) and
    corrected it: `date -u` first.

## Clearing the board (2026-12-26, 13:05 to 13:20 UTC): plans live, brochure closed, product pages on hold

- **Alex, about 13:00 UTC:** "business plans done and deployed. you can close the related opus/fable / codex
  sessions." / "the crm / TR / expansions pages are on hold, we will work on them later to not mess with google
  rankings, have them take notes, remmeber everything in GIT notes, we will resume is in some weeks and you can close
  them as well." / "Brochure redesign done and deployed. Take notes we may need them if we work on it in the future."
  / "keep the Marketer Automations session, Iwill need it now."
- **Closed** (`hc kill`, then `hc rm`): t52 to t55 (the four plan writers) and t4g ("Forex web design page build",
  the builder of the plan pages) at 13:09 UTC; t4x ("Product pages redesign") at 13:13 after its notes; t4c
  ("Brochure redesign") at 13:16. Available memory went from about 3.0 GB to 5.4 GB. No Codex terminal was open;
  the two `codex app-server` processes are Codex's own daemon (since 2026-12-17), not a session.
- **Left open:** t3d ("Facts, GMP, Partner Outreach"), t3m (nick-advisor), t4d ("Contact forms and web design
  pages"): Alex did not name them. t3v is in the tab "ops" and not this session's. **"Marketer Automations
  (email,hermes,whatsapp)"** is a Remote Control session that `ListAgents` shows and `hc ls` does not: it is not a
  terminal of this Herdr, so nothing here can close it. To map a terminal to its session name: `hc get <t> --json`,
  fields `title` and the `--remote-control` argument.
- **Plan pages are live:** deploy by Alex on the evening of 2026-12-25; check and fingerprint in `kd-site.md` (entry
  of that date) and `~/marketing/plans/plan-download-pages.md`.
- **Product pages on hold:** the way back is `wordpress/product-pages-redesign-2026-12/RESUME.md` (written by the
  session on request, plus a section by the orchestrator: start line, where the copies came from). Nothing of the
  job is on dev or www. The six pages as www served them on 2026-12-25 went into git (`git add -f`,
  `ref/current/*.html`); the raw Search Console file stays out (4 MB, to be pulled again). The demo login stays in
  the job's `.secrets/` for the resume. Do not touch these six pages on dev or www until Alex resumes the job; the
  reason is their Google rankings. Roadmap item 11 (Forex CRM page after the core update) is the same question.
- **Brochure closed:** the job folder's `README.md` is the way back in (how to change it, the start line for a new
  session); final line added to its `STATUS.md`. Where the brochure is in use was not said; no brochure file is
  under www's uploads. Open: tracking tags on its links, `FACTS.md` following its wording.
- **Asking a Remote Control session for hand-over notes worked in four minutes:** one cross-session message that
  names the file, lists what must be in it, and says the session is closed afterwards. `hc wait` returned early
  once while the session was still working; check `hc get` and the file before acting. The session's input box
  showed a suggested message ("send me the six files here"): `SendMessage`, not `hc send`.
- **Roadmap file:** `~/marketing/roadmap.json` keeps one task per line by hand. Writing it back with `json.dump`
  rewrites the whole file; change the lines, or rebuild only the `todo` lists and keep unchanged lines byte for byte.
- The relays stay stopped. The uncommitted files of `forms-webdesign-2026-12/` belong to its open session and were
  left alone.

