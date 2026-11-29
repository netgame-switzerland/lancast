# LANcast – Specification

The product and the program are called **LANcast** (`LANcast.exe`, window and tray titles). The project, repository and crate keep the name `lancast`.

Findings, sources and the reasoning behind decisions are in `docs/DECISIONS.md` (referenced as D<n>).

## 1. Goal
A participant launches a single exe, picks their game window and clicks "Go live". An NDI® source then appears on the LAN, carrying the window image and **only the game's audio** (no Discord, no system sounds). No installation, no configuration, and no OBS on the participant's machine.

The app shows a small live preview and an audio level meter, so the participant can see that picture and sound are actually being captured. It lives in the system tray while sending.

## 2. Non-goals (v1)
- No receiving and no projector control. The central machine handles that with OBS + DistroAV or NDI Studio Monitor.
- No webcam, no microphone, no overlays.
- No own encoding and no recording. The NDI SDK compresses (SpeedHQ, full bandwidth).
- No NDI|HX (H.264/H.265). The standard SDK cannot send it; that needs the commercial Advanced SDK (D6).
- No macOS or Linux.

## 3. User flow and UI

### 3.1 Main window (egui)
Before sending (window picker):
```
┌─ LANcast ──────────────────────────────────────────────┐
│ Choose the window to cast                              │
│ ┌─┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─┐         │
│ │<│ │ (live    │ │ (live    │ │ (live    │ │>│         │
│ │ │ │ thumb)   │ │ thumb)   │ │ thumb)   │ │ │         │
│ │ │ │▣ Title…  │ │▣ Title…  │ │▣ Title…  │ │ │         │
│ └─┘ └──────────┘ └──────────┘ └──────────┘ └─┘         │
│ Source name: [ war3 ]  NDI name: MY-PC (war3)        │
│ Audio: game only (checked)                             │
│ [ Send ]                                               │
│ ☑ Close and minimize to tray   ☐ Always on top         │
│ ☑ Show capture border          ☐ Capture cursor        │
│ ▸ Advanced                                             │
│ NDI® is a registered trademark of Vizrt NDI AB. ndi.video │
└────────────────────────────────────────────────────────┘
```
Below the carousel, as soon as a window is selected, the **live preview** and the L/R audio meter appear. They are centered and scale with the window. At the bottom: source name, status, the centered **Go live**/Stop button, and the **Settings** panel (Window / Capture / Video / Audio / … in a framed grid), collapsed by default; its header and the event name stay visible, and the open/closed state is remembered (D46).

- **Preview before sending.** Selecting a window starts a preview capture without NDI: 20 fps, plus game audio for the meter if game-only audio is available. Video is read back only while the preview is visible, and the preview image is made straight from the readback (D21).
- **Preview quality.** The image is produced at the size it is displayed, in physical pixels (up to 1920×1080), with area averaging, and refreshes about 20 times per second.
- **Switching to the session.** "Go live" replaces the preview capture with the session; "Stop" returns to the preview. Changing the border or cursor option restarts the preview, so the effect is visible immediately.
- **While sending, the carousel is locked** (requirement 2026-10-17, D22):
  - no clicking, scrolling, dragging or arrows; the arrows are shown disabled
  - the cast window is scrolled into view and marked with a red frame and a **LIVE** badge
  - all other tiles, including their live thumbnails, are dimmed
  - the heading becomes a padlock plus "Window selection is locked while casting – press Stop to choose another window"

1. The participant launches `LANcast.exe`. The main window opens and the tray icon appears.
2. **Window picker: a carousel like Alt-Tab** (requirement 2026-10-17, D19).
   - **Tiles:** four are visible, and the carousel cycles endlessly. The most recent window is on the left, like Alt-Tab. Each tile shows a **live thumbnail** of the window, the exe's icon, the title and the process name. A click selects the tile.
   - **Movement is continuous** (D20):
     - the mouse wheel or touchpad scrolls it softly over the carousel
     - it can be **dragged ("pulled")** with mouse or finger, with momentum after release
     - afterwards it eases onto the nearest tile
     - the arrows move by one tile
   - **Order:** like Alt-Tab, i.e. Z-order, most recently active first; LANcast's own window is excluded.
   - **Last cast window** (D54): Go live remembers the window's program and title. At the next start, LANcast selects that window as soon as it is open: the same program with the same title, else that program's most recently used window. It stops trying after the first selection, automatic or by the user. It never goes live by itself.
   - **Search** (D53): a field right of the heading. Typing anywhere in LANcast (when no other text field has the cursor) starts a search there. The carousel scrolls to the first window, in carousel order, whose title or exe name contains all typed words, ignoring case, and outlines it; all windows stay in the carousel. With several matches, "2 of 5" and up / down buttons appear next to the field; the buttons or the Down / Up keys step to the next / previous match (wrapping around). Enter selects the outlined window, and the next Tab focuses Go live (Enter or Space there goes live); after going live the focus is on Stop. The outline and the focus ring use the Windows accent color. Esc clears the search. Disabled while casting.
   - **Refresh:** every 2 s. Known windows keep their place, new windows are inserted at the front, and the centered window stays centered.
   - **Thumbnails:** DWM thumbnails (`DwmRegisterThumbnail`, the Alt-Tab mechanism). They are composited by Windows, cost no CPU and send nothing to the game process (anti-cheat safe).
   - **Icons:** read from the exe file (`SHGetFileInfo`).
   - **Window list:** `src/windows_list.rs` (D9).
     1. Enumerate windows with `EnumWindows`.
     2. Keep visible, non-cloaked, unowned, non-tool windows that have a title.
     3. Get the PID with `GetWindowThreadProcessId` and the path with `QueryFullProcessImageNameW`.
     4. Create the capture item from the HWND.

     The WGC system picker (`GraphicsCapturePicker`) is not used, because it returns neither the HWND nor the PID.
