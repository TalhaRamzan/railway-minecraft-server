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

## 2026-12-26: health 0% on the publish page, fixed (Trial/Free RAM)

- Symptom: the first real deploy (1 deploy / 1 active) showed health 0%.
- Cause, reproduced on a fresh marketplace deploy with the service limited to **1 GB** (Railway Trial limit):
  `MEMORY=2G` + Aikar flags = `-Xms2G -Xmx2G`, the container is OOM-killed, `mc-server-runner ... exitCode -1`
  in a loop. Hobby (8 GB per service) was fine, so earlier tests on Hobby never saw it.
- Also tried: 667M heap at 1 GB still OOM-killed (JVM native overhead); 480M OK. At **0.5 GB** (Free plan) Paper 26.3
  fails at any heap (228M: `OutOfMemoryError: Java heap space`; with Aikar flags the JVM does not even start:
  `SurvivorRatio (32) must be less than or equal to ...`).
- Fix (start command, template updated in the composer, live config verified equal to `start-command.txt`):
  if `MEMORY` is unset, read `/sys/fs/cgroup/memory.max`, heap = 48% (min 200M, max 2048M), Aikar flags only when
  heap >= 1 GB. Under 900 MB: no crash loop, it prints "Minecraft is NOT started: this service has only N MB of RAM..."
  every 5 min. Wrong `EULA`: same, prints the EULA message instead of exiting (no crash loop). `EULA` accepts
  TRUE/YES/Y/1.
- Results (fresh deploys from `minecraft-server-2`, EULA=TRUE):
  - 1 GB: heap 457M, Done in 9-28 s; 512 force-loaded chunks via RCON (more than one player at view distance 8),
    tick ~2 ms, no OOM for 3+ min; diamond block placed, redeploy, block still there. PASS
  - 0.5 GB: clear "NOT started" message, deployment SUCCESS, no restart loop. PASS (expected: Free plan unsupported)
  - Hobby (8 GB): heap 2048M + Aikar flags (same as before), Done in 8 s, Server List Ping via TCP proxy
    "Paper 26.3, 0/10". PASS
  - EULA=no: message, no crash; EULA=true + MEMORY=3G override: heap 3G, Done in 9 s. PASS
  - Test projects deleted; only enthusiastic-liberation left.

## 2026-12-28: full re-test at 1 GB (Trial)

- Fresh deploy from `minecraft-server-2` with EULA=TRUE, then 1 GB / 2 vCPU + new deployment.
- Log: "Container RAM limit: 999997440 bytes, Java heap set to 457M", Done in 8.5 s. Server List Ping through the TCP
  proxy: "Paper 26.3, 0/10". PASS
- RCON: 256 chunks force-loaded. Generating them in one command froze the main thread for 10 s and Paper's watchdog
  printed a thread dump ("THIS IS NOT A BUG OR A CRASH"); the server carried on, TPS 19.9-20.0, MSPT ~0.5 ms avg. No
  OutOfMemory / kill. PASS (the watchdog dump comes from the extreme test command, not normal play)
- Diamond block placed + save-all, redeploy: block still there ("Test passed"), TPS 20.0. PASS
- Test project deleted.

## 2027-01-01: update image 2026.12.0 -> 2026.12.2

Template `minecraft-server-2`: image changed in the composer to `itzg/minecraft-server:2026.12.2` (digest-pinned), applied.
- Fresh deploy from the template with EULA=TRUE, then 1 GB / 2 vCPU + new deployment: SUCCESS.
- Log: "Container RAM limit: 999997440 bytes, Java heap set to 457M", "Resolving type given PAPER", Done in 14.6 s. PASS
- Server List Ping through the TCP proxy: "Paper 26.3, 0/10". PASS
- RCON (temporary proxy): diamond block placed + save-all, new deployment (Done in 11.5 s), block still there
  ("Test passed"), TPS 20.0. PASS
- Logs: no OutOfMemory / ERROR / Exception. Test project deleted.
