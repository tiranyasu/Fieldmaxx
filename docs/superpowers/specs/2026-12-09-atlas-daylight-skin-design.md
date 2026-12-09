# Atlas Daylight skin: a patched copy of a friend's app (design)

Date: 2026-12-09
Status: approved by the owner 2026-12-09 ("GitHub works, go ahead")

## 1. Intent and why

The owner and a friend both use **Atlas**, the friend's field-survey app (the
"web clone of Cadastrus" that the Fieldmaxx design mentions). The friend
updates it constantly but can't settle on a look; the owner can, and wants
the **Daylight** look ("B" on the style canvas,
https://claude.ai/artifact/UawA6pHRd5AW29F9mFUop3, frames B-Map and B-Point)
on the Atlas they use every day, **while still getting every feature the
friend adds**.

Success: the owner installs a Daylight-skinned Atlas on the phone, it works
exactly like the friend's (camera, stamp, photo uploads, map, sync), it looks
like B, and when the friend ships something new the owner gets it either with
no effort (website changes) or by running one command (new APK).

## 2. How Atlas is built (evidence, 2026-12-09)

- The APK (`Atlas_6.apk`, package `com.atlasfield.app`) is a thin native
  shell: `MainActivity` shows a WebView that loads `https://atlasfieldapp.com/`.
  The native code is small: `MainActivity` (with a `Bridge` exposed through
  `addJavascriptInterface` and a `WebChromeClient`), `CameraOverlay` (CameraX
  camera with stamp and HOA), `PhotoQueue`, `SendWorker` (WorkManager
  uploads), `Stamper`. The page calls back into native with
  `window.atlasSent()`, `window.atlasNativeHoa(...)`, `window.atlasUpdate`.
  The WebViewClient overrides `shouldOverrideUrlLoading` but not
  `onPageFinished`. A FileProvider uses the authority
  `com.atlasfield.app.files`.
- **Every screen is the website**: plain JS modules (`js/main.js`, `core.js`, …)
  + one stylesheet `app.css` (~42 KB, ~144 class selectors) + Leaflet for the
  map.
- **Colours are all CSS variables** on `:root`: `--bg --panel --raised --line
  --text --muted --accent --ink --todo --done --skip --danger --me --goodt
  --warnt`. Atlas already has `dark` (default), `light`
  (`html[data-theme=light]`) and `custom` themes; `applyTheme()` in `core.js`
  sets `data-theme` on `<html>` and, for custom, writes the variables as
  inline styles on `<html>`.
- Its stylesheet already aims at outdoor use: 44–56 px touch targets, a
  light theme "for bright sun".

## 3. Goals, non-goals, anti-goals

Goals
1. A **skin**: one stylesheet that gives Atlas the Daylight look (B).
2. A **patch script**: `Atlas_N.apk` in → `Atlas_N-daylight.apk` out, signed
   with the owner's own key, that loads the skin into every Atlas page.
3. The skinned copy **installs next to the friend's original** (it has its own
   package name), so the original never has to be uninstalled and no waiting
   photos are lost.
4. Website-only updates reach the skinned copy with no action; a new APK
   needs one run of the script.

Non-goals
- Changing what any screen does, moving or hiding features, rewriting the
  page's HTML. The skin changes appearance only.
- A switch between several skins, or a settings screen for the skin.
- Publishing or sharing the skinned APK beyond the owner (and the friend, if
  he wants it). No Play Store.
- Anything for iPhone.

Anti-goals (failure even if it "works")
- A feature of the friend's that stops working in the skinned copy (camera,
  stamp, HOA, uploads, update notice, login).
- Text that becomes unreadable (contrast below 4.5:1), or touch targets made
  smaller than Atlas's own.
- Photos lost because of the switch-over.
- The skin breaking a new screen the friend adds. When something it styles
  is renamed, that piece must simply fall back to the friend's look.

## 4. Approaches considered

1. **Ask the friend to add a "load a skin" option** to Atlas. Most durable,
   nothing to redo, but depends on his agreement. Not chosen by the owner.
2. **Patch the friend's APK with a script** (**chosen by the owner**). Keeps
   all his native features; website updates flow through; each new APK needs
   one script run.