3. **Stream name**: `Hostname (Username - Gamename)`, e.g. `LAN-PC-07 (Player1 - war3)` (D26).
   - NDI prepends the hostname itself (D4); LANcast sends `Username - Gamename`. The UI shows the resulting full name.
   - "Your name" defaults to the Windows login name, is editable, and is saved globally (§4.6).
   - In an organizer or event edition, a personal event link can set the name instead; it is then fixed while that event is in force (D38). If a configuration loaded from the event's `source` is for another event, the name is kept but marked with its old event (e.g. `Alice [NetGame 2026]`) until the new event's personal link confirms it, and a notice says so (D47).
   - "Game" is proposed from the process name without `.exe` (e.g. `war3`), is editable, and is remembered per process.
4. **Go live / Stop**: "Go live" starts streaming and "Stop" ends it. If the target window closes, sending stops automatically and a notice appears (also as a tray notification).
5. **Preview (miniview)**: a live preview of what is sent.
   - About 320×180, letterboxed, refreshed at 10–15 fps. It is shown only while the window is visible.
   - When no frames arrive, it says "No picture: window minimized?" or "Please use borderless windowed mode" (§5.1).
6. **Audio meter**: one vertical bar per channel (L/R) in the style of the OBS audio mixer.
   - Scale −60…0 dBFS. Zones: green below −20, yellow −20…−9, red from −9 dB (OBS defaults, D12).
   - Each bar shows the RMS level, the peak level and a peak-hold marker.
   - Next to the meter, the audio mode is shown: "Game only" (process loopback) or "System audio – includes Discord etc." (fallback, §5.2). A dot marks whether non-silent audio is arriving.
   - **System-audio warning (requirement 2026-10-17).** The fallback must be impossible to miss, and the user must see it **before** switching to the game, because nobody reads the window or the log while playing.
     1. **Pre-flight check on selection.** As soon as the user selects a window (not only on "Go live"), lancast checks whether process loopback can be activated for that PID. The check activates and initializes the client, then releases it; this takes a few milliseconds (D7, D16).
     2. **If it fails, show a prominent warning banner** (amber/red, icon, above the Send button):
        > ⚠ Game-only audio is not available on this system. lancast would send **all system audio** – everyone will hear your Discord, music and notifications.

        The Go live button is replaced by two explicit choices: **"Go live with system audio"** and **"Go live without audio"**. A plain "Go live" that silently uses system audio is not allowed.
     3. **While sending with system audio:**
        - The tray icon shows a distinct warning state (amber, not the normal green).
        - The tray tooltip says "sending SYSTEM audio".
        - A Windows notification appears when sending starts: "lancast is sending ALL system audio (incl. Discord)".
        - The main-window banner stays visible.
     4. **Mid-session fallback:** if process loopback fails after "Go live" despite a passing pre-flight check, lancast does **not** silently fall back. It sends without audio, shows the banner and a notification, and offers to switch to system audio.
     5. The choice is not remembered across sessions; the warning appears every time.
   - The meter is only an indicator; there is no volume control in v1.
