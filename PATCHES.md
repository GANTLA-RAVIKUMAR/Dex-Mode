# Local patches on top of Open Android DeX v0.3.37 (portable bundle)

These are installed-user fixes for the Infinix NOTE 60 Pro test phone.
Backups of the originals sit next to the patched files (`*.orig`).

## 1. Window daemon (`resources\bin\openandroiddex-wmd.dex`) — rebuilt

The v0.3.37 bundle's dex predates the `TASKKEY` verb, while its launcher
already sends it — so every caption Back/Copy/Paste failed with
`ERR unknown TASKKEY` (logcat `DexCaption`). Rebuilt from current
upstream source (`openandroiddex-wmd/build.cmd`, javac 21 + d8,
android-36) and replaced the bundle file. Verified: caption Back logs
`key 4 for task …: OK <ms>` instead of `ERR unknown TASKKEY`.

## 2. Launcher (`resources\bin\openandroiddex-launcher.apk`) — patched build

Built with `:app:assembleDebug` from `src-ref2\openandroiddex-launcher`
(same package/versionCode 337, same checked-in debug key as the bundle):

- `Wallpapers.java`: new **"My Phone"** spec rendering
  `/sdcard/Android/data/com.ccrstech.openandroiddex.launcher/files/phone_wallpaper.jpg`
  (cover-crop; dark gradient fallback while missing). The actual photo
  file is still pending user identification — Gallery filename needed.
- `CaptionService.onBack`: after sending KEYCODE_BACK, if the task has
  disappeared (Back finished the root activity), relaunch its top
  activity and minimise the fresh task. In-app navigation (task stays
  visible) is untouched. Verified on Edits: home-page Back minimises
  (taskbar tile, tap restores); in-editor Back returns to the project
  list without minimising.

Attempted and reverted: captioning letterboxed fullscreen tasks
(WhatsApp refuses freeform, opens `mode=fullscreen`). Forcing a caption
strip on it recreated the virtual display in a loop and dropped the
session, so fullscreen tasks keep upstream behaviour (no caption).
For WhatsApp, the PC **Apps** window (own title bar with Back) is the
working route.

## 3. Audio follows the focused surface (launcher + daemon)

`CaptionService` watches real interaction events
(`TYPE_WINDOW_STATE_CHANGED` / `VIEW_CLICKED` / `VIEW_FOCUSED` /
`VIEW_TEXT_CHANGED` on app windows, added to the service's runtime
event types) and, on a surface transition, calls the existing
`DexMedia.setAudioMode`: phone screen (display 0, non-launcher/
non-SystemUI app) → `phone`; desktop display → `computer`. Applied
only on transitions, so a manual pick inside one surface stands until
the person switches surfaces. Polling the globally focused display was
tried first and flapped (it drifts back to the phone while the desktop
is idle); the daemon keeps a read-only `FOCUSID` verb from that
attempt. Verified live: Dex tap → computer, phone Settings → phone,
Dex click → computer (logcat `audio context … sound to …` +
`[media] sound will play on: … (live)`).

## Rebuild notes

- `src-ref2` is a sparse clone (launcher + wmd + doc, GPL-3.0 upstream).
- wmd dex must be built from a path without spaces (`build.cmd`'s javac
  argfile breaks on `Default Project`); built under
  `%LOCALAPPDATA%\Temp\opencode\wmd-build`.
- Relaunching the PC app after replacing bundle files re-pushes both
  payloads on connect.
