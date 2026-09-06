# 🔨 Build it yourself

Don't fancy trusting a stranger's binary? **Good instinct, keep it.** Here's how to make your own.

This turns the Python app into a standalone Windows build that runs without Python installed on the target machine. The in-game Workshop mod is built separately in ModBuddy from the source in `modbuddy/`, and isn't covered on this page.

---

## 🧰 One-time setup

**Python 3.13**, and one clone.

```bash
cd xcom_anarchymusicengine
python -m venv venv
venv\Scripts\pip install -r requirements.txt
venv\Scripts\pip install nuitka
```

> 📖 **The documentation is in this repository now.** It used to be a separate
> wiki repo that had to be cloned alongside the code, and the build copied one
> file out of it. Everything under `wiki/` is rendered into `manual/` by
> `tools/build_manual.py` and bundled, so the whole manual ships with the app
> and opens in your browser offline. Nothing to clone, nothing to remember.

`requirements.txt` is **seven packages, every one of them pinned to an exact version** — numpy, pydub, audioop-lts, PyAudio, pedalboard, av and PySide6-Essentials. Nothing floats. A build you make today and the same build made a year from now pull identical wheels, which is the only reason a checksum in `build.json` means anything at all.

Nuitka isn't in the list on purpose — it builds the app, it isn't part of it.

## 🏗️ Build

```bash
venv\Scripts\python.exe make_release.py
```

**Not Nuitka directly.** The script quietly does several things you'd otherwise have to remember by hand, and forgetting any single one of them ships a broken release:

