# Atlas Daylight Skin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A GitHub repo that turns each uploaded Atlas APK into a Daylight-skinned copy (`com.atlasfield.app.daylight`) and publishes it as a Release.

**Architecture:** `patch.sh` → `patcher.py` decodes the APK with apktool, renames the package and its unique names, adds an `onPageCommitVisible`/`onPageFinished` hook to every `WebViewClient` subclass under `com/atlasfield/app`, rebuilds, adds a separately compiled `classes2.dex` holding `SkinLoader` (+ the skin as an asset), aligns, signs and self-checks. A GitHub Actions workflow runs it on every APK pushed to `input/` and attaches the result to a Release.

**Tech Stack:** bash, Python 3 (stdlib only), apktool 2.12.1, Android SDK build-tools 35.0.0 (`d8`, `zipalign`, `apksigner`, `aapt2`), platform `android-35` (`android.jar`), JDK 17+, GitHub Actions, Playwright (preview only).

**Spec:** `docs/superpowers/specs/2026-12-09-atlas-daylight-skin-design.md` (in the Fieldmaxx repo).

## Global Constraints

- New package: `com.atlasfield.app.daylight`; label `Atlas Daylight`. Class names unchanged.
- Every `com.atlasfield.app.`-prefixed authority and declared/used permission in the manifest, and every `const-string` equal to a renamed authority, gets the `com.atlasfield.app.daylight.` prefix. (Seen in Atlas_6: `com.atlasfield.app.files`, `com.atlasfield.app.androidx-startup`, `com.atlasfield.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`.)
- apktool pinned: v2.12.1, SHA-256 `66cf4524a4a45a7f56567d08b2c9b6ec237bcdd78cee69fd4a59c8a0243aeafa`.
- Skin is appearance only: no `display:none`, no smaller sizes, touch targets ≥ 44 px, text contrast ≥ 4.5:1.
- Skin only applies on pages whose host is `atlasfieldapp.com`.
- Output never published unless every self-check passes and the APK is signed with the secret key.
- Camera (native) is left alone.
- Secrets: `SKIN_KEYSTORE_B64`, `SKIN_KEYSTORE_PASSWORD`, `SKIN_KEY_ALIAS`, `SKIN_KEY_PASSWORD`.

## Review Focus

1. The friend later adds his own `onPageFinished`/`onPageCommitVisible` → the hook is inserted at the top of his method, not duplicated (test in Task 2).
2. The pop-up WebView (`MainActivity$Chrome$1`) opens a non-Atlas page (OneDrive, Google Maps) → no skin there (host check, Task 1 test).
3. Atlas's *custom* theme writes inline variables on `<html>` → the skin still wins (`!important`, Task 3 check).
4. Same APK uploaded twice, or a file name with spaces → the workflow re-publishes over the existing release instead of failing, and the tag is sanitized (Task 4).
5. Secrets missing in a run → the job fails before building; no unsigned APK published (Task 4).

---

### Task 1: SkinLoader and its dex

**Files:**
- Create: `loader/src/com/atlasfield/skin/SkinLoader.java`
- Create: `tools/env.sh` (finds/installs SDK pieces and apktool into `.tools/`, verifies apktool SHA)
- Create: `tools/build-loader.sh` → writes `build/loader/classes.dex`
- Test: `tests/test_loader.sh`

**Interfaces:**
- Produces: `public static void com.atlasfield.skin.SkinLoader.inject(android.webkit.WebView view)` (smali descriptor `Lcom/atlasfield/skin/SkinLoader;->inject(Landroid/webkit/WebView;)V`); `static boolean SkinLoader.isAtlas(String url)`; asset name `atlas-skin.css`.
- Produces: `tools/env.sh` exports `APKTOOL_JAR`, `BUILD_TOOLS`, `ANDROID_JAR`.

