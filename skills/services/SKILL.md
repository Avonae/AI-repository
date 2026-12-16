---
name: services
description: "Catalog of self-hosted services on server zxc - location, access, deploy, user's names for them. Read before any request naming a service, container, *.filinkov.org host or the server. Names: server, zxc, Docker, containers, Mealie, recipe bot, channels bot, posts bot, Instagram bot, reels stats, n8n, workflows, downloader, Trivy, security alerts, ZenMoney, zenmoney-web, finances, money, dashboard, Dynacat, monitoring, Checkmate, WUD, Apprise, Matrix, Obsidian, Quartz, Syncthing, Jellyfin, Sonarr, Radarr, LazyLibrarian, Prowlarr, Seerr, media search bot, avernole_bot, PocketID, Tinyauth, Traefik, Cloudflare tunnel; сервер, докер, контейнеры, мили, рецепты, бот рецептов, бот каналов, бот для постов, бот статистики, статистика рилсов, нейтан, н8н, автоматизации, воркфлоу, даунлоадер, уязвимости, триви, дзенмани, финансы, деньги, расходы, траты, бюджет, счета, дашборд, динакат, мониторинг, аптайм, чекмейт, вуд, эпрайз, уведомления, матрикс, обсидиан, кварц, синктинг, джеллифин, фильмы, сериалы, книги, подписки, бот поиска, сонарр, радарр, лейзи, проулар, сир, покет айди, трафик, туннель."
---

# Services catalog

Read the entry for the service the user names. Use the paths and access methods below; do not search the disk for them again.
If a fact here turns out wrong, fix this file in the same turn.

## Common layout

- "Сервер" / "на сервере" always means `zxc` (hostname `zxc.filinkov.org`). On zxc run commands locally; from another machine prefix them with `ssh zxc.filinkov.org`.
- Paths `~/github/<repo>` below are the server clones (user ubuntu). On the desktop the clones live in `~/Sync/github/<repo>`.

- Ansible playbooks run from the Linux desktop, not from the server: `cd ~/Sync/github/ansible-playbooks && git pull && ansible-playbook <playbook>` (`ansible-playbook` is on PATH). Commits made in the server clone reach the desktop through `git pull`.

- Docker apps: `/opt/docker/apps/<name>/docker-compose.yml`, one compose project per app. `docker compose ls` lists them.
- Public access: Cloudflare tunnel (`cloudflared`, token-based, hostnames set in the Cloudflare dashboard) and Traefik (`Host(...)` labels). Domain: `filinkov.org`.
- Public hostnames are often behind Cloudflare challenge or SSO (`pocketid`, `tinyauth`). From the server, use the localhost port or `docker exec`.
- Files under `/opt/docker/apps/*/data`, `trivy-scan`, `traefik/acme`, `matrix/secrets` are root-only. Root commands go to the user through the `avonae-agents:notify` skill, section "Root requests".

## Mealie (recipes)

- Aliases: мили, милли, рецепты, книга рецептов.
- Container `mealie`, compose `/opt/docker/apps/mealie/`, data `/opt/docker/apps/mealie/data` (root-only).
- API: `http://127.0.0.1:9000`. Public UI: `https://eda.filinkov.org` (Cloudflare challenge: MUST NOT call it from scripts).
- API calls: use the wrapper `/opt/mealie-bot/mealie METHOD /api/path` (adds base URL and token from `/opt/mealie-bot/.env`). Example: `/opt/mealie-bot/mealie --jq '.items[].slug' GET '/api/recipes?search=борщ'`. Food search: `/opt/mealie-bot/mealie foods <words>`.
- Recipe link: `https://eda.filinkov.org/g/home/r/<slug>`.

## Mealie bot (recipe bot in Telegram)