- 📖 **Regenerates the manual** from `wiki/` before the build reads it, so editing a page and forgetting the generator can't ship the previous release's documentation
- 🧹 Deletes the versioned folder first and refuses to continue if it can't — a builder overwrites what it produces but never removes what it doesn't, so incremental builds silently inherit debris from every previous version
- 🚫 **Refuses to package** if the folder has runtime state sitting in it, which happens the moment you run the app straight out of `dist/` (otherwise you'd ship your own personal config and music folders to everyone downloading it — ask me how I know)
- 📄 Copies in `update_manually.bat`, and writes `create_config.bat` from `src/bootstrap.py` rather than from a second copy that could drift
- 🔐 Writes `build.json` with a **SHA-256** for every file — a fingerprint that changes if so much as one byte does, so an update can prove it downloaded what it meant to — then checks its own work
- 📛 Names absolutely everything correctly

It takes roughly two minutes. It is slow, not hung.

You get:

```
dist/AnarchyME_v<version>/
  AnarchyME.exe          <- the app
  update_manually.bat         <- opens the releases page if all else fails
  create_config.bat           <- writes xipod_config.json when the app won't open
  manual/                     <- the whole wiki, rendered, opened by the Docs button
  _internal/
    build.json                <- checksums, so an update can verify itself
    xipod_defaults.json
    helpers/  audio/  assets/ <- the bundled resources
    ...                       <- Python runtime, Qt
dist/AnarchyME_v<version>.zip
```

`build.json` sits **inside `_internal/`**, not beside the exe. It's proof of what the build contains, not something anyone is meant to open, and a stray `.json` next to the exe reads as clutter — which is an invitation to delete it. Deleting it costs the user their download verification and their half-applied-update warning, silently. Builds up to 2.4.2 put it at the root and the app still reads it there, so an old install can still be updated.

> ⚠️ **The FOLDER carries the version. The EXE does not.** That's not an
> oversight — it's load-bearing, for two reasons. The versioned folder is what
> lets an update install itself beside a running copy instead of fighting it
> for the same filename. And because the update installs *beside* the old one
> rather than over it, a versioned exe name would change on every update and
> **break every desktop shortcut and every non-Steam-game entry** pointing at
> it, in exchange for nothing.

**Size, measured on the last build made — v2.4.4: 174.0 MB installed, 70.3 MB zipped.** That build predates `audio/` moving out of the Steam mod and into the app, and `audio/` weighs 3.5 MB, so the next one lands a shade above both numbers.

## 🔢 Before a release

Bump `__version__` in **`src/version.py`**, then upload the zip `make_release.py` produces to the release folder under **exactly the name it was given**.

**The filename is the only place the version lives.** Releases sit in a public Google Drive folder, which has no notion of a tag, a title or an asset list — so `AnarchyME_v1.0.1.zip` carries its own version and `updater.newest_asset` reads it straight back out of the name. Rename the zip and nothing fails loudly; every install simply stops finding updates. `make_release.py` pins the name it produces against what the updater looks for, and refuses to build if the two disagree.

**Never rebuild a version that's already published.** Two different builds under one number means the updater will never offer the newer one to anyone, and `build.json` will disagree with whatever zip is actually in the folder.

---

## 📁 Why a folder, not a single file

Nuitka builds in `--standalone` mode — an exe plus its runtime in one folder — rather than packing everything into a single self-extracting file.

- Qt starts noticeably faster without the self-extract step slowing it down
- `xipod_config.json` and `xipod_presets.json` land **next to the exe**, where people can actually find and back them up (see `src/paths.py` — `data_path()` resolves to the exe's own folder in a build and the project root from source)
- Nothing unpacks to a temp folder that evaporates when the app exits, which is what makes the settings above possible at all

## 📦 What ships, and what you still need

**Bundled:** Python 3.13, PySide6-Essentials, PyAV (which carries ffmpeg's decoders along with it), numpy, pydub, audioop-lts, pedalboard and PyAudio — plus everything `make_release.py`'s `--include-data-*` flags name, one line at a time:

| What | Why it's in there |
|---|---|
| `xipod_defaults.json` | the shipped presets and their defaults |
| `helpers/state_folders.json` | the state taxonomy — the app **refuses to start** without it |
| `helpers/tag_roles.json` | the filename-tag vocabulary — same, refuses to start |
| `helpers/cue_vocabulary.json` | the tactical cue wire — same again; without it the app can't read the log at all |
| `helpers/ui_text.json` | every word the interface shows; missing, it degrades to printing key names |
| `helpers/dialogue.json` | everything the station says |
| `audio/` + `audio/xipod_sfx.json` | the tuning sting and the vinyl crackle, **3.5 MB** |
| `assets/banner.png` | the banner, 512 px |
| `assets/check_x.svg`, `assets/combo_arrow.svg` | loaded by `url()` from the stylesheet, so they have to be real files on disk — a missing tick is a checkbox that looks identical checked and unchecked, with no error anywhere |
| `manual/` | the whole manual, rendered from `wiki/`. Without it the Docs button has nothing to open |

The sting and the bed used to ship inside the Steam Workshop mod. Three things retired that: the mod is UnrealScript that writes log lines and never plays a sound, Steam **overwrites** the Workshop folder on every mod update, and the app and the mod version independently — so anyone a version behind, or not subscribed at all, silently had no sting and no crackle.

**Not bundled — still needed on the player's end:**
- The **in-game Workshop mod** and **MMS**, same as always
- **Nothing else.** ffmpeg used to be a prerequisite. It isn't any more, hasn't been for a while.

**Folders the build deliberately never contains:**
- `impulses/` — the Convolution effect's impulse responses. An IR is somebody's recording of somebody's room and carries its own licence, so **this app ships none and may ship none.** An absent folder is the ordinary case; the player drops their own `.wav` files in beside the exe and the "Which room" dropdown fills itself.
- `vst/` — third-party plugin binaries with their own licences, for the Load VST slot. Same rule.

---

## 🐋 Keeping the size down

The build sits at ~174 MB installed. **It used to be 507 MB.**

The culprit was the old embedded-browser Web Player: it dragged QtWebEngine in, and QtWebEngine was almost all of that number. **We were shipping an entire copy of Chromium just so you could look at one web page.** That feature is gone, and nothing in the current bundle mentions WebEngine at all.

Rules for keeping it that way:

- 🚨 **Install `PySide6-Essentials`, never plain `PySide6`.** The bare meta-package drags in `PySide6-Addons`, which is exactly what carries QtWebEngine back in. A venv with Addons installed is the easiest possible way to accidentally re-bloat everything back to half a gigabyte — and there is no longer a spec `excludes` list standing between you and that, so the venv is the whole defence.

  > *Careful:* `pip uninstall PySide6-Addons` deletes shared Qt DLLs that Essentials still needs to function. Reinstall with `--force-reinstall --no-deps` afterwards, or QtWidgets stops importing entirely.

- ✂️ **`--noinclude-qt-translations`** drops Qt's `.qm` translation files; the app never calls `QTranslator`. This replaces a hand-written prune pass the old spec ran, which also dropped `opengl32sw.dll` (~20 MB, the Mesa software-GL fallback that was only ever a WebEngine concern). **Worth checking on the first Nuitka build** whether that DLL comes back — the prune pass is gone with the spec and nothing replaces that half.
- 🖼️ The bundled banner is **`assets/banner.png`** — 512×512, 1.00 MB. Image files are named **one at a time** rather than by collecting the folder, which is what keeps the rest of `assets/` out: the banners in there are 1.9–2.7 MB each and no build has any use for them.

**The largest remaining block is `av.libs` — 62.6 MB across 25 files — and it genuinely can't be trimmed further.** `avcodec` statically imports the video codec DLLs, so deleting any of them breaks `import av` outright. This is what an audio-only app is carrying:

| | |
|---|---|
| `libx265` | 12.2 MB |
| `libSvtAv1Enc` | 7.3 MB |
| `libvpx` | 2.5 MB |
| `libx264` | 2.2 MB |

Twenty-four megabytes of video encoders, for an app that only ever decodes audio. Annoying. Unavoidable, at least for now.

---

## 🧪 Testing what you built

**Run the tests first:**

```bash
venv\Scripts\python.exe -m unittest discover -s tests
```

**Then check the zip:**

You want one top-level folder, `AnarchyME.exe` present under that exact name, `_internal/build.json` sitting there, and no `xipod_config.json`, `xipod_presets.json`, `music/` or `addon_projects/` lurking anywhere inside.

**Then test the update path:**

```bash
update_test.bat
```

Point it at an old install and then at your new zip. It runs the **real** updater — same verification, same helper script, same install logic — without publishing anything to anyone.

> ⚠️ **You need two builds of your own to practise on.** The updater only recognises an `AnarchyME.exe`, so there is nothing to test against until you have built twice. Build two versions and keep the older zip.

> Do this whenever the updater, the build, or the release naming scheme changed. The update path is the one piece of this app that **cannot be tested just by using the app normally.**

Going further than that — the revert path, what survives an update, what a half-failed one leaves behind — has its own runbook at **`tests/updater/README.md`**, including the one trap that makes a tester think the updater has hung when it hasn't. Worth reading before you go poking.

**Smoke-test the exe:**

```powershell
$p = Start-Process dist\AnarchyME_v<version>\AnarchyME.exe -PassThru
Start-Sleep 9
if ($p.HasExited) { "CRASHED $($p.ExitCode)" } else { "OK"; Stop-Process $p.Id -Force }
```

The exe is windowless, so a startup crash is otherwise completely silent — no window, no error, just a process that was briefly alive. If it does fall over, it now leaves a note at **`%TEMP%\anarchyme_crash.log`**.

---

## 🪤 Gotchas

- **New bundled resource?** Add an `--include-data-files=` (or `-dir=`) flag in **`make_release.py`** *and* read it via `paths.resource_path()`. Missing the flag works fine from source and then quietly vanishes in the exe — a failure that only shows up after packaging. `tests/test_sources_of_truth.py` fails on it instead, and checks the *destination* too, not just that the filename appears somewhere.
  > This is exactly how the manual nearly shipped missing: while there were two builders there were two lists, the manual reached only one of them, and the build that ships carried no documentation at all.
- **Anything the app *writes*** goes through `paths.data_path()`, never `resource_path()`. The distinction is not cosmetic: `resource_path` points at the bundle, which is read-only and, in a single-file build, a temp dir that evaporates the instant the app exits.
- **Anything imported lazily** — only when it's first needed, rather than at startup — may need an explicit `--include-module=` or `--include-package=` in `make_release.py`, because the builder finds what to bundle by following imports and a lazy one isn't up there where it can see it. `pedalboard` and `av.utils` are already listed for this reason. Add a lazy import and it has to go in that list in the same breath, or it works perfectly from source and vanishes in the exe.
- `build/` and `dist/` are git-ignored; `make_release.py` and `manual/` are tracked.
- **Supported audio extensions live in exactly one place:** `AUDIO_EXTENSIONS` in `src/library.py`. Add a format there and update the tables in `music/music_readme.md` and [Making a music pack](Making-a-music-pack) to match — and check `src/decode.py` actually reads it too. PyAV handles far more formats than the list advertises, but we only expose what we've actually tested.

---

Built it yourself? Good. Now you know exactly what's running on your machine, which is more than most people can honestly say about anything else installed on it. *Vigilo Confido.*
