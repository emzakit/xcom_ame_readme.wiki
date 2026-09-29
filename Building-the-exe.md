# 🔨 Build it yourself

**How to build the app from the source code, so you don't have to trust anyone's download.** This page is for developers and for anyone whose antivirus has made them suspicious.

Download it here:

https://drive.google.com/drive/folders/1WSQk0aXRQExnR4gbJlhFQTb8tA83d_vo

Why is it not on GitHub? Wasn’t fully explained to me, but the OG version had a Spotify and YouTube feature being routed through an audio channel and that seemed to have caused a stir and got all my accounts suspended for a while…

This no longer has it, but I decided to play it safe.

It turns the Python code into a Windows program that runs on a machine with no Python installed. The in-game Workshop **mod** is built separately in ModBuddy from the source in `steam/XiPod/`, and isn't covered here.

> 🎵 **Making a music pack needs none of this.** No SDK, no ModBuddy, no build at all — you copy a folder. See [Making a music pack](Making-a-music-pack).

---

## 🧰 One-time setup

**Python 3.13**, and one clone.

```bash
cd xcom_anarchymusicengine
python -m venv venv
venv\Scripts\pip install -r requirements.txt
venv\Scripts\pip install nuitka
```

> 📖 **The documentation lives in this repository now.** It used to be a separate wiki repo you had to clone alongside the code, and the build copied one file out of it. Everything under `wiki/` is turned into web pages in `manual/` by `tools/build_manual.py` and packed into the build, so the whole manual ships with the app and opens in your browser offline. Nothing to clone, nothing to remember.

`requirements.txt` is **seven packages, every one of them locked to an exact version** — numpy, pydub, audioop-lts, PyAudio, pedalboard, av and PySide6-Essentials. Nothing floats. A build you make today and the same build made a year from now install identical packages, which is the only reason the fingerprints in `build.json` mean anything at all.

Nuitka isn't in that list on purpose — it builds the app, it isn't part of it.

## 🏗️ Build

```bash
venv\Scripts\python.exe make_release.py
```

**Not Nuitka directly.** The script quietly does several things you'd otherwise have to remember by hand, and forgetting any one of them ships a broken release:

- 📖 **Rebuilds the manual** from `wiki/` before the build reads it, so editing a page and forgetting to rebuild can't ship the previous release's documentation
- 🧹 Deletes the versioned folder first, and refuses to continue if it can't. A builder overwrites what it produces but never removes what it doesn't, so without this, each build quietly inherits leftovers from every previous version
- 🚫 **Refuses to package** if the folder has files the app made while running, which happens the moment you run the app straight out of `dist/`. Otherwise you'd ship your own settings and music folders to everyone downloading it — ask me how I know
- 📄 Copies in `update_manually.bat`, and writes `create_config.bat` from `src/bootstrap.py` rather than from a second copy that could drift out of date
- 🔐 Writes `build.json` with a **fingerprint** for every file — a SHA-256, which changes if so much as one byte does, so an update can prove it downloaded what it meant to — then checks its own work
- 📛 Names absolutely everything correctly

It takes roughly two minutes. It's slow, not hung.

You get:

```
dist/AnarchyME_v<version>/
  AnarchyME.exe          <- the app
  update_manually.bat         <- opens the releases page if all else fails
  create_config.bat           <- writes xipod_config.json when the app won't open
  manual/                     <- the whole wiki, rendered, opened by the Docs button
  _internal/
    build.json                <- fingerprints, so an update can verify itself
    xipod_defaults.json
    helpers/  audio/  assets/ <- the bundled resources
    ...                       <- Python runtime, Qt
dist/AnarchyME_v<version>.zip
```

`build.json` sits **inside `_internal/`**, not beside the app. It's proof of what the build contains, not something anyone is meant to open, and a stray `.json` next to the app looks like clutter — which is an invitation to delete it. Deleting it silently costs the user their download check and their half-applied-update warning.