7. **Status line**: resolution, FPS actually sent, and the number of connected receivers (`connection_count`).
8. **Options**:
   - **Show capture border**: default **on** (requirement 2026-10-17; the player sees what is captured). It can be turned off where the OS allows it; the checkbox is disabled (always on) where the OS does not allow it (§5.1, D8).
   - **Capture cursor**: default off. It is disabled on systems that cannot turn the cursor off.
   - These options can change only while not sending. Changing them restarts the capture session.
   - **Close and minimize to tray**: default **off** (opt-in). When on, both × and minimize hide LANcast to the tray, but only while the tray icon can be reached (on the taskbar, or in the overflow with the ^ arrow turned on); otherwise LANcast behaves as if the option were off, and Settings says so and offers to open the taskbar settings (D29). When off, × quits and minimize behaves normally; while sending, × asks "Stop sending and quit LANcast?" first. There is no separate Quit button; quit with ×, or from the tray menu in tray mode.
   - **Always on top**: default off. Keeps LANcast above the game to check the setup. Works with borderless windowed games only.
   - **Theme**: System default (follows the Windows app theme), Light or Dark; default System default. Applies at once (D52).
9. **Advanced** (collapsed by default): discovery server (§5.4), FPS cap, max resolution. These are stored in the config.
10. Footer or About: "NDI® is a registered trademark of Vizrt NDI AB" with a link to https://ndi.video/ (D5).

### 3.2 Tray icon
- The tray icon is always present while LANcast runs. Its overlays show the state: red REC dot = casting, **REC + amber dot = casting SYSTEM audio** (§3.1 item 6), amber dot alone = stopped unexpectedly (e.g. the window was closed).
- Tooltip: `lancast – sending war3 (1920×1080 60 fps, 2 receivers)` or `lancast – idle`.
- **Left click** shows or hides the main window.
- **Menu**: `Show window`, `Start sending` / `Stop sending` (Start uses the last selected window), separator, `Quit`.
- **× and minimize hide the main window to the tray** while "Close and minimize to tray" is on (opt-in, default off). `Quit` in the tray menu exits. The first time the window is hidden, a tray notification explains this; clicking it, or starting LANcast again, reopens the window.
- If the icon cannot be reached (Windows 11 puts new icons into the overflow, and its ^ arrow can be turned off), the window is never hidden to the tray: × quits and minimize is normal, so LANcast never vanishes (D29). The icon is still registered, for notifications and so that Windows offers to show it.
- **Icon:** the LANcast icon (`assets/icon-source.png`) with state overlays (preview in `docs/ICON.md`):
  - idle: plain icon
  - **casting: a glowing red REC dot, top right**
  - casting with SYSTEM audio: REC dot plus an amber dot, bottom right
  - stopped unexpectedly (error): amber dot only

  Red always means "on air", amber always means "attention".
- Implementation (D18): the tray is lancast's own `Shell_NotifyIconW` icon on a dedicated thread with its own message loop, so it is independent of eframe, which does not paint a hidden window.
  - The send session lives in a controller thread, so stop-on-close, tray state and notifications keep working while the window is hidden.
  - The window is hidden and shown with Win32 `ShowWindow` on the eframe HWND.
  - Preview and meter rendering are skipped while the window is hidden.
  - "Start sending" in the tray uses game audio only. If the pre-flight check failed, it opens the window instead, so system audio is never sent without the explicit choice.

## 4. Architecture
```
            ┌───────── tray icon (event handler) ─────────┐
            ▼                                              │
[UI thread (eframe/egui)] ◄── status, preview, levels ──┐  │
      │ start/stop, options                              │  │
      ▼                                                  │  │
[Controller] ──► [Video: WGC capture thread] ──frames──┐ │  │
             └─► [Audio: WASAPI loopback thread] ──────┤ │  │
                                                       ▼ │  │
                                          [NDI sender thread] (owns the Sender)
```
- **Channels.** Capture → NDI uses bounded `crossbeam-channel`s. When a channel is full, frames are dropped rather than blocking.
- **Preview and levels.** These go to the UI through "latest value" slots (a mutex-protected `Option`, or a channel of size 1 that is overwritten). They never block capture.
- **Single sender thread.** One NDI sender thread owns the `Sender` (`send_video_async` needs `&mut`). It runs with `clock_video = true, clock_audio = false` and submits audio from the same thread (D3).

Modules:
- `src/windows_list.rs`: enumerate and filter windows, map HWND → PID → process name (done in M0); Win32 backend in `windows_list/win32.rs`
- `src/os_caps.rs`: detect the OS build and feature support at startup (§5.0)
- `src/capture/video.rs`: video options, stats, preview and the per-frame pipeline (`FrameSink`: FPS cap, scaling, preview); `video_wgc.rs`: WGC via `windows-capture`, produces BGRA frames (CPU buffer)
- `src/capture/audio.rs`: audio types and level metering; `audio_wasapi.rs`: process loopback via the `wasapi` crate, with fallback to system loopback
- `src/ndi_out.rs`: NDI sender, frame conversion, timecode
- `src/ndi_config.rs`: writes the NDI config JSON for the discovery server (§5.4)
- `src/app.rs`: egui UI and controller
- `src/ui/preview.rs`, `src/ui/meter.rs`: preview widget and audio meter
- `src/tray.rs`: tray states and icon image; `tray/win32.rs`: tray icon, menu, show/hide
- Platform split (D32): Windows backends are `cfg(windows)`; other platforms compile against stubs (in the same file, or `src/unsupported/`) that report the feature as unavailable
- `src/config.rs`: `lancast.toml` next to the exe (FPS cap, max resolution, discovery server, options, source name per process)

