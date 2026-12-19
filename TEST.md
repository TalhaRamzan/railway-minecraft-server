# Test log

## 2026-12-18: first build (itzg 2026.12.0, Paper 26.3)

Local (docker-compose.yml):
- Found: the image pre-sets `TYPE=VANILLA` / `VERSION=LATEST`, so `${TYPE:-PAPER}` never applied. Fixed by using
  `SERVER_TYPE` / `MC_VERSION` as our variables. After the fix: "Resolving type given PAPER", Paper 26.3, Done in 15 s. PASS
- RAM ~2.6 GB with MEMORY=2G.

Railway source project:
- TCP proxy: Server List Ping through `*.proxy.rlwy.net` returns "Paper 26.3, 0/10". PASS
- itzg autopause: FAILS on Railway (knockd cannot attach to `railnet0`, no raw sockets). Disabled.
- Railway Serverless instead: deployment went SLEEPING ~15 min after the last connection; the first ping
  woke it, answered after ~45 s; world loaded from the volume ("Preparing level world"). PASS
- Serverless is not stored in the template (composer has no toggle), so README step 3 tells users to enable it.

Template (draft eycvVS):
- Only input: `EULA` (required, with description). Deploy test with EULA=TRUE: SUCCESS, Paper 26.3 up, ping via
  TCP proxy OK. Test project deleted. PASS
- Published 2026-12-18 as `minecraft-server-2`.
- Deep check (2026-12-20, fresh marketplace deploy with EULA=TRUE): "Resolving type given PAPER", Paper 26.3 jar
  downloaded, RCON on 25575, Done in 43 s; Server List Ping through the TCP proxy (`*.proxy.rlwy.net`) ->
  "Paper 26.3", 0/10, MOTD "A Minecraft server on Railway". Redeploy: no re-download, world loaded from the volume,
  Done in 13 s; no errors. Test project deleted. PASS