- [ ] Step 1: Write `tests/test_loader.sh`: builds the dex, then asserts with `$BUILD_TOOLS/dexdump` that `Lcom/atlasfield/skin/SkinLoader;` with `inject` exists; and runs a JVM check of `isAtlas` (compile `SkinLoader` against `android.jar` stubs is not runnable on JVM, so `isAtlas` lives in a tiny pure-Java helper `HostCheck.isAtlas(String)` that the test runs with plain `java`): `https://atlasfieldapp.com/` → true, `https://www.atlasfieldapp.com/x` → true, `https://atlasfieldapp.com.evil.io/` → false, `https://onedrive.live.com/` → false, `null` → false.
- [ ] Step 2: Run it; expect failure (files missing).
- [ ] Step 3: Implement. `inject`: if `!isAtlas(view.getUrl())` return; read the asset once (cache in a static `String`, UTF-8) via `view.getContext().getAssets()`; `view.evaluateJavascript("(function(){if(document.getElementById('atlas-skin'))return;var s=document.createElement('style');s.id='atlas-skin';s.textContent=" + JSONObject.quote(css) + ";(document.head||document.documentElement).appendChild(s);})()", null)`; swallow and log (`Log.w("AtlasSkin", …)`) any exception so a skin problem never crashes the app. `build-loader.sh`: `javac --release 8 -cp $ANDROID_JAR` → `d8 --min-api 26 --lib $ANDROID_JAR`.
- [ ] Step 4: Run the test; expect PASS.
- [ ] Step 5: Commit.

### Task 2: The patcher

**Files:**
- Create: `patcher.py`, `patch.sh` (wrapper: sources `tools/env.sh`, runs `build-loader.sh` if needed, calls `patcher.py`)
- Create: `tools/make-key.sh` (local dev key into `.tools/dev.keystore`, used when the `SKIN_*` env vars are absent)
- Test: `tests/test_patcher.py` (unittest), fixture `input/Atlas_6.apk`

**Interfaces:**
- Consumes: Task 1's `build/loader/classes.dex`, env from `tools/env.sh`.
- Produces: `patch.sh IN.apk [OUT_DIR=out]` → `OUT_DIR/<stem>-daylight.apk`, exit 0; non-zero with `patch: <step>: <reason>` on any failure. `patcher.py` functions used by tests: `add_hooks(smali_text: str) -> str`, `rename_manifest(xml: str, old: str, new: str) -> tuple[str, set[str]]` (returns renamed names), `rename_strings(smali_text: str, names: set[str], old: str, new: str) -> str`.

- [ ] Step 1: Write unit tests: `add_hooks` on a class without the two methods appends both (each calls `SkinLoader.inject(p1)` then `invoke-super`); on a class that already has `onPageFinished` inserts the call as its first instruction and does not add a second `onPageFinished`; applying `add_hooks` twice changes nothing the second time. `rename_manifest` on Atlas_6's manifest renames the three names in Global Constraints and leaves `android:name="com.atlasfield.app.MainActivity"` alone. `rename_strings` rewrites `const-string v1, "com.atlasfield.app.files"` and leaves other strings.
- [ ] Step 2: Write the end-to-end test (skipped when the SDK is missing): patch `input/Atlas_6.apk`, then on the output: `aapt2 dump badging` shows `package: name='com.atlasfield.app.daylight'` and `application-label:'Atlas Daylight'`; `apksigner verify` exits 0; the zip contains `assets/atlas-skin.css` and `classes2.dex`; decode the output and assert both `MainActivity$1` and `MainActivity$Chrome$1` contain `SkinLoader;->inject`, and no manifest authority/permission starts with `com.atlasfield.app.` unless it starts with `com.atlasfield.app.daylight.`.
- [ ] Step 3: Run; expect failures.
- [ ] Step 4: Implement `patcher.py`: decode (`apktool d -f`), set `renameManifestPackage` in `apktool.yml`, rename manifest names and matching smali strings, set `app_name`, apply `add_hooks` to every class under `smali*/com/atlasfield/app/` whose `.super` is `Landroid/webkit/WebViewClient;` (self-check: at least one), copy `skin/daylight.css` to `assets/atlas-skin.css`, `apktool b`, add `build/loader/classes.dex` as `classes2.dex` (self-check: the decoded app has no `smali_classes2`, else name it `classesN.dex` for the next free N), `zipalign -p -f 4`, `apksigner sign` with the `SKIN_*` env (or the dev key), then run the Step 2 checks as self-checks before reporting success.
- [ ] Step 5: Run all tests; expect PASS.
- [ ] Step 6: Commit.

### Task 3: The Daylight skin