### 4.5 Logging
`tracing` to stdout and to `logs\LANcast.log` in the data folder (§4.6). The previous run is kept as `LANcast.prev.log`, and the level is set via env `LANCAST_LOG`. **Window titles are logged at debug level only.** Participants may share their log file for troubleshooting, and titles can contain private text (browser tabs, documents). Info level identifies windows by process name and HWND.
With diagnostics on, a `diagnostics` line is logged every 5 s while sending (D57).

### 4.6 Config file and data folder (D23)
Following Windows conventions, everything LANcast writes is per-user, machine-specific data and lives in `%LOCALAPPDATA%\LANcast\`; nothing is written into the program folder:
- `LANcast.toml`: the settings.
- `ndi\ndi-config.v1.json`: LANcast's NDI configuration (§5.4).
- `logs\LANcast.log`: the log; the previous run is kept as `LANcast.prev.log`.

**Portable mode:** if a `LANcast.toml` exists next to the exe, that folder is used instead, e.g. on a USB stick. An empty file is enough.

The update check (§6, D37) adds `check_updates` (default on), `update_url` (empty = the latest GitHub release) and `skipped_update`.

All settings are optional. A missing file means defaults; an invalid one is kept as `LANcast.toml.bak`, and defaults are used. Settings are saved about 0.7 s after a change. The source name is remembered per game (exe name). The footer links to the folder ("Settings & logs folder").

## 5. Technical details

### 5.0 Supported Windows versions (graceful degradation)
Minimum: **Windows 10 version 1903 (build 18362)**, the first build where WGC can capture a window (`CreateForWindow`). Each feature is detected at runtime (`ApiInformation::IsPropertyPresent` / `GraphicsCaptureApi::is_*_supported()`, D8). A missing feature only disables that feature, never the app.

| Feature | Available from | Below that |
|---|---|---|
| Window capture (WGC) | 18362 (Win10 1903) | App shows an error and exits |
| Cursor on/off | 19041 (Win10 2004) | OS default (cursor visible); checkbox disabled |
| Border on/off | 20348 → in practice Win11 | Border always visible; checkbox disabled with hint |
| Process loopback (game audio only) | 20348 per docs; may work on Win10 19041+ | Fallback to system loopback, UI hint "System audio – includes Discord etc." |
| `MinUpdateInterval` (OS-side FPS cap) | 26100 (Win11 24H2) | FPS cap by dropping frames in our own code |

Windows 10 cannot be tested by the developer (D7); these paths are built "blind" against the documentation. Activation failures must therefore lead to the fallback without exceptions, with clear logging.

### 5.1 Video (Windows Graphics Capture)
- Use the `windows-capture` crate and create the item from the HWND.
- **Check every non-default session setting with `is_*_supported()` first.** windows-capture fails at startup otherwise (D8).
- Cursor **off** by default (user option).
- Capture border **off** by default where supported (user option).
  - Verified on Win11 26200: `IsBorderRequired = false` works for the unpackaged exe without `RequestAccessAsync` (D8), so no consent call is needed.
- Pixel format is BGRA8, sent as `BGRX` (alpha is irrelevant; with alpha NDI uses a costlier codec, D6).
- Size changes at runtime are handled by windows-capture (frame pool recreation). A minimized window produces no frames. The sender keeps the last frame, and NDI re-sends it to new receivers.
- WGC delivers frames only when the content changes. The NDI thread sends at most the FPS cap and does not duplicate frames in v1.
- FPS cap: default 60, configurable; best set to the show output's rate (the projector, usually 60). Enforced by a pacer on the capture thread that drops surplus frames before the readback: it keeps one tick per period and takes the frame whose compositor timestamp is nearest to each tick. `MinUpdateInterval` (where supported) is 1 ms, so every refresh is available. On a refresh rate that is a multiple of the cap (60/120/240 Hz for 60 fps) every gap is exactly one period; otherwise (144 Hz) gaps mix neighbouring refresh counts, each frame at most half a refresh off (D8, D59).
- Max resolution: default 1920×1080. Downscale larger windows on the CPU, keeping the aspect ratio; a box or bilinear filter is enough in v1.
- On a network link too slow for the max. resolution (e.g. 100 Mbit/s), a smaller 16:9 size is sent at the same frame rate; the settings show it, and "Keep it on a slow network link" overrides it. Max. resolution and frame rate can be changed while sending (D58).
- Preview: produced on the capture thread from the CPU frame, downscaled to ≤ 320×180 and swizzled to RGBA in one pass, at most 15 fps. It is produced only when the UI is visible.
- Diagnostics ("Diagnostics" toggle next to the settings, CLI `--diagnostics`): a separate window while sending and a log line every 5 s with frame gaps, frame counters, readback and send times, refresh rate, CPU and network adapter (D57).
- Known limitation: games in **exclusive fullscreen** may deliver black frames or none at all. The UI shows the hint "Please use borderless windowed mode".

### 5.2 Audio (WASAPI process loopback)
- Use the `wasapi` crate (0.26): `AudioClient::new_application_loopback_client(pid, include_tree = true)` (D7).
  - Call `wasapi::initialize_mta()` on the audio thread first.
  - Pass the PID of the window's process; it is the root of the tree.
- `GetMixFormat` is not supported, so set the format explicitly: 48 kHz, stereo, Float32, `StreamMode::EventsShared { autoconvert: true, buffer_duration_hns: 0 }`.
- Fallback: if activation or Initialize fails, use system loopback (default render endpoint). In the GUI this is never automatic: it requires the explicit choice after the pre-flight warning (§3.1 item 6). The CLI keeps the automatic fallback with a log warning.
- Silence:
  - Measured on Win11: the client delivers 10 ms packets continuously, even when the target is silent.
  - On `AUDCLNT_BUFFERFLAGS_SILENT`, write zeros.
  - If the stream falls more than 50 ms behind the wall clock, pad with silence. NDI must always receive continuous audio.
- Batch audio into 10 ms frames for NDI (480 samples). WASAPI delivers interleaved data and NDI wants planar FLTP; `AudioLayout::Interleaved` in grafton-ndi converts.
- Level metering on the audio thread, per 10 ms block and channel: sample peak and RMS in dBFS. The UI applies OBS-like ballistics (D12):
  - peak: instant attack, decay 11.76 dB/s
  - RMS: 300 ms integration
  - peak hold: 20 s

### 5.3 NDI output
- Use the `grafton-ndi` crate (2.0, NDI 6 SDK). Check the current API in the crate source when upgrading.
- Sender settings: `clock_video = true`, `clock_audio = false`. One sender thread submits both (D3).
- Video: `send_video_async` with two `VideoFrame`s alternating (the crate hands the previous frame back once the SDK has released it).
- Audio: planar float FLTP, 10 ms frames.
- **Audio level convention (D17).** NDI defines float 1.0 = +4 dBu, with full scale at 10.0 (20 dB headroom); NDI Studio Monitor follows this. OBS + DistroAV passes the floats through unchanged (1.0 = full scale).
  - Receivers at the party may be OBS + DistroAV, NDI Studio Monitor or **Resolume** (requirement 2026-10-17).
  - Default: unity gain (correct in OBS + DistroAV).
  - Setting "Receiver audio level: Unity – OBS/DistroAV (default) / NDI standard +20 dB – Studio Monitor and SDK-compliant apps", as a config option and in Advanced (M4). CLI: `--audio-gain-db 20`.
  - Resolume: unverified. Its forum says NDI audio input is not supported at all (D17). Measure on site before the event with a known test tone.
- Timecode: the default `NDIlib_send_timecode_synthesize` (the crate's default).
- Optional: with 0 receivers, reduce the capture rate (e.g. 5 fps for the preview only) to save CPU.
- Groups (D39): sent in `Public,lancast` by default. `Public` keeps the stream visible to receivers with NDI's default receive groups (DistroAV, Studio Monitor, D10); a receiver limited to `lancast` lists only LANcast sources. Configurable in "Network → NDI groups" (empty = NDI's own setting) and enforceable by an event (`groups`). Groups only filter what receivers list; they are no access control.

### 5.4 Discovery and network (how the stream reaches the central machine)
- **There is no target address.** The sender announces itself and **the receiver connects to the sender** (D10). On the central machine, the source is picked from a list:
  - NDI Studio Monitor: the ☰ menu at top left (or right-click) → `MY-PC (war3)`. The "Web Control URL" shown there is only for remote-controlling the monitor.
  - OBS + DistroAV: add an "NDI Source" → "Source name" dropdown.
- **Default: mDNS** (UDP 5353). This works when sender and receiver share a subnet / L2 segment, as on a typical LAN party network. No configuration is needed.
- **Optional: NDI Discovery Server**, for networks with several subnets/VLANs or blocked multicast. "Advanced → Discovery server" takes an IP (or `ip:port`, default port 5959).
  - The standard SDK has no API for this.
    - At startup, before any thread exists, LANcast sets `NDI_CONFIG_DIR` to `<data folder>\ndi\`.
    - Before each send it writes `ndi-config.v1.json` there: a copy of the system file with only `ndi.networks.discovery` adjusted. Without an override, the behaviour equals the system setting.
  - NDI reads the file only when its DLL loads. The DLL is delay-loaded at "Go live" and unloaded after each send, so the value takes effect the next time the user goes live. If unloading fails, the UI offers "Restart LANcast" (D41).
  - While sending, the UI shows the discovery method in use: "automatic (mDNS)", or each server with "connected" / "NOT connected" (LANcast's own TCP connection to it, D41).
  - Caveat shown in the UI: with a discovery server set, the sender **stops announcing via mDNS**, so receivers must use the same server.
  - If the **event** sets the discovery server and it is not reachable, "Go live" is disabled with a banner until a recheck (every 15 s) finds it reachable; "Go live" checks it once more before starting and shows "Going live…" meanwhile (D49). A server the user set, or one from NDI Access Manager, only shows "NOT reachable".
  - While casting with a discovery server and none is connected, LANcast shows that it is **not live**: a red banner, "NOT LIVE" on the cast window instead of "LIVE", and the tray's error icon with a notification. The cast keeps running and is live again once NDI reconnects (D49).
  - The server ships with NDI Tools / the NDI SDK (`NDI Discovery Service.exe`) and runs on the central machine or any server.
- Alternative without a server, configured on the receiver: "Extra IPs" in NDI Access Manager on the central machine. Documented in the README only.
- **Stale system discovery-server check (D14).** At startup, lancast reads the system-wide `C:\ProgramData\NDI\ndi-config.v1.json` (written by NDI Access Manager). If `ndi.networks.discovery` is set:
  1. Test each listed server with a TCP connect to `ip:port` (default 5959, timeout ~1 s, in the background so the UI is not blocked). An unreachable server is tested again every 15 s, and all are tested again at "Go live"; the same applies to LANcast's own or the event's discovery server (D48).
  2. **Unreachable:** show a warning: "A discovery server (10.0.18.19) is configured in NDI Access Manager but cannot be reached. Your source will be invisible to receivers using mDNS."
     - Offer **"Ignore for lancast"**. It writes lancast's own `ndi-config.v1.json` (§5.4) with the discovery server cleared, so the sender uses mDNS again, and sets `NDI_CONFIG_DIR` to it.
     - The system file is **never** modified.
     - The choice is stored in `lancast.toml`.
  3. **Reachable:** show an info line "Using discovery server <ip>". Receivers must use the same server.
  4. If the user set a discovery server in lancast's own Advanced settings, that one wins and the system file is not consulted.

  Also log the effective NDI network configuration (discovery servers, groups, multicast) at startup.
- **Transport:** NDI 6 default is reliable UDP. Receivers connect to the sender on TCP 5960 and UDP/TCP 5960+.
- **Firewall:** the sender needs **inbound** access, on every network type: Windows classifies a new network (a LAN party) as "Public" (D55).
  - The setup adds an inbound allow rule for LANcast.exe on all profiles.
  - LANcast checks the firewall itself and, if receivers are blocked on the connected network, offers "Allow LANcast in the firewall" (UAC prompt; D55).
  - The README documents this, including a `netsh advfirewall firewall add rule … program=… dir=in action=allow` command for admins.
  - Symptom of a blocked firewall: the source is listed but stays black.
- **Bandwidth:** full NDI at 1080p60 is up to ~132 Mbit/s per source (D6), so a 1 GbE uplink at the central machine carries about 6 such sources.
  - Mitigations: a lower max resolution or FPS cap per participant (config), and the receiver's "Lowest" bandwidth mode for multiview tiles. The latter makes the sender produce an additional low-resolution stream and costs sender CPU.

### 5.4.1 Event links (D27)
An event website can configure every LANcast with one click:

`lancast://config?event=<name>&discovery=<host[:port],…>&groups=<group,…>&max=<W>x<H>&fps=<N>&level=unity|ndi&border=0|1&cursor=0|1`

