# jenny

Always-on Mac mini, tailnet `100.85.194.92` (`jenny.tail768f53.ts.net`). It runs Codex LB and has the iPhone with the support WhatsApp permanently attached (controlled with `iph`). Not commissioned: ops has no SSH login, and work there is done by Claude running on jenny. Items marked *(reported)* come from that session or from Alex and were not checked from ops.

## Set up 2026-12-28

README on jenny (run, pause, uninstall, logs): `/Users/jenny/jenny-watch/README.md`.

### A. Daily WhatsApp keep-alive
- **Why:** WhatsApp logs out linked devices when the phone's app is unused for about 14 days, which takes the bridge on matrix down. Evidence is in [matrix.md](matrix.md), "WhatsApp bridge and the idle phone".
- **What was asked for:** a LaunchAgent that opens both WhatsApp apps on the iPhone every day (one is bridged now, the second will be), confirms each one loaded, and visits only safe chats. Never client chats (read receipts), never sends anything.
- **If it stops working:** macOS notification and a terminal warning after 48 h without success for either app. No Telegram.
- **State:** works by hand and through launchd *(reported)*. WhatsApp (Adil's account): 73 s in front, own "My notes" chat opened. WA Business (Kenmore Design): 62 s, tabs only, no safe chat chosen.
- **Schedule:** 04:30 local, retries every 3 h until 22:30; waits while the phone is in use.
- **Limits:** `iph` cannot enter a passcode, so after a phone restart (for example an iOS update) someone must unlock it by hand. A reboot of the Mac is untested, and the macOS notification was sent but not confirmed on screen.
- **Which linked device is the bridge:** very likely "Other device" in WA Business, last active 2 Oct. The bridge's account name is Kenmore Design and it was paired 2026-10-02 15:07 UTC. **Do not remove it from Linked Devices**; the old date there does not mean it is dead.

### B. Remote login alerts
- Telegram message from Jenny's bot when someone connects by SSH or Screen Sharing, Alex's own logins included.
- **Live Screen Sharing alert confirmed by Alex 2026-12-28.** An earlier login (22:54 UTC) was also delivered, read back from the log *(reported)*.
- Sent by Jenny's Hermes bot to Alex's Telegram. Restarts after a crash and queues alerts while offline *(reported)*.
- Untested: SSH (it is off), real failed logins, Apple Account Screen Sharing. Not covered: Parsec. Alerts start at login, not at boot.

### C. Network exposure
- **Goal (Alex):** reachable from the local network and Tailscale only, never from the public internet. LAN access is fine.
- Seen from ops over the tailnet: open 88, 443, 2455 (Codex LB), 5000, 5900 (Screen Sharing), 7000, 8443; closed 22, 80, 445, 548, 3283. Only common ports were tried. This does not show whether anything is public.
- **From the internet:** 17 TCP ports tried on jenny's public address from ops, 2026-12-28 23:34 UTC, including every port in this section; none answered. UDP and other ports were not tried.
- On jenny *(reported)*: Funnel off, no public IPv6, router does not answer UPnP, SSH off, macOS firewall off; no AnyDesk, TeamViewer, Chrome Remote Desktop, cloudflared, ngrok or SSH tunnels.
- LAN and Tailscale: 88, 5000/7000 (AirPlay), 5900, 8642 (Hermes API, key), 8123 ("super-racer" test page, no login), 17500 (Dropbox), 49166. Tailscale only: 443/2455 (Codex LB), 8443 (Nick's plan page, no login), 9119 (Hermes dashboard), 2465 (pplx2api).
- **Parsec hosting was on**, which lets people in through Parsec's own servers whatever the ports say. Alex is dealing with Parsec and super-racer himself (2026-12-28).
- Proposed, not applied: a firewall rule dropping new connections from non-private addresses on Ethernet and Wi-Fi. Any such change must keep Codex LB reachable over Tailscale: matrix and kd-site use it.

## Codex LB: 5.6 models gone, 2026-12-28
- From 18:13 UTC the LB's model list no longer had `gpt-5.6-terra` and `gpt-5.6-sol`: OpenAI retired them for ChatGPT sign-ins. Accounts and LB healthy *(reported)*. Requests fail with 503 `no_plan_support_for_model`, which reads like an account problem but is not one.
- Each LB API key has its own model allow-list, so a model change needs **both** the calling app and the key updated. A model missing from the key gives 403 `model_not_allowed`.
- Effect on the Support Hub: [matrix.md](matrix.md), "Translation outage 2026-12-28".

## Open
- [ ] Check that `phone_last_seen` in the bridge database moves after a run (needs a root window on matrix).
- [ ] Alex: Parsec and super-racer.
- [ ] Alex: decide on the firewall rule, and on a safe internal chat for WA Business.
- [ ] Hermes configs on jenny still named `gpt-5.6-terra` when last reported.
