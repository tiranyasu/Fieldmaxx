# Silkyrealm server app Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A Cloudflare Worker that gives the owner a phone-first, glass-styled control app for the Silkyrealm Minecraft server on PebbleHost, and the same powers to Claude as a connector.

**Architecture:** One Worker (`silkyrealm-panel`). Static Preact app served as Worker assets; `/api/*` routes and the MCP tools both call one shared services layer, which talks to PebbleHost's Pterodactyl Client API with the stored key. Two SQLite Durable Objects: `Store` (config, sessions, login limits, Claude's activity) and `ConsoleHub` (one relayed Wings console websocket, line buffer, command capture). `@cloudflare/workers-oauth-provider` wraps the Worker so `/mcp` needs an OAuth token issued after the owner signs in.

**Tech Stack:** TypeScript; Cloudflare Workers + Durable Objects (SQLite) + KV; `agents` 0.35.1 (`createMcpHandler` from `agents/mcp/server`) with `@modelcontextprotocol/server` 2.4.0 and `zod` ^4; `@cloudflare/workers-oauth-provider` 1.4.2; Preact 11 + Vite 8; Vitest; `@playwright/test` 1.63.0 (matches the preinstalled Chromium); wrangler 4.172.

**Spec:** `docs/superpowers/specs/2026-12-10-silkyrealm-panel-design.md` (in this session also at `/home/user/Fieldmaxx/silkyrealm-panel/docs/superpowers/specs/`). Mockups: https://claude.ai/artifact/VJGQBNKzo9jzpGyVZ9qi9S

## Global Constraints