**Files:**
- Create: `skin/daylight.css`, `skin/fonts/README.md` (where the embedded Manrope came from + its licence, OFL)
- Create: `tools/embed-font.py` (downloads Manrope latin woff2 once, writes the `@font-face` block with a base64 `src`)
- Create: `preview/preview.js` (Playwright: loads `https://atlasfieldapp.com/` and `/board.html` at 390×844, injects the CSS exactly as `SkinLoader` does, screenshots before/after into `preview/out/`)
- Test: `tests/test_skin.py`

**Interfaces:**
- Consumes: Atlas's variables (`--bg --panel --raised --line --text --muted --accent --ink --todo --done --skip --danger --me --goodt --warnt`) and classes from `https://atlasfieldapp.com/app.css` (`.bar`, `.icon-btn`, `.btn`, `.btn.primary`, `.chip`, `.chip.on`, `.chips`, `.progress`, `.sheet`, plus those found for cards, job list, point sheet, toggles, tabs when reading the full `app.css`).
- Produces: `skin/daylight.css`, the file Task 2 copies.

- [ ] Step 1: Write `tests/test_skin.py`: parses the variable block and asserts contrast ≥ 4.5 for `--text` and `--muted` on `--bg`, `--panel`, `--raised`; `--ink` on `--accent`; `--goodt`/`--warnt`/`--danger` on `--panel`. Asserts the file contains no `display:\s*none`, that every variable declaration in the `html` block carries `!important`, and that the selector list covers `html`, `html[data-theme=light]`, `html[data-theme=custom]`.
- [ ] Step 2: Run; expect failure.
- [ ] Step 3: Write the skin. Layer 1 values (from B): `--bg #ecebe6; --panel #f6f6f3; --raised #ffffff; --line #dcdcd6; --text #0b0b0c; --muted #5f5f66; --accent #0b0b0c; --ink #ffffff; --done #3f9a4a; --goodt #1f5f2a; --todo #e8a13a; --warnt #8a5a12; --danger #c62828; --skip #8a8a90; --me #2f6bff`. Layer 2 from the screenshots: pill shapes on chips/buttons/icon buttons, selected chip = black pill, top bar and sheets as rounded floating cards (28–32 px), job cards white 24 px radius, Manrope with heavy weights on titles and numbers, black bottom area for primary actions where Atlas already groups them (Take photo stays the strongest button). Leave Leaflet tiles and markers alone.
- [ ] Step 4: Run the test; expect PASS. Run `preview/preview.js`; look at the screenshots and fix anything unreadable.
- [ ] Step 5: Commit.

### Task 4: GitHub workflow, key and first release

**Files:**
- Create: `.github/workflows/skin.yml`, `README.md`, `.gitignore` (`.tools/ build/ out/ preview/out/ *.keystore`)
- Test: the first real run on `input/Atlas_6.apk`

**Interfaces:**
- Consumes: `patch.sh` (Task 2), the four secrets.

- [ ] Step 1: Workflow: on `push` to `input/**.apk` and `workflow_dispatch`; `permissions: contents: write`; first step fails with "Add the SKIN_* secrets" if any secret is empty; set up JDK 17, cache `.tools/`; for each APK added or changed in the push (all of `input/*.apk` on manual runs), run `patch.sh`, then `gh release create <tag> out/<stem>-daylight.apk --title "<stem> Daylight"` where `<tag>` = stem lowercased with non `[a-z0-9.-]` → `-`, plus `-daylight`; if the tag exists, `gh release upload --clobber`.
- [ ] Step 2: Make the release key (`keytool -genkeypair -storetype PKCS12 -keyalg RSA -keysize 4096 -validity 36500 -alias atlas-daylight`, random passwords), store the four secrets via the GitHub API, and save one backup copy (keystore + passwords) for the owner outside the repo.
- [ ] Step 3: README: what it is, upload steps from the phone, install steps (allow "install unknown apps", install next to Atlas, sign in once), what to try after installing, what to do when a run fails, keep the backup key safe.
- [ ] Step 4: Push with `input/Atlas_6.apk`; watch the run; expect a release `atlas-6-daylight` holding `Atlas_6-daylight.apk`; download it and re-run the Task 2 output checks on it.
- [ ] Step 5: Commit any fixes.