- `discovery` sets the event's NDI discovery server (gateway).
- `groups` sets the NDI send groups (D39).
- `max` and `fps` are **limits** the user cannot exceed. Set `fps` to the show output's rate (usually 60): senders with a multiple of it as refresh rate then send perfectly even motion (D59).
- The other keys are **defaults**.

LANcast asks before applying an event or changed enforced settings, and never starts sending by itself. A link that repeats the event in force with the same enforced settings applies nothing and asks nothing (D36). The settings show the event with a "Leave event" button. The `lancast:` scheme is registered by the installer, or per user by LANcast itself.

### 5.4.2 Organizer and event editions / LAN distro (D28, D35)
An organizer can build a LANcast package with its public key compiled in. It sends only with a valid event configuration signed by the organizer (Ed25519): a signed `lancast://event?p=…&s=…` link, or `LANcast.event` next to the exe.
- **Organizer edition (default, D35):** named after the organizer, without `LANcast.event`. One key for all of the organizer's events; participants get each event's configuration from its signed link, so the edition is built once per release (`-Edition <name> -PublicKey <key>`; *Release* builds it when the repository variables `ORGANIZER_EDITION` and `ORGANIZER_PUBLIC_KEY` are set). Needs only the public key. Its setup doesn't offer to start LANcast; the last page tells the user to click the LANcast link on the event website.
- **Event edition (D28):** named after one event, with its signed `LANcast.event` in the download (`-EventConfig event.toml -SigningKey secret.key`, or the *Event package* workflow).
- **Enforced** section: signed, with a validity window (local dates), fixed while the event is active.
- **Defaults** section: unsigned starting values the user may change.
- **Configuration address (D44):** a signed configuration may name a `source` URL serving the current signed `LANcast.event`. The edition loads it when the link is clicked (the dialog shows that configuration, which wins over the link's), at every start (Send waits up to about 5 s) and every `refresh_minutes` (signed, default 5, 0 = only at start; D45), and applies it without asking if it is validly signed, not expired and signed later (`issued`) than the one in force. During a cast it applies at the next Send. Offline, the saved configuration stays. The normal edition ignores `source`.
- **Dates** are shown in the user's short date format from the Windows region settings (e.g. `05.11.2026` for de-CH); stored and signed dates stay `YYYY-MM-DD` (D45).
- Configurations are signed with the `lancast-event` tool or by the event website. The private key never goes into a build or the repository; an organizer keeps it in a password manager.

### 5.5 Performance roadmap (GPU)
- **v1:** WGC (GPU) → CPU readback of BGRA → optional CPU downscale → NDI as BGRX. Measured readback cost: 1–5.6 ms per frame at 2560×1392 (D8).
- **v2 (M5):** scaling and BGRA→**UYVY** conversion on the GPU (D3D11 pixel/compute shader into a half-width RGBA8 texture), a ring of 2–3 staging textures, then send UYVY.
  - This halves memory traffic and saves NDI's internal colour conversion. The NDI docs explicitly recommend it (D11).
  - Vendor-neutral; no NVIDIA/AMD SDK needed.
- **Evaluated and rejected (D11):**
  - NVIDIA Capture SDK: NvFBC is deprecated on Windows, NvIFR is removed and would be injection.
  - ShadowPlay / Instant Replay: no public API. Highlights SDK: legacy, and only usable when integrated into the game.
  - AMD AMF DisplayCapture: full display only, AMD-only. ReLive: no API.
  - Hardware encoders (NVENC/AMF/QSV): only useful for NDI|HX via the Advanced SDK (v3 at the earliest, with a commercial licence).

## 6. Distribution
- **License:** LANcast is Apache-2.0, Copyright 2026 Kay Huber (`LICENSE`, `NOTICE`, D24).
- Ship `LANcast.exe`, `Processing.NDI.Lib.x64.dll`, `Processing.NDI.Lib.Licenses.txt`, `README.txt`, `EULA.txt`, `LICENSE.txt`, `NOTICE.txt` and `THIRD-PARTY-LICENSES.txt` in the same folder, as a ZIP and as an Inno Setup installer `LANcast-<version>-setup.exe` (both from `tools\package.ps1`, D25). With admin rights, the installer adds the inbound firewall rule, so the first-start firewall dialog disappears. `build.rs` copies the DLL next to the exe on build (done in M0).
- **Versions and releases (D30):** SemVer; `Cargo.toml` holds the last released version, tagged `v<version>`. Releases (ZIP, setup, SHA256SUMS, and the organizer edition when configured) are built and published by the GitHub workflow *Release*; event editions of a release by *Event package*. Local builds are snapshots (`<version>+snapshot.g<hash>`).
- **Updates (D37):** at startup (setting, default on) LANcast fetches the signed manifest `LANcast-update.json` of the latest release (or `update_url`), verifies it with the release key compiled in, and offers a newer version of its own edition in a banner. An installed copy runs the new setup silently (`/SILENT … /LANCASTSTART=1`), which closes and restarts LANcast; a portable copy links to the release page. Never automatic, never while sending; offline LANcast starts normally. Event editions with a bundled `LANcast.event` are not updated online.
- NDI SDK license requirements (verified, D5):
  - The DLL may be redistributed in the app folder.
  - The license file must accompany it.
  - Trademark notice "NDI® is a registered trademark of Vizrt NDI AB" (README and About) and a link to https://ndi.video/.
  - An EULA with the clauses from NDI License Agreement §3d.
  - Ship the latest SDK version at release time.
  - "NDI" must not be part of the product name.
- Ship `LANcast.exe`. Its icon and version info are embedded by `build.rs` via `winresource` from `assets/LANcast.ico`. The window and the tray use the pre-scaled `assets/icon-<N>.png`; `tools/make_icons.py` regenerates all of them from `assets/icon-source.png`. See `docs/ICON.md` for previews and details.
- The exe is unsigned, so a SmartScreen warning is expected. That is acceptable for a LAN party; note it in the README.
- Windows Firewall: see §5.4; note it in the README.
- Single instance: a second launch brings the running instance's window to the front (named mutex + `FindWindowW`).

## 7. Milestones
- **M0 – Spikes (done, see D1–D9):** `list_windows`, `ndi_testpattern`, `wgc_window`, `process_loopback` under `examples/`.
- **M1 (done, D15):** video of a selected window (CLI argument PID/HWND) → NDI, including `os_caps` and the capture options (border, cursor) with support checks. CLI: `lancast <0xHWND | PID> [--name NAME] [--fps N] [--max-size WxH] [--border] [--cursor]`; without arguments it lists the capturable windows. `examples/ndi_probe` is a test receiver.
- **M2 (done, D16):** integrate audio (process loopback + fallback + silence handling); A/V in sync at the receiver. CLI adds `--system-audio` and `--no-audio`.
  - Measurement tools:
    - `examples/av_sync_source` is a window that flashes and beeps once per second; `--silent` only flashes.
    - `ndi_probe --av` measures the flash→beep offset at the receiver.
  - Still to check by hand: YouTube in a browser, and Discord on a real system.
- **M3 (done, D18):** egui UI per §3.1 (window list, source name proposal, preview, audio meter, status, options), including the system-audio pre-flight check and warning (§3.1 item 6), and tray icon per §3.2.
  - `lancast` without arguments opens the window; with arguments it runs as the CLI (`--list`, `--help`).
  - Release builds are GUI-subsystem exes; the CLI attaches to the parent console.
  - The window list refreshes whenever the dropdown is opened.
  - The preview is shown while sending. A preview before sending, to confirm the right window, is a possible later addition.
  - Test switch: env `LANCAST_SIMULATE_NO_PROCESS_LOOPBACK=1` makes process loopback fail, to exercise the Windows 10 warning path.
- **M4 (done, D23):** config file, discovery server (§5.4), stale system discovery-server check with "Ignore for LANcast" override (§5.4, D14), receiver audio level setting (§5.3, D17), CPU scaling/FPS cap, single instance, release ZIP with README/EULA/license file (`tools\package.ps1` → `dist\LANcast-<version>-win64.zip`).
- **M5 (v2):** GPU scaling + UYVY conversion (§5.5), reduced capture when there are 0 receivers.

## 8. Acceptance criteria
- A 1080p60 game in borderless windowed mode appears in NDI Studio Monitor on a second PC, with subjective latency below roughly 200 ms.
- Only the game audio is audible. Discord audio on the same system is **not** audible (on Windows 11; on Windows 10 the fallback is clearly indicated in the UI).
- The preview shows the captured window, and the audio meter moves when the game makes sound and stays at the bottom when it is silent.
- Minimizing, restoring and resizing the window cause neither a crash nor a permanent freeze.
- Quitting the game leads to a clean stop with a notice.
- Closing the main window keeps lancast running in the tray. The tray menu can start and stop sending and quit.
- The tool's CPU load at 1080p60 is reasonable on a mid-range PC (guideline: < 10 %; checked again after M5).

## 9. Open points
- Resolved in M0: process loopback minimum version (D7), NDI license (D5), NDI|HX and bandwidth (D6).
- Process loopback on Windows 10 19041–19045: untested (no test machine). Rely on the fallback.
- CPU cost on the sender when receivers request the "Lowest" bandwidth proxy stream: measure in M2/M3.
- **Idea: tournament mode (delayed stream).** Send the stream with a configurable delay of a few seconds, so the projector gives the opposing team no live information. Feasibility and options are in D20. **Deferred** (user decision 2026-10-17).
- **Idea: share a browser tab.** Share any tab, e.g. an HTML/CSS/JS animation or a web app the user is logged into, using the user's own browser profile. The tab keeps running in the background, ideally even with the browser minimized. Planned approach: a Chromium extension using `chrome.tabCapture` that streams to LANcast over a localhost WebSocket; LANcast sends it as NDI. CEF and a Cast receiver were rejected. Details in D60. **Deferred** (user decision 2026-11-29).