- Aliases: бот рецептов, рецептный бот, мили-бот.
- Answers the "Рецепты" topic of a family Telegram chat; n8n receives messages and runs Claude in the bot folder.
- Dev clone: `~/github/mealie` (user ubuntu, remote `Avonae/mealie`). Edit and commit only there; read its `HANDOFF.md` before any change.
- Production: `/opt/mealie-bot` (root-owned, runs as user `mealiebot`). MUST NOT edit it by hand: the Ansible role `roles/mealie_bot` in `~/github/ansible-playbooks` (branch `dev`) deploys it.
- Deploy: push to `main` in `~/github/mealie`, set `mealie_bot_version` to the new commit SHA in `roles/mealie_bot/defaults/main/main.yml`, then run `ansible-playbook test_playbooks/mealie_bot.yml` from the desktop (see "Common layout"; real runs need the user's permission each time).
- Rules for the bot: `CLAUDE.md`, state: `HANDOFF.md`, n8n workflow export: `n8n/workflow.json`, `n8n/live.json`.
- Media from Telegram: `/opt/docker/apps/n8n/files/mealie` (cron deletes files older than 7 days).
- Helpers: `video` and `profile` call the `downloader` container (`127.0.0.1:8000`).

## Downloader (media downloader)

- Aliases: даунлоадер, качалка.
- Container `downloader`, `127.0.0.1:8000` (`/info`, `/download`, `/health`, `/bulk`, `/post_stats`): yt-dlp and gallery-dl over HTTP for the recipe bot, the channel posts bot, the Instagram stats bot and n8n.
- Bulk jobs (`/bulk`) write ZIP and CSV files to `/opt/docker/apps/downloader/files/bulk`; they are deleted after `downloader_bulk_ttl_hours` (336 h, 14 days).
- Ansible role `roles/downloader` in `~/github/ansible-playbooks` (branch `dev`); MUST NOT edit `/opt/docker/apps/downloader` by hand. Secrets (cookies, Instagram proxy) live in the gitignored `roles/downloader/vars/main.yml`.
- Instagram goes through a static ISP proxy and a dedicated account; other sites go direct.
- Details, checks, cookie refresh and proxy change: Basic Memory note `projects/downloader` in project `claude-knowledge`. Read it before any change.

## Instagram bot (profile download and reels stats)

- Aliases: бот статистики, статистика рилсов, инстаграм-бот, бот для инсты, instagram bot.
- Telegram bot, container `instagram-bot` (Python, `bot.py`), compose `/opt/docker/apps/instagram-bot/`. Allowed Telegram ids: 50021989, 6861334003, 319777230.
- A profile link: download (ZIP of reels/posts), stats (CSV: views, likes, comments, reposts, music, caption), transcription of reels, or all at once, for a period. A post link: stats, transcript or both.
- Calls the downloader: `/bulk` (start), `/bulk/<job>` (status, polled every 30 s), `/bulk/<job>/stop`, `/post_stats`. Stats CSVs are sent as Telegram files; archives as links.
- Archives are served by `instagram-bot-files` (Angie) at `https://download.filinkov.org/<job>/<user>.zip`, behind tinyauth.
- Ansible role `roles/instagram_bot` in `~/github/ansible-playbooks` (branch `dev`; code and tests in `files/`). MUST NOT edit `/opt/docker/apps/instagram-bot` by hand. Bot token: gitignored `roles/instagram_bot/vars/main.yml`.
- Dialogs live in memory: a restart drops running dialogs and their progress watchers.

## Channels bot (Telegram channel monitor)

- Aliases: бот каналов, мониторинг каналов, channel monitor.
- Lives in n8n: workflow "Channel monitor", id `chMonitorHourly01`, hourly. Related workflows: "Sites monitor" `sitesMonitor01`, "Pages monitor" `T9nMS7HJHFLiA0PK`, "Companies monitor" `companiesMon01`, "Feed monitor" `DvEBjcMuievBWpXL`.
- Repo: `~/github/telegram-bot-checking`, remote `Avonae/telegram-bot-checking` (workflow exports in `n8n/`, extractor in `extract/`, state and next steps in `HANDOFF.md`). Read `HANDOFF.md` before any change.
- Production: `/opt/jobs-bot` (root-owned), runs as user `jobsbot` over SSH: chat `run.sh`, "Extract" `extract/run.sh`. Deploy steps: `HANDOFF.md`, section "Deployment".
- Data files: `/opt/docker/apps/n8n/files/channels-monitor/` (`channels.csv`, `state.json`, `filter.json`, `searches.json`, `pages.csv`, `boards.csv`, `sites-state.json`).
- Reads channels through the `telegram-api-server` container. Sends matches to bot @Automaaaate_bot, chat 50021989.
- Names, messages and notes for this bot MUST stay neutral (no words that reveal the topic).

## Posts bot (publishes to a Telegram channel)

- Aliases: бот для постов, бот постов, постинг в канал, channel poster.
- n8n-only, no repository and no LLM: workflow "Бот для постов в канал", id `3bZRO5O2UKWtLtJE`. The live workflow is the source of truth; `n8nbackup` holds only an automatic export.
- Allowed senders: Telegram ids 50021989 and 113664834. A photo, video or album is copied to the channel; an Instagram/TikTok/X link goes through the `downloader` container.
- Uses `$env.CHANNEL_BOT_TOKEN` and `$env.CHANNEL_CHAT_ID`. On success it reacts 👌 and replies with the channel post link (node `Reply link`); on failure it replies with the error and notifies 50021989 about other senders.
- Network errors on the send nodes (`Copy message`, `Copy album`, `Send files`) go to `Retry state` → `Wait retry` (3 s) → `Check channel` (`messages.getHistory` on `telegram-api-server`) → `Decide` → `Next`. `Decide` looks for a channel post after the user's message with the same media types; found → link reply, missing → resend (up to 3 attempts), history unreadable → error without retry.
- Change it through the n8n public API (see the n8n section): export, edit the JSON, `PUT`, then `activate`.

## n8n (automation)

- Aliases: нейтан, эн-эйт-эн, н8н, автоматизации, воркфлоу.
- Containers `n8n`, `n8n-runner`, `postgres`; compose `/opt/docker/apps/n8n/`. Public: `n8n.filinkov.org`.
- Shared files for workflows: `/opt/docker/apps/n8n/files/` (mounted into the container).
- List workflows: `docker exec n8n n8n list:workflow`. Export: `docker exec n8n n8n export:workflow --id=<id>`.
- Deploy a workflow change without a restart. MUST NOT `docker restart n8n` for it: that kills running executions. Older handoff notes that ask for a restart are outdated.
  1. Load the JSON: `docker cp` + `n8n import:workflow --input=<file>`, or the public API `PUT /api/v1/workflows/{id}`.
  2. Activate through the public API of the running instance: `POST /api/v1/workflows/{id}/deactivate`, then `POST /api/v1/workflows/{id}/activate`. The CLI (`import:workflow`, `publish:workflow`) only writes the database: the running n8n does not register the new webhooks, and a Webhook trigger answers 404 until this step (checked on n8n 2.46.4).
  3. Check: `GET /api/v1/workflows/{id}` shows `active: true`, and the n8n log has no `webhook ... is not registered`.
- Public API: `http://localhost:5678/api/v1/` from inside the container, header `X-N8N-API-KEY`, key in `/home/ubuntu/.config/n8n-api-key` on zxc. BusyBox `wget` in the container has no PUT: use `node -e` with `fetch`, and pass the key with `docker exec -e`, never in the command line output.
- Example: `K=$(cat ~/.config/n8n-api-key); sudo docker exec -e K="$K" n8n node -e "(async()=>{for(const a of ['deactivate','activate']){const r=await fetch('http://localhost:5678/api/v1/workflows/<id>/'+a,{method:'POST',headers:{'X-N8N-API-KEY':process.env.K}});console.log(a,r.status)}})()"`.
- Ansible example: role `media_search_bot` in `ansible-playbooks` (import via CLI, activate via the API, key read from the host file).
- `n8n execute` does not work (collides with the running instance on port 5679). Test via a temporary webhook copy; see `~/github/telegram-bot-checking/HANDOFF.md`, section "Testing".
- Execution data: table `execution_data`, container `postgres`, database `n8n`, user `n8ndatabaseuser`.
- Webhooks from the host: resolve the `n8n` container IP (see `/usr/local/sbin/trivy-scan`).

## Media subscriptions (Sonarr, Radarr, LazyLibrarian, search bot)

- Aliases: подписки, бот поиска, найди фильм, радарр, книги, лейзи, lazylibrarian.
- Trackers only report releases; nothing is downloaded. Sonarr (series), Radarr `radarr.filinkov.org` (movies), LazyLibrarian `books.filinkov.org` (books). Indexers come from Prowlarr. Seerr sends requests to Sonarr and Radarr.
- Ansible roles in `~/github/ansible-playbooks`: `radarr`, `lazylibrarian` (settings in `config.ini`, edited only while the app is stopped), `arr_stack_setup` (all links between the apps, Prowlarr indexers, notifications), `media_search_bot`. Change settings through these roles, not in the web UI. Design: `openspec/specs/media-*` (after archive) or `openspec/changes/media-subscriptions/`.
- No host ports: call the APIs by container IP on `cloudflare_network`. Keys: `<ApiKey>` in `/opt/docker/apps/<app>/config/config.xml` (Sonarr, Radarr, Prowlarr), `.main.apiKey` in Seerr `config/settings.json`, `api_key` in section `[API]` of LazyLibrarian `config/config.ini`. Radarr logs: `/opt/docker/apps/radarr/config/logs/radarr*.txt` (times in Asia/Tbilisi).
- Blackhole: grabs land as files in `/opt/docker/apps/<app>/data/blackhole` (sonarr, radarr, lazylibrarian). Many indexers give only magnet links, so the Sonarr and Radarr "Torrent Blackhole" clients have `saveMagnetFiles: true` and write `.magnet` files next to `.torrent` ones. A grab notification with an empty folder means that setting is off. Whether LazyLibrarian writes a file for a magnet release is not checked yet. A monthly root cron deletes old `.torrent` and `.magnet` files.
- Search bot @avernole_bot: n8n workflow `mediaSearchBot01`, Telegram webhook `https://n8n.filinkov.org/webhook/media-search-bot` with a secret token. Listens only in topic 1360 of the family chat `-1002475459498` and in private chats of 50021989 and 113664834. Items requested from the topic get the tag `family`. Env in the n8n container: `MEDIA_BOT_TOKEN`, `MEDIA_BOT_WEBHOOK_SECRET`, `SEERR_API_KEY`, `LAZYLIBRARIAN_API_KEY`. Deploy: role `media_search_bot` (see the n8n section for the activation step).
- Notification routing through Apprise (key `apprise`): untagged URL goes to the private chat 50021989, tag `family` goes to topic 1360. Sonarr and Radarr have two On Grab connections: "Apprise" (item tag `private`, no Apprise tag) and "Apprise family" (item tag `family`, Apprise tag `family`). An Auto Tagging rule puts `private` on every item without `family`, at add or refresh. LazyLibrarian sends On Snatch to `apprise://apprise:8000/apprise?tags=family`. Prowlarr On Grab is off, so a grab is reported once, by the app that grabbed it.

## Vulnerability tracking (Trivy)

- Aliases: уязвимости, сканер, сканер уязвимостей, триви, security alerts.
- systemd `trivy-scan.timer` daily at 04:30 Asia/Tbilisi, runs `trivy-scan.service` → `/usr/local/sbin/trivy-scan`.
- Scans the image of every running container (HIGH, CRITICAL, fixed only), posts findings to the n8n webhook `security-alerts`.
- Telegram alerts (node "Alert filter") go out only for images reachable without Cloudflare Access (cloudflared, traefik, synapse, MAS, lk-jwt, syncthing, n8n: CRITICAL or KEV/EPSS) and for images that parse untrusted content (downloader, telegram-api-server, flaresolverr: KEV/EPSS only). All other images are still stored in the tables but never alert.
- Exposure: almost every `*.filinkov.org` host is behind Cloudflare Access (Google login, country rule). Without Access: `m.filinkov.org` (Synapse) and `mas.filinkov.org`. Host ports: SSH 23080, Syncthing 53131.
- App dir `/opt/docker/apps/trivy-scan` (root-only; reports in `out/reports`, payload `out/payload.json`).
- n8n side: workflows "Security alerts" `secAlertsFlow0001` and "Security alerts tables" `secAlertsTables01`.
- Host OS check: "Security alerts" runs daily at 12:00 Tbilisi over SSH as user `secscan`. Its key has a forced command (`pro security-status --format json; /usr/local/bin/reboot-cves`), so the command set in n8n is ignored. `reboot-cves` (role `security-scan` in `~/github/ansible-playbooks`) lists the CVEs fixed by packages waiting for a reboot, with their Ubuntu priority. n8n sends the reboot alert only for high/critical/unrated CVEs or a kernel update.
- Status: `systemctl status trivy-scan.service`, `journalctl -u trivy-scan.service`. Manual run needs root.

## ZenMoney (finances)

- Aliases: дзенмани, финансы, деньги, расходы, траты, доходы, бюджет, счета, транзакции.
- Any question about money, spending, income, budgets or accounts MUST start with the `zenmoney-web` container.
- Container `zenmoney-web`, public UI `fin.filinkov.org`. Updated by `zenmoney-web-update.timer`.
- Data: SQLite `/app/data/zenmoney.db` in the container, synced every 15 minutes (`sync_state.server_timestamp`). Read-only query from the desktop: `ssh zxc.filinkov.org "docker exec -i -w /app zenmoney-web node -" < script.js` with `require('better-sqlite3')('/app/data/zenmoney.db',{readonly:true})`. Plain `ssh zxc` does not resolve.
- Bank reconciliation rules: Basic Memory note `projects/zenmoney-reconciliation` in project `claude-knowledge`. Read it before any reconciliation.

## Other Docker containers

| Container (compose) | What it is | Access | Aliases |
|---|---|---|---|
| `wud` | What's Up Docker: image update checks | wud.filinkov.org | вуд, обновления контейнеров |
| `checkmate`, `checkmate-mongodb`, `checkmate-capture` | Uptime monitoring | mon.filinkov.org, 127.0.0.1:52345 | чекмейт, мониторинг, аптайм |
| `apprise` | Notifications to Telegram (skill `avonae-agents:notify`) | apprise.filinkov.org | эпрайз, уведомления |
| `telegram-api-server` | TelegramApiServer (MTProto user API) for n8n | internal :9503 | телеграм апи |
| `matrix` project: `matrix`, `matrix-mas`, `matrix-postgres`, `matrix-lk-jwt`, `matrix-element` | Matrix Synapse, auth service, Element web | m.filinkov.org, mas.filinkov.org | матрикс, элемент |
| `element-admin` | Matrix admin UI | element-admin.filinkov.org | админка матрикса |
| `obsidian` | Obsidian in a browser. Uses config folder `.obsidian-server` (Override config folder, stored in app localStorage), without waypoint, obsidian-linter, syncthing-integration | obs.filinkov.org | обсидиан, заметки |
| `syncthing` | File sync | sync.filinkov.org, port 53131 | синктинг |
| `free-games-claimer` | Claims free games (Epic etc.) | egs.filinkov.org | бесплатные игры |
| `sonarr` | TV series manager (see "Media subscriptions") | sonarr.filinkov.org | сонарр, сериалы |
| `radarr` | Movie manager (see "Media subscriptions") | radarr.filinkov.org | радарр, фильмы |
| `lazylibrarian` | Book manager (see "Media subscriptions") | books.filinkov.org | лейзи, книги |
| `prowlarr` | Indexer manager | prowlarr.filinkov.org | проулар, индексеры |
| `seerr` | Media requests | seer.filinkov.org | сир, запросы фильмов |
| `flaresolverr` | Cloudflare challenge solver for indexers | internal :8191 | |
| `pocketid` | OIDC / passkey SSO | pid.filinkov.org, 127.0.0.1:1411 | покет айди, SSO |
| `tinyauth` | Auth proxy in front of apps | tinyauth.filinkov.org | тайни-аус |
| `traefik` | Reverse proxy | traefik.filinkov.org | трафик |
| `cloudflared` | Cloudflare tunnel | none | туннель |
| `docker-socket-proxy` | Restricted Docker API for other containers | internal :2375 | |
| `dynacat` | Dashboard (role `roles/dynacat` in `~/github/ansible-playbooks`) | dash.filinkov.org, internal :8080 | дашборд, дэшборд, динакат |
| `quartz` | Static site from the vault folder `share/` | notes.filinkov.org | кварц, сайт заметок |
| `jellyfin` | Media server | jf.filinkov.org | джеллифин, фильмы |
| `mealie-videos` | Angie static server for recipe videos (role `roles/mealie`) | internal :80 | |

Jellyfin lives outside `/opt/docker/apps`: compose `/opt/jellyfin/compose.yaml`, started by the oneshot systemd unit `jellyfin.service` (`docker compose up -d`). Folders without a running container in `/opt/docker/apps`: `FlareSolverr`, `docker-3proxy`, `homarr`, `homepage`, `uptime-kuma-api`.

## Obsidian vault backup

- Aliases: бэкап хранилища, бэкап обсидиана, vault push.
- `obs.filinkov.org` is the server copy. On the Linux desktop the vault is local at `~/Sync/Obsidian-vault`: read and edit notes there, not through the server.
- n8n workflow "Vault push" runs hourly. It logs in over SSH with a forced-command key and runs `/opt/obsidian-git/vault-push.sh`.
- The script commits the Syncthing vault `/opt/docker/apps/syncthing/config/obsidian_vault` as user `ubuntu` and pushes to `Avonae/Obsidian-vault` (branch `main`) with the deploy key `~/.ssh/gh_obsidian_vault`.
- Ansible role `roles/obsidian_git` in `~/github/ansible-playbooks`, playbook `obsidian_git.yml`. MUST NOT edit `/opt/obsidian-git` by hand.
