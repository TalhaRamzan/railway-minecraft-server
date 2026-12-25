# Minecraft Java Server (Paper / Fabric) on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/minecraft-server-2)

A Minecraft Java Edition server on Railway in one click: Paper by default (fast, plugin support), Fabric with one
variable, your world on a persistent volume, and a public TCP address your friends can join.

> **Unofficial community template.** Not affiliated with Mojang, Microsoft, PaperMC or the
> [itzg/docker-minecraft-server](https://github.com/itzg/docker-minecraft-server) project.

The Railway notes behind this template (no autopause, use Serverless, connect through the TCP proxy) are also
in the image's own docs: [Deployment → On Railway](https://docker-minecraft-server.readthedocs.io/en/latest/misc/deployment/#on-railway).

**Image:** `itzg/minecraft-server:2026.12.0` pinned by digest
`sha256:a24eddcd8030a3d1debf24ab0a569203838481abf77bcf8225c9ee4254b066b1` (Java 25). Default game version: **Paper 26.3**
(the newest Paper release marked stable). Updated Dec 2026.

## Deploy

1. Click **Deploy on Railway** and type `TRUE` in **EULA** (you accept the [Minecraft EULA](https://aka.ms/MinecraftEULA)).
2. Wait ~1 minute. The server address is in the `Minecraft` service → Settings → Networking → **TCP Proxy**,
   for example `maglev.proxy.rlwy.net:53827`. Add it as a server in Minecraft (Multiplayer → Add Server).
3. **Turn on sleeping to save money (recommended):** `Minecraft` service → Settings → Deploy →
   **Serverless** → on. Railway templates cannot switch this on for you.

**Which Railway plan?** Minecraft needs at least **1 GB of RAM**. It runs on the 30-day **Trial** (1 GB per service)
and on **Hobby**. The **Free** plan allows only 0.5 GB per service, which is not enough for any current Minecraft
server: the logs then say `Minecraft is NOT started: this service has only ... MB of RAM`. The template sizes Java
to the RAM your plan gives (about half of it, at most 2 GB), so it does not crash on a small plan.

## Sleeping (Serverless): pay only while people play

With Serverless on, Railway stops the server after about 10 minutes with nobody connected. The world stays on the
volume. The next time someone joins, Railway starts it again: **the first join attempt after a sleep times out;
wait ~40 seconds and join again.** Tested on Railway: slept after ~15 minutes idle, woke on the first connection
and answered after ~45 seconds.

(The image's own "autopause" does not work on Railway, because it needs raw network access; it is off.)

## Cost

| Usage | RAM | Rough cost / month |
|---|---|---|
| Serverless on, ~2 h of play per day | ~2.5 GB while running | **~$2–5** |
| Serverless on, ~6 h per day | ~2.5 GB while running | ~$6–12 |
| Always on (Serverless off) | ~2.5 GB | ~$25–30 |

Railway bills RAM at about $10 per GB-month plus CPU while the server runs. Lower `MEMORY` (for example `1G`) for
1–3 players, raise it (`4G`) for mods or more players. Set a usage limit in your Railway workspace to be safe.

## Settings (variables on the `Minecraft` service)

Defaults live in the start command, so every one of these is optional:

| Variable | Default | What it does |
|---|---|---|
| `EULA` | (required) | `TRUE` = you accept the Minecraft EULA (`yes` also works) |
| `SERVER_TYPE` | `PAPER` | `PAPER`, `FABRIC`, `VANILLA`, `PURPUR`, `FORGE`, `NEOFORGE`, `MODRINTH`... (itzg `TYPE`) |
| `MC_VERSION` | `26.3` | Game version, e.g. `1.21.11`, `26.2`, `LATEST` |
| `MEMORY` | automatic: ~48% of the service RAM, max `2G` | Java heap. Set it (e.g. `4G`) to override |
| `MAX_PLAYERS` | `10` | |
| `DIFFICULTY` / `MODE` | `normal` / `survival` | |
| `MOTD` | `A Minecraft server on Railway` | Server list text |
| `VIEW_DISTANCE` / `SIMULATION_DISTANCE` | `8` / `6` | Lower = less CPU/RAM |
| `ONLINE_MODE` | `TRUE` | Keep `TRUE` (only real accounts can join) |
| `WHITELIST`, `ENFORCE_WHITELIST`, `OPS` | unset | e.g. `WHITELIST=Steve,Alex`, `OPS=Steve` |
| `TZ` | `UTC` | |

Any other [itzg variable](https://docker-minecraft-server.readthedocs.io/en/latest/variables/) also works
(note: use `SERVER_TYPE` / `MC_VERSION` instead of `TYPE` / `VERSION`, which the image pre-sets).

**Changing `MC_VERSION` to a newer version upgrades the world, and worlds cannot be downgraded.** Back up first.

## Mods and modpacks

- Fabric: `SERVER_TYPE=FABRIC` (then put mods in `/data/mods`, or use `MODRINTH_PROJECTS=fabric-api,lithium`).
- Modrinth modpack: `SERVER_TYPE=MODRINTH`, `MODRINTH_MODPACK=<slug or URL>`, and raise `MEMORY` to `4G`+.
- Paper plugins: `PLUGINS` (URLs) or `MODRINTH_PROJECTS`.

## Console and admin

- Railway → `Minecraft` → Logs shows the console.
- RCON is enabled inside the container (`RCON_PASSWORD` is generated). Run commands with Railway's shell:
  `railway ssh -s Minecraft` then `rcon-cli op Steve`.

## Backups

The world is on the volume mounted at `/data`. Turn on Railway volume backups: `Minecraft` → Settings → Backup
Schedule (daily/weekly).

## Local test

`docker-compose.yml` runs the same image and start command (`start-command.txt`): `docker compose up -d`, then join
`localhost:25565`.

## License

The files in this repository are MIT licensed. Minecraft is a trademark of Mojang/Microsoft; by deploying you accept
the Minecraft EULA. itzg/docker-minecraft-server is Apache-2.0.
