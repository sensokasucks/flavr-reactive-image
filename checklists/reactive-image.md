# Checklist — Reactive Image

Home: this repo (`reactive_image.py`). The old Node app (`legacy/`) was deleted 2026-12-18: its server.js was unused and a risk; it stays in git history if ever needed.

## Must keep

- [ ] Native Python app (tkinter + sounddevice + Pillow + pynput + optional pyserial). Not Electron.
- [ ] Mic tiers: idle → soft → speak → loud.
- [ ] Custom states: hold **or** toggle hotkeys (pynput). Priority **hold > toggle > audio**.
- [ ] Settings window is scrollable.
- [ ] HTTP control on **3851** for tablet / ESP. Default bind `127.0.0.1`; LAN only via `control.http_lan` (Settings checkbox). Cross-site browser requests refused unless `control.allow_cross_site`.
- [ ] Optional USB serial for Arduino.
- [ ] Bounce, live intensity, chroma-key background, debug HUD.
- [ ] Capture path is **Window Capture**, not a Webpage source.
- [ ] `build.bat` still produces `ReactiveImage.exe`.
- [ ] `start.bat` still runs from source.
- [ ] No Node / browser renderer comes back “to add a browser preview”; the native app is the only one.

## Drop risks

- Binding HTTP to `0.0.0.0` in the default config without saying so.
- Dropping serial when touching the HTTP control path.

## After-change verify

- [ ] README still lists custom states, HTTP :3851, serial, and `build.bat`.
- [ ] README still says port 3851; Stream Core's Sources & overlays list still links `http://127.0.0.1:3851/status`.