3. **The owner's own WebView app that loads the website with the skin.**
   Ruled out: the camera, stamp and background uploads live in the friend's
   APK, so they would be lost or have to be rebuilt and kept in step.

(An app that injects into another app at runtime isn't possible on an
unrooted Android phone, which is why the owner's first idea became 2.)

## 5. What gets built

### 5.1 The skin (`atlas-skin/skin/daylight.css`)

Two layers, in this order, so the first survives any update:

1. **Variables.** Daylight values for every Atlas variable, applied whatever
   theme Atlas thinks it's in: on `html`, `html[data-theme=light]` and
   `html[data-theme=custom]`, with `!important` so the inline styles of
   Atlas's custom theme don't win. Palette from B: warm light ground
   `#ecebe6`, cards `#f6f6f3` / white, ink `#0b0b0c`, muted `#5f5f66`
   (both pass 4.5:1 on the cards), done green `#3f9a4a` with
   `#cfe6c4` tint, waiting amber `#e8a13a`, danger kept clearly red. The
   accent becomes near-black (B uses black pills as its accent), with white
   text on it (`--ink: #fff`).
2. **Components**, by Atlas's own class names: pill shapes (`border-radius:
   99px`) for `.chip`, `.btn`, `.icon-btn`; selected chip = black pill, white
   text; larger, rounder cards and the bottom sheet (`.sheet`) with 28–32 px
   corners and a soft shadow; the top bar (`.bar`) as a floating rounded card;
   big, heavy numerals for progress counts and point names (Manrope 700–800,
   tight letter spacing). The exact selectors come from the owner's
   screenshots of the logged-in screens (§7).

Rules for the skin:
- CSS only. No script changes the page apart from the loader in 5.2.
- Never `display: none`, never change sizes downward, never change layout
  order. Touch targets stay ≥ 44 px.
- The font is embedded in the CSS (a Latin subset of Manrope as a base64
  `woff2`), because Atlas works offline and a Google Fonts link would fail
  with no signal. System font is the fallback.
- The Leaflet map tiles and markers are left alone unless a screenshot shows
  a clear need; markers are drawn by Atlas's JS and are part of how the crew
  reads the map.

### 5.2 The loader (in the patched APK)

- The skin ships inside the APK as an asset (`assets/atlas-skin.css`).
- A small helper class (`SkinLoader`, written in Java, compiled and
  converted to smali by the script) reads the asset once and, through the
  existing WebView's `evaluateJavascript`, adds
  `<style id="atlas-skin">…</style>` to the page's `<head>` if it isn't there
  yet.
- It runs on every page load: the script adds `onPageCommitVisible` and
  `onPageFinished` overrides to every WebViewClient subclass in Atlas's own
  package (found by `.super`, not by name; Atlas_6 has two: the main screen
  `MainActivity$1` and the pop-up window client `MainActivity$Chrome$1`), each
  calling `SkinLoader` before doing whatever the parent class does.
  `SkinLoader` only styles pages on `atlasfieldapp.com`, so pop-ups to other
  sites are untouched.
- Atlas is a single-page app, so after the first load the style stays put
  across screens.

### 5.3 The patch script (`atlas-skin/patch.sh`)

`./patch.sh path/to/Atlas_N.apk` →
`out/Atlas_N-daylight.apk` (+ a one-line summary). Steps:

1. Decode with apktool (a pinned version, downloaded and checked by SHA-256
   on first run into a git-ignored `atlas-skin/.tools/`).
2. Rename the package to `com.atlasfield.app.daylight` so the copy installs
   next to the original: the manifest package, the app label ("Atlas
   Daylight"), and **every other name that starts with `com.atlasfield.app`
   and must be unique on the phone**: provider authorities (e.g. the
   FileProvider's `com.atlasfield.app.files`), declared permissions (e.g.
   `com.atlasfield.app.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`) and their
   uses, in the manifest and as string constants in the smali. Class names
   stay as they are. (A permission left with the old name and a different
   signing key would stop Android installing the copy next to the original.)
3. Copy the skin into `assets/`, add `SkinLoader`, add the two overrides.
4. Build with apktool, `zipalign`, sign with `apksigner` using the owner's
   key (`atlas-skin/keystore.properties` + keystore, git-ignored; a helper
   makes the key on first run, like Fieldmaxx's `tools/make-release-key.sh`).
5. **Self-check, and refuse to output an APK if any check fails**: the
   at least one WebViewClient subclass was found and hooked; no authority or declared
   permission still carries the old `com.atlasfield.app` prefix; `apksigner verify` passes; the output's package name is the
   new one. The error says which step failed, so a big change in the friend's
   APK stops the script instead of producing a broken app.

Android build tools come from the same SDK setup Fieldmaxx uses
(`tools/android-sdk.sh`).

### 5.3a Where it runs: GitHub (owner's decision)

The signing key must survive forever (a lost key means the next skinned APK
can't install over the last one), and cloud sessions are wiped, so the script
runs in **GitHub Actions** in a new private repository:

- The owner uploads the friend's new APK into the repo's `input/` folder (from
  the GitHub website or app, phone included).
- A workflow runs `patch.sh` on it and publishes a **GitHub Release** named
  after the APK with `Atlas_N-daylight.apk` attached, ready to download on
  the phone. A failed self-check fails the run and publishes nothing.
- The keystore and its password live in the private repo itself, at
  `keys/atlas-daylight.keystore` and `keys/atlas-daylight.pass` (owner's
  decision, 2026-12-09, replacing Actions secrets: "Only Claude and I are ever
  going to read it"; this session also could not write Actions secrets). The
  repo must stay private: anyone who can read it can sign an update phones
  accept. The owner keeps one backup copy outside the repo. `SKIN_*` env
  variables still override the repo key if ever set.
- A push that changes the skin or the patcher rebuilds every APK in `input/`
  and replaces the files in their releases.
- `patch.sh` still runs locally too (Linux), for development and tests.

### 5.4 Behaviour the owner should know

- The skinned copy is a **separate app** on the phone: sign in once; its jobs
  and settings are its own (the website keeps the data on the friend's server,
  so jobs show up after sign-in; photos still waiting in one copy stay in that
  copy).
- When Atlas says an update is available, the friend's updater installs his
  plain app (the other package). It doesn't touch the skinned copy. To get
  the new native features in the skinned copy, run the new APK through the
  script.
- The owner should tell the friend they're running a skinned copy of his app.
- **The camera keeps the friend's look.** It is native code (`CameraOverlay`),
  which the CSS can't reach, and restyling it would mean re-patching
  scrambled native resources on every APK. (Builder's call, recorded here.)
- The owner currently uses Atlas's *custom* theme (purple accent). The
  skinned copy ignores Atlas's theme setting; the original keeps it.

## 6. Where it lives

A new private repository, `atlas-daylight-skin`, in the owner's GitHub
account: `patch.sh`, `skin/daylight.css`, `loader/SkinLoader.java`,
`.github/workflows/skin.yml`, `input/`, a short README, and tests. This
design doc stays in Fieldmaxx, where the conversation started.

## 7. Open inputs and what's left to the builder

- **Owner's screenshots** of Atlas's logged-in screens. Received 2026-12-09:
  job list, job map (top bar, chips with progress underline, progress and
  daylight strips, client's-folder line, Leaflet map, floating Map / locate /
  + buttons), job menu sheet, Settings, Performance (My stats, Leaderboard,
  Team), point sheet (status pill, Take photo / Not done, stamp preview,
  tag chips, comment, photo strip, note, Delete / From gallery / Directions /
  Edit, Client folder), camera (native, black, confirms §5.4). Layer 1 and the whole
  script don't depend on them. No sign-in by the builder: screenshots only.
- Left to the builder: the exact smali for the overrides and the helper;
  apktool version; how the preview page is set up; tests for the script
  (at least: patch the provided `Atlas_6.apk`, check the output's manifest,
  provider authorities, asset, the added methods, and the signature);
  checking the skin's contrast numbers.
- Can't be checked here: running the patched app on a phone (no emulator in
  this environment). The owner installs it and reports back; the README
  lists what to try (sign in, open a job, take a photo with the stamp, see it
  upload).