> ⚠️ **The FOLDER carries the version. The EXE does not.** That's not an oversight — it matters, for two reasons. The versioned folder is what lets an update install itself beside a running copy instead of fighting it for the same filename. And because the update installs *beside* the old one rather than over it, a versioned exe name would change on every update and **break every desktop shortcut and every non-Steam-game entry** pointing at it, in exchange for nothing.

**Size, measured on the v2.0.0 build: 194 MB installed, 78.1 MB zipped.**

---

## 📁 Why a folder, not a single file

Nuitka builds in `--standalone` mode — the program plus everything it needs, in one folder — rather than packing it all into a single self-extracting file.

- Qt starts noticeably faster without the self-extract step slowing it down
- `xipod_config.json` and `xipod_presets.json` land **next to the program**, where people can actually find and back them up (see `src/paths.py` — `data_path()` points at the program's own folder in a build, and the project root when running from source)
- Nothing unpacks to a temp folder that vanishes when the app exits, which is what makes the point above possible at all

## 📦 What ships, and what you still need

**In the build:** Python 3.13, PySide6-Essentials, PyAV (which brings ffmpeg's decoders along with it), numpy, pydub, audioop-lts, pedalboard and PyAudio — plus everything `make_release.py`'s `--include-data-*` flags name, one line at a time:

| What | Why it's in there |
|---|---|
| `xipod_defaults.json` | the sounds that ship with the app, and their default values |
| `helpers/state_folders.json` | the list of music folders and what plays where — the app **refuses to start** without it |
| `helpers/tag_roles.json` | the tag words the app looks for in filenames — same, refuses to start |
| `helpers/cue_vocabulary.json` | the list of battle events the mod can report — same again; without it the app can't read the log at all |
| `helpers/ui_text.json` | every word the interface shows; missing, it falls back to printing internal names |
| `helpers/dialogue.json` | everything the station says |
| `audio/` + `audio/xipod_sfx.json` | the tuning sound, and the file that says which clip it is, **2.3 MB** |
| `assets/xipod_icon.png` | the window and tray icon, 512 px square |
| `assets/check_x.svg`, `assets/combo_arrow.svg` | loaded by `url()` from the stylesheet, so they have to be real files on disk — a missing tick is a tick box that looks identical ticked and unticked, with no error anywhere |
| `manual/` | the whole manual, built from `wiki/`. Without it the Docs button has nothing to open |

The tuning sound used to ship inside the Steam Workshop mod. Three things retired that: the mod is UnrealScript that writes log lines and never plays a sound, Steam **overwrites** the Workshop folder on every mod update, and the app and the mod are versioned separately — so anyone a version behind, or not subscribed at all, silently had no tuning sound.

**Not in the build — still needed on the player's end:**
- The **in-game Workshop mod** and **Music Modding System**, same as always
- **Nothing else.** ffmpeg used to be a prerequisite. It isn't any more, and hasn't been for a while.

**Folders the build deliberately never contains:**
- `impulses/` — the room recordings the Real room effect uses. A room recording is somebody's recording of somebody's building and carries its own licence, so **this app ships none and may ship none.** An empty folder is the ordinary case; the player drops their own `.wav` files in beside the program and the "Which room" dropdown fills itself.
- `vst/` — third-party audio plugins with their own licences, for the Load VST slot. Same rule.

---

## 🐋 Keeping the size down

The build sits at about **194 MB installed**. **It used to be 507 MB.**

The culprit was the old built-in Web Player: it dragged QtWebEngine in, and QtWebEngine was almost all of that number. **We were shipping an entire copy of Chromium just so you could look at one web page.** That feature is gone, and nothing in the current build mentions WebEngine at all.

Rules for keeping it that way:

- 🚨 **Install `PySide6-Essentials`, never plain `PySide6`.** The plain one drags in `PySide6-Addons`, which is exactly what carries QtWebEngine back in. A venv with Addons installed is the easiest possible way to accidentally re-bloat everything back to half a gigabyte — and there's no longer an exclude list in a build file standing between you and that, so the venv is the whole defence.

  > *Careful:* `pip uninstall PySide6-Addons` deletes shared Qt DLLs that Essentials still needs. Reinstall with `--force-reinstall --no-deps` afterwards, or QtWidgets stops importing entirely.

- ✂️ **`--noinclude-qt-translations`** drops Qt's `.qm` translation files; the app never calls `QTranslator`. This replaces a hand-written trimming step the old build file ran, which also dropped `opengl32sw.dll` (~20 MB, a software graphics fallback that was only ever a WebEngine concern). **Worth checking on your first Nuitka build** whether that DLL comes back — the trimming step went with the old build file, and nothing replaces that half of it.
- 🖼️ The bundled icon is **`assets/xipod_icon.png`** — 512×512, 0.44 MB, downscaled from the 2048 px original. Image files are named **one at a time** rather than by grabbing the whole folder, and that is what keeps `assets/artwork/` out: the two full-size PNGs are 4.4 and 6.2 MB and the layered PSDs beside them are 16 and 50 MB. None of it is any use to a build, and an icon is never drawn anywhere near 2048 px.

**The largest remaining block is `av.libs` — 62.6 MB across 25 files — and it genuinely can't be trimmed further.** `avcodec` hard-wires the video codec DLLs, so deleting any of them breaks `import av` outright. This is what an audio-only app is carrying:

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

Point it at an old install and then at your new zip. It runs the **real** updater — same checks, same helper script, same install logic — without publishing anything to anyone.

> ⚠️ **You need two builds of your own to practise on.** The updater only recognises an `AnarchyME.exe`, so there's nothing to test against until you've built twice. Build two versions and keep the older zip.

> Do this whenever the updater, the build, or the release naming scheme changed. The update path is the one piece of this app that **cannot be tested just by using the app normally.**

Going further than that — going back a version, what survives an update, what a half-failed one leaves behind — has its own guide at **`tests/updater/README.md`**, including the one trap that makes a tester think the updater has hung when it hasn't. Worth reading before you go poking.

**Smoke-test the program:**

```powershell
$p = Start-Process dist\AnarchyME_v<version>\AnarchyME.exe -PassThru
Start-Sleep 9
if ($p.HasExited) { "CRASHED $($p.ExitCode)" } else { "OK"; Stop-Process $p.Id -Force }
```

It has no console window, so a startup crash is otherwise completely silent — no window, no error, just a process that was briefly alive. If it does fall over, it leaves a note at **`%TEMP%\anarchyme_crash.log`**.

---

## 🪤 Gotchas

- **New bundled file?** Add an `--include-data-files=` (or `-dir=`) flag in **`make_release.py`** *and* read it through `paths.resource_path()`. Miss the flag and it works fine from source, then quietly vanishes in the build — a failure that only shows up after packaging. `tests/test_sources_of_truth.py` fails on it instead, and checks where it lands too, not just that the filename appears somewhere.
  > This is exactly how the manual nearly shipped missing: while there were two builders there were two lists, the manual reached only one of them, and the build that ships carried no documentation at all.
- **Anything the app *writes*** goes through `paths.data_path()`, never `resource_path()`. The difference isn't cosmetic: `resource_path` points into the build, which is read-only and, in a single-file build, a temp folder that vanishes the instant the app exits.
- **Anything imported lazily** — only when it's first needed, rather than at startup — may need an explicit `--include-module=` or `--include-package=` in `make_release.py`. The builder works out what to pack by following imports, and a lazy one isn't up at the top where it can see it. `pedalboard` and `av.utils` are already listed for this reason. Add a lazy import and it has to go in that list in the same breath, or it works perfectly from source and vanishes in the build.
- `build/` and `dist/` are git-ignored; `make_release.py` and `manual/` are tracked.
- **Supported audio extensions live in exactly one place:** `AUDIO_EXTENSIONS` in `src/library.py`. Add a format there and update the tables in `music/music_readme.md` and [Making a music pack](Making-a-music-pack) to match — and check `src/decode.py` actually reads it too. PyAV handles far more formats than the list advertises, but we only offer what we've actually tested.

---

Built it yourself? Good. Now you know exactly what's running on your machine, which is more than most people can honestly say about anything else installed on it. *Vigilo Confido.*