- Project folder: `/home/user/silkyrealm-panel` (git). Remote: private `tiranyasu/silkyrealm-panel`, which the owner creates (this session's GitHub access can't); commit locally until it exists, then attach it with `add_repo` and push. Copy the spec and this plan into `docs/superpowers/` in Task 1.
- One user, the owner. No accounts or roles.
- The PebbleHost key is never sent to the browser, logged, committed or put in chat. Stored only AES-GCM-encrypted in `Store`, with the `ENCRYPTION_KEY` secret.
- The Worker only ever calls the one server identifier chosen at setup. Every panel path is built by `PanelClient` from that id; there is no pass-through route.
- Panel URL must be `https://` (plain `http://` only when `ALLOW_HTTP_PANEL` is `"1"`, which only the `test` environment sets). The Wings websocket is opened with `Origin` set to the panel URL's origin.
- Console commands: rejected if they contain `\r`, `\n` or NUL, or are empty or over 4000 characters. Player names must match `/^[A-Za-z0-9_]{1,16}$/`. Player actions use `minecraft:`-namespaced commands so EssentialsX doesn't change the output.
- MCP tool annotations: read-only tools `readOnlyHint: true`; every other tool `readOnlyHint: false`; `destructiveHint: true` on `power`, `run_command`, `write_file`, `rename_or_move`, `delete_files`, `restore_backup`, `delete_backup`. `create_folder` and `create_backup` only add things, so they are `destructiveHint: false` (MCP's meaning of the hint); Claude still asks before them because they aren't read-only. `run_command`'s description tells Claude to use `power` for start/stop/restart.
- Every MCP tool call is logged to `Store` (time, tool, input truncated to 500 chars, ok, one-line summary); the last 200 are kept and shown in Settings.
- Free plan: Durable Objects use `new_sqlite_classes`. `ConsoleHub` closes the Wings socket 60 s after the last app socket or tool call, so it doesn't stay awake.
- Passwords: PBKDF2-SHA256, 100,000 iterations (the Workers maximum), 16-byte salt. Session cookie `__Host-sr`: HttpOnly, Secure, SameSite=Lax, Path=/, Max-Age 2592000 (30 days); only its SHA-256 is stored.
- Sign-in limit: 5 failures per IP per 15 minutes, then 429 with the wait time.
- Non-GET `/api/*` requests with an `Origin` header that isn't `PUBLIC_URL`'s origin get 403.
- First setup needs the one-time `SETUP_CODE` secret; once configured, setup routes return 409.
- `wrangler.jsonc`: `compatibility_date` `2026-12-10`, flags `nodejs_compat` and `global_fetch_strictly_public`; `ALLOW_HTTP_PANEL` and `TEST_RESET` exist only under `env.test`. `env.test` overrides `compatibility_flags` to `["nodejs_compat"]` only, because the strictly-public flag can stop the Worker reaching the fake panel on `localhost`.
- Look: the mockups. Dark backdrop `#0b1626` with blurred colour blobs (`#2563eb`, `#7c3aed`, `#10b981`); glass = `rgba(255,255,255,.13)` + `backdrop-filter: blur(26px) saturate(180%)` (with `-webkit-` prefix) + 1px `rgba(255,255,255,.22)` border + inset top highlight + `0 10px 30px rgba(0,0,0,.28)` shadow; cards radius 24–28 px; floating tab bar 64 px tall, radius 32. Fonts: `-apple-system, BlinkMacSystemFont, "Segoe UI", Inter, sans-serif` and `ui-monospace, "SF Mono", Menlo, monospace` (no web fonts). The spec and mockups say Inter; on an iPhone the system font is San Francisco, the real iOS typeface, which suits the owner's iOS look better and needs no download (my call, reported at hand-off). Text contrast ≥ 4.5:1. Touch targets ≥ 44 px. Icons are inline stroke SVGs, never emoji.
- Wording in the app: plain, friendly English, no jargon (the owner's preference).
- Commits end with:
  `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>` and `Claude-Session: https://claude.ai/code/session_01JZ7QjJsQbvknrVaY4rGGcC`. No model IDs anywhere else.
- Nothing is run against the live server without the owner's go-ahead (Tasks 6 and 11 are the only live steps).

## Review Focus

1. A command, message or player name containing a newline or extra words (`kai\nstop`, `kai stop`) must be refused, never sent as a second command. Test: Task 3 (`refuses multi-line commands`), Task 7 (`refuses bad player names`).
2. Someone who finds the address before the owner has set it up must not be able to claim it. Test: Task 2 (`setup needs the setup code`, `setup is locked once done`).
3. The Wings token expires every ~10 minutes and sockets drop; the console must carry on by itself. Test: Task 4 (`refreshes the token before it expires`, `reconnects after the socket drops`).
4. The server being offline or stopping while the app or Claude needs the console must give a clear "server is offline" answer within 5 s, not hang. Test: Task 4 (`run answers offline quickly`).
5. Huge or binary files (a 50 MB log, a `.mca` region file) must be refused with their size, not loaded. Test: Task 7 (`refuses large and binary files`).

---

### Task 1: Project skeleton, crypto helpers and test harness

**Files:**
- Create: `package.json`, `tsconfig.json`, `tsconfig.app.json`, `wrangler.jsonc`, `vite.config.ts`, `vitest.config.ts`, `playwright.config.ts`, `.gitignore`, `.dev.vars.test`, `README.md`
- Create: `src/worker/index.ts`, `src/worker/env.ts`, `src/worker/http.ts`, `src/worker/crypto.ts`
- Create: `src/app/index.html`, `src/app/main.tsx` (placeholder "Silkyrealm" page)
- Create: `test/fake-panel/server.mjs`, `test/harness.ts`, `test/integration/global-setup.ts`, `test/e2e/global-setup.ts`, `test/integration/helpers.ts`
- Test: `test/unit/crypto.test.ts`, `test/unit/config.test.ts`, `test/integration/health.test.ts`

**Interfaces:**
- Produces:
  - `interface Env { ASSETS: Fetcher; STORE: DurableObjectNamespace<Store>; CONSOLE: DurableObjectNamespace<ConsoleHub>; OAUTH_KV: KVNamespace; ENCRYPTION_KEY: string; SETUP_CODE: string; PUBLIC_URL: string; ALLOW_HTTP_PANEL?: string; TEST_RESET?: string }` (`src/worker/env.ts`; the DO classes are added in Tasks 2 and 4).
  - `src/worker/http.ts`: `json(data: unknown, status = 200, headers?: HeadersInit): Response`, `fail(status: number, message: string): Response` (body `{ error: message }`), `readJson<T>(req: Request, maxBytes = 65536): Promise<T>` (throws `HttpError(400|413)`), `class HttpError extends Error { status: number }`.
  - `src/worker/crypto.ts`: `hashPassword(pw: string): Promise<string>` (format `pbkdf2$100000$<saltB64>$<hashB64>`), `verifyPassword(pw: string, stored: string): Promise<boolean>`, `encryptText(plain: string, keyB64: string): Promise<string>` (format `v1.<ivB64>.<ctB64>`), `decryptText(blob: string, keyB64: string): Promise<string>`, `randomToken(bytes = 32): string` (base64url), `sha256Hex(text: string): Promise<string>`, `timingSafeEqual(a: string, b: string): boolean`.
  - Fake panel: `startFakePanel(opts?: { port?: number }): Promise<{ url: string; close(): Promise<void> }>`. Its state holds `apiKey = "ptlc_test_key"`, `servers = [{ identifier: "abcd1234", name: "Silkyrealm" }, { identifier: "ffff0000", name: "Other server" }]`, and fields later tasks extend. Unknown key → Pterodactyl's `401 {"errors":[{"code":"AuthenticationException","status":"401","detail":"Unauthenticated."}]}`. Tests run in other processes, so they reach that state over HTTP: `GET /__test/state` → snapshot (`commands: string[]`, `powerLog: string[]`, `authCount: number`, `openSockets: number`, `lastRestore: { uuid: string; truncate: boolean } | null`, `files`), `POST /__test/state` (shallow patch of knobs such as `running`, `tokenTtlMs`), `POST /__test/say` `{ text }` (prints a console line), `POST /__test/drop-sockets`, `POST /__test/file` `{ path, size, mime, text? }`, `POST /__test/reset`.
  - `test/harness.ts`: `startHarness(): Promise<{ stop(): Promise<void> }>` starts the fake panel on fixed port 8791 and `wrangler dev --env test --port 8790 --ip localhost --persist-to .wrangler/test-state` (state wiped first), and waits for `/api/health`. Vitest's and Playwright's global setups both use it. Fixed ports, so tests need nothing passed in: `BASE = "http://localhost:8790"`, `fake.url = "http://localhost:8791"`. Integration files run one at a time (`fileParallelism: false`); Playwright runs with one worker.
  - Test helpers (`test/integration/helpers.ts`, also used by e2e): `BASE`; `get(path: string, o?: { cookie?: string | null; origin?: string }): Promise<Response>`; `post(path: string, body: unknown, o?: …same): Promise<Response>` (JSON, `Origin: BASE` unless `o.origin`), also `put` and `del` the same way; these send the cookie saved by the last `setupOwner()` unless `o.cookie` is given (`null` = none). `fake`: `fake.url`, `fake.state(): Promise<FakeSnapshot>`, `fake.set(patch)`, `fake.say(text)`, `fake.dropSockets()`, `fake.putFile(path, { size, mime, text? })`, `fake.reset()`. In the test sketches below, `fake.state.X` means `(await fake.state()).X`, and `fake.state.X = v` means `await fake.set({ X: v })`.

- [ ] **Step 1: Scaffold.** `npm init`, install the Tech Stack versions exactly (`@modelcontextprotocol/server@2.4.0`, `@modelcontextprotocol/client@2.4.0` as dev, `@playwright/test@1.63.0` as dev, `jsonc-parser` as dev). Scripts: `build` (vite → `dist/client`), `typecheck`, `test:unit`, `test:int`, `test:e2e` (`npm run build && playwright test --trace off`), `test` (all three). `wrangler.jsonc`: `main` `src/worker/index.ts`; `assets` `{ directory: "dist/client", binding: "ASSETS", not_found_handling: "single-page-application", run_worker_first: ["/api/*", "/mcp", "/mcp/*", "/authorize", "/token", "/register", "/.well-known/*"] }`; `vars.PUBLIC_URL` `"https://panel.silkyrealm.com"`; `env.test` with `PUBLIC_URL "http://localhost:8790"`, `ALLOW_HTTP_PANEL "1"`, `TEST_RESET "1"` and its own bindings. `.dev.vars.test`: test-only `ENCRYPTION_KEY` and `SETUP_CODE=test-setup-code`. Copy spec and plan into `docs/superpowers/`. `git init`.

- [ ] **Step 2: Write the failing unit tests.**

```ts
// test/unit/crypto.test.ts
test('password hash verifies only the right password', async () => {
  const h = await hashPassword('correct horse');
  expect(h).toMatch(/^pbkdf2\$100000\$/);
  expect(await verifyPassword('correct horse', h)).toBe(true);
  expect(await verifyPassword('wrong', h)).toBe(false);
});
test('encryption round-trips and never contains the plain text', async () => {
  const key = btoa(String.fromCharCode(...crypto.getRandomValues(new Uint8Array(32))));
  const blob = await encryptText('ptlc_secret', key);
  expect(blob.startsWith('v1.')).toBe(true);
  expect(blob).not.toContain('ptlc_secret');
  expect(await decryptText(blob, key)).toBe('ptlc_secret');
});
test('decrypting with another key fails', async () => { /* expect(decryptText(blob, otherKey)).rejects.toThrow() */ });

// test/unit/config.test.ts
test('production config has no test switches', () => {
  const cfg = parseJsonc(readFileSync('wrangler.jsonc', 'utf8'));
  expect(cfg.vars.ALLOW_HTTP_PANEL).toBeUndefined();
  expect(cfg.vars.TEST_RESET).toBeUndefined();
  expect(cfg.env.test.vars.ALLOW_HTTP_PANEL).toBe('1');
  expect(cfg.compatibility_flags).toEqual(expect.arrayContaining(['nodejs_compat', 'global_fetch_strictly_public']));
  expect(cfg.env.test.compatibility_flags).toEqual(['nodejs_compat']);
});
```

```ts
// test/integration/health.test.ts
test('the worker answers health', async () => {
  const r = await fetch(`${BASE}/api/health`);
  expect(r.status).toBe(200);
  expect(await r.json()).toEqual({ ok: true });
});
test('unknown api paths are 404 json', async () => {
  const r = await fetch(`${BASE}/api/nope`);
  expect(r.status).toBe(404);
  expect((await r.json()).error).toBeTruthy();
});
```

- [ ] **Step 3: Run them.** `npm run test:unit && npm run test:int`. Expected: FAIL (modules and routes missing).

- [ ] **Step 4: Implement** `crypto.ts` (WebCrypto only), `http.ts`, the fake panel's `GET /api/client`, and `index.ts` routing `GET /api/health` → `{ ok: true }` and any other `/api/*` → `fail(404, 'Not found')`.

- [ ] **Step 5: Run.** `npm run typecheck && npm run test:unit && npm run test:int`. Expected: PASS.

- [ ] **Step 6: Commit.** `git add -A && git commit -m "Skeleton: worker, crypto helpers, fake panel and test harness"`

---

### Task 2: Store, first-run setup and signing in

**Files:**
- Create: `src/worker/store.ts`, `src/worker/auth.ts`, `src/worker/routes/setup.ts`, `src/worker/routes/session.ts`, `src/worker/routes/test.ts`
- Modify: `src/worker/index.ts`, `src/worker/env.ts`, `wrangler.jsonc` (DO binding `STORE`, migration `v1` `new_sqlite_classes: ["Store"]`), `test/fake-panel/server.mjs`
- Test: `test/integration/setup.test.ts`, `test/integration/session.test.ts`, `test/unit/panel-url.test.ts`

**Interfaces:**
- Consumes: Task 1 `crypto.ts`, `http.ts`, `Env`.
- Produces:
  - `type StoredConfig = { panelUrl: string; serverId: string; serverName: string; keyBlob: string; passwordHash: string; configuredAt: string }`
  - `class Store extends DurableObject<Env>` (RPC): `getConfig(): Promise<StoredConfig | null>`, `saveConfigIfEmpty(c: StoredConfig): Promise<boolean>`, `updateConfig(p: Partial<Omit<StoredConfig, 'configuredAt'>>): Promise<void>`, `createSession(tokenHash: string, ttlSeconds: number): Promise<void>`, `sessionValid(tokenHash: string): Promise<boolean>`, `deleteSession(tokenHash: string): Promise<void>`, `deleteAllSessions(): Promise<void>`, `loginAllowed(ip: string): Promise<{ allowed: boolean; retryAfterSeconds: number }>`, `recordLoginFailure(ip: string): Promise<void>`, `clearLoginFailures(ip: string): Promise<void>`, `logActivity(e: ActivityEntry): Promise<void>`, `listActivity(limit?: number): Promise<ActivityEntry[]>`, `reset(): Promise<void>`.
  - `type ActivityEntry = { at: string; tool: string; input: string; ok: boolean; summary: string }`
  - `store(env: Env): DurableObjectStub<Store>` (`idFromName("store")`).
  - `src/worker/auth.ts`: `SESSION_COOKIE = "__Host-sr"`, `startSession(env: Env): Promise<string>` (returns a `Set-Cookie` value), `endSession(req: Request, env: Env): Promise<string>`, `isOwner(req: Request, env: Env): Promise<boolean>`, `requireOwner(req: Request, env: Env): Promise<Response | null>` (401 `{ error: "Please sign in." }`), `checkOrigin(req: Request, env: Env): Response | null`.
  - Routes: `GET /api/me` → `{ configured: boolean; signedIn: boolean }`; `POST /api/setup/check` `{ setupCode, panelUrl, apiKey }` → `{ servers: { id: string; name: string }[] }`; `POST /api/setup` `{ setupCode, panelUrl, apiKey, serverId, password }` → `{ ok: true }` + cookie (password ≥ 10 chars); `POST /api/session` `{ password }` → `{ ok: true }` + cookie; `DELETE /api/session`; `POST /api/test/reset` (only when `env.TEST_RESET === "1"`, else 404).
  - Test helpers (in `test/integration/helpers.ts`): `resetWorker(): Promise<void>` (calls `/api/test/reset` and `fake.reset()`, forgets the saved cookie), `setupOwner(password = "a long test password"): Promise<string /* cookie header, also saved for get/post */>`, `persistedFilesContain(text: string): boolean` (scans every file under `.wrangler/test-state`).

- [ ] **Step 1: Write the failing tests.**

```ts
// setup.test.ts (beforeEach: resetWorker())
test('setup needs the setup code', async () => {
  const r = await post('/api/setup/check', { setupCode: 'wrong', panelUrl: fake.url, apiKey: 'ptlc_test_key' });
  expect(r.status).toBe(403);
});
test('check lists the servers the key can reach', async () => {
  const r = await post('/api/setup/check', { setupCode: 'test-setup-code', panelUrl: fake.url, apiKey: 'ptlc_test_key' });
  expect((await r.json()).servers).toEqual([{ id: 'abcd1234', name: 'Silkyrealm' }, { id: 'ffff0000', name: 'Other server' }]);
});
test('a wrong key is reported plainly', async () => { /* apiKey 'ptlc_bad' → 400, error mentions the key */ });
test('setup refuses a server the key cannot reach', async () => { /* serverId 'zzzz' → 400 */ });
test('setup signs the owner in and stores the key encrypted', async () => {
  const r = await post('/api/setup', { setupCode: 'test-setup-code', panelUrl: fake.url, apiKey: 'ptlc_test_key', serverId: 'abcd1234', password: 'a long test password' });
  expect(r.status).toBe(200);
  expect(r.headers.get('set-cookie')).toMatch(/^__Host-sr=.+HttpOnly.+Secure.+SameSite=Lax/i);
  expect(persistedFilesContain('ptlc_test_key')).toBe(false); // helper: scans every file under .wrangler/test-state
});
test('setup is locked once done', async () => { /* second POST /api/setup and /api/setup/check → 409 */ });

// test/unit/panel-url.test.ts
test('production refuses plain http panel urls', () => {
  expect(() => validatePanelUrl('http://panel.example', { allowHttp: false })).toThrow();
  expect(validatePanelUrl('https://panel.pebblehost.com/', { allowHttp: false })).toBe('https://panel.pebblehost.com');
  expect(validatePanelUrl('https://panel.pebblehost.com/server/abc', { allowHttp: false })).toBe('https://panel.pebblehost.com');
});

// session.test.ts
test('right password signs in, wrong is 401', async () => { /* right → 200 with a __Host-sr cookie; wrong → 401 { error: "That password isn't right." } */ });
test('five wrong passwords lock sign-in for a while', async () => {
  for (let i = 0; i < 5; i++) await post('/api/session', { password: 'nope' });
  const r = await post('/api/session', { password: 'a long test password' });
  expect(r.status).toBe(429);
  expect((await r.json()).error).toMatch(/minutes?/);
});
test('signing out ends the session', async () => { /* DELETE then GET /api/me → signedIn false */ });
test('posts from another site are refused', async () => { /* post('/api/session', { password }, { origin: 'https://evil.example' }) → 403 */ });
```

- [ ] **Step 2: Run.** `npm run test:int`. Expected: FAIL (routes missing).
- [ ] **Step 3: Implement** `Store` (SQLite tables `config`, `sessions`, `login_failures`, `activity`; prune expired rows on read), `auth.ts`, the routes, and `validatePanelUrl(url: string, opts: { allowHttp: boolean }): string` (returns the origin, no path). The fake panel's `GET /api/client` returns Pterodactyl's list shape (`{ object: "list", data: [{ object: "server", attributes: { identifier, name, uuid } }], meta: { pagination } }`).
- [ ] **Step 4: Run.** `npm run typecheck && npm test -- --project unit --project integration`. Expected: PASS.
- [ ] **Step 5: Commit.** "Setup with a one-time code, password sign-in, encrypted key storage"

---

### Task 3: Panel client, status, power and commands

**Files:**
- Create: `src/shared/types.ts`, `src/worker/panel.ts`, `src/worker/context.ts`, `src/worker/console/lines.ts`, `src/worker/services.ts`, `src/worker/routes/server.ts`
- Modify: `src/worker/index.ts`, `test/fake-panel/server.mjs`
- Test: `test/unit/panel.test.ts`, `test/unit/lines.test.ts`, `test/integration/server.test.ts`

**Interfaces:**
- Consumes: `store(env)`, `decryptText`, `requireOwner`, `checkOrigin`.
- Produces:
  - `class PanelClient { constructor(o: { baseUrl: string; apiKey: string; fetch?: typeof fetch }); listServers(): Promise<{ id: string; name: string }[]>; details(id: string): Promise<ServerDetails>; resources(id: string): Promise<Resources>; power(id: string, signal: PowerSignal): Promise<void>; command(id: string, command: string): Promise<void>; websocket(id: string): Promise<{ token: string; socket: string }> }` (files and backups added in Task 7). Headers: `Authorization: Bearer <key>`, `Accept: application/json`, `User-Agent: silkyrealm-panel`. Non-2xx → `PanelError { status: number; message: string }` with Pterodactyl's `errors[0].detail` as the message.
  - `src/shared/types.ts` (imported by both the Worker and the app): `type PowerSignal = 'start' | 'stop' | 'restart' | 'kill'`; `type ServerState = 'running' | 'starting' | 'stopping' | 'offline'`; `type LineKind = 'chat' | 'join' | 'warn' | 'error' | 'info' | 'system'`.
  - `type Resources = { state: ServerState; uptimeMs: number; cpuPercent: number; memoryBytes: number; diskBytes: number; rxBytes: number; txBytes: number }`; `type ServerDetails = { name: string; memoryLimitBytes: number | null; diskLimitBytes: number | null; address: string | null }` (limits in the API are MB, 0 = unlimited → `null`; address from the default allocation, `ip_alias` preferred, `host:port`).
  - `type ServerCtx = { env: Env; client: PanelClient; serverId: string }`; `serverCtx(env: Env): Promise<ServerCtx>` (throws `HttpError(409, "Finish setting up first.")` when not configured). Task 4 adds `hub` to it.
  - `src/worker/console/lines.ts`: `stripAnsi(s: string): string`, `classifyLine(text: string): LineKind`, `parseListReply(text: string): { online: number; max: number; names: string[] } | null`, `isValidCommand(c: string): boolean`, `isValidPlayerName(n: string): boolean`.
  - `services.ts`: `getStatus(ctx): Promise<Resources & ServerDetails>`, `power(ctx, signal: PowerSignal): Promise<void>`.
  - Routes: `GET /api/server` → status; `POST /api/power` `{ signal }`. (`POST /api/command` arrives in Task 4, since it returns the console reply.)

- [ ] **Step 1: Write the failing tests.**

```ts
// lines.test.ts
test('classifies Paper console lines', () => {
  expect(classifyLine('[14:02:11 INFO]: mossy joined the game')).toBe('join');
  expect(classifyLine('[14:03:00 INFO]: <kai_builds> who has spare iron?')).toBe('chat');
  expect(classifyLine("[14:05:00 WARN]: Can't keep up! Is the server overloaded? Running 2015ms or 41 ticks behind")).toBe('warn');
  expect(classifyLine('[14:12:00 ERROR]: Could not pass event PlayerJoinEvent to Skript')).toBe('error');
  expect(classifyLine('[Pterodactyl Daemon]: Server marked as running...')).toBe('system');
});
test('strips colour codes', () => { expect(stripAnsi('\u001b[33mWARN\u001b[0m')).toBe('WARN'); });
test('reads the vanilla list reply', () => {
  expect(parseListReply('[14:20:01 INFO]: There are 2 of a max of 20 players online: kai_builds, mossy'))
    .toEqual({ online: 2, max: 20, names: ['kai_builds', 'mossy'] });
  expect(parseListReply('[14:20:01 INFO]: There are 0 of a max of 20 players online: ')).toEqual({ online: 0, max: 20, names: [] });
});
test('refuses multi-line commands', () => {
  expect(isValidCommand('say hi')).toBe(true);
  expect(isValidCommand('say hi\nstop')).toBe(false);
  expect(isValidCommand('say hi\rstop')).toBe(false);
  expect(isValidCommand('   ')).toBe(false);
  expect(isValidCommand('x'.repeat(4001))).toBe(false);
});

// panel.test.ts (fake fetch records requests)
test('every call goes to the chosen server with the key', async () => {
  await client.power('abcd1234', 'restart');
  expect(calls[0]).toMatchObject({ method: 'POST', url: 'https://panel.example/api/client/servers/abcd1234/power', body: { signal: 'restart' } });
  expect(calls[0].headers.authorization).toBe('Bearer ptlc_k');
});
test('panel errors carry the panel\'s message', async () => { /* 409 {errors:[{detail:'Server is suspended'}]} → PanelError status 409, message 'Server is suspended' */ });
test('memory limit 0 means unlimited', async () => { /* details → memoryLimitBytes null */ });

// server.test.ts
test('status needs sign-in', async () => { expect((await fetch(`${BASE}/api/server`)).status).toBe(401); });
test('status shows the server', async () => { /* name 'Silkyrealm', state 'running', cpuPercent number */ });
test('restart reaches the panel', async () => { /* POST /api/power restart → fake.state.powerLog ends with 'restart' */ });
test('unknown power signals are refused', async () => { /* 'explode' → 400 */ });
```

- [ ] **Step 2: Run.** Expected: FAIL.
- [ ] **Step 3: Implement** the client, `lines.ts`, `serverCtx`, services and routes. Fake panel: `/api/client/servers/:id` (details with `relationships.allocations`), `/resources`, `/power`, `/command` (appends to its console), 404 for any other server id.
- [ ] **Step 4: Run.** `npm run typecheck && npm run test:unit && npm run test:int`. Expected: PASS.
- [ ] **Step 5: Commit.** "Panel client, server status and power"

---

### Task 4: The console hub

**Files:**
- Create: `src/worker/console/hub.ts`, `src/worker/routes/console.ts`
- Modify: `src/shared/types.ts`, `src/worker/context.ts` (adds `hub`), `src/worker/services.ts`, `src/worker/routes/test.ts`, `src/worker/index.ts`, `wrangler.jsonc` (binding `CONSOLE`, migration `v2` `new_sqlite_classes: ["ConsoleHub"]`), `test/fake-panel/server.mjs`
- Test: `test/integration/console.test.ts`

**Interfaces:**
- Consumes: `serverCtx`, `PanelClient.websocket`, `PanelClient.resources`, `lines.ts`.
- Produces:
  - In `src/shared/types.ts`: `type ConsoleLine = { n: number; at: string; text: string; kind: LineKind }` (`text` without ANSI codes), and the app socket messages below as `HubEvent` (server → app) and `AppMessage` (app → server).
  - `class ConsoleHub extends DurableObject<Env>` (RPC): `recent(limit?: number): Promise<ConsoleLine[]>`, `run(command: string, o?: { settleMs?: number; maxMs?: number }): Promise<{ lines: ConsoleLine[]; timedOut: boolean }>` (defaults 750 / 5000), `players(): Promise<{ online: number; max: number; names: string[] }>` (runs `minecraft:list`, cached 15 s, the reply line is not sent to app sockets), `status(): Promise<{ connected: boolean; state: ServerState | null; lastError: string | null }>`, `reset(): Promise<void>` (closes everything and clears the buffer; `/api/test/reset` now calls it too), and `fetch(req)` accepting the app's WebSocket.
  - Hub errors: `HubError { code: 'offline' | 'not_configured' | 'refused' | 'unreachable'; message: string }`, mapped by routes to 409/409/502/502 with plain messages ("The server is offline.").
  - App socket protocol (JSON): server → app `{ type: 'hello', lines: ConsoleLine[], state }`, `{ type: 'lines', lines }`, `{ type: 'state', state }`, `{ type: 'stats', cpuPercent, memoryBytes }`, `{ type: 'status', connected: boolean }`; app → server `{ type: 'command', command }`.
  - `hub(env: Env): DurableObjectStub<ConsoleHub>` (`idFromName("console")`); `ServerCtx` gains `hub`. `Env` gains `IDLE_MS?: string` (idle close delay; code default 60000; `env.test` sets `"2000"`).
  - The app socket upgrade is refused (403) unless the request's `Origin` is `PUBLIC_URL`'s origin.
  - `services.ts`: `runCommand(ctx, command: string): Promise<{ lines: ConsoleLine[]; timedOut: boolean }>` (removes one leading `/`, then validates with `isValidCommand`; the app and Claude both go through it).
  - Routes: `POST /api/command` `{ command }` → `{ lines, timedOut }`; `GET /api/console/recent?limit=` → `{ lines }`; `GET /api/console/socket` (WebSocket upgrade, owner only); `GET /api/console/check` → `{ status, lines }` (last 5 lines, for the Task 5 check page).
  - Fake Wings (on the fake panel): accepts upgrades only with `Origin` equal to the fake panel's origin and a current token sent in `{ event: 'auth', args: [token] }`; answers `auth success`; `send logs` replays its console; `send command` appends, with canned replies for `minecraft:list` ("There are 2 of a max of 20 players online: kai_builds, mossy"), `spark tps` (a block starting "TPS from last 1m, 5m, 15m:") and `spark health`; `state.tokenTtlMs` (default 600000) drives `token expiring` (at ttl − 60 s) and `token expired`; `state.running = false` makes commands fail like Wings; `fake.dropSockets()` closes all sockets. Its console starts with these lines (later tests rely on them): `[14:02:11 INFO]: mossy joined the game`, `[14:03:00 INFO]: <kai_builds> who has spare iron?`, `[14:05:00 WARN]: Can't keep up! Is the server overloaded? Running 2015ms or 41 ticks behind`, `[14:12:00 ERROR]: Could not pass event PlayerJoinEvent to Skript`.

Hub behaviour the tests pin: connects on demand (first app socket, `run`, `players` or `recent`); sends `auth`, then `send logs` on a new connection only (not after a token refresh); on `token expiring` fetches a new token over REST and re-sends `auth`; on close or `token expired` reconnects with backoff (1, 2, 5, 10 s) while anyone needs it; on a reconnect, replayed lines up to the last line already in the buffer are skipped (match by text, searching the replay from its end), so nothing shows twice; keeps the last 1,000 lines; `run` first checks `resources()` and throws `offline` unless running; capture ends when no new line arrives for `settleMs` after the first, or at `maxMs`; an alarm closes the Wings socket 60 s after the last app socket closes and the last call ends.

- [ ] **Step 1: Write the failing tests.**

```ts
test('the console replays recent lines', async () => { /* GET /api/console/recent → lines include the fake's seeded 'mossy joined the game' with kind 'join' */ });
test('a command returns what the server printed', async () => {
  const r = await post('/api/command', { command: 'spark tps' });
  expect((await r.json()).lines.map(l => l.text).join('\n')).toMatch(/TPS from last/);
});
test('a leading slash is dropped', async () => { /* '/spark tps' → fake.state.commands.at(-1) === 'spark tps' */ });
test('refuses multi-line commands', async () => { /* 'say a\nstop' → 400; fake.state.commands has no 'stop' */ });
test('run answers offline quickly', async () => {
  fake.state.running = false;
  const t = Date.now(); const r = await post('/api/command', { command: 'list' });
  expect(r.status).toBe(409); expect((await r.json()).error).toBe('The server is offline.');
  expect(Date.now() - t).toBeLessThan(5000);
});
test('refreshes the token before it expires', async () => {
  fake.state.tokenTtlMs = 61_500; // expiring fires after 1.5 s
  /* open app socket; wait 3 s; fake.state.authCount >= 2; still receives a new line pushed by fake.say('hello') */
});
test('reconnects after the socket drops', async () => { /* await fake.dropSockets(); within 4 s a line from fake.say('after drop') reaches the open app socket, and a { type: 'status', connected: true } message arrives; GET /api/console/recent has 'mossy joined the game' exactly once */ });
test('the hub lets go of the server when nobody listens', async () => { /* open then close the app socket; after 3 s (IDLE_MS 2000 in env.test) fake.state.openSockets === 0 */ });
test('the live console refuses other sites', async () => { /* upgrade with Origin https://evil.example and a valid cookie → 403 */ });
```

- [ ] **Step 2: Run.** Expected: FAIL.
- [ ] **Step 3: Implement** the hub (outbound socket: `fetch(socketUrl.replace(/^ws/, 'http'), { headers: { Upgrade: 'websocket', Origin: panelOrigin } })`, then `resp.webSocket.accept()`), the routes and the fake Wings.
- [ ] **Step 4: Run.** `npm run typecheck && npm run test:int`. Expected: PASS, twice in a row (timing tests must not flake).
- [ ] **Step 5: Commit.** "Console hub: relayed live console, token refresh, command replies"

---

### Task 5: First screens: setup, sign-in and the connection check

**Files:**
- Create: `src/app/main.tsx`, `src/app/router.tsx`, `src/app/api.ts`, `src/app/styles/glass.css`, `src/app/components/Backdrop.tsx`, `src/app/components/Glass.tsx`, `src/app/screens/Setup.tsx`, `src/app/screens/Login.tsx`, `src/app/screens/Check.tsx`
- Test: `test/e2e/first-run.spec.ts`

**Interfaces:**
- Consumes: `/api/me`, `/api/setup/check`, `/api/setup`, `/api/session`, `/api/server`, `/api/console/check`.
- Produces:
  - Hash routes: `#/setup`, `#/login`, `#/check` (later tasks add `#/`, `#/console`, `#/players`, `#/files`, `#/backups`, `#/settings`). On load: not configured → `#/setup`; not signed in → `#/login?next=<route>`.
  - `api<T>(method: string, path: string, body?: unknown): Promise<T>` (JSON; on 401 goes to `#/login`; throws `ApiError { status, message }` with the server's `error` text).
  - CSS classes for later screens: `.glass`, `.card`, `.btn`, `.btn-primary`, `.btn-danger`, `.chip`, `.label`, `.tabbar`, `.screen`; CSS variables `--accent`, `--text`, `--muted`, `--glass-bg`, `--glass-border`.
- Setup screen wording (exact): title "Set up your server app"; fields "Setup code", "Panel address" (prefilled `https://panel.pebblehost.com`), "PebbleHost API key" (type password, hint "Make it in the panel: your avatar → Account Settings → API Credentials."), button "Continue", then a server picker "Which server is this for?" with the note "Your key can reach these servers. This app will only ever use the one you pick.", then "Choose a password" (hint "At least 10 characters. You'll use it here and when connecting Claude."), button "Finish setup". Note under the key field: "Your key is stored encrypted on your app's server and never shown again." Check screen: "Connection check" with Server (name, state), Console ("Connected" / the error) and the last 5 console lines.

- [ ] **Step 1: Write the failing e2e test** (390×844 viewport, against wrangler dev + fake panel, `resetWorker()` first):

```ts
test('first run: setup, then the check shows the live console', async ({ page }) => {
  await page.goto(`${BASE}/`);
  await expect(page).toHaveURL(/#\/setup/);
  await page.getByLabel('Setup code').fill('test-setup-code');
  await page.getByLabel('Panel address').fill(fake.url);
  await page.getByLabel('PebbleHost API key').fill('ptlc_test_key');
  await page.getByRole('button', { name: 'Continue' }).click();
  await page.getByRole('radio', { name: 'Silkyrealm' }).check();
  await page.getByLabel('Choose a password').fill('a long test password');
  await page.getByRole('button', { name: 'Finish setup' }).click();
  await expect(page).toHaveURL(/#\/check/);
  await expect(page.getByText('Connected')).toBeVisible();
  await expect(page.getByText('mossy joined the game')).toBeVisible();
});
test('wrong password shows a plain message', async ({ page }) => { /* after setup, sign out, wrong password → "That password isn't right." */ });
test('the key field never echoes the key back', async ({ page }) => { /* after setup, page content and localStorage do not contain 'ptlc_test_key' */ });
```

- [ ] **Step 2: Run.** `npm run test:e2e`. Expected: FAIL.
- [ ] **Step 3: Implement** the shell, glass styles (Global Constraints values), and the three screens.
- [ ] **Step 4: Run.** `npm run typecheck && npm run test:e2e`. Expected: PASS. Take one 390×844 screenshot of each screen for the hand-off (deviceScaleFactor 2) and look at it.
- [ ] **Step 5: Commit.** "First screens: setup, sign-in, connection check"

---

### Task 6: First deploy and the owner's real-key check (checkpoint)

No new code unless the check fails. Needs the owner.

- [ ] **Step 1: Cloudflare access.** Call `request_credential` for host `api.cloudflare.com` (a token from the "Edit Cloudflare Workers" template, plus Zone → DNS → Edit for silkyrealm.com for the custom domain). Run wrangler with `CLOUDFLARE_API_TOKEN=dummy`; the proxy replaces it. `npx wrangler whoami` must name the owner's account.
- [ ] **Step 2: Resources and secrets.** `npx wrangler kv namespace create OAUTH_KV` → put the id in `wrangler.jsonc`. `openssl rand -base64 32 | npx wrangler secret put ENCRYPTION_KEY` (never printed). Generate a setup code (`openssl rand -hex 6`), `wrangler secret put SETUP_CODE`, keep it for the owner.
- [ ] **Step 3: Deploy.** Add `routes: [{ pattern: "panel.silkyrealm.com", custom_domain: true }]`; `npm run build && npx wrangler deploy`. Expected: `curl https://panel.silkyrealm.com/api/health` → `{"ok":true}`. If the custom domain is refused, deploy to `workers.dev`, set `PUBLIC_URL` to that address, and tell the owner.
- [ ] **Step 4: Owner runs setup.** Give the owner the address and the setup code; they paste their key and pick Silkyrealm. Then they open `#/check`. Expected: their server's name and state, "Connected", and real console lines.
- [ ] **Step 5: If the console check fails** (Wings refuses the relayed socket): record the error in the README; switch the hub to the spec's fallback (commands through `PanelClient.command`, output read from `logs/latest.log` through the files API, polled every 2 s while needed) behind the same `ConsoleHub` interface; rerun Task 4's tests against a fake with websockets disabled; redeploy; owner re-checks.
- [ ] **Step 6: Commit** the KV id and route (no secrets). Push if the GitHub repo exists.

---

### Task 7: Files, backups and players

**Files:**
- Create: `src/worker/routes/files.ts`, `src/worker/routes/backups.ts`, `src/worker/routes/players.ts`
- Modify: `src/worker/panel.ts`, `src/worker/services.ts`, `test/fake-panel/server.mjs`
- Test: `test/integration/files.test.ts`, `test/integration/backups.test.ts`, `test/integration/players.test.ts`

**Interfaces:**
- Consumes: `ServerCtx` (with `hub`), `isValidPlayerName`, `isValidCommand`.
- Produces:
  - `PanelClient` gains: `listFiles(id, dir): Promise<FileEntry[]>`, `readFile(id, path, maxBytes: number): Promise<FileRead>`, `writeFile(id, path, text): Promise<void>`, `createFolder(id, dir, name)`, `rename(id, dir, from, to)`, `deleteFiles(id, dir, names: string[])`, `upload(id, dir, file: File): Promise<void>` (gets Wings' signed upload URL, posts the file from the Worker), `downloadUrl(id, path): Promise<string>`, `listBackups(id): Promise<Backup[]>`, `createBackup(id, name?)`, `restoreBackup(id, uuid, truncate: boolean)`, `deleteBackup(id, uuid)`, `backupDownloadUrl(id, uuid): Promise<string>`.
  - `type FileEntry = { name: string; isFile: boolean; size: number; modifiedAt: string; mime: string }`; `type FileRead = { kind: 'text'; text: string } | { kind: 'too_large'; size: number } | { kind: 'binary'; size: number }` (limit 1,048,576 bytes for the app, 262,144 for Claude; text = the listing's mimetype is `text/*`, JSON, YAML or XML, or the name ends in `.yml .yaml .json .properties .txt .sk .log .conf .toml .cfg .ini .md .csv .xml .mcmeta`; anything else is `binary` without downloading; a downloaded file with a NUL in its first 8 KB is also `binary`); `type Backup = { uuid: string; name: string; sizeBytes: number; createdAt: string; completedAt: string | null; ok: boolean | null }`.
  - Players: `type PlayersView = { online: { online: number; max: number; names: string[] } | null; whitelist: string[]; ops: string[]; banned: { name: string; reason: string | null }[] }` (from `hub.players()` when running, else `null`, plus `whitelist.json`, `ops.json`, `banned-players.json`; no server-list ping, because the Silkyrealm whitelist part hides waiting players from it); `type PlayerAction = 'message' | 'teleport' | 'gamemode' | 'kick' | 'ban' | 'pardon' | 'op' | 'deop' | 'whitelist-add' | 'whitelist-remove'`; `playerAction(ctx, action, name, value?): Promise<{ lines: ConsoleLine[] }>` builds exactly: `minecraft:tell <name> <value>`, `minecraft:tp <name> <value>` (value a player name), `minecraft:gamemode <value> <name>` (value ∈ survival|creative|adventure|spectator), `minecraft:kick <name>`, `minecraft:ban <name>`, `minecraft:pardon <name>`, `minecraft:op <name>`, `minecraft:deop <name>`, `minecraft:whitelist add <name>`, `minecraft:whitelist remove <name>`. The `teleport` value must pass `isValidPlayerName`; every built command must pass `isValidCommand` (so a message with a line break is refused).
  - Fake panel files (seeded; later tests rely on them): `/server.properties` (includes `motd=Silkyrealm`), `/whitelist.json` (`ender_lyn`, `kai_builds`, `mossy`), `/ops.json` (`kai_builds`), `/banned-players.json` (`griefer99`, reason `Griefing`), `/logs/latest.log`, folders `/plugins`, `/world`.
  - Services: `listFiles`, `readFile(ctx, path, limit)`, `writeFile`, `createFolder`, `renameOrMove`, `deleteFiles`, `uploadFile`, `fileDownloadUrl`, `listBackups`, `createBackup`, `restoreBackup(ctx, uuid, truncate = false)`, `deleteBackup`, `backupDownloadUrl`, `players(ctx): Promise<PlayersView>`, `playerAction`.
  - Routes: `GET /api/files?dir=`; `GET /api/files/content?path=` → `{ text }` or 413 `{ error: "This file is too big to open here (52.4 MB)." }` or 415 `{ error: "This isn't a text file." }`; `PUT /api/files/content?path=` (text body ≤ 1 MB); `POST /api/files/folder` `{ dir, name }`; `POST /api/files/rename` `{ dir, from, to }`; `POST /api/files/delete` `{ dir, names }`; `POST /api/files/upload?dir=` (multipart, field `file`, ≤ 95 MB); `GET /api/files/download?path=` → `{ url }`; `GET /api/backups`; `POST /api/backups` `{ name? }`; `POST /api/backups/:uuid/restore` `{ truncate? }`; `DELETE /api/backups/:uuid`; `GET /api/backups/:uuid/download` → `{ url }`; `GET /api/players`; `POST /api/players/action` `{ action, name, value? }`.

- [ ] **Step 1: Write the failing tests.**

```ts
test('lists, reads, writes and deletes files', async () => { /* server.properties round-trip through PUT/GET; delete then list lacks it */ });
test('refuses large and binary files', async () => {
  await fake.putFile('/logs/huge.log', { size: 52_400_000, mime: 'text/plain' });
  const big = await get('/api/files/content?path=/logs/huge.log');
  expect(big.status).toBe(413);
  expect((await big.json()).error).toBe('This file is too big to open here (52.4 MB).');
  await fake.putFile('/world/region/r.0.0.mca', { size: 4096, mime: 'application/octet-stream' });
  expect((await get('/api/files/content?path=/world/region/r.0.0.mca')).status).toBe(415);
});
test('rename and new folder reach the panel', async () => { /* post('/api/files/folder', { dir: '/', name: 'notes' }) → listing of '/' has folder 'notes'; post('/api/files/rename', { dir: '/', from: 'notes', to: 'notes-old' }) → listing has 'notes-old', not 'notes' */ });
test('backups: create, list, restore keeps files unless asked, delete', async () => {
  /* restore without truncate → fake.state.lastRestore.truncate === false */
});
test('players shows online, whitelist, ops and bans', async () => {
  const v = await (await get('/api/players')).json();
  expect(v.online).toEqual({ online: 2, max: 20, names: ['kai_builds', 'mossy'] });
  expect(v.whitelist).toContain('ender_lyn');
});
test('the players list does not spam the live console', async () => { /* app socket open; GET /api/players; no 'There are 2 of a max' line arrives on the socket within 2 s */ });
test('player actions send exactly one namespaced command', async () => {
  await post('/api/players/action', { action: 'gamemode', name: 'mossy', value: 'creative' });
  expect(fake.state.commands.at(-1)).toBe('minecraft:gamemode creative mossy');
});
test('refuses bad player names', async () => {
  for (const name of ['kai stop', 'kai\nstop', 'a'.repeat(17), '']) expect((await post('/api/players/action', { action: 'kick', name })).status).toBe(400);
  expect(fake.state.commands).not.toContain('stop');
});
test('refuses gamemodes that are not real', async () => { /* value 'god' → 400 */ });
test('a message with a line break is refused', async () => { /* action 'message', value 'hi\nstop' → 400; fake.state.commands has no 'stop' */ });
```

- [ ] **Step 2: Run.** Expected: FAIL.
- [ ] **Step 3: Implement** client methods (Pterodactyl paths: `/files/list?directory=`, `/files/contents?file=`, `/files/write?file=` raw body, `/files/create-folder` `{root,name}`, `/files/rename` `{root, files:[{from,to}]}`, `/files/delete` `{root, files}`, `/files/upload`, `/files/download?file=`, `/backups`, `/backups/:uuid/restore` `{truncate}`, `/backups/:uuid/download`), the fake's matching endpoints, services and routes. Size check uses the listing's `size` before any download.
- [ ] **Step 4: Run.** `npm run typecheck && npm run test:int`. Expected: PASS.
- [ ] **Step 5: Commit.** "Files, backups and players"

---

### Task 8: The Claude connector

**Files:**
- Create: `src/worker/mcp/server.ts`, `src/worker/mcp/tools.ts`, `src/worker/mcp/instructions.ts`, `src/worker/oauth/authorize.ts`, `src/worker/routes/settings.ts`, `src/worker/lag.ts`
- Modify: `src/worker/index.ts` (default export becomes the `OAuthProvider`), `src/worker/routes/test.ts` (`/api/test/reset` also clears `OAUTH_KV`), `wrangler.jsonc` (`OAUTH_KV` binding; test env uses a local KV)
- Test: `test/integration/oauth.test.ts`, `test/integration/mcp.test.ts`, `test/integration/settings.test.ts`

**Interfaces:**
- Consumes: all services from Tasks 3, 4, 7; `isOwner`, `store(env).logActivity/listActivity`, `verifyPassword`, `encryptText`.
- Produces:
  - `src/worker/index.ts`: `export default new OAuthProvider({ apiHandlers: { '/mcp': mcpHandler }, defaultHandler: app, authorizeEndpoint: '/authorize', tokenEndpoint: '/token', clientRegistrationEndpoint: '/register', clientIdMetadataDocumentEnabled: true, scopesSupported: ['server'], resourceMetadata: { resource: `${env.PUBLIC_URL}/mcp` } })` (check option names against the installed 1.4.2 `.d.ts`); `export { Store, ConsoleHub }`.
  - `mcpHandler` = `createMcpHandler(createServer, { route: '/mcp', allowedHostnames: [new URL(env.PUBLIC_URL).hostname] })`; `createServer(): McpServer` (name `silkyrealm`, version from `package.json`, instructions from `instructions.ts`).
  - `/authorize`: GET (owner signed in) → consent page "Allow {client name} to control Silkyrealm?" with the client name escaped, buttons "Allow" and "Don't allow"; not signed in → 302 to `/#/login?next=<the full /authorize URL>`; POST approve → `completeAuthorization({ userId: 'owner', props: { owner: true }, scope: ['server'] })`.
  - Tools (names, inputs, annotations exactly): `server_status {}` RO; `power { signal: 'start'|'stop'|'restart'|'kill' }` D; `run_command { command: string }` D; `read_console { limit?: number (1–500, default 100); search?: string; kind?: LineKind }` RO; `list_files { directory: string }` RO; `read_file { path: string }` RO (262,144-byte limit); `write_file { path: string; content: string }` D; `create_folder { directory: string; name: string }` W; `rename_or_move { directory: string; from: string; to: string }` D; `delete_files { directory: string; names: string[] }` D; `list_backups {}` RO; `create_backup { name?: string }` W; `restore_backup { backup_id: string; delete_existing_files?: boolean }` D; `delete_backup { backup_id: string }` D; `players {}` RO; `lag_report {}` RO. (RO = `readOnlyHint: true`; W = `readOnlyHint: false, destructiveHint: false`; D = `readOnlyHint: false, destructiveHint: true`.) Each returns text content; failures return `isError: true` with the plain message. `server_status` reports `getStatus` plus who's online (`hub.players()` when running).
  - `withActivity(env, tool: string, input: unknown, run: () => Promise<{ text: string; summary: string }>)` wraps every tool.
  - `lagReport(ctx): Promise<string>` (in `src/worker/lag.ts`): status and limits; `spark tps` and `spark health` replies; the last 30 warn/error lines and every "Can't keep up" line in the buffer; players online. Server offline → says so and skips the spark part.
  - `instructions.ts`: what Silkyrealm is (Paper 26.4, Java 25), its plugins (Silkyrealm with teams, shields, waypoints, team vaults, the Market/trade, the whitelist lobby, carry, map sketch, quiet moves; DiscordSRV; Skript; EssentialsX; spark), that the whitelist follows Discord via the Silkyrealm plugin, to use `lag_report` first for lag and `spark profiler` (through `run_command`, with `--timeout`) for depth, and to use `power` for start/stop/restart.
  - Settings routes: `GET /api/settings/activity` → `{ entries: ActivityEntry[] }`; `POST /api/settings/password` `{ current, next }` (signs out other sessions); `POST /api/settings/key` `{ password, panelUrl, apiKey }` (key must still reach the chosen server); `POST /api/settings/disconnect-claude` → `{ revoked: number }` (`listUserGrants('owner')` + `revokeGrant`).
  - Test helper: `connectClaude(cookie?: string): Promise<{ client: Client; token: string }>` (defaults to the saved cookie) doing register → authorize (cookie) → approve → token (PKCE) → MCP client over Streamable HTTP with `Authorization: Bearer`.

- [ ] **Step 1: Write the failing tests.**

```ts
// oauth.test.ts
test('the connector refuses calls without a token', async () => { expect((await fetch(`${BASE}/mcp`, { method: 'POST' })).status).toBe(401); });
test('connecting asks the owner to sign in first', async () => { /* GET /authorize?… without cookie → 302 Location contains '#/login?next=' */ });
test('the consent page escapes the client name', async () => { /* register client_name '<img src=x onerror=alert(1)>' → page contains '&lt;img' */ });
test('Don\'t allow sends Claude away without a token', async () => { /* redirect carries error=access_denied */ });

// mcp.test.ts (beforeAll: setupOwner + connectClaude)
test('tools and their markings', async () => {
  const { tools } = await client.listTools();
  const by = Object.fromEntries(tools.map(t => [t.name, t.annotations]));
  expect(by.server_status.readOnlyHint).toBe(true);
  expect(by.run_command).toMatchObject({ readOnlyHint: false, destructiveHint: true });
  expect(by.create_backup).toMatchObject({ readOnlyHint: false, destructiveHint: false });
  expect(Object.keys(by).sort()).toEqual(['create_backup','create_folder','delete_backup','delete_files','lag_report','list_backups','list_files','players','power','read_console','read_file','rename_or_move','restore_backup','run_command','server_status','write_file']);
});
test('restart through Claude reaches the panel and is logged', async () => {
  await client.callTool({ name: 'power', arguments: { signal: 'restart' } });
  expect(fake.state.powerLog.at(-1)).toBe('restart');
  const { entries } = await (await get('/api/settings/activity')).json();
  expect(entries[0]).toMatchObject({ tool: 'power', ok: true });
});
test('lag report includes spark and the warnings', async () => { /* text contains 'TPS from last' and "Can't keep up" */ });
test('a refused command comes back as a plain error', async () => { /* run_command 'a\nb' → isError true, no command sent */ });
test('read_file refuses big files for Claude too', async () => { /* 300 KB text file → isError, message has the size */ });

// settings.test.ts
test('disconnect Claude revokes its token', async () => { /* POST disconnect → revoked ≥ 1; next tool call → 401 */ });
test('changing the password needs the current one and signs out elsewhere', async () => { /* wrong current → 403; right → 200; a cookie from an earlier sign-in → GET /api/me signedIn false; the new password signs in */ });
test('changing the key checks it still reaches the server', async () => { /* key for an account without abcd1234 → 400 */ });
```

- [ ] **Step 2: Run.** Expected: FAIL.
- [ ] **Step 3: Implement** the provider wiring, consent page (server-rendered HTML with the glass styles inline, every interpolated value escaped), tools, activity wrapper, lag report, instructions and settings routes.
- [ ] **Step 4: Run.** `npm run typecheck && npm run test:int`. Expected: PASS.
- [ ] **Step 5: Commit.** "Claude connector: sign-in, tools, activity log"

---

### Task 9: Home and Console screens

**Files:**
- Create: `src/app/screens/Home.tsx`, `src/app/screens/Console.tsx`, `src/app/components/TabBar.tsx`, `src/app/components/StatCard.tsx`, `src/app/components/PlayerTile.tsx`, `src/app/console/socket.ts`, `src/app/console/history.ts`
- Create: `public/manifest.webmanifest`, `public/icons/*` (192, 512, maskable 512, apple-touch 180)
- Modify: `src/app/index.html` (manifest, `apple-mobile-web-app-capable`, `theme-color #0b1626`, `viewport-fit=cover`), `src/app/router.tsx`
- Test: `test/e2e/home.spec.ts`, `test/e2e/console.spec.ts`

**Interfaces:**
- Consumes: `/api/server`, `/api/power`, `/api/players`, `/api/console/socket` protocol (Task 4), `/api/command`, glass classes (Task 5).
- Produces:
  - `connectConsole(onEvent: (e: HubEvent) => void): { send(command: string): void; close(): void }` (`HubEvent` from `src/shared/types.ts`; reconnects with backoff; shows "Reconnecting…").
  - `CommandHistory` (`src/app/console/history.ts`): `add(cmd)`, `older()`, `newer()`, `recent(n = 3): string[]`; last 50 kept in `localStorage` key `sr.history`.
  - `PlayerTile`: square with the name's first letter on a colour picked from the name (no outside image services).
- Home (as the mockup): status line ("Online · up 3 h 12 min" / "Offline" / "Starting…"), server name, address with Copy; one glass bar with Start / Restart / Stop (only valid ones enabled; Stop and Restart ask "Stop the server? Players will be disconnected." / "Restart the server? Players will be disconnected for a minute."); CPU, Memory (of limit), Players (of max), Disk cards, refreshed every 10 s while visible; who's online row → Players; last 3 console lines → Console. Floating tab bar: Home, Console, Players, Files (Backups and Settings from a "More" button on Home's header).
- Console (as the mockup): lines coloured by kind; filters All / Chat / Warnings / Errors; search; log auto-scrolls unless the owner has scrolled up ("Jump to latest" button); the command box is a textarea that grows from 1 to 5 lines and wraps, so the whole command is visible; Enter sends, Shift+Enter is a new line only on a keyboard (newlines are stripped before sending); a leading `/` is removed; ↑/↓ walk history; chips above show the 3 most recent commands and, while typing, matching suggestions from a fixed list (`list`, `say`, `tell`, `tp`, `gamemode`, `give`, `time set day`, `weather clear`, `whitelist add`, `kick`, `ban`, `spark tps`, `spark health`) plus online player names.

- [ ] **Step 1: Write the failing e2e tests** (390×844, signed in):

```ts
test('home shows the server and asks before stopping', async ({ page }) => {
  await page.goto(`${BASE}/#/`);
  await expect(page.getByRole('heading', { name: 'Silkyrealm' })).toBeVisible();
  await expect(page.getByText('2 of 20')).toBeVisible();
  page.once('dialog', d => d.dismiss());
  await page.getByRole('button', { name: 'Stop' }).click();
  expect(fake.state.powerLog).not.toContain('stop');
});
test('a long command stays fully visible while typing', async ({ page }) => {
  const cmd = 'give kai_builds minecraft:diamond_sword[enchantments={levels:{sharpness:5,unbreaking:3}}] 1';
  await page.goto(`${BASE}/#/console`);
  const box = page.getByLabel('Command');
  await box.fill(cmd);
  const { scrollHeight, clientHeight, scrollWidth, clientWidth } = await box.evaluate(e => ({ scrollHeight: e.scrollHeight, clientHeight: e.clientHeight, scrollWidth: e.scrollWidth, clientWidth: e.clientWidth }));
  expect(scrollHeight).toBeLessThanOrEqual(clientHeight + 1);
  expect(scrollWidth).toBeLessThanOrEqual(clientWidth + 1);
});
test('sending a command shows the reply and adds it to history', async ({ page }) => {
  /* type '/spark tps', press Enter → fake.state.commands ends with 'spark tps'; 'TPS from last' visible; a chip 'spark tps' appears */
});
test('filters show only warnings', async ({ page }) => { /* Warnings → "Can't keep up" visible, 'mossy joined' hidden */ });
test('the live console survives a dropped connection', async ({ page }) => { /* await fake.dropSockets(); 'Reconnecting…' then a new line pushed by fake.say('back again') appears */ });
test('installable to the home screen', async ({ request }) => { /* manifest has name 'Silkyrealm', display 'standalone', 192 and 512 icons */ });
```

- [ ] **Step 2: Run.** Expected: FAIL.
- [ ] **Step 3: Implement** the screens to match the mockups at 390×844 (no horizontal scrolling; content clears the tab bar and the iPhone home indicator via `env(safe-area-inset-bottom)`).
- [ ] **Step 4: Run.** `npm run typecheck && npm run test:e2e`. Expected: PASS. Screenshot both screens at 390×844 (deviceScaleFactor 2) next to the mockups and fix visible differences.
- [ ] **Step 5: Commit.** "Home and Console screens, installable app"

---

### Task 10: Players, Files, Backups and Settings screens

**Files:**
- Create: `src/app/screens/Players.tsx`, `src/app/screens/Files.tsx`, `src/app/screens/FileEditor.tsx`, `src/app/screens/Backups.tsx`, `src/app/screens/Settings.tsx`, `src/app/components/Confirm.tsx`
- Modify: `src/app/router.tsx`
- Test: `test/e2e/players.spec.ts`, `test/e2e/files.spec.ts`, `test/e2e/backups.spec.ts`, `test/e2e/settings.spec.ts`

**Interfaces:**
- Consumes: Task 7 and Task 8 routes; `PlayerTile`, `TabBar`, glass classes.
- Produces: screens only. `Confirm` (`confirm(opts: { title: string; body: string; action: string; danger?: boolean; typeToConfirm?: string }): Promise<boolean>`), a glass sheet used by every destructive action.
- Players (as the mockup): Online / Whitelist / Banned segments with counts; "+ Whitelist" (name field, validated as you type); tapping a player opens Message, Teleport (pick an online player), Mode (pick one of four), Kick, Ban, Op/Deop; the reply line shows as a toast. The Whitelist segment says once: "Removing someone here doesn't unlink their Discord."
- Files: breadcrumb path, folders first, sizes; tap a text file → editor (monospace textarea, Save, unsaved-changes warning on leaving); too big or binary → the server's message plus Download; actions: New folder, Upload, Rename/Move, Delete (confirm lists the names).
- Backups: list with size and date; Create (optional name); Download; Restore (confirm with `typeToConfirm` = the backup's name, plus a "Delete files that aren't in the backup" switch, off by default); Delete (confirm).
- Settings: Sign out; Change password; Change PebbleHost key; Disconnect Claude (confirm); "What Claude did" list (newest first: time, tool, summary, ✓/✗ as icons with text alternatives); app version.

- [ ] **Step 1: Write the failing e2e tests.**

```ts
test('change a player\'s game mode', async ({ page }) => { /* Players → mossy → Mode → Creative → fake.state.commands.at(-1) === 'minecraft:gamemode creative mossy' */ });
test('whitelist add refuses a bad name before sending', async ({ page }) => { /* 'kai stop' → message 'Names are 1–16 letters, numbers or _'; nothing sent */ });
test('edit and save server.properties', async ({ page }) => { /* change motd line, Save → fake file updated; leaving with unsaved changes asks first */ });
test('a huge log offers download instead of opening', async ({ page }) => { /* logs/huge.log → 'too big to open here' + Download */ });
test('restoring a backup needs its name typed', async ({ page }) => { /* Restore button disabled until the exact name is typed; restore sent with truncate false */ });
test('settings lists what Claude did', async ({ page }) => { /* seed via connectClaude + a tool call; entry 'power' visible */ });
test('disconnect Claude asks first', async ({ page }) => { /* confirm → 'Claude is disconnected.' */ });
```

- [ ] **Step 2: Run.** Expected: FAIL.
- [ ] **Step 3: Implement** the screens in the mockups' style.
- [ ] **Step 4: Run.** `npm run typecheck && npm test`. Expected: all PASS. Screenshot each screen at 390×844 and check against the Global Constraints look (contrast, 44 px targets, nothing under the tab bar).
- [ ] **Step 5: Commit.** "Players, Files, Backups and Settings screens"

---

### Task 11: Final deploy, README and hand-over

**Files:**
- Modify: `README.md` (what it is, the address, how to add the connector in Claude, how to change the key, how to deploy, the free-plan notes), `wrangler.jsonc` if needed

- [ ] **Step 1: Full suite.** `npm run typecheck && npm test`. Expected: PASS.
- [ ] **Step 2: Deploy** with the Task 6 credential: `npm run build && npx wrangler deploy`. Expected: `/api/health` ok on the live address; the owner's existing setup and session still work (Store keeps them).
- [ ] **Step 3: Owner adds the connector** in Claude (Settings → Connectors → Add custom connector → `https://panel.silkyrealm.com/mcp`), signs in, allows it, and asks Claude "how's the server doing?" Expected: Claude uses `server_status` / `lag_report`, and the entry appears under "What Claude did".
- [ ] **Step 4: Commit and push.** "Deploy notes and README"; push to `tiranyasu/silkyrealm-panel` (attach with `add_repo` first if not yet attached).
