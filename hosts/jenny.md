# jenny

Always-on Mac mini, tailnet `100.85.194.92` (`jenny.tail768f53.ts.net`). It runs Codex LB and has the iPhone with the support WhatsApp permanently attached (controlled with `iph`). Not commissioned: ops has no SSH login, and work there is done by Claude running on jenny. Items marked *(reported)* come from that session or from Alex and were not checked from ops.

## Set up 2026-12-28 (work still finishing on jenny)

### A. Daily WhatsApp keep-alive
- **Why:** WhatsApp logs out linked devices when the phone's app is unused for about 14 days, which takes the bridge on matrix down. Evidence is in [matrix.md](matrix.md), "WhatsApp bridge and the idle phone".
- **What was asked for:** a LaunchAgent that opens both WhatsApp apps on the iPhone every day (one is bridged now, the second will be), confirms each one loaded, and visits only safe chats. Never client chats (read receipts), never sends anything.
- **If it stops working:** macOS notification and a terminal warning after 48 h without success for either app. No Telegram.
- **State:** built and running *(reported)*. The first launchd run was holding off because the phone had just been used, due about 23:27 UTC. **Result not seen yet.**

### B. Remote login alerts
- Telegram message from Jenny's bot when someone connects by SSH or Screen Sharing, Alex's own logins included.
- **Live Screen Sharing alert confirmed by Alex 2026-12-28.** An earlier login (22:54 UTC) was also delivered, read back from the log *(reported)*.
- SSH alert: no test reported. Port 22 was closed when checked from ops that day.

### C. Network exposure
- **Goal (Alex):** reachable from the local network and Tailscale only, never from the public internet. LAN access is fine.
- Seen from ops over the tailnet: open 88, 443, 2455 (Codex LB), 5000, 5900 (Screen Sharing), 7000, 8443; closed 22, 80, 445, 548, 3283. Only common ports were tried. This does not show whether anything is public.
- **Findings pending.** Any firewall change must keep Codex LB reachable over Tailscale: matrix and kd-site use it.

## Codex LB: 5.6 models gone, 2026-12-28
- From 18:13 UTC the LB's model list no longer had `gpt-5.6-terra` and `gpt-5.6-sol`: OpenAI retired them for ChatGPT sign-ins. Accounts and LB healthy *(reported)*. Requests fail with 503 `no_plan_support_for_model`, which reads like an account problem but is not one.
- Each LB API key has its own model allow-list, so a model change needs **both** the calling app and the key updated. A model missing from the key gives 403 `model_not_allowed`.
- Effect on the Support Hub: [matrix.md](matrix.md), "Translation outage 2026-12-28".

## Open
- [ ] Keep-alive: result of the first launchd run, for both apps.
- [ ] Check that `phone_last_seen` in the bridge database moves after a run (needs a root window on matrix).
- [ ] Network findings, then Alex's decision on any change.
- [ ] LB key `MATRIX`: allow `gpt-6.1-terra` and `gpt-6.1-sol`.
- [ ] Add the paths of the scripts, logs and README on jenny once reported.
