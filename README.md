# Phone ⇄ Laptop Desktop Mode Pack

Use your Android phone like a computer — on your laptop **and** on a TV/monitor.
No Samsung phone needed. Works with any Android 8.0+ phone (tested on Infinix NOTE 60 Pro, Android 16).

**Two downloads (Releases section, v1.0.0):**

| File | What it is | Size |
|---|---|---|
| `DesktopMode-Share-Pack.zip` | RustDesk (see laptop on phone, fully wireless) + Infinix Dex Mode APK (TV/monitor) + step-by-step readme | ~58 MB |
| `OpenAndroidDeX-Portable-Patched.zip` | Laptop app that opens a real desktop on your laptop (phone apps in windows, taskbar, phone as touchpad) | ~132 MB |

Direct links:
- https://github.com/GANTLA-RAVIKUMAR/desktop-mode-pack/releases/download/v1.0.0/DesktopMode-Share-Pack.zip
- https://github.com/GANTLA-RAVIKUMAR/desktop-mode-pack/releases/download/v1.0.0/OpenAndroidDeX-Portable-Patched.zip

---

## You need

- Android phone 8.0 or newer
- Windows 10/11 laptop (for laptop mode)
- USB **data** cable (charge-only cables will not work)
- Optional, for TV/monitor mode: USB-C to HDMI adapter + a phone with video-out

## Part 1 — See/control the LAPTOP from your PHONE (fully wireless)

1. On the laptop, open `RustDesk-Windows.exe` from the Share Pack.
   It shows **Your Desktop** with an ID and a Password. Keep it open.
2. On the phone, install `RustDesk-Android.apk` and open it.
3. Type the laptop ID in **Remote ID** → **CONNECT** → enter the laptop password.
4. The laptop screen now appears on your phone. Control it with touch.
   Same Wi-Fi is fastest; with internet it works from anywhere.
   Keep the password private.

No cable is needed for this part, ever.

## Part 2 — Phone apps as a desktop on the LAPTOP

1. Extract `OpenAndroidDeX-Portable-Patched.zip`. Open
   `portable\open-android-dex-tauri.exe`.
2. On the phone: **Settings → About phone → tap "Build number" 7 times**,
   then **Developer options → USB debugging ON**.
3. Connect the USB cable **once** (1 minute). On the phone tap **Allow**
   and tick **“Always allow from this computer”**.
4. First time, allow every permission the phone asks:
   *Display over other apps*, *Notifications*, *Accessibility*,
   *Start now* (screen sharing).
5. A desktop opens on the laptop: taskbar, windows you can drag/resize,
   app drawer. Use the laptop keyboard and mouse.
6. **Unplug the cable** — it keeps working over Wi-Fi (phone and laptop on
   the same Wi-Fi, Android 11+). Next time it reconnects by itself.
   On some phones also enable **Wireless debugging** in Developer options.

Notes:
- **Sound follows where you are:** use the phone → sound on the phone;
  use the Dex window → sound on the laptop. It switches automatically
  (1–3 seconds). Manual override: taskbar gear icon → **Media output**.
- **Back button:** in-app Back goes back a page; Back on the app's home
  page minimises the window (taskbar tile; click it to restore).
- **Text too small?** Desktop Settings → **Display size** → larger size.
- **WhatsApp-type apps** open fullscreen and have no Dex caption bar.
  Open those from the PC app's **Apps** tab instead — that window has its
  own Back/minimise/close bar.

## Part 3 — Phone Dex Mode on a TV / MONITOR (optional)

1. Install `InfinixDexMode.apk` (in the Share Pack) and open it once.
   Optional: install [Shizuku](https://shizuku.rikka.app/) and grant it
   access for better input binding (basic use works without).
2. Connect phone → TV/monitor with a USB-C to HDMI adapter.
3. The phone asks **“Enable Infinix Dex Mode?”** — it auto-detects a
   connected keyboard/mouse. Tick what you have, tap **Enable**.
   - Keyboard: yes → no soft-keyboard popups while typing;
     no → the phone keyboard types on the TV.
   - Mouse: no → the phone itself becomes the touchpad/cursor.
4. The desktop opens on the TV/monitor.

Needs phone hardware video-out (many phones, e.g. older Pixels, do not
have it — no app can add it). Samsung phones already have real DeX.

## Troubleshooting

- **Windows blue warning** on first run: *More info → Run anyway*.
  Normal for portable apps.
- **Phone not detected:** unlock the phone, use a data cable, keep USB
  debugging ON, try another USB port.
- **Desktop text tiny:** increase Display size (Part 2 notes).
- **No sound on laptop:** taskbar gear → Media output → *Computer only*.
- **Keyboard popup on phone while typing on laptop:** type inside the
  Dex window and don't touch the phone screen (except touchpad use).

## Credits & licences

Built on open-source projects (thank you):

- **Open Android DeX** — <https://github.com/dotnetdreamer/open-android-dex> (GPL-3.0)
- **Extend** — <https://github.com/jqssun/android-display-extend> (GPL-3.0)
- **RustDesk** — <https://github.com/rustdesk/rustdesk>
- **scrcpy** — <https://github.com/Genymobile/scrcpy> (Apache-2.0)

Local patches (window-daemon rebuild for the caption Back button,
Back-at-home minimises, sound follows the focused surface, "My Phone"
wallpaper slot) are documented in `PATCHES.md`. This pack is GPL-3.0;
see `LICENSE`.
