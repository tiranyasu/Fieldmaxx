# Silkyrealm server app: design

Date: 2026-12-10. Status: draft for the owner's approval.
Mockups: https://claude.ai/artifact/VJGQBNKzo9jzpGyVZ9qi9S (Home, Console, Players).

## Why

The owner runs the Silkyrealm Minecraft server on PebbleHost. PebbleHost's panel is Pterodactyl underneath. The panel is ugly and clunky, hard to navigate, and its console input is the worst part: on a phone you can't see more than about 20 characters of what you type. The owner wants:

1. **Their own control app** with a clean, iOS-style look (glass panels over colour, the feel of Apple's Liquid Glass; inspired by it, not a copy of Apple's assets), easy to navigate, and comfortable on a phone.
2. **Claude connected to the server**, as a connector in the Claude app they already pay for. No separate API bill. Claude should be able to do anything the app can: restart the server, run commands, add/edit/delete files, and work out why the server lags.

Success: the owner stops opening PebbleHost's panel for day-to-day work, and can say to Claude "why is it lagging?" or "restart it" and have it done.

## Goals

- One person uses it: the owner. Phone first, works fine on a laptop.
- Screens: Home (status, power, live stats, who's online, console preview), Console, Players, Files, Backups.
- Console where the whole command is always visible (box grows to several lines), with command history and tap-to-reuse recent commands, and no slash needed.
- A Claude connector (remote MCP server) with the same powers as the app.
- Lag diagnosis using spark, which is already installed on the server.
- Free to run (Cloudflare Workers free plan, for one user), little to maintain.

## Non-goals (first version)

- Other users, staff accounts, roles.
- Scheduled tasks, databases, startup/egg settings, sub-users, server transfer. They can come later; the API supports them.
- An AI chat inside the app (that would need a paid API key).
- Replacing the Silkyrealm website or touching its Worker.

## Anti-goals (would make it a failure even if it works)

- The PebbleHost key reachable by anyone else: in the web page, in a chat with Claude, in the repo, or in logs.
- Anyone who finds the address being able to control the server (the connector must require the owner's login).
- Claude changing things (deleting files, stopping the server, restoring a backup, running commands) without the owner's permission. Agreed with the owner: the Claude app asks before each tool that changes things, and the owner may loosen that per tool in Claude's connector settings. That setting is the owner's to choose; the Worker doesn't add a second confirmation step.
- The app breaking the Discord whitelist flow (see Silkyrealm notes below).
- A monthly bill.

## Constraints and facts

- **Server:** Silkyrealm, Paper 26.4 (build 53 at last note), Java 25. Plugins include the owner's Silkyrealm plugin (which now contains Whitelist, Carry, Trade, Map sketch and Quiet moves as parts), DiscordSRV, Skript, EssentialsX and spark. Source and notes: the `tiranyasu/silkycodex` repo (many branches; `codex/silkyrealm` holds the main plugin).
- **Panel API:** Pterodactyl's Client API (`/api/client/...`) with a client API key the owner creates in the panel (Account Settings → API Credentials). Checked 2026-12-10: `https://panel.pebblehost.com/api/client` answers with Pterodactyl's own `401 AuthenticationException` JSON, so the Client API is open to customers there. Not yet checked: the console websocket, which needs a real key (the build's first step, below).
- **What the key can reach:** in standard Pterodactyl a client key reaches every server on the account, and its only extra limit is by IP address, which doesn't work from Cloudflare Workers (no fixed outgoing IPs). PebbleHost may offer a per-server choice when creating the key; if so, the owner picks only Silkyrealm. Either way (my call): at setup the app lists the servers the key can reach, the owner picks Silkyrealm, and the Worker only ever calls that one server. The setup page says plainly what the key can reach.
- **Live console:** Pterodactyl gives a short-lived token and a Wings websocket URL (`/api/client/servers/{id}/websocket`). Wings checks the `Origin` header against the panel's address, so a browser on another site can't connect directly: the Worker must relay it, sending the panel's origin. The token expires every few minutes and must be refreshed on the `token expiring` event.
- **Browser can't call the panel directly** (cross-site requests are normally refused, and the key must not be in the page). All calls go through the Worker.
- **Silkyrealm website:** `silkyrealm.com` already runs on Cloudflare Workers (repo `tiranyasu/silkyrealm-website`), so the owner has a Cloudflare account and already deploys with Wrangler.
- **Whitelist:** the Silkyrealm Whitelist part keeps the vanilla whitelist in step with Discord. It only ever removes entries it added itself; entries added by hand are left alone. Adding or removing players from the app counts as "by hand". That's fine, but the Players screen should say a removal from the app doesn't touch the player's Discord link.
- **Player list:** Pterodactyl has no player list. Online players come from a Minecraft server-list ping (Workers can open TCP sockets) or from the `list` command's console reply. Note that the Whitelist part hides waiting players from the server-list sample, so `list` is the more complete source.

## Approaches considered

- **A. Its own Cloudflare Worker on the owner's existing account (chosen).** One Worker serves the app, holds the key, relays the console, and is the Claude connector, all behind the owner's login. Cloudflare provides ready-made pieces for remote MCP servers with OAuth (`agents` SDK, `@cloudflare/workers-oauth-provider`). Should fit the free plan for one user. Same deploy flow the owner already uses. The owner chose it for being the least effort.
- **B. Inside the existing website Worker.** Less setup, but puts the server-control key in the same program as the public website and its whitelist code. Rejected.
- **C. A small always-on server (a VPS).** Simplest for the live console, but costs a few dollars a month and needs upkeep. Rejected: the owner wants no bill and no chores.
- **Dropped: a plugin on the Minecraft server itself.** If the server crashes or stops, the app and Claude go down with it and can't restart it.

## The design

### One Worker, four parts

Name `silkyrealm-panel`, at `panel.silkyrealm.com` (my call). silkyrealm.com's DNS is on Cloudflare (nameservers `fred`/`khloe.ns.cloudflare.com`), so a custom domain on the Worker works if the zone is in the same account as the website, which it should be; otherwise a `workers.dev` address.

1. **The app** (static files served by the Worker): installable to the iPhone home screen (web app manifest, icons, full-screen), so it feels like an app.
2. **The app's API** (`/api/...`): a small, fixed set of routes that call the Pterodactyl Client API with the stored key. No general pass-through: each route maps to one Pterodactyl call, so the app can't be tricked into calling anything else.
3. **The console hub**: a Durable Object that holds one Wings websocket while anyone is listening (the app or a Claude tool call), refreshes its token, keeps the last ~1,000 console lines, and fans lines out to the app over its own websocket. It closes the Wings connection a while after the last listener leaves.
4. **The Claude connector** (`/mcp`): a remote MCP server behind OAuth, so adding it in Claude opens the owner's login page.

### Login and secrets

- **First run:** the app opens a setup page where the owner sets a password and pastes the panel address and the PebbleHost client API key directly into their own app. The key never passes through a chat, the repo or the person building it. It's stored encrypted in the Worker's storage, with the encryption key as a Worker secret generated at deploy time. Setup locks itself once done; changing the key later needs the password.
- **Signing in:** password (stored as a slow hash), giving a long-lived, http-only, same-site session cookie (30 days), with sign-in attempts rate-limited. My call: a password now; passkeys (Face ID) are a later improvement.
- **Claude:** the OAuth login page is the same sign-in, followed by an "Allow Claude to control Silkyrealm?" page. Tokens can be revoked from the app's settings ("Disconnect Claude").

### What Claude can do (MCP tools)

Each tool maps to the same API routes as the app. Tools that change things are marked as such (`readOnlyHint: false`, plus `destructiveHint` where they can lose data or stop the server), so the Claude app asks the owner before using them by default; read-only tools are marked read-only. The owner can change any tool's permission in Claude's connector settings.

Every tool call Claude makes is recorded (time, tool, what it was asked to do, result) and the last 200 are listed in the app's Settings under "What Claude did" (my call: cheap, and it lets the owner check up on Claude).

- `server_status`: state, uptime, CPU, memory, disk, network, players online.
- `power`: start, stop, restart, kill. Stop, restart and kill are destructive.
- `run_command`: sends a console command and returns the console lines that follow it, for a few seconds or until output settles. Marked as changing things and destructive, since any command can (`stop` included), so it gets the same approval as `power`. Its description tells Claude to use `power` for starting, stopping and restarting.
- `read_console`: recent lines, with optional search and a filter (warnings, errors, chat, joins).
- `list_files`, `read_file`: browse and read (text files, with a size limit).
- `write_file`, `create_folder`, `rename_or_move`, `delete_files`: change files. Destructive.
- `list_backups`, `create_backup`, `restore_backup`, `delete_backup`: restore and delete are destructive.
- `players`: who's online, the whitelist, the ban list, operators (from `whitelist.json`, `banned-players.json`, `ops.json` and `list`).
- `lag_report`: one call that gathers what's needed to explain lag: CPU/memory, `spark tps` and `spark health` output, recent "Can't keep up" warnings and errors, and players online. For deeper checks Claude can run `spark profiler` through `run_command`; spark's full report is a web link the owner can open, which Claude can't read in depth, so Claude works from spark's text summaries.

The connector also gives Claude a short description of the server (Paper version, main plugins and what they do) so its lag advice fits Silkyrealm.

### The app's screens

The look follows the mockups: dark colour backdrop, frosted-glass cards and a floating glass tab bar; Inter type; white text that passes contrast on the glass.

- **Home:** status and uptime, server address with copy, Start/Restart/Stop (Stop asks to confirm), CPU/memory/players/disk cards, who's online, last few console lines.
- **Console:** live log with colour by type and filters (All, Chat, Warnings, Errors), search, a command box that grows as you type and keeps the whole command visible, history (up arrow on a keyboard, chips on a phone), suggestions for common commands and online player names.
- **Players:** Online / Whitelist / Banned. Tapping a player: Message, Teleport, Game mode, Kick, Ban, Op. Each runs a console command and shows the reply.
- **Files:** folder browser, a text editor for config files (YAML, JSON, properties, Skript), upload, rename/move, delete with confirm.
- **Backups:** list, create, download, restore (confirm with the backup's name), delete.
- **Settings:** sign out, change password, change the panel key, disconnect Claude, and "What Claude did" (the log above).

### Testing

- Worker routes and the console hub tested against a fake Pterodactyl API and a fake Wings websocket (recorded shapes from the API docs).
- The app tested in a headless browser at phone size against the same fakes.
- The connector tested with an MCP client: OAuth sign-in, each tool, and that destructive tools are marked.
- Nothing is run against the live server without the owner's go-ahead. After deploy, the owner tries it for real.

### Deploying

The Worker is deployed with Wrangler to the owner's Cloudflare account, using a Cloudflare API token limited to Workers (and the domain's routes). The token is entered in a secure form, never in chat, or the owner runs the one deploy command themselves. The code lives in a new private GitHub repo, `tiranyasu/silkyrealm-panel` (pending the owner's OK to create it); this design moves there once it exists.

**First step of the build (my call):** deploy the smallest working piece first (setup page, sign-in, and a status call plus a console websocket check against the real server, read-only) and have the owner run setup with their real key. That proves the key and the console websocket work through PebbleHost before the rest is built. If the websocket is refused, the console falls back to sending commands through the API and reading recent output from the server's `logs/latest.log` through the files API.

## Left to the builder

- The front-end stack (keep it small and fast; the Worker side is TypeScript).
- Exact console colouring rules and how `run_command` decides output has settled.
- How the player list combines the ping and `list`.
- Durable Object storage details, and confirming they're available on the free plan (if not, the fallback is to open the Wings websocket from the Worker only while the Console screen is open or a tool call needs it, without a shared hub).
- Icons and app-icon design within the mockups' look.
