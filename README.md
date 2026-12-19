# Phone ⇄ Laptop Desktop Mode Pack

Use your Android phone like a computer — on your laptop **and** on a TV/monitor.
No Samsung phone needed. Works with any Android 8.0+ phone (tested on Infinix NOTE 60 Pro, Android 16).

**Three downloads (Releases section, v1.0.0):**

| File | What it is | Size |
|---|---|---|
| `InfiDEX.apk` | **Easiest — single APK on the phone only.** Install, open **Infi DEX**; laptop needs nothing installed (open the address in Chrome/Edge). Starts the Web viewer by itself on open | ~72 MB |
| `DesktopMode-Share-Pack.zip` | RustDesk (see laptop on phone, fully wireless) + Infinix Dex Mode APK (TV/monitor) + step-by-step readme | ~58 MB |
| `OpenAndroidDeX-Portable-Patched.zip` | Laptop app that opens a real desktop on your laptop (phone apps in windows, taskbar, phone as touchpad) | ~132 MB |

Direct links:
- https://github.com/GANTLA-RAVIKUMAR/Dex-Mode/releases/download/v1.0.0/InfiDEX.apk
- https://github.com/GANTLA-RAVIKUMAR/Dex-Mode/releases/download/v1.0.0/DesktopMode-Share-Pack.zip
- https://github.com/GANTLA-RAVIKUMAR/Dex-Mode/releases/download/v1.0.0/OpenAndroidDeX-Portable-Patched.zip

---

## Quickest way — ONE APK on the phone, NOTHING on the laptop (browser mode)

1. Install `InfiDEX.apk` on the phone and open **Infi DEX** from the app
   list. A desktop opens on the phone (taskbar, app drawer, windows).
2. The phone asks to start screen capture — tap **Allow / Start now**.
   The Web viewer starts by itself and a small pill above the dock shows
   the address, for example `Infi DEX · 192.168.1.20:8787 · Code 123456`.
3. For mouse/keyboard control from the laptop, turn on the accessibility
   service once: **Settings → Accessibility → Infi DEX → ON**.
4. On the laptop open **Chrome or Edge** (nothing to install), type that
   address, enter the 6-digit code. The desktop appears in the browser:
   - clicks become touches, keys type into the focused field
   - files: browse/download from the phone, drag files onto the page to send
5. Network — any one of these works:
   - **Wi-Fi:** phone and laptop on the same Wi-Fi. The pill shows the
     Wi-Fi address.
   - **USB tethering (no Wi-Fi needed):** connect the USB cable, phone:
     **Settings → Hotspot & tethering → USB tethering ON** (or tap the pill
     when it says "USB connected" to open that screen). The pill then shows
     the `192.168.42.x:8787` address — type it in the laptop browser.
   - **Phone hotspot:** turn on the phone's hotspot and connect the laptop
     to it; the pill shows the hotspot address.
   Tap the pill to open the full Web viewer window (address, copy button,
   code, picture/quality switches).

Note: in this mode the phone's own screen shows the same desktop (the browser
views the phone's display). If you want the phone to stay a normal phone while
the desktop is on the laptop, use the PC app in Part 2 instead.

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
