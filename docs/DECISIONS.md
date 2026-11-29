# Decisions and findings

Assumptions, verified facts and decisions, each with its source. Newest milestone first.
Test machine for the M0 measurements: Windows 11 build 26200 (`ver` → 10.0.26200.9711),
NDI SDK 6.3.2.0, rustc 1.99.1 (MSVC).

---

## M0 – 2026-10-17

### D1. Crate versions (checked on crates.io / docs.rs and in the crate sources)

| Crate | Version | Notes |
|---|---|---|
| `grafton-ndi` | 2.0.0 | Default feature `image-encoding` disabled (not needed). Links `Processing.NDI.Lib.x64.lib` from `NDI_SDK_DIR`, generates bindings via bindgen (needs `LIBCLANG_PATH`). |
| `windows-capture` | 2.0.1 | Uses `windows` 0.62.2. |
| `wasapi` | 0.26.0 | Uses `windows` 0.62.2. **Wraps process loopback cleanly** (see D6), so no hand-written `ActivateAudioInterfaceAsync` code is needed. |
| `windows` | 0.62.2 | Same version as the two crates above, so there is only one copy in the build. Used directly for the window list. |

Edition 2024 (the `cargo new` default; CLAUDE.md requires ≥ 2021).

`.cargo/config.toml` was in a nested `lancast/.cargo/`, where cargo does not find it. It now sits in
the project root, and the `.gitignore` entry was changed to `/.cargo/config.toml`.

### D2. grafton-ndi 2.0 API (read from the crate source, `src/sender.rs`, `src/frames.rs`)

- `NDI::new()` → `Sender::new(&ndi, &SenderOptions::builder(name).clock_video(b).clock_audio(b).build())`.
  **Both clocks default to `true`** in the builder, so `clock_audio(false)` must be set explicitly.
- Video: `VideoFrame::builder().resolution(w,h).pixel_format(PixelFormat::BGRX).frame_rate(n,d).build()`;
  pixels are reached through `data_mut()`. The timecode defaults to `NDIlib_send_timecode_synthesize`.
- Async video: `send_video_async(frame) -> Option<VideoFrame>` takes ownership. It returns the
  *previous* frame once the SDK has released it, so double buffering is built in.
  `finish_video_async()` flushes and returns the last frame. It needs `&mut Sender`.
- Audio: `AudioFrame::builder().sample_rate().channels().samples().data(Vec<f32>)` is planar FLTP by
  default (`channel_stride = samples*4`). `.layout(AudioLayout::Interleaved)` converts interleaved data
  to planar at build time, so the WASAPI → FLTP conversion can be left to the crate.
- `send_audio(&self)` is synchronous. `connection_count(timeout)` wraps `NDIlib_send_get_no_connections`.
  `source()` returns the full network name.

### D3. NDI clocking and threading
- SDK documentation (`Processing.NDI.Send.h` l.43–48; *NDI SDK Documentation.pdf* p.18–19): "if you are
  submitting video and audio off a single thread, you should only clock one of them (video is probably
  the better choice…). If you are submitting audio and video of separate threads, then having both
  clocked can be useful."
- **Decision:** SPEC §4 plans a *single* NDI sender thread that takes frames from both channels. That
  fits `clock_video = true, clock_audio = false` (as in SPEC §5.3). `send_video_async` needs `&mut Sender`,
  which is another reason for a single owning thread.
- Async send buffer rules (PDF §13.1, p.21–22): the buffer "will continue to be used until a synchronizing
  API call is made" (the next async send, an async send with NULL, a sync send, or destroy). grafton-ndi
  enforces this through ownership (D2).
- Audio buffers: the PDF recommends audio frames "approximately half the length of the video frames"
  (p.69–70). At 60 fps that is about 8 ms, so batching to 10 ms WASAPI packets (D7) fits well.
- **Measured:** `ndi_testpattern` with async video plus audio from the same thread holds 60.0–60.2 fps
  at 1080p BGRX.

### D4. NDI source name
- PDF p.18: name "My Video" on machine "MyMachine" → "MyMachine (My Video)". Duplicate names on the same
  machine get a counter.
- **Measured:** `ndi_testpattern "lancast test"` → `MY-PC (lancast test)`.
- **Decision (confirmed 2026-10-17):** the source name is editable in the GUI. The proposed default is the
  **process name without `.exe`** (e.g. `game.exe` → `game`). The old SPEC proposal `<Hostname> – <process>`
  would show the hostname twice. The UI shows the resulting full name.

### D5. NDI license and distribution (SPEC §9, §6)
Sources: `NDI SDK License Agreement.pdf`, `Documentation/NDI SDK Documentation.pdf` §3, §4.2, §4.3, §6.1,
`Bin/x64/Processing.NDI.Lib.Licenses.txt` (all in the local SDK install).
- **Shipping `Processing.NDI.Lib.x64.dll` next to the exe is allowed and recommended.** §4.2: "You may
  distribute these files [Bin\*.*] within your application if your EULA terms cover the specific
  requirements of the NDI SDK EULA…". §3: "keep them in your application folders… Please do not install
  your NDI DLLs into the system path." Free products are explicitly allowed with no license fee.
- Required:
  - `Processing.NDI.Lib.Licenses.txt` must ship with the DLL.
  - A link to https://ndi.video/ near where NDI is used in the UI, on the website and in the docs.
  - "NDI® is a registered trademark of Vizrt NDI AB" at the first use and **in the About box**.
  - An end-user EULA with the clauses from License Agreement §3d: no reverse engineering, keep the
    notices, warranty/liability disclaimer, export compliance, NDI copyright notice.
  - Ship the latest SDK version available at distribution time (§2b).
  - Do not put "NDI" in the product name; "lancast – for NDI®" is fine (§3f, brand guidelines).
  - The NDI Tools must not be redistributed; a link to https://ndi.video/tools/ is fine.
- Alternative: the user installs the runtime from http://ndi.link/NDIRedistV6, and the runtime folder
  comes from env `NDI_RUNTIME_DIR_V6` (`Processing.NDI.Lib.h` l.51–53).
- **Decision:** ship the DLL plus `Processing.NDI.Lib.Licenses.txt` in the ZIP (SPEC §6). `build.rs`
  already copies the DLL to `target/<profile>/` and `target/<profile>/examples/`. M4 adds the license
  file, a short EULA, the notices in the README and the About text.
- Open: because `grafton-ndi` links the import library, Windows searches for the DLL only in the exe
  folder and on `PATH`. A fallback to `NDI_RUNTIME_DIR_V6` would need delay-loading or
  `SetDllDirectory` before the first NDI call. Not needed while we ship the DLL ourselves.
  (Since D41 the DLL is delay-loaded, so `SetDllDirectory` before the first send would now work.)

### D6. NDI|HX and bandwidth (SPEC §9)
- **HX sending is not possible with the standard SDK.** "For HX codecs (H.264 and H.265), the SDK provides
  decoding only" (https://docs.ndi.video/all/developing-with-ndi/developer-guides/decoding-with-ndi).
  Compressed sending needs the NDI Advanced SDK (`NDIlib_compressed_packet_t`), which requires a vendor ID
  from licensing@ndi.video (https://docs.ndi.video/docs/advanced-sdk/overview). Not pursued for v1.
- Full bandwidth (SpeedHQ2, 8-bit 4:2:2) at 1080p60: **132.14 Mbit/s** maximum
  (https://docs.ndi.video/all/getting-started/white-paper/bandwidth/ndi-high-bandwidth-based-on-speedhq2-8bit-4-2-2);
  the white paper says "up to 150 Mbps per stream". With alpha (SpeedHQ7) it is 165 Mbit/s, so we send
  **BGRX, not BGRA**.
- Consequence: a 1 GbE uplink on the central machine carries roughly 6 sources at 1080p60. Using
  720p/30 or lowering the max resolution (SPEC §5.1, config) helps proportionally. Plan the LAN
  accordingly; that sits outside this tool.

### D7. WASAPI process loopback (SPEC §5.2, §9)
- **Minimum version: Windows 10 build 20348.** Every reference page lists "Minimum supported client:
  Windows 10 Build 20348":
  - https://learn.microsoft.com/en-us/windows/win32/api/audioclientactivationparams/ns-audioclientactivationparams-audioclient_process_loopback_params
  - the same on the pages for `AUDIOCLIENT_ACTIVATION_PARAMS`, `AUDIOCLIENT_ACTIVATION_TYPE` and `PROCESS_LOOPBACK_MODE`.

  The ApplicationLoopback sample README says "requires Windows 10 build 20348 or later"
  (https://github.com/microsoft/Windows-classic-samples/blob/main/Samples/ApplicationLoopback/README.md).
  The `ActivateAudioInterfaceAsync` page says "20438", which is probably a typo. The 19041 claim comes
  only from community sources (a GStreamer commit), not from Microsoft. Build 20348 is Windows Server 2022.
  No consumer Windows 10 release (19041–19045) reaches it, so **in practice that means Windows 11 (≥ 22000)**.
- **Decision:** don't gate on the build number. Always try process loopback. If activation fails, fall
  back to system loopback with the UI hint (SPEC §5.2). On Windows 10 22H2 it may well work; that has to
  be tested on a Win10 machine.
- `GetMixFormat` / `IsFormatSupported` return E_NOTIMPL on this client (Microsoft Q&A,
  https://learn.microsoft.com/en-us/answers/a/1183153). `GetDevicePeriod` is not implemented either
  (wasapi docs). Request 48 kHz / 2 ch / f32 explicitly with `AUTOCONVERTPCM` (wasapi:
  `StreamMode::EventsShared { autoconvert: true, buffer_duration_hns: 0 }`). The official sample uses
  `LOOPBACK | EVENTCALLBACK | AUTOCONVERTPCM` with a buffer duration of 0.
- Threading: the completion handler is called on an MTA worker thread and must be agile
  (https://learn.microsoft.com/en-us/windows/win32/api/mmdeviceapi/nf-mmdeviceapi-activateaudiointerfaceasync).
  `wasapi::AudioClient::new_application_loopback_client(pid, include_tree)` blocks until activation
  finishes. The crate does **not** call `CoInitializeEx`, so the audio thread calls `wasapi::initialize_mta()`.
- `include_tree = true` (`PROCESS_LOOPBACK_MODE_INCLUDE_TARGET_PROCESS_TREE`). Pass the root of the tree
  (the browser or launcher main process). For a window, `GetWindowThreadProcessId` gives that PID.
- **Measured (`process_loopback`):**
  - Activation plus Initialize takes 2–3 ms.
  - The client delivers **10 ms packets continuously, even when the target renders nothing**: an idle
    explorer.exe gave 300 packets in 3 s, all zeros, without `AUDCLNT_BUFFERFLAGS_SILENT`. The docs do not
    specify this, so the code still handles both cases: on the SILENT flag it writes zeros (the buffer
    content is undefined then), and it pads with silence when it falls more than 50 ms behind the wall clock.
  - A PowerShell `SoundPlayer` as the target was recorded correctly (peak -9 dBFS).
  - Isolation from Discord has not been tested yet; that is the M2 acceptance test.

### D8. Windows Graphics Capture (SPEC §5.1)

| API | Minimum | Source |
|---|---|---|
| `IGraphicsCaptureItemInterop::CreateForWindow` | Win10 1903 (18362) | https://learn.microsoft.com/en-us/windows/win32/api/windows.graphics.capture.interop/nf-windows-graphics-capture-interop-igraphicscaptureiteminterop-createforwindow |
| `GraphicsCaptureSession.IsCursorCaptureEnabled` | Win10 2004 (19041) | https://learn.microsoft.com/en-us/uwp/api/windows.graphics.capture.graphicscapturesession.iscursorcaptureenabled |
| `GraphicsCaptureSession.IsBorderRequired` | build 20348 | https://learn.microsoft.com/en-us/uwp/api/windows.graphics.capture.graphicscapturesession.isborderrequired |
| `GraphicsCaptureSession.MinUpdateInterval` | Win11 24H2 (26100, per the docs' version moniker) | https://learn.microsoft.com/en-us/uwp/api/windows.graphics.capture.graphicscapturesession.minupdateinterval |

- **Pitfall in windows-capture 2.0.1:** a non-`Default` setting for an unsupported property makes
  capture start fail (`BorderConfigUnsupported`, `MinimumUpdateIntervalUnsupported`, …). Check
  `GraphicsCaptureApi::is_*_supported()` first and use `Default` otherwise, as `wgc_window` does.
- Border: per the docs, `IsBorderRequired = false` only takes effect after
  `GraphicsCaptureAccess.RequestAccessAsync(Borderless)` and the `graphicsCaptureWithoutBorder` package
  capability; otherwise it is "ignored". How this behaves for an unpackaged exe is not documented.
  windows-capture does not call `RequestAccessAsync`.
  - **Observed 2026-10-17 (Win11 build 26200, unpackaged exe):** `wgc_window` on Rocket League with
    `WithoutBorder` drew **no** yellow border. Without `RequestAccessAsync` and without a package
    manifest, `IsBorderRequired = false` is honoured for an unpackaged desktop app. The consent
    requirement in the docs evidently applies to packaged apps.
  - `wgc_window --border` sets `WithBorder` for the comparison test.
  - **Decision:** no `RequestAccessAsync` call. If a future Windows build starts ignoring the setting,
    the border just reappears, which is harmless.
- FPS cap, corrected 2026-10-17 after a measurement:
  - `MinUpdateInterval = 1/60 s` gave **exactly 48.0 fps** with Rocket League on a 144 Hz display.
    WGC delivers on the refresh grid (6.94 ms). Two ticks (13.9 ms) are shorter than 16.67 ms, so every
    frame waits for the third tick (20.8 ms), and 144/3 = 48.
  - **Decision:** `MinUpdateInterval` is only a coarse prefilter at **half the target period** (≥ 26100).
    (Superseded by D59: 1 ms, and the pacer takes the frame nearest to each tick by timestamp.)
    The exact cap comes from a **deadline pacer** in our code:
    - The deadline advances by exactly one period per accepted frame.
    - Frames up to 1 ms early are accepted.
    - After falling behind by more than one period, the schedule restarts.
  - The pacer drops frames *before* `frame.buffer()`, so dropped frames cost no readback.
  - Measured: 60.0 fps, 12 of 72 delivered frames dropped per second, readback 1.1–1.4 ms at 2560×1440.
  - On older builds without `MinUpdateInterval`, the pacer alone does the job.
- WGC delivers frames only when the content changes, and none at all while the window is minimized
  (community knowledge: OBS, robmikh/Win32CaptureSample; Microsoft does not document it). Consequence
  for M1: the NDI thread repeats the last frame or sends nothing; NDI re-sends the last frame to new
  receivers anyway (PDF p.19).
- windows-capture recreates the frame pool itself when the window size changes
  (`graphics_capture_api.rs` l.244–258), so resizing works.
- **Measured (`wgc_window`, RustRover window at 2560×1392):**
  - 19–26 fps with changing IDE content.
  - GPU → CPU readback (`frame.buffer()` plus copying without padding) takes **0.9–5.6 ms per frame**.
    At 60 fps that could become the main CPU cost; M1 measures it with a real game. A GPU path
    (staging texture or D3D11 Video Processor for scaling) stays planned for v2.
- Exclusive fullscreen: Microsoft makes no official statement; keep the UI hint from the SPEC.

### D9. Window list (SPEC §3)
- windows-capture's `Window::enumerate()` does not filter cloaked windows, and `process_name()` opens the
  process with `PROCESS_VM_READ`, which fails for elevated or protected processes (often games with
  anti-cheat).
- **Decision:** our own `src/windows_list.rs`:
  - `EnumWindows`, `IsWindowVisible`, `DwmGetWindowAttribute(DWMWA_CLOAKED)` and a non-empty title.
  - Not owned (`GW_OWNER`), no `WS_EX_TOOLWINDOW`.
  - `GetWindowThreadProcessId`, then `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION)` and `QueryFullProcessImageNameW`.
  - Only the HWND goes to windows-capture (`Window::from_raw_hwnd`).
- **Measured:** `list_windows` shows exactly the Alt-Tab windows, including minimized ones (marked);
  hidden UWP frames do not appear. UWP apps (frame, app process, full screen): D56.

### D10. Discovery, routing and firewall (SPEC §5.4)
Sources: SDK headers (`Processing.NDI.Send.h` l.36–62, `Processing.NDI.Find.h` l.41–50), *NDI SDK
Documentation.pdf* (ports table p.11, configuration p.12–14, Discovery Service p.61),
https://docs.ndi.video/tools/tools-for-windows/studio-monitor, DistroAV `src/ndi-source.cpp` and `src/ndi-finder.cpp`.

- **The sender has no target address.** `NDIlib_send_create_t` has only name, groups and the two clock
  flags. The sender advertises itself via mDNS (UDP 5353), and receivers connect to it.
  - In Studio Monitor you pick the source from the ☰ menu (top left) or with a right-click. Its "Web
    Control URL" is only for remote-controlling the monitor.
  - In DistroAV the "Source name" dropdown (editable) is filled by a finder with default groups.
- mDNS only reaches the local segment. For several subnets there are two options:
  - an **NDI Discovery Server** (`NDI Discovery Service.exe`, ships with the SDK and NDI Tools, TCP 5959)
  - "extra IPs" on the *receiver's* finder (Access Manager)
- **Configuring a discovery server on the sender**: the standard SDK has no per-instance API.
  `send_create_v2` and JSON config are Advanced SDK only ("when using the Advanced NDI SDK … all
  settings are per instance"). The standard way is `ndi-config.v1.json`:
  - in `C:\ProgramData\NDI\` (system-wide, written by Access Manager), or
  - in the folder named by env `NDI_CONFIG_DIR`, read when `NDIlib_initialize` runs.
    **Corrected by D41:** read once per process, when the DLL loads.

  Schema: `{"ndi":{"networks":{"discovery":"192.168.1.10"}}}`. "Senders however will avoid using mDNS
  when a discovery server is configured."
- **Decision:** lancast writes its own config to `%APPDATA%\lancast\ndi\` and sets `NDI_CONFIG_DIR`
  before creating `NDI`. The system-wide ProgramData file stays untouched. grafton-ndi 2.0 only calls
  `NDIlib_send_create`, so this env-var route is the only one available.
- Transport: NDI 6 defaults to reliable UDP ("5960 and up UDP", one port per process). Source queries
  use TCP 5960. Multicast is off by default. Receivers connect *to* the sender, so the sender needs
  inbound firewall access. NDI only adjusts firewall rules itself "where the application has
  permissions".
- Groups: `NULL` gives "Public". DistroAV and Studio Monitor search with the default receive groups.
  **Decision:** set no group of our own (a "lancast" group would be invisible to them).
  *Superseded by D39:* LANcast sends in `Public,lancast`, so it stays visible to them.
- Bandwidth "Lowest" is chosen by the receiver (`NDIlib_recv_bandwidth_lowest`, DistroAV "Bandwidth"
  property). It needs no sender code. That it costs extra sender CPU is an assumption, not documented;
  measure it.

### D11. GPU vendor capture SDKs and GPU path (SPEC §5.5)
- NVIDIA Capture SDK (https://developer.nvidia.com/capture-sdk, v9.0.0 is Linux-only): "NVFBC has been
  deprecated on Windows 10 and above… Last supported Windows 10 version is 1803". "NvIFR headers and
  samples are removed from the SDK" (https://developer.nvidia.com/capture-sdk-archive).
  - NvFBC captured the whole desktop.
  - NvIFR captured inside the game's D3D device, which would violate the no-injection rule anyway.
- ShadowPlay / Instant Replay (NVIDIA) and ReLive (AMD) are consumer features with no public API.
  - The NVIDIA Highlights SDK only lets a *game itself* mark clips, and NVIDIA calls it "a legacy SDK…
    no longer supported" (https://developer.nvidia.com/highlights).
- AMD AMF `DisplayCapture` (github.com/GPUOpen-LibrariesAndSDKs/AMF) captures a whole monitor (DXGI
  output index, Desktop Duplication backend) and only on AMD GPUs.
- NDI performance recommendations (docs.ndi.video, "Performance"):
  - "Use UYVY or UYVA color, if possible, as this avoids internal color conversions."
  - "If the data that you are sending to NDI is on the GPU, and you can have the GPU perform the color
    conversion before downloading it to system memory, you are likely to find that this has the best
    performance."
  - "Sending BGRA or BGRX video will incur a performance penalty."
  - SpeedHQ *encoding* runs on the CPU; GPU acceleration exists only for decoding.
- **Decision:** no vendor SDKs. v1 sends BGRX from the CPU readback. v2 (M5) converts BGRA→UYVY plus
  scaling in a D3D11 shader, with a staging ring, and halves readback traffic. Hardware encoders
  (NVENC/AMF/QSV) would only matter for NDI|HX via the commercial Advanced SDK.

### D12. UI stack: eframe, tray, preview, meter (SPEC §3)
Versions checked with `cargo info` on 2026-10-17.
- **eframe/egui 0.37.0** (MSRV 1.95, winit 0.30). Planned features: `default-features = false,
  features = ["glow", "default_fonts", "accesskit"]`, because glow is lighter than wgpu for a small
  tool window. If glow causes problems (egui #7401 reports high CPU use with pure glow), switch to wgpu.
- **tray-icon 0.26.1** (tauri-apps, menus via the re-exported `muda` 0.21.2). On Windows the tray needs
  a running event loop on the creating thread, so create it in the eframe creation closure on the main
  thread (official example `examples/egui.rs` in the tray-icon repo).
- **Hidden-window pitfall:** a hidden eframe window does not call `update()`, and
  `ViewportCommand::Visible` cannot reliably re-show it (egui #5096, #3655, #8459; #7776 reports CPU use
  while hidden).
  - **Decision:** handle tray and menu events in `set_event_handler` callbacks. Show or hide the window
    with Win32 `ShowWindow`/`SetForegroundWindow` on the HWND (from `CreationContext` via
    `raw-window-handle`).
  - Intercept the close button with `close_requested()` + `ViewportCommand::CancelClose`.
- Preview: egui has no BGRA image constructor. Downscale and swizzle to `Color32` in one pass on the
  capture thread, then `TextureHandle::set` at ≤ 15 fps (320×180 ≈ 230 KB, well under 1 ms).
- Audio meter: no maintained egui crate exists, so paint it with `egui::Painter`. Constants from OBS
  `frontend/components/VolumeMeter.cpp`:
  - range −60 dB; warning −20 dB; error −9 dB
  - peak decay 11.76 dB/s ("20 dB / 1.7 sec"); magnitude integration 0.3 s; peak hold 20 s
- Exe icon: `winresource` 0.1.34 (maintained fork of `winres`). Tray icon via
  `tray_icon::Icon::from_rgba` from an embedded PNG.
- Single instance: named mutex via `windows` (`CreateMutexW` + `ERROR_ALREADY_EXISTS`), no extra crate.

### D13. Minimum Windows version and graceful degradation (SPEC §5.0)
- Requirement (2026-10-17): Windows 10 is the minimum, and a minimal version should still work on older
  machines.
- **Decision:** the minimum is build 18362 (Win10 1903), because `CreateForWindow` exists from there
  (D8). Everything newer is detected at runtime and degrades (cursor setting 19041, border control
  20348, process loopback 20348 with system-loopback fallback, `MinUpdateInterval` 26100).
- Windows 10 paths cannot be tested on our hardware. They are implemented against the documentation,
  with defensive fallbacks and logging.
- Border: a user option, default off where supported (requirement 2026-10-17: the border may disturb
  players).

### D14. Stale system-wide discovery server (observed 2026-10-17)
- Symptom: `ndi_testpattern` ran and logged "NDI source created", but Studio Monitor and the NDI
  Discovery tool on the same PC showed "No Sources on your network". Firewall rules (inbound allow,
  Private and Public), the network profile (Private) and the listening ports (TCP 5960/5961) were all fine.
- Cause: `C:\ProgramData\NDI\ndi-config.v1.json` (last modified 2025-12-06, probably from an earlier
  event) contained `"networks": {"discovery": "10.0.18.19"}`. The server was unreachable (ping and TCP
  5959 failed; the LAN is 192.168.1.0/24).
  - With a discovery server configured, senders skip mDNS (D10), so the source was registered nowhere.
  - Studio Monitor reads the same file and also looked only at that server.
- Fix on the test machine: the user cleared the field in NDI Access Manager → Advanced. After that the
  source was visible.
- **Decision:** expect the same at LAN parties. Participants bring PCs with leftover NDI settings, and
  the failure is silent. M4 adds a startup check that warns about unreachable configured servers. It
  offers a lancast-only override via `NDI_CONFIG_DIR` and never modifies the system file (SPEC §5.4).

---

## M1 – 2026-10-17

### D15. Video pipeline and results
- Threads:
  - The WGC capture thread (windows-capture) runs the pacer (D8). It reads back and scales on the CPU,
    then `try_send`s into a bounded channel (2) to the NDI thread.
  - The NDI thread owns the `Sender` and calls `send_video_async`.
  - The frame the SDK releases goes back to the capture thread through a recycle channel (4).
  - Frames are `grafton_ndi::VideoFrame`s throughout. Capture writes straight into `data_mut()`, so
    there is no per-frame allocation and no copy beyond readback/scaling.
  - If the NDI thread lags, the capture thread checks `is_full()` *before* the readback and skips the
    frame (CLAUDE.md: drop, don't block).
- `VideoFrame` sets the picture aspect ratio to width/height. The builder default is 16:9, which would
  make receivers stretch non-16:9 windows.
- Downscaling: bilinear with fixed-point weights, rows in parallel via `rayon`. The output width is
  rounded to an even number. Unit tests cover `fit_size`, padding removal and colour preservation.
- `frame.buffer()` in windows-capture 2.0.1 creates a new staging texture each frame and maps it
  immediately, which stalls until the GPU copy is done. That is acceptable for v1; M5 replaces it with
  a staging ring.
- OS build via `RtlGetVersion`, which is manifest-independent, unlike `GetVersionEx`. Feature flags via
  `GraphicsCaptureApi::is_*_supported()` (`src/os_caps.rs`).
- **Measured** (Rocket League 2560×1440 → 1920×1080, Win11 26200, 16 logical cores, release build,
  received by `examples/ndi_probe` on the same PC):
  - capture 59.3–59.7 fps, send 59.1–59.9 fps, received 57.8–60.9 fps (per-second windows)
  - backlogged 0
  - readback + scaling 3.1–3.2 ms per frame
  - **CPU ≈ 171 % of one core ≈ 10.7 % of the machine**, including NDI SpeedHQ encoding of BGRX.
    That is just above the < 10 % guideline (SPEC §8); M5 (GPU scaling + UYVY) targets this.
- Robustness test with a Notepad window:
  - Minimize: logged, last frame stays on air.
  - Restore: works.
  - Resize to 890×495: the new size is picked up (`capture size changed`).
  - Close: `on_closed` fires, lancast logs "target window closed" and exits cleanly by itself.
- Ctrl-C: confirmed by the user (2026-10-17). The session stops cleanly ("stopping: interrupted").
- Privacy finding from that test: a window title containing private text ended up in `lancast.log`.
  **Decision:** titles are logged at debug level only (SPEC §4.5).

---

## M2 – 2026-10-17

### D16. Audio pipeline and results
- `src/capture/audio_wasapi.rs`: its own thread with `initialize_mta()`, then
  `new_application_loopback_client(pid, include_tree = true)`. If that fails, it falls back to loopback
  of the default render device. `--system-audio` forces system loopback, `--no-audio` turns audio off.
  - Format: 48 kHz / 2 ch / f32, `EventsShared { autoconvert: true, buffer_duration_hns: 0 }` (D7).
  - Output: continuous 10 ms chunks (480 frames, interleaved), sent to the NDI thread through a bounded
    channel of 50 (500 ms), dropped when full.
  - Wall-clock correction: if capture is more than **50 ms** short, it pads with silence; if more than
    **100 ms** ahead, it trims the oldest samples. Synthesized NDI audio timecodes follow the sample
    count, so this bounds drift between the device clock and the wall clock.
  - Peak and RMS per channel and chunk go into atomics (`AudioLevels`) for the M3 meter.
  - No `unsafe` needed; the `wasapi` crate wraps everything.
- NDI thread: `crossbeam select!` over video and audio. After a (clocked, blocking) video send it drains
  the queued audio. Audio goes out via `AudioFrame` with `AudioLayout::Interleaved`, which the crate
  converts to FLTP.
- Observation: **system loopback delivers no packets at all while nothing plays** (5.2 s padded in 6 s).
  Process loopback, by contrast, delivers continuous zero packets (D7). The padding covers both.
- **Measured: A/V sync** (`ndi_probe --av`, positive = audio late):
  - Calibration with `ndi_testpattern` (pure NDI): **0.0 ms** by timecode. By arrival, audio comes
    about 27 ms *before* video; that is NDI's own video pipeline.
  - End-to-end `av_sync_source` → lancast (process loopback) → probe: **+23 to +40 ms** by timecode
    (mean +28.4 ms over 16 flashes), +17 to +25 ms by arrival. The source schedules its beep by
    *playback* time, while loopback captures at mix time.
  - ITU-R BT.1359 puts the detectability limit for late audio at about 125 ms, so this is imperceptible.
  - **Decision:** keep the synthesized timecodes.
  - Possible later improvement if needed: explicit timecodes from QPC on both paths (WGC
    `SystemRelativeTime`, WASAPI `BufferInfo` QPC timestamp), shifted to UTC.
- **Measured: isolation** (`av_sync_source --silent` captured by lancast while another process plays
  `Alarm01.wav`):
  - `--system-audio`: peak -10 to -16 dBFS, the foreign sound is audible.
  - Process loopback: **-200 dBFS (digital zero)**, the foreign sound is not in the stream.
  - This is the technical stand-in for "Discord not audible" (SPEC §8); the Discord test itself remains
    manual.
- **Measured: Rocket League:**
  - Video stays at 59.9–60 fps, and lancast CPU is 10.4 % of the machine, i.e. audio costs practically
    nothing.
  - The audio stream was continuous (no padding) but digital silence. Probably the game mutes itself
    in the background, since it was out of focus during the test. Check by hand with the game focused.

### D17. NDI audio level convention (observed 2026-10-17)
- Symptom: the user recorded lancast in NDI Studio Monitor and the game audio was audible but very quiet.
- NDI SDK documentation §21.2 (p.69): "a sinewave that is 2.0 floating-point units peak-to-peak (i.e.,
  -1.0 to +1.0) is assumed to represent an audio level of +4 dBU". The SMPTE recipe maps NDI **10.0** to
  digital full scale, giving "20 dB of headroom above the SMPTE reference level". The SDK's 16-bit
  conversion uses `3276.8 * sample`.
- lancast sent WASAPI samples 1:1 (full scale = 1.0), so a convention-following receiver such as Studio
  Monitor plays them **20 dB too quiet**.
- DistroAV (OBS), `ndi_source_thread_process_audio3` in `src/ndi-source.cpp`, hands `p_data` unchanged
  to OBS as `AUDIO_FORMAT_FLOAT_PLANAR`. In OBS, 1.0 = 0 dBFS, so 1:1 is correct there, and ×10 would be
  20 dB too loud and clip.
- **Decision:** unity gain by default, because OBS + DistroAV is the planned receiver. The gain is
  configurable: CLI `--audio-gain-db`, applied in the NDI thread just before sending; the meter shows the
  unscaled source level. M4 adds a setting "Receiver level: OBS / NDI Studio Monitor (+20 dB)".
- Verified: an `av_sync_source` beep at -20 dBFS arrives at `ndi_probe` as 0.0 dB (float 1.0) with
  `--audio-gain-db 20`.
- **Resolume** may also be the receiver (requirement 2026-10-17). It has no official documentation on NDI
  audio levels.
  - Resolume forum posts (about 2016–2024) say NDI audio *input* is not supported: staff "not supported
    currently", feature ticket; the only audio input is the external FFT input
    (https://resolume.com/forum/viewtopic.php?t=20627, https://resolume.com/forum/viewtopic.php?t=18627).
  - The streaming support page (https://resolume.com/support/en/streaming) does not mention audio.
  - The convention conflict is known elsewhere too (vMix forum,
    https://forums.vmix.com/posts/t21599-NDI-output---audio-levels-low).
  - **Open:** check with the current Resolume version whether NDI audio arrives at all, and at which
    level. If it doesn't, game audio must reach the PA another way (event setup, outside lancast).

---

## M3 – 2026-10-17

### D18. GUI architecture: controller thread, own tray, eframe 0.37
- **eframe 0.37 API change:** `App::ui(&mut self, ui, frame)` replaces `update`. A new `App::logic`
  also runs while hidden when `request_repaint` is called. Panels use `Panel::top/bottom(..).show(ui, ..)`
  (`show_inside` is deprecated). The renderer is glow (`default-features = false`).
- **Threads:**
  - The **controller** owns the `Session` (shared with the CLI, `src/session.rs`), runs the pre-flight
    check, polls the session every 250 ms and publishes `AppState` (`Arc<Mutex>`).
  - The **UI** only renders `AppState` and sends `Command`s.
  - The **tray** has its own thread.
  - So closing the window, notifications and tray state work while the window is hidden; this sidesteps
    the hidden-window issues listed in D12.
- **Tray: own `Shell_NotifyIconW` implementation instead of the `tray-icon` crate.** `tray-icon` has no
  API for balloon/toast notifications, which SPEC §3.1 item 6 requires. A small Win32 module
  (`src/tray.rs`, all `unsafe` there) is enough:
  - a hidden window (not message-only, because the context menu needs a foreground-capable window)
  - `NOTIFYICON_VERSION_4`: left click arrives as `NIN_SELECT` and right click as `WM_CONTEXTMENU`
  - re-adding the icon on `TaskbarCreated`, i.e. after an Explorer restart
  - icons drawn in code (circle per state), so no asset files are needed
  - `NIN_KEYSELECT` is missing from windows-rs 0.62 and is defined locally as `NIN_SELECT | 1`
    (shellapi.h).
- **Meter:** the UI samples at about 30 fps while audio arrives at 100 chunks/s, so `AudioLevels` keeps
  the maximum peak since the last read via a lock-free `fetch_max` on the f32 bits (valid for
  non-negative floats). Ballistics are as in D12.
- **Fonts:** egui's default fonts lack ⟳ → ▶ ■ ⚠ ✔ (rendered as boxes; eframe logs "No font has …"), so
  labels are plain text ("Refresh", "Send", "WARNING:").
- **Quit:** eframe does not return while its window is hidden, so the controller exits the process
  after stopping the session cleanly and removing the tray icon.
- **Testing without a human at the screen:**
  - eframe/AccessKit exposes widgets to Windows UI Automation (buttons with InvokePattern, the window
    with WindowPattern).
  - Combo boxes cannot be expanded through UIA, so the test simulated mouse clicks on them.
  - Tray icons are visible as `SystemTray.NormalButton`. Their context menu items are not visible to
    UIA, so the test used the keyboard.
  - Screenshots via `PrintWindow(PW_RENDERFULLCONTENT)` of the lancast window only.
- **Verified by those tests (Win11 26200):**
  - The GUI starts and the window list is filled.
  - **The window list refreshes when opened** (a window started after lancast appeared). This was a real
    usability bug found by the test.
  - Pre-flight "game only (checked)"; Send; the probe receives video plus -20 dBFS audio.
  - Preview shows the window; the meter shows -20 dB with peak hold and the activity dot.
  - Closing hides to the tray while the stream continues. The tray tooltip shows the source, resolution,
    fps and receivers, and a left click on the tray icon restores the window.
  - Target window closed → session stops, tray goes red ("stopped (see window)").
  - Tray menu Quit and the Quit button exit cleanly.
  - With `LANCAST_SIMULATE_NO_PROCESS_LOOPBACK=1`:
    - amber warning banner after selection, with "Send with system audio" / "Send without audio" instead
      of "Send"
    - after choosing system audio: a permanent amber banner, and the tray tooltip says "– SYSTEM audio"
  - The CLI still works in the GUI-subsystem exe (`--list`, `--help`, piped output).
- **Not verified automatically:** how the Windows toast notifications look (Focus Assist may suppress
  them), the amber tray icon colour, and the tray menu's Start/Stop items. Left for a manual check.

### D19. M3 refinements (2026-10-17): name, carousel, tray behaviour, icon
- **Name:** the program is called **LANcast**. A `[[bin]] name = "LANcast"` target produces
  `LANcast.exe` (`#![allow(non_snake_case)]` for the crate name). The window title, tray texts,
  notifications and `LANcast.log` use the same name. Package, crate and repository stay `lancast`.
  - Pitfall: NTFS is case-insensitive, so deleting `lancast.exe` also deletes `LANcast.exe`.
- **Carousel instead of a dropdown** (SPEC §3.1 item 2):
  - Live thumbnails via DWM (`DwmRegisterThumbnail` / `DwmUpdateThumbnailProperties`), the Alt-Tab
    mechanism. They are composited by Windows: no CPU cost, and **nothing is sent to the game process**.
    The alternatives (`PrintWindow` sends WM_PRINT to the target; one WGC frame per window flashes the
    capture border) were rejected.
  - Thumbnails are overlays on our window. LANcast computes their destination rectangle in physical
    pixels (egui points × `pixels_per_point`), clips them to the carousel area and crops the source
    rectangle accordingly. `DWM_THUMBNAIL_PROPERTIES` is `packed(1)` in windows-rs, as in dwmapi.h.
  - Icons come from the exe file via `SHGetFileInfoW` → `GetIconInfo` → `GetDIBits`, again without
    touching the process. Old icons without alpha are treated as opaque.
  - Testing pitfall: a background process cannot bring a window to the foreground, so screenshots
    via `CopyFromScreen` showed other windows on top at first. The window is now set topmost for the
    screenshot. Thumbnails do not appear in `PrintWindow` captures.
- **Close / minimize to tray (default on), Always on top (default off), no Quit button:**
  - eframe does not run `App::ui` for a minimized window, so the minimize check in the UI never fired
    (found by test). The **tray thread now checks `IsIconic` every 250 ms** and hides the window.
  - With the option off, × quits.
  - Always on top uses `ViewportCommand::WindowLevel`.
  - Verified: minimize → hidden; × with the option off → process exits.
- **Capture border on by default** (user requirement). The CLI flag changes from `--border` to
  `--no-border`.
- **Icon:** the user's design (`assets/icon-source.png`). `tools/make_icons.py` (Pillow) crops the
  transparent margin and produces PNGs at 16–64 px plus a multi-size `LANcast.ico` (16–256).
  - `build.rs` embeds the .ico and version info with `winresource` 0.1.34. Verified with
    `ExtractAssociatedIcon` and the `VersionInfo` ProductName.
  - Window and tray decode the embedded PNGs with `png` 0.18, which is already in the tree through
    eframe.
  - The tray state is a coloured dot in the lower right corner instead of the previous coloured circles.
- Known cosmetic gap: emoji in window titles (e.g. Discord channel names) render as boxes with egui's
  default fonts.

### D20. M3 refinements, round 2 (2026-10-17)
- **Carousel physics:**
  - The position is continuous (fractional tile index).
  - The mouse wheel or touchpad (`smooth_scroll_delta`) moves it by `delta × 1.5 / tile step`.
  - Dragging with `Sense::click_and_drag` on the whole strip moves it by `drag_delta`. On release the
    momentum comes from the pointer velocity and decays exponentially (friction 4/s).
  - Below 0.15 tiles/s, and 150 ms after the last wheel input, it eases onto the nearest tile (or the
    arrow/click target).
  - Clicks are mapped to the tile under the pointer. egui-winit turns single-finger touch into pointer
    events, so dragging also works on touchscreens; touchpads send smooth scroll deltas.
  - Verified with simulated input: 3 wheel notches and a 300 px drag each moved the carousel to another
    window.
- **Preview before sending:**
  - `session::Preview` runs `VideoCapture` without an NDI channel (`frames: None`) at 15 fps and reads
    back **only while the preview is visible**. `AudioCapture` without a channel only measures levels.
  - The controller starts it on selection, restarts it when video options change, replaces it on
    "Send", resumes it on "Stop", and drops it with the selection when the window closes.
  - Verified: selection → `preview started`; the screenshot shows the preview and meter.
- **Layout:**
  - Bottom panels: footer, then controls (source name, status, Send/Stop, Settings).
  - The central panel holds the carousel, and the preview fills the rest at the image's aspect ratio,
    centered, next to the meter, so it scales with the window.
  - Default window size 933×1000 (adjusted 2026-10-17: 1400 wide was ⅓ too wide, 800 high ¼ too low), minimum 600×680.
  - Settings is a framed `Frame::group` with a 3-column grid (Window / Capture / Video / Audio). The
    "Advanced" fold-out is gone.
- **Icon v2:** the user's updated design (`Gaming-Streaming-App-Symbol.png`) has **no alpha channel**
  (RGB with a black background). `tools/make_icons.py` now makes the outer black transparent by flood
  fill from the four corners (tolerance 12, then a 0.8 px blur for soft edges). Black inside the shape
  is not affected. Verified on light and dark backgrounds and via the exe icon. Explorer may show the old
  icon until its icon cache refreshes.
- **Tournament mode (idea, user question):** send the stream several seconds late, so the projector
  gives the opposing team no live information.
  - Feasible in LANcast: a ring buffer between capture and NDI send, with audio delayed by the same
    amount in samples. NDI timecodes stay synthesized at send time, so A/V sync is unaffected.
  - The limit is **RAM**, since uncompressed frames are large:
    - 1080p60 BGRX is 8.3 MB/frame, about 5 GB for 10 s.
    - 1080p30 UYVY (M5 path) is 4.1 MB/frame, about 1.2 GB for 10 s.
    - 720p30 BGRX is about 1.1 GB for 10 s.
  - Practical options:
    - (a) Delay mode with a lower rate/resolution, e.g. a fixed 720p30, and a RAM-based maximum delay
      shown in the UI.
    - (b) Compress in the buffer (hardware H.264 via Media Foundation, then decode before sending).
      This allows minutes of delay but is noticeably more work.
    - (c) Delay centrally on the receiving machine. One place for all players, but it depends on the
      receiver software's features.
  - Not scheduled.

### D21. Preview quality and cost (2026-10-17)
- Symptom: the big preview looked blocky. A fixed 320×180 image, made by nearest-neighbour downscaling,
  was stretched to about 1040×585 in a large window.
- **Fix:**
  - The UI reports the displayed size in physical pixels (`PreviewSlot::set_display_size`, capped at
    1920×1080).
  - The capture produces the preview at exactly that size, with an **area-average filter**: each
    output pixel is the mean of the source pixels it covers. Rows run in parallel via rayon, and the
    filter reads padded readback rows directly.
  - Refresh interval 50 ms (about 20 fps). egui displays the image 1:1, so nothing is upscaled.
- **Cost (Rocket League 2560×1440, preview about 1030×580 physical, before sending):**
  - First version: 30 fps preview capture, with each frame first scaled to the NDI size (1920×1080) and
    then reduced → **83 % of one core**.
  - Preview-only mode now builds the image **straight from the GPU readback**, without the NDI-sized
    frame, and captures at 20 fps (the preview rate) → **44 % of one core (≈ 2.8 % of 16 threads)**, at
    the same visual quality.
  - Nothing is read back while the window is hidden or in the tray.
  - While sending, the preview is still made from the NDI frame, which exists anyway.

### D22. Carousel with four tiles, locked while casting; build fixes (2026-10-17)
- **Four tiles:** with an even count there is no center tile, so `position` is now the continuous index
  of the **leftmost** visible tile. Like Alt-Tab, the most recent window is on the left. A click
  selects without moving the carousel.
- **Locked while casting:**
  - The strip senses hover only, and the wheel and drag are ignored. The arrows are greyed out via
    `add_enabled_ui`.
  - On locking, the cast window is scrolled into view once (shortest way).
  - The cast tile gets a red frame and a LIVE badge.
  - The other tiles get a dark fill and grey text, and their DWM thumbnails `opacity = 70/255` (the
    `opacity` field of `DWM_THUMBNAIL_PROPERTIES`).
  - The lock note sits in the heading, because DWM thumbnails are composited **above** egui content and
    would hide any overlay text on the tiles. The padlock is drawn with shapes, since egui's default
    fonts have no glyph for it.
  - Verified: a click on another tile while casting does not change the selection.
- **Default window width** 1400 (was 700).
- **Build pitfalls found:**
  - A running `LANcast.exe` blocks the replacement of the exe, so cargo fails with "failed to remove
    file". A shortened output (`grep … | head`) once hid that error and an old exe was reported as
    rebuilt. Since then the exe timestamp is checked after every build.
  - `build.rs` now skips copying the NDI DLL if the copy already exists with the same size and is not
    older. This avoids "failed to copy … (os error 32)" while a running LANcast has the DLL loaded.

---

## M4 – 2026-10-17

### D23. Settings, data folder, NDI discovery, single instance, release package
- **Data folder (user question: "Windows best practice?"):**
  - Microsoft's guidance: no writing into the program folder (`Program Files` is read-only anyway).
    Per-user, machine-specific data goes in `%LOCALAPPDATA%`; roaming data in `%APPDATA%`.
  - LANcast's settings, NDI config and logs are machine/network-specific, so everything lives in
    `%LOCALAPPDATA%\LANcast\`.
  - Opt-in **portable mode:** a `LANcast.toml` next to the exe redirects everything there.
  - Earlier drafts wrote next to the exe, or to `%APPDATA%` as a fallback; that is replaced.
- **Settings** `LANcast.toml` (serde + toml 1.1):
  - All fields are optional (`#[serde(default)]`) and clamped to the UI ranges.
  - An invalid file is renamed to `.bak`.
  - Writes go through a temp file, then a rename. Saves are debounced (0.7 s); the source name per exe
    is saved on "Send".
  - Verified: file written with the expected content, source name remembered.
- **NDI discovery:**
  - `NDI_CONFIG_DIR` is set exactly once, at the start of `main`, before any thread exists:
    `set_var` is `unsafe` in edition 2024 because it races with other threads.
  - Before each session, a copy of `C:\ProgramData\NDI\ndi-config.v1.json` with an adjusted
    `ndi.networks.discovery` is written: own server, `""` for "Ignore it for LANcast", or unchanged.
    grafton-ndi destroys the runtime when the last handle drops, so each session re-reads the file.
    **Wrong, see D41:** NDI read the file neither from `main` (the DLL loaded before it) nor again
    after `NDIlib_destroy`.
  - **Verified end to end:** with `discovery_server = "10.255.255.1"` (unreachable) an mDNS receiver
    (`ndi_probe`) does **not** find the source; with an empty value it does. So the SDK honours
    LANcast's file, and a configured server disables mDNS announcing (as documented, D10).
- **Stale system discovery server (D14):**
  - At startup the system value is read and checked in the background with a TCP connect to port 5959
    (1.5 s timeout).
  - If it is unreachable and not overridden, an amber banner offers "Ignore it for LANcast", which is
    persisted in the settings.
  - The network row of the settings shows the system value and its status, plus LANcast's own
    discovery server field with a reachability check when editing ends.
  - Verified with a fake `ProgramData` (10.0.18.19) for the test process only: banner shown, button
    removes it, the setting is saved. The real system file was not touched.
- **Single instance:**
  - A named mutex `Local\LANcast.SingleInstance` (per user session).
  - A second start finds the tray window (class `lancast_tray`), calls `AllowSetForegroundWindow`
    for that process and posts `WM_TRAY_ACTIVATE`. The first instance shows its window, even from
    the tray.
  - Verified: the second instance exits; the first becomes visible and foreground.
  - CLI mode is not limited.
- **Release package:**
  - `tools\package.ps1` builds, checks that the exe is fresh, and stages exe, NDI DLL,
    `Processing.NDI.Lib.Licenses.txt`, `README.txt` (from `packaging\`, with the version) and
    `EULA.txt` into `dist\LANcast-<version>-win64.zip`.
  - It refuses to run while LANcast is running. It did refuse once, correctly, when a LANcast was
    started during packaging.
  - The **EULA is a draft.** It contains the clauses required by NDI SDK License Agreement §3d:
    no modification, no reverse engineering (including protocols), no circumvention, notices kept,
    warranty and liability disclaimers on behalf of NDI, US export compliance, copyright notice.
    The copyright notice follows `Processing.NDI.Lib.Licenses.txt` ("Copyright (C) 2023-2026 Vizrt NDI
    AB"), while §3d itself still says "NDI, Inc.". Have it reviewed before public distribution.
- **Default window size** 933×1000 (user: ⅓ narrower, ¼ higher than 1400×800).
- The footer shows the version and links to the data folder.

### D24. License, window geometry, release check (2026-10-17)
- **License:** LANcast is **Apache-2.0**, copyright **Kay Huber** (user decision).
  - `LICENSE` is the official text with the appendix, taken verbatim from a crate's `LICENSE-APACHE`
    (201 lines).
  - `NOTICE` names the holder and points out that the NDI runtime is *not* covered.
  - `Cargo.toml` has `license`; the exe version info has `LegalCopyright`.
- **EULA restructured:** part 1 is LANcast under Apache-2.0, which permits modification. Part 2 holds
  the NDI §3d clauses, which apply only to the NDI components. Parts 3 and 4 are the disclaimers.
  Still a draft for review.
  - **Final (2026-10-21):** the user reviewed the license terms and accepted them unchanged; the
    draft note was removed from `packaging/EULA.txt`.
- **Third-party licenses:** `tools/third_party_licenses.py` walks `cargo metadata` (normal dependencies
  only; build-time tools like bindgen are not shipped).
  - Result: **150 crates**, with their license files and repeated texts deduplicated.
  - Licenses: mostly MIT/Apache-2.0 dual, plus Zlib, BSD-3, Unlicense, and OFL-1.1 / Ubuntu Font
    Licence for egui's bundled fonts (from the `fonts/` folder).
  - 12 crates ship no license file; they are all used under Apache-2.0, whose text is included.
  - The script writes UTF-8 itself, because a pipe through PowerShell 5.1 would re-encode it.
- **Package contents** (`dist\LANcast-0.1.0-win64.zip`, 7.5 MB): `LANcast.exe`,
  `Processing.NDI.Lib.x64.dll`, `Processing.NDI.Lib.Licenses.txt`, `README.txt`, `EULA.txt`,
  `LICENSE.txt`, `NOTICE.txt`, `THIRD-PARTY-LICENSES.txt`. Verified: unpacked into an empty folder,
  LANcast starts.
- **Window geometry:**
  - Inner size and outer position (points) plus the maximized flag are saved in `LANcast.toml`; while
    maximized, the normal geometry is kept.
  - A saved position is only applied if its title-bar area lies on a connected monitor
    (`MonitorFromRect`, `MONITOR_DEFAULTTONULL`).
  - Default inner size **1050×980**.
  - Verified: moved to (200,120) and resized to 1134×861, quit, restarted → identical.

### D25. Installer (Inno Setup) (2026-10-17)
- **Choice:** Inno Setup 6 (`setup.exe`) instead of WiX/MSI. It is simple and common for tools; MSI only
  pays off for company rollouts (GPO/Intune). The ZIP stays as the portable option.
- **Script:** `packaging/LANcast.iss`, built by `tools/package.ps1` when ISCC is present. Installed on
  the dev machine with `winget install JRSoftware.InnoSetup --scope user` (6.7.3).
  - Fixed AppId `{F98C4151-0F3E-495C-B8D3-B823EE2D71F2}`; it must never change (updates/uninstall).
  - Default "for all users" (`PrivilegesRequired=admin`): installs to `Program Files` and offers a
    **firewall task**, checked by default. It deletes, then adds, an inbound rule "LANcast" for
    `LANcast.exe` (`profile=private,domain`).
  - `PrivilegesRequiredOverridesAllowed=dialog` allows "for me only" without admin, into
    `%LOCALAPPDATA%\Programs\LANcast`. That mode has no firewall task (`Check: IsAdminInstallMode`).
  - The uninstaller removes the firewall rule (admin mode). Settings and logs in
    `%LOCALAPPDATA%\LANcast` are kept.
  - Other features: EULA page, start menu entry, optional desktop shortcut, `MinVersion=10.0.18362`,
    x64 only, `CloseApplications=yes` (a running LANcast is closed for updates), English and German
    setup UI.
  - The final "Start LANcast" runs with `runasoriginaluser`, so LANcast does not run elevated like the
    setup.
- **Verified:** silent per-user install (`/CURRENTUSER /VERYSILENT`) installs all 8 files, the start menu
  entry and the uninstall entry ("LANcast 0.1.0 by Kay Huber") and offers no firewall task. The silent
  uninstall removes them again.
  - Not verified automatically: the admin install with the firewall rule, which needs UAC → manual test.
- **Unsigned:** SmartScreen warns about the setup as well. Only a code-signing certificate helps (e.g.
  Azure Trusted Signing, or a classic certificate). That is not part of this change.

### D26. User name in the stream name (2026-10-18)
- **Requirement:** the organizers must see who is casting. The format is **`Hostname (Username - Gamename)`**.
- NDI prepends the hostname itself (D4), so LANcast sets the source name to `Username - Gamename`
  (`config::source_name`; with an empty part, only the other one is used).
- The user name defaults to the Windows login name (`%USERNAME%`), is editable ("Your name"), and is
  saved globally in `LANcast.toml` (`user_name`).
- The game name is proposed from the window's process, is editable ("Game"), and is remembered per exe
  as before.
- Verified: the receiver sees `MY-PC (<login name> - av_sync_source)`.

### D27. Event links (`lancast://`) (2026-10-18)
- **Requirement:** an event must hand out the same settings to every participant without anyone
  typing them in. The settings are the NDI gateway (discovery server), a maximum resolution allowed
  (bandwidth), and other defaults.
- **Design:** a link on the event website, e.g.
  `lancast://config?event=NetGame%202026&discovery=10.0.0.5&max=1280x720&fps=60&level=unity`.
  - Keys: `event` (display name) and `discovery`.
  - **Limits** (enforced; the user can only go lower): `max`, `fps`.
  - **Defaults** (applied once): `level`, `border`, `cursor`.
  - Unknown keys are ignored; invalid values reject the whole link (no half-applied link). The length
    is capped at 2 KB, and discovery entries are restricted to plain `host[:port]` characters.
- **Always confirmed:** a modal dialog lists what the link sets; "Apply" or "Cancel". A link never
  starts sending, and the system NDI configuration is never touched. So the worst a malicious link can
  do is propose settings the user sees first.
- **Registration:**
  - The installer writes `HKA\Software\Classes\lancast` (HKLM for all users, HKCU per user) and
    removes it on uninstall.
  - The ZIP/portable version registers itself in HKCU at startup if no registration exists or the
    registered exe is gone (`src/url_scheme.rs`; no admin needed).
- **Delivery to a running LANcast:**
  - The browser starts `LANcast.exe "lancast://…"`.
  - That second instance finds the first instance's tray window and sends the link with `WM_COPYDATA`
    (marker `dwData`, max 8 KB, UTF-16), then exits.
  - The first instance shows its window and the dialog.
- **Stored:** `event_name` and `event_max_width/height/fps` in `LANcast.toml`. The settings panel shows
  "Event: …" with **Leave event**, which removes the name, the limits and the discovery server.
  (Superseded by D28: enforced values are stored as `event_enforced` and are no longer copied into
  the user's settings.)
  - The resolution list offers only presets within the limit (plus the limit itself), and the frame
    rate is capped.
- **Verified end to end:**
  - Starting LANcast registered `lancast:` for the user.
  - `Start-Process "lancast://config?event=Test%20LAN%202026&discovery=&max=1280x720&fps=30&level=unity&border=1"`
    started a second instance that handed the link over and exited.
  - The dialog showed all values; Apply saved the event name and the limits (fps 30, 1280×720).
  - Leave event removed them.
- Notes for the event website:
  - Browsers ask "Open LANcast?" before starting it.
  - Chat apps (e.g. Discord) usually do not make custom schemes clickable, so link to a web page with
    the button instead.
  - Participants must have run LANcast once (ZIP), or installed it.

- **Follow-up (2026-10-18):**
  - *Settings → Links* shows where `lancast:` links lead: this copy, another copy (with the path), or
    not set up. "Use this copy" / "Set up for this copy" registers the current exe in HKCU, which takes
    precedence over an all-users registration.
  - At startup LANcast re-registers itself if the registered exe no longer exists, e.g. after the
    folder was moved.
  - Verified with the setup (per user): after install, HKCU `lancast\shell\open\command` points to
    the installed `LANcast.exe`; after uninstall, the key is gone.
  - Full user documentation: `docs/EVENT_LINKS.md`.

### D28. Event edition ("LAN distro") with signed event configurations (2026-10-18)
- **Requirement:** an event can hand out a LANcast package that does not send until it has the
  event's configuration, either bundled with the download or from a link. People must not be able to
  fake that configuration (e.g. raise the bandwidth limits).
- **Decisions (with the user):** Ed25519 signatures, one configuration per event, validity window
  (from/until dates).
- **Two sections:**
  - **enforced**: signed; fixed while the event is active. Limits (`max`, `fps`) cap the user's
    choice; the other keys (`discovery`, `level`, `border`, `cursor`) replace it.
  - **defaults**: unsigned starting values, applied once; the user may change them afterwards.
  - Every key may appear in either section; enforced always wins.
- **Keys and trust:**
  - The organizer creates a key pair with `lancast-event keygen`.
  - The **public key** is compiled into the event edition (`LANCAST_DISTRO_KEY`, plus
    `LANCAST_DISTRO_NAME` for the title; `option_env!`, `src/distro.rs`).
  - The **private key** stays with the organizer and is used only by `lancast-event sign`. The exe
    can verify but not sign, so a configuration cannot be forged even by someone who takes the exe
    apart.
  - Library: `ed25519-dalek` 3.0 (verify_strict-compatible standard Ed25519), base64url without
    padding.
- **Format:**
  - Signed payload: JSON `{v, event, event_id, valid_from, valid_until, enforced: {key: value}}`. The
    signature covers the exact payload bytes (base64url), so there is no canonicalization problem.
  - `LANcast.event` (TOML): `payload`, `signature` and a `[defaults]` table.
  - Link: `lancast://event?p=<payload>&s=<signature>&<default key>=<value>…`. Defaults are plain
    parameters, unsigned by design.
- **Validity:** `valid_from`/`valid_until` are inclusive **local** dates. Everyone at a LAN party
  shares one time zone; the first test compared against UTC and reported "valid from today" in the
  early morning, which is confusing. The event edition checks the dates at startup and every minute.
  It accepts a configuration whose signature is valid even before `valid_from` (people download
  early) and shows the reason in the banner.
- **Behaviour of the event edition:**
  - Window title "LANcast – <event> edition".
  - Without a valid configuration, Send (and Send from the tray) is disabled with a banner explaining
    why. The controller also refuses to start (`Settings::send_blocked`), so the check does not rely
    on the UI alone.
  - At startup it applies `LANcast.event` next to the exe without asking (it comes with the original
    download), but only when that file changed since it was last applied (`event_bundled` = its
    signature). An event link clicked later therefore stays in force.
  - Event links must be signed for this key; `lancast://config` links are rejected. The confirmation
    dialog shows "Signed by the event organizers, valid … to …" and both sections separately.
  - No "Leave event" button (an event edition is for exactly this event).
- **Normal edition:** unchanged in spirit (D27). `lancast://config` keeps `discovery`, `max`, `fps`
  as enforced and the rest as defaults; stored as `event_enforced` key/value pairs, so "Leave event"
  restores the user's own values (they are no longer overwritten). A signed link is accepted there
  but marked "only an event edition checks the signature".
- **UI for enforced values:** disabled controls showing the event's value with a blue "(set by the
  event)", limits as "(event limit …)" with the choices restricted, and the heading "Settings marked
  'set by the event' are fixed".
- **Packaging:** `tools/package.ps1 -EventConfig event.toml -SigningKey secret.key` additionally
  builds `target\distro\release\LANcast.exe` with the public key and produces
  `dist\LANcast-<ver>-<event_id>-win64.zip`, `…-setup.exe` (with `LANcast.event`, AppName
  "LANcast (<event> edition)") and `…-link.txt`. It uses the same AppId, so the event edition
  replaces a normal install (one LANcast per PC, one owner of the `lancast:` scheme).
- **Honest limits:** the signature proves that settings come from the organizer, and the event
  edition honours them. It cannot stop someone from running the normal edition, a self-built LANcast
  or any other NDI sender on the event network. Enforcing the network side (discovery server access,
  switch QoS/limits) is the organizer's job. The point is to make the right thing the easy thing,
  and to prevent tampered configurations within the event edition.
- **Verified (2026-10-18):**
  - `lancast-event`: keygen refuses to overwrite a key; sign → verify OK; a different key and a
    modified payload both fail ("the signature is not valid for this LANcast edition").
  - Package script built both editions; the event ZIP contains `LANcast.event`.
  - Event edition without `LANcast.event`: banner "sends only with the event configuration", Send
    disabled.
  - With the bundled file: event applied, 60 fps / 1280×720 limits, discovery server fixed.
  - Enforced `level`/`border`/`cursor`: shown disabled with "(set by the event)".
  - Signed link: dialog with both sections and "Signed by the event organizers". Unsigned
    `lancast://config` link: "Event link rejected: this event edition only accepts signed event
    links".
  - Tests in a portable copy, so the user's own `LANcast.toml` was not touched.

### D29. Tray icon visibility: tray mode only when the icon can be reached (2026-10-18)
- **Problem:** Windows 11 puts every new notification-area icon into the overflow, and the user can
  also turn off the overflow arrow ("Hidden icon menu"). Hiding the main window to the tray then makes
  LANcast vanish: no window, no taskbar button, no visible icon. Every new exe path counts as a new
  icon (each unzipped copy at a LAN party), so this is the normal case, not an exception.
- Apps cannot promote their own icon: by design the user decides which icons are shown (Notification
  area guidelines, https://learn.microsoft.com/windows/win32/uxguide/winenv-notification).
- **Finding (undocumented, observed on Windows 11):** Explorer stores the choice per exe path under
  `HKCU\Control Panel\NotifyIconSettings\<id>` with `ExecutablePath` and `IsPromoted` (DWORD, 1 =
  shown on the taskbar; missing or 0 = overflow). The path may start with a known-folder GUID, e.g.
  `{6D809377-6AF0-444B-8957-A3773F02200E}\LANcast\LANcast.exe` for Program Files, which is expanded
  with `SHGetKnownFolderPath` (result freed with `CoTaskMemFree`,
  https://learn.microsoft.com/windows/win32/api/shlobj_core/nf-shlobj_core-shgetknownfolderpath).
  On the dev machine ten LANcast entries existed (one per build and test folder), only one promoted.
- **Finding 2 (undocumented, verified by toggling):** the "Hidden icon menu" switch (the ^ arrow) is
  `SystemTrayChevronVisibility` (DWORD, 1 = on, 0 = off) under
  `HKCU\Software\Classes\Local Settings\Software\Microsoft\Windows\CurrentVersion\TrayNotify`. Windows
  writes it at once. An icon in the overflow can be reached with the arrow, so it counts as visible;
  only "not promoted and arrow off" makes it unreachable.
- **Finding 3:** `Shell_NotifyIconGetRect`
  (https://learn.microsoft.com/windows/win32/api/shellapi/nf-shellapi-shell_notifyicongetrect), the
  documented alternative, cannot tell these cases apart. A probe icon reported success in every state:
  in the overflow it returned the arrow's rectangle (32×48), with the arrow off an icon-sized rectangle
  on the taskbar (40×48), and while pinned to the taskbar still the arrow's rectangle.
- **Caution:** Explorer caches `NotifyIconSettings`. Deleting entries while it runs left it believing
  the paths were known, so it wrote no new entries and the apps vanished from the taskbar settings until
  Explorer was restarted. Clean up only with Explorer stopped.
- **Decision** (`src/tray_visibility.rs`):
  - The key is only read, never written (writing `IsPromoted` would override the user's choice and is
    not guaranteed to take effect without an Explorer restart).
  - "Close and minimize to tray" is **opt-in** (default off; existing `LANcast.toml` files keep their
    value). It takes effect only while the icon can be reached (`tray_visibility::icon_placement`):
    promoted, or in the overflow with the arrow on. Otherwise LANcast behaves as if it were off: × quits
    and minimize is normal.
  - × quits after a confirmation while sending ("Stop sending and quit LANcast?"), so an accidental ×
    does not end a cast. "Close window" on the taskbar restores the window to show the question.
  - The icon is still always registered: tray notifications need it, and Windows lists an app under
    "Other system tray icons" only after it has added an icon. Adding it only on demand would not make
    it visible either, as new icons start in the overflow whenever they are added.
  - Rejected (first attempt): keeping the option on and minimizing to the taskbar instead. With Quit
    only in the invisible tray menu, × and "Close window" both minimized and LANcast could not be quit.
  - No `NotifyIconSettings` key (Windows 10, which shows the overflow arrow): hide as before. An entry
    missing for our path counts as in the overflow (new icons start there); a missing
    `SystemTrayChevronVisibility` counts as arrow on.
  - With the option on, Settings shows a quiet note "Tray icon is under the ^ arrow" while the icon is in
    the overflow, and "Tray icon hidden by Windows: × quits" (amber) with a button that opens
    `ms-settings:taskbar` while it cannot be reached. The check is cached for 3 s, so the note follows
    the user's taskbar settings.
  - Clicking a LANcast notification restores the window (`NIN_BALLOONUSERCLICK` with
    `NOTIFYICON_VERSION_4`, https://learn.microsoft.com/windows/win32/api/shellapi/nf-shellapi-shell_notifyiconw),
    and the "still running" notification now says so, plus that starting LANcast again reopens it.

### D30. SemVer, snapshot builds and GitHub releases (2026-10-18)
- **Versioning:** SemVer 2.0 (https://semver.org/). `Cargo.toml` holds the **last released** version
  and is the single source of truth; each release is tagged `v<version>`. The version is only changed
  by the release workflow, never by hand. Rejected: a Maven-style `X.Y.Z-snapshot` in `Cargo.toml`
  between releases, because it needs a second "next snapshot" commit per release and guesses the next
  version before it is known.
- **Snapshots:** `build.rs` sets `LANCAST_VERSION` (exposed as `lancast::VERSION`). With
  `LANCAST_RELEASE=1` it is the plain version; otherwise `<version>+snapshot.g<hash>[.dirty]`. SemVer
  *build metadata* (`+…`) is used rather than a pre-release suffix: `0.2.0-snapshot` would sort
  **before** 0.2.0, although a snapshot is built after it. The hash comes from `git rev-parse`; the
  dirty check uses `git --no-optional-locks status`, so that it doesn't rewrite `.git/index` and
  retrigger the build script. Only existing git files are watched with `rerun-if-changed`: a missing
  path (e.g. `packed-refs`) makes cargo rerun the script on every build.
- **Exe version resource:** FileVersion stays numeric (Cargo.toml); ProductVersion is the full string.
  `tools\package.ps1` reads ProductVersion for the file names (`+` → `-`, awkward in URLs) and passes
  the numeric version to Inno Setup as `FileVersion`, because `VersionInfoVersion` must be numeric
  (https://jrsoftware.org/ishelp/topic_setup_versioninfoversion.htm).
- **`package.ps1 -Release`** refuses a dirty tree, needs HEAD tagged `v<Cargo.toml version>`, requires
  Inno Setup and checks that the exe reports exactly that version. `-EventOnly` skips the normal
  edition (event workflow).
- **GitHub Actions** (`.github/`, runner `windows-2025`, which ships Rust, LLVM 20, Python 3.12 and
  Inno Setup 6.7 according to the runner image readme,
  https://github.com/actions/runner-images/blob/main/images/windows/Windows2025-Readme.md):
  - `actions/setup-build`: downloads the latest NDI 6 SDK from
    `https://downloads.ndi.tv/SDK/NDI_SDK/NDI%206%20SDK.exe` (an Inno Setup installer, ~42 MB, so
    `/VERYSILENT /DIR=…` works) on every run, not cached: SPEC §6 / D5 require the latest SDK at
    release time. The runtime DLL version is put into the release notes.
  - *Release* (manual, `main` only): bump (`patch`/`minor`/`major`/`none`) or exact version →
    commit and annotated tag locally → clippy, tests, `package.ps1 -Release`, SHA256SUMS → `git push
    --atomic` of commit and tag → `gh release create --generate-notes`. Pushing only after a successful
    build avoids orphaned tags; if `main` moved meanwhile, the atomic push fails and nothing is
    published. Versions with a pre-release suffix become GitHub pre-releases. A patch bump of a
    pre-release (`1.0.0-rc.1`) releases `1.0.0`.
  - *Event package* (manual): builds the event edition of a release tag. `event.toml` and the
    signing key come from a GitHub environment (variable `EVENT_TOML`, secret `EVENT_SIGNING_KEY`),
    so they stay out of the repository (D28); the key file on the runner is deleted after signing.
    Output is a workflow artifact, attached to the release only on request.
  - *CI*: `cargo fmt --check`, clippy, tests on pushes to `main` and pull requests.
- **Assumption:** the release workflow pushes to `main` with `GITHUB_TOKEN`. A branch protection rule
  or ruleset on `main` must allow that (or the workflow needs a token that may bypass it).

### D31. Dependency updates and checks, snapshot packages from CI (2026-10-18)
- **Dependabot** (`.github/dependabot.yml`, monthly): crates with `minor`/`patch` update types grouped
  into one PR; others (a new major, or for 0.x crates a breaking 0.y bump that Dependabot may still
  label "minor" — CI catches those) as separate PRs. GitHub Actions updates in one grouped PR, scanning
  the workflows and the composite action (`directories: ["/", "/.github/actions/*"]`). Dependabot
  *alerts* (repository setting) cover new advisories between updates.
- **cargo-deny 0.20** (`deny.toml`, CI job `dependencies` via `EmbarkStudios/cargo-deny-action@v2` on
  Linux, since it only reads metadata): graph limited to `x86_64-pc-windows-msvc`; RustSec
  advisories; permissive licenses only (0BSD, Apache-2.0, BSD-2/3-Clause, ISC, MIT, Unicode-3.0, Zlib,
  plus OFL-1.1 and Ubuntu-font-1.0 for egui's embedded fonts), because the exe and
  THIRD-PARTY-LICENSES.txt ship under Apache-2.0 (D24); crates.io only; duplicate versions only warn
  (on 2026-10-18: `windows-sys`, `syn`, `miniz_oxide`, `itertools`). Local result that day:
  advisories, bans, licenses and sources ok.
- **Snapshot packages:** a manual run of *CI* adds the job `snapshot-package` (after the checks),
  which runs `package.ps1` without `-Release` and uploads the ZIP and setup as a workflow artifact.
  Nothing is tagged or published.

### D32. Platform split: portable core, Windows backends, stubs elsewhere (2026-10-18)
- **Goal:** first step towards a Linux version. The tree must type-check for
  `x86_64-unknown-linux-gnu`, with no change in behavior on Windows. No Linux backends yet.
- **Pattern:** backends are chosen at compile time with `#[cfg(windows)]`, not via traits. A build
  only ever has one backend, so dynamic dispatch gains nothing. Each backend exposes the same
  functions and types as its stub, and the Linux type-check enforces that.
  - Mixed modules keep the portable part and re-export the backend:
    - `capture/audio.rs` holds the types, levels and constants, with `audio_wasapi.rs` as backend.
    - `capture/video.rs` holds the options, stats, preview and `FrameSink`, with `video_wgc.rs` as
      backend.
    - `windows_list.rs` holds `WindowInfo`, the filter and target resolution, with
      `windows_list/win32.rs` as backend.
    - `tray.rs` holds the states, commands and icon drawing, with `tray/win32.rs` as backend.
    - Their stubs sit in the same file (`mod unsupported` / `mod backend`).
  - Windows-only modules (`exe_icon`, `tray_visibility`, `win_thumbnail`) get stub files under
    `src/unsupported/`, selected with `#[cfg_attr(not(windows), path = …)]` in `lib.rs`.
  - Small cases are gated inline: `os_caps`, `url_scheme`, `main.rs` (console attach) and
    `distro::today_local`.
- **`FrameSink`:** WGC's per-frame work (pacer, backlog check, scaling into recycled NDI frames,
  preview) moved unchanged into a portable `FrameSink`. A backend calls `wants_frame()` and then
  `deliver()` with a closure that maps the frame (trait `Readback`). The mapping is still released
  right after the copy, as before. A Linux backend (PipeWire, XComposite) reuses all of this.
- **Stub behavior:**
  - Starting a video or audio capture fails with "not supported on this platform yet".
  - The window list is empty.
  - `OsCaps` reports nothing supported.
  - There is no tray: `icon_visible()` is false, so × quits.
  - There are no thumbnails or icons, so the carousel shows placeholders.
  - The `lancast:` scheme is not registered.
  - `today_local()` uses the UTC date, so it can be a day off around midnight. A real
    implementation needs a time zone source.
- **Not renamed:** `WindowInfo::hwnd` stays as it is, typed as `WindowHandle = isize`, to avoid
  churn across the UI. Renaming it to `id` can come with the first real Linux backend.
- **Dependencies:** `windows`, `windows-capture` and `wasapi` are now `cfg(windows)` dependencies.
  On Linux, eframe gets the `x11` and `wayland` features, because winit needs a backend there.
  - A Linux build therefore needs `libwayland-dev`/pkg-config, or `WAYLAND_CLIENT_NO_PKG_CONFIG=1`
    for a check only.
  - `build.rs` copies the NDI DLL only for Windows targets. On Linux, `libndi.so` comes from the
    NDI SDK/runtime on the loader path.
- **Examples:** `av_sync_source`, `process_loopback` and `wgc_window` call Windows APIs directly.
  Their code moved to `examples/windows/`, and the example file is a thin `cfg(windows)` wrapper
  (elsewhere it prints "needs Windows"). `cargo run --example …` is unchanged.
- **Verification:**
  - Windows: fmt, clippy `-D warnings`, 25 tests and `cargo deny check` are ok. A CLI smoke test
    (`LANcast.exe 0x… --fps 30`, game audio) captured, scaled and sent frames, and audio chunks
    flowed (`dropped=0`).
  - Linux: `cargo clippy --target x86_64-unknown-linux-gnu --all-targets -- -D warnings` is clean,
    run from Windows with:
    - a header-only stub NDI SDK (`include/` from the Windows SDK, plus an empty
      `lib/x86_64-linux-gnu/libndi.so`),
    - `BINDGEN_EXTRA_CLANG_ARGS="-ffreestanding -isystem <LLVM>/lib/clang/<v>/include"`,
    - `WAYLAND_CLIENT_NO_PKG_CONFIG=1`.

    Nothing was linked or run on Linux.
  - `cargo deny --target x86_64-unknown-linux-gnu check`: licenses, bans and sources are ok.
    Advisories fail on `zbus_names`, `zvariant` and `zvariant_derive` being unmaintained (pulled in
    by eframe's accesskit via `accesskit_unix`/`atspi`). This is not relevant while `deny.toml` only
    covers Windows. Revisit before shipping a Linux build.
- **Next (see the Linux research of 2026-10-18):** an X11 backend (XComposite capture, EWMH window
  list), then PipeWire per-app audio, then the Wayland ScreenCast portal, which needs its own
  window-selection UX.

### D33. Linux CI job (2026-10-18)
- **Why:** D32 only type-checked Linux from Windows, against a header-only stub SDK. With parallel
  sessions, a Windows-only change can break the Linux build unnoticed. CI job `check-linux`
  (`ubuntu-24.04`) runs `cargo clippy --all-targets -- -D warnings` and `cargo test --release`
  natively on every push and PR, linked against the real NDI SDK. No Linux packages yet: the backends
  are stubs.
- **Setup** (`.github/actions/setup-build-linux`): apt `pkg-config libwayland-dev libxkbcommon-dev
  libclang-dev` (eframe's winit backends, bindgen); the NDI 6 SDK for Linux from
  `https://downloads.ndi.tv/SDK/NDI_SDK_Linux/Install_NDI_SDK_v6_Linux.tar.gz` (~62 MB, v6.3.2 on
  2026-10-18). It is a shell script that pages the EULA, reads `y` and unpacks
  `NDI SDK for Linux/` (`include/`, `lib/x86_64-linux-gnu/libndi.so.6.3.2` plus symlinks); run as
  `echo y | PAGER=cat bash …`, checked locally. grafton-ndi finds `include/` and
  `lib/x86_64-linux-gnu` under `NDI_SDK_DIR`; `LD_LIBRARY_PATH` lets the test binaries load
  `libndi.so`. Accepting the EULA in CI matches the silent Windows install (D30).
- **Not yet:** `cargo deny` for Linux (unmaintained `zbus_names`/`zvariant*`, D32), Linux packages and
  a multi-platform release workflow (build jobs per platform, one publish job that tags and pushes).

### D34. CI: NDI installer hang, caches, timeouts (2026-10-18)
- **Finding:** in the first GitHub runs the Windows job hung in `setup-build` for over 10 minutes
  (the Linux setup took 26 s), until cancelled. Logs need a login, so the step itself couldn't be
  seen. Likely cause: PowerShell 7's `Start-Process -Wait` waits for the whole process tree, so a
  process the NDI installer leaves running blocks it
  (https://learn.microsoft.com/powershell/module/microsoft.powershell.management/start-process).
  Now only the installer process is awaited (`WaitForExit`, 5 min timeout), with an Inno Setup
  `/LOG`; on failure its last lines become an `::error` annotation, which the public API shows
  without a login. If it still fails, the annotation says why.
- **NDI SDK cache:** `actions/cache` keyed on the installer's `Last-Modified` header (Windows and
  Linux). A new SDK release is a cache miss, so releases still ship the latest SDK (SPEC §6).
- **Rust cache:** `Swatinem/rust-cache` with `shared-key` per OS, so CI, Release and Event package
  share one Windows cache (the default key contains the job id). Only `main` saves it
  (`save-if`); pull requests and tag builds only restore, which keeps the 10 GB repository cache
  limit for main. The cache is only saved after a successful job.
- **Concurrency:** only pull request runs are cancelled when superseded; on `main` every commit
  keeps its result and its cache save. Before, a push to `main` cancelled the previous run, which
  hid the hang.
- **Timeouts:** 30–60 min per job instead of GitHub's default 6 hours.

### D35. Organizer edition: one build for all of an organizer's events (2026-10-21)
- **Question (user):** can a LAN edition be released on GitHub in a generic form, and are keys in
  the build? Only the public key is compiled in (D28); the private key never is. A build without a
  key can't enforce anything, so a truly generic edition makes no sense: the normal edition with
  `lancast://config` links already covers that.
- **Decision:** an edition per organizer instead of per event. `LANCAST_DISTRO_NAME` is the
  organizer's name (window title, installer name, file names `LANcast-<ver>-<organizer>-…`), no
  `LANcast.event` is bundled, and each event's configuration is signed with the organizer's one
  key. The app needed no change beyond the banner text: it already verifies against the compiled
  key and accepts any configuration signed with it (D28).
- **Build:** `package.ps1 -Edition <name> -PublicKey <key>` (or `-SigningKey`, which derives the
  public key). The key is checked (32 bytes base64url) before anything is built. The *Release*
  workflow builds it when the repository variables `ORGANIZER_EDITION` and
  `ORGANIZER_PUBLIC_KEY` are set; both are public, so no secret is involved.
- **Trade-off:** one key covers all of the organizer's events; losing it affects all of them,
  and replacing it needs a new edition. Per-event editions (D28) remain for events that want
  their own key or a download with the configuration bundled.
- **Setup of the organizer edition:** no "Start LANcast" at the end (it couldn't send without an
  event link). The finish page text (`[Messages] FinishedLabel`, English and German) says to open
  the event website and click the LANcast link; the setup registers `lancast:`, so the link works
  right away. The README checkbox stays. Normal and event editions are unchanged. Checked by
  compiling all three variants and inspecting the preprocessed script; a test installer confirmed
  that ISCC reads the UTF-8 script without BOM correctly (umlauts in the German text).
- **No key folder in the repository:** the git-ignored `events\` folder (f9dce9d) was dropped
  again. An organizer key lives for years and covers all events, and ignored files in a working
  copy vanish with `git clean -fdx`, a fresh clone or a deleted checkout, without a backup. The
  key belongs in a password manager (and the website's secret store if the site signs); event
  files in any folder outside the repository. `*.key` stays in `.gitignore` as a safety net.
- **Verified locally:** organizer edition built with a test key (exe contains the key and the
  name, no `LANcast.event`, setup without it); invalid keys and argument combinations are
  rejected before the build; `-Edition` with `-EventConfig` bundles the signed file and names
  the edition after the organizer.

### D36. Repeated event links don't ask again (2026-10-21)
- **Requirement (user):** the landing page opens the event link on every visit, and LANcast asked
  *Apply* every time. Ask only the first time, and again when the enforced settings change;
  otherwise just start with the settings already in force.
- **Rule:** a link *repeats* the event in force when it names the same event with the same
  enforced values (compared as parsed values, not text). Then nothing is applied, and the
  defaults are not re-applied, so the participant's own changes stay. Every other link asks as
  before: no event in force yet (also after *Leave event* or *Cancel*), another event, or any
  enforced value added, removed or changed. A link with only defaults and no event always asks.
- **Event editions:** both signed payloads are compared (`event`, `event_id`, enforced values);
  the dates may differ. A repeated link re-signed with new dates replaces the stored signed
  configuration silently, so a longer validity takes effect. It was verified when it arrived.
- **Safety:** the dialog stays the safeguard for anything new. A forged or altered link that
  matches the accepted event exactly changes nothing, because its defaults are ignored.
- `repeats_event` in `src/app/ui.rs`, with unit tests for plain and signed links.

### D37. Update check and self-update (2026-10-21)
- **Requirement (user):** LANcast checks at startup whether an update exists for its edition and
  tells the user; the place to look is configurable (default: GitHub releases); the check can be
  turned off (default **on**); LANcast starts normally when the update site is unreachable.
- **Install by running the setup, not by replacing the exe:**
  - The exe ships with the NDI DLL, which every release updates (D5), and an all-users install in
    `Program Files` cannot replace itself without admin rights.
  - The Inno setup already does everything an update needs: same AppId, previous install mode and
    tasks (firewall rule), closes the running LANcast (`CloseApplications=yes`), `lancast:` scheme,
    uninstall entry, UAC prompt.
  - LANcast starts it with `/SILENT /SUPPRESSMSGBOXES /NORESTART /CLOSEAPPLICATIONS
    /ALLUSERS|/CURRENTUSER /LANCASTSTART=1` (https://jrsoftware.org/ishelp/topic_setupcmdline.htm),
    then quits. `/ALLUSERS`/`/CURRENTUSER` keep the install mode and skip the mode dialog
    (`PrivilegesRequiredOverridesAllowed=dialog` allows the override).
  - A new `[Run]` entry with `Check: StartAfterUpdate` (`{param:LANCASTSTART|0}`) starts LANcast
    again, `runasoriginaluser` (valid on any `[Run]` entry, not only `postinstall`:
    https://jrsoftware.org/ishelp/topic_runsection.htm). The organizer edition restarts too:
    after an update it already has its event configuration.
  - Started with `ShellExecuteW`, not `CreateProcess`, so a setup that needs admin rights gets the
    UAC prompt instead of `ERROR_ELEVATION_REQUIRED`. Return values above 32 mean success.
  - **Install mode:** the setup's uninstall entry `…\Uninstall\{F98C4151-…}_is1`, value
    `InstallLocation` (`C:\Program Files\LANcast\` on the dev machine), in HKLM (all users) or
    HKCU (per user), compared with the exe's folder. Anything else (ZIP, build) is portable: the
    banner only offers "Download…" (release page). Replacing a portable copy in place is possible
    later (a running exe and DLL can be renamed) but not done now (user decision).
  - A release that cannot be installed this way can set `manual` in the manifest: the banner then
    shows that text and only a download link.
- **Signed manifest instead of the GitHub API:**
  - Every release publishes `LANcast-update.json`: `{payload, signature}` (base64url, Ed25519 as
    in D28) over `{v, product, version, notes_url, manual, editions: {<edition>: {setup, zip}}}`,
    each package with file name, SHA-256 and size.
  - Default URL `https://github.com/<repo>/releases/latest/download/LANcast-update.json`: a
    redirect, not the REST API, which allows only 60 unauthenticated requests per hour per IP; a
    LAN party shares one public IP. `releases/latest` skips pre-releases, so release candidates
    get no update offers; an RC user is offered the final release.
  - Package names are resolved relative to the manifest URL, so a mirror (event LAN, `update_url`)
    is a folder with the manifest and the packages. Plain HTTP is fine for a mirror: the signature
    and the hashes protect the content, wherever it comes from.
  - **Release key:** a new Ed25519 key (`lancast-event keygen`), separate from organizer keys. The
    public key is `UPDATE_KEY` in `src/update.rs` (overridable at build time with
    `LANCAST_UPDATE_KEY`, for forks and tests). The private key is the repository secret
    `UPDATE_SIGNING_KEY`; *Release* refuses to start without it and signs with
    `lancast-event update-manifest <dist> <version> <notes url> <key> <out>`, which also verifies
    what it wrote. Losing the key means a release with a new public key, and copies older than that
    release no longer recognize updates.
  - Downgrades: only versions newer than the running one are offered (SemVer precedence, build
    metadata ignored, so a snapshot of 1.2.0 is not offered 1.2.0). An old manifest replayed by a
    mirror can only hide updates.
  - `update_url` is a local setting only; event links cannot set it (their keys are a fixed list).
- **Editions:** the normal edition is `standard`; an organizer edition gets
  `LANCAST_UPDATE_EDITION=<slug>` from `package.ps1` (the name used in its file names); an event
  edition with a bundled `LANcast.event` gets none and does no check (its setup carries the
  event's file and is not published on GitHub). An exe never sees another edition's packages.
- **HTTP client:** `ureq` 3.5 (blocking, no async runtime; MIT/Apache-2.0) with
  `native-tls-no-default`, configured with `TlsProvider::NativeTls` and
  `RootCerts::PlatformVerifier` (https://docs.rs/ureq/3.5.0/ureq/tls/enum.RootCerts.html): on
  Windows that is SChannel with the Windows certificate store, so no ring/rustls and no bundled
  root list, and proxy/company roots work as in the browser. Windows-only dependency; other
  platforms get an "unsupported" backend (D32). Timeouts: connect 5 s, manifest 8 s in total,
  download 10 min; the manifest is read up to 64 KiB. SHA-256 via `sha2` 0.11 (already a
  dependency of ed25519-dalek), versions via `semver` 1.0. `cargo deny check` passes unchanged.
- **UI:** the check runs on its own thread after the window is up. A result shows as a blue banner
  above the controls: "Update now" (disabled while sending) or "Download…", "What's new", "Skip
  this version" (saved as `skipped_update`), "Later". Errors of the check appear only as a small
  "Could not check for updates" in Settings → Updates (hover for the reason) and in the log; a
  failed install shows an amber banner with "Try again". "Check now" clears a skipped version.
  Downloads go to `<data folder>\updates\`, which is emptied at the next start.
- **Opening links (fixed after 1.0.0):** "Download…" did nothing; the log said
  `Cannot open url - feature "links" not enabled`. egui-winit opens URLs only with its `links`
  feature (the `webbrowser` crate), which `default-features = false` on eframe had turned off, so
  the footer's ndi.video link and "What's new" were dead as well. eframe now enables `links`; on
  Windows it adds `webbrowser` and `url` (`cargo deny` passes).
- **Verified (2026-10-21):**
  - Unit tests: signature (wrong key, changed payload), file names with paths rejected, version
    comparison incl. RC → final and snapshots, URLs relative to the manifest.
  - Portable copy against a local mirror (`python -m http.server`): banner with "Download…".
    Unreachable server (10.255.255.1): window after 0.5 s, "timeout: connect" logged after 5 s.
    Default GitHub URL: HTTPS via SChannel works; 404, because only pre-releases exist yet.
  - Real update of a per-user install (snapshot setup, `/CURRENTUSER /VERYSILENT`): "Update now"
    (clicked via UI Automation) downloaded and verified the setup, started it, LANcast quit, the
    setup installed and restarted LANcast about 2 s later. A tampered setup on the mirror (one
    byte appended) was rejected: "does not match the manifest", amber banner with "Try again".
    Afterwards the test install was uninstalled and the `lancast:` registration restored.
  - Not tested: the all-users update with its UAC prompt (needs a click on the prompt), and the
    Release workflow itself (it needs the secret and runs only on GitHub). If the UAC prompt is
    declined, LANcast has already quit; the user starts it again.

### D38. Personal links: the participant's name from the event website (2026-10-23)
- **Requirement (user):** in the organizer and event editions, a personalized link on the
  organizer's website sets the user name (the user part of the stream name, D26) instead of the
  Windows login name, and the personalization persists.
- **Format:** the signed event link plus `&id=<payload>.<signature>`. The payload is
  `{"v":1,"event_id":…,"user":…}`, signed with the same organizer/event key (Ed25519, D28).
  A separate id rather than a `user` key in `enforced`, so that:
  - the event configuration stays one signature per change, and the website signs only the small
    id per participant;
  - the name survives links without an id for the same event (landing page, a new link after
    changing the limits). With `user` in the signed configuration, every generic link would drop
    it, and every change would need re-signing for every participant.
- **Bound to the event:** the id names the `event_id`; the parser rejects a link whose id belongs
  to another event, and the edition checks the signature and the `event_id` again when the link
  arrives and at every start. A name can neither be made up nor moved to another event. The two
  payload types can't stand in for each other (an id lacks `event`/dates, an event payload lacks
  `user`, so deserializing fails); a unit test covers it.
- **Persistence:** `event_user` in `LANcast.toml`, next to `event_signed`. A link with an id
  replaces it; a link without one keeps it if the `event_id` stays the same, else clears it.
  `user_name` (the participant's own name) is not touched and applies again without an event
  id. A stored id that no longer verifies is ignored with a warning (own name instead).
- **Asking (D36):** a link repeats the event in force only if it has no id or the same name; a
  new name shows the confirmation dialog with "Your name in the stream name". The same name
  re-signed is taken silently.
- **Normal edition:** ignores `id=` (logged), since it cannot check the signature and the
  participant can edit the name anyway. `lancast://config` links have no `id`.
- **Names:** 1–32 code points, no control characters, no leading or trailing spaces, checked when
  signing and when verifying.
- **Organizer tool:** `lancast-event user <LANcast.event> <name> <secret.key>` prints the personal
  link. `docs/EVENT_LINKS.md` has the format, TypeScript for websites and a test vector (produced
  by the Rust code; the TypeScript could not be run here, no Node.js on the dev machine).
- **Out of scope (discussed):** a short token in the stream name to authenticate streams at the
  receiver. NDI source names are visible to the whole LAN, so such a token can be copied into
  any NDI sender; real authenticity needs the receiver/gateway to take part (e.g. a challenge over
  NDI metadata, bound to the sender's IP). Postponed until there is a gateway of our own.
- **Verified:** unit tests (sign/verify, wrong key, other event, changed name, type confusion,
  name rules, link parsing, D36 repeat rules with ids, same-event detection); clippy clean.

### D39. NDI groups: a discovery filter, not access control (2026-10-23)
- **Question (from a team member):** support NDI groups "to gain more control over the users"?
  Do groups control who may be part of a group?
- **Finding: no.** Groups only decide which sources a receiver *lists*:
  - Every device has send groups and receive groups. A receiver lists a source if they share a
    group; the default for both is `Public`. Names are plain strings, compared
    case-insensitively, at most 248 bytes per list (NDI white paper, *NDI Groups*:
    https://docs.ndi.video/all/getting-started/white-paper/discovery-and-registration/ndi-groups).
  - Each machine sets its own groups: in NDI Access Manager (`ndi-config.v1.json`), or the
    application through `NDIlib_send_create_t::p_groups` / the finder's `p_groups`
    (https://docs.ndi.video/all/using-ndi/ndi-tools/ndi-tools-for-windows/access-manager).
    Nobody hands out or checks membership. NDI's docs describe groups as "visibility and
    discoverability" and never as authentication. Vizrt's TriCaster best-practices guide
    says knowing the group name is all it takes to gain access
    (https://www.vizrt.com/wp-content/uploads/2024/11/NDI_Best_Practices_with_TriCaster__Final__1_-1.pdf).
  - The Discovery Server supports groups but documents no authentication
    (https://docs.ndi.video/all/getting-started/white-paper/discovery-and-registration/discovery-server).
    NDI on the LAN has no stream encryption or authentication; only NDI Bridge encrypts, for
    links across the internet.
  - So any participant can send into the projector's group (Access Manager, another NDI tool),
    or receive in it and watch every stream there.
  - Not verified: whether a receiver can still connect to a source outside its groups when it
    knows the source's name or IP ("External Sources"). It doesn't change the answer, since
    joining a group is free anyway.
- **What groups are good for:** order. A projector PC that receives only `lancast` lists just
  the LANcast streams, not every camera, OBS or NDI tool on the event network.
- **Where control comes from instead:** the operator choosing the source at the receiver; the
  network (VLANs, firewall rules); LANcast's signed event configuration (D28, D35), which
  makes the organizer's settings the default and stops tampering within LANcast, but not other
  NDI software (see EVENT_LINKS "What it does not do").
- **Decision (user):** support groups anyway, for order:
  - **Default** `Public,lancast` (`ndi_out::DEFAULT_GROUPS`), not `lancast` alone: receivers
    with NDI's default settings (OBS/DistroAV, Studio Monitor) keep seeing LANcast without any
    change after the update (D10), and an organizer can still filter by `lancast`.
  - **Setting** `ndi_groups` in `LANcast.toml` and in *Settings → Network*. It is passed to
    `SenderOptions::groups` (grafton-ndi 2.0.0, `p_groups`) and applies at the next Send. Empty
    = no `p_groups`, so NDI uses Access Manager's send groups (else `Public`). Sending explicit
    groups overrides Access Manager's send groups for LANcast, which is intended (the default
    must not depend on how the PC is configured); clearing the field restores them.
  - **Event key** `groups`: enforced in `lancast://config` links (with the other network keys),
    either section in signed configurations. An organizer can enforce e.g. `lancast` or
    `NetGame`, so the projector lists only the event's LANcast streams. Older LANcast versions
    ignore the unknown key (`EventValues::from_pairs`), so signed configurations stay usable.
  - **Validation** (`event_link::groups`, same in the TypeScript of EVENT_LINKS): comma-separated
    names of letters, digits, space, `.`, `-`, `_`, at most 64 characters each, at most 248 in
    all; whitespace trimmed, duplicates (case-insensitive) dropped. An invalid value in
    `LANcast.toml` falls back to the default; in the UI it is flagged and the default is used
    until fixed.
  - CLI: `--groups`, same default.
- **Verified:** unit tests (parsing, normalization, limits, round trip, config fallback); clippy
  clean. Not yet tested with a receiver: a Studio Monitor limited to `lancast` should list the
  stream, one on `Public` too, one on another group not.

### D40. Setup: firewall rule and lancast: links after install (2026-10-23)
Source: https://learn.microsoft.com/en-us/windows/security/operating-system-security/network-security/windows-firewall/rules
("Rule precedence", "Applications rules").

- **Report:** after installing (all users) with the firewall task, Windows still asked about the
  firewall on the first start; and an event link clicked right after setup did not open the
  installed (organizer) LANcast.
- **Firewall, findings** on the dev PC (firewall event log, `Get-NetFirewallRule`):
  - The task works: netsh added the rule "LANcast" (allow, inbound, Domain+Private, any protocol)
    at every install.
  - The prompt still comes, because Windows asks when there is "no active … allow rule" and our
    rule leaves out Public. The PC has a connected interface without a network profile (the WSL
    adapter), which counts as Public. That this triggered it is our reading, not verified.
  - The prompt of 2026-10-21 had been cancelled. Windows then created the block rule "TCP Query
    User{…}" for the exe on Private+Public, and "explicit block rules take precedence over any
    conflicting allow rules". So the setup's rule was dead for TCP. The setup's
    `delete rule name="LANcast"` did not remove it (its name is the exe's description).
- **Firewall, decision:** setup and uninstall delete every rule for the exe
  (`delete rule name=all program="{app}\LANcast.exe"`) before adding ours. Running the setup again
  repairs a cancelled prompt. The rule stays on Domain+Private (D25): opening Public is a
  security decision for the user. `packaging/README.txt` says to answer the prompt with "Allow
  access", not "Cancel".
- **Links, findings:** the log showed the click 7 s after setup finished started the dev build:
  `HKCU\Software\Classes\lancast` (written by another copy, D27) wins over the setup's HKLM entry.
  The installed copy does not take the link over at startup either (it only registers when
  nothing valid is registered).
- **Links, decision:** an all-users install deletes the installing user's
  `HKCU\Software\Classes\lancast` (`[Registry]` with `deletekey`, `Check: IsAdminInstallMode`,
  `UsedUserAreasWarning=no`). "HKCU" is the account that ran the setup; for an admin who installs
  for another user (over-the-shoulder UAC) it is the admin's. A per-user install overwrites HKCU
  anyway. ZIP copies still register themselves only when nothing valid is registered, and
  *Settings → Links → Use this copy* still overrides.
- **Verified:** the script compiles (ISCC 6.7.3, organizer edition). Install test pending (needs
  UAC).

### D41. NDI reads its configuration once, when the DLL loads (2026-10-31)
- **Observed:** with `discovery_server = "127.0.0.1"` and a local `NDI Discovery Service.exe`
  listening on TCP 5959, LANcast wrote the right `ndi-config.v1.json`, but the process had only mDNS
  sockets (UDP 5353) and no connection to 5959.
- **Findings** (probe sending with grafton-ndi 2.0.0 / NDI 6 runtime, checking its own sockets with
  `netstat -ano`):
  - `NDI_CONFIG_DIR` set inside `main`: the file was ignored entirely (`machinename` from it not
    applied, no connection to the server). Set in the environment before the process starts: the
    file was used (`PROBEHOST (…)`, connection to 127.0.0.1:5959 established). grafton-ndi links
    the import library, so the DLL loads before `main` and reads the variable then.
  - Read only once per process: after `NDIlib_destroy` and a new `NDIlib_initialize` with a
    rewritten file (discovery `""`), the sender connected to 5959 again.
  - So D23's end-to-end check cannot have tested LANcast's file. Event-enforced discovery servers
    and "Ignore it for LANcast" had no effect; NDI always used the system file.
- **Decision:**
  - `build.rs` links `LANcast.exe` with `/DELAYLOAD:Processing.NDI.Lib.x64.dll` and `delayimp.lib`
    (MSVC). The DLL loads at the first NDI call, `NDI::new()` at the first send, after `main` has
    set `NDI_CONFIG_DIR` and the file is written. Verified with `llvm-readobj --coff-imports`
    (DelayImport entry) and end to end: `LANcast.exe <hwnd> --discovery 127.0.0.1` connects to the
    server, `--discovery ""` does not, `--discovery 127.0.0.1:5999` (nothing listening) reports
    "not connected". Nothing in the capture path calls NDI (`VideoFrame` is plain Rust), so the
    preview does not load the DLL.
  - **Unload after each send** (follow-up the same day). `/DELAY:UNLOAD` plus
    `__FUnloadDelayLoadedDLL2` (delayimp.lib) unloads the DLL; its next call loads it again and
    NDI reads the file anew. Probes: 20 cycles sending 1280×720 video and audio, unloaded right
    after dropping the sender mid-stream; 16 cycles with a receiver (`ndi_probe`) connected and
    reconnecting each cycle (2 connections, ~60 fps); and 4 sessions through the real code path
    (`apply` → `Session::start` → `stop` → `unload`) alternating server / mDNS. Every cycle
    re-read the file (machinename and 5959 connection followed it); no crash or hang.
    - `ndi_config::unload` runs after every session (and after a failed start). It unloads only
      if `grafton_ndi::NDI::is_running()` is false, i.e. no NDI handle exists and grafton-ndi has
      called `NDIlib_destroy`. Nothing else in LANcast calls NDI.
    - So the discovery setting applies at the next Send again. A change during a send shows a
      banner "applies at the next Send: press Stop, then Send".
  - Fallback: `ndi_config::apply` writes the file only while the DLL is not loaded
    (`GetModuleHandleW`). If unloading failed, the UI shows a banner with "Restart LANcast". The
    restarted process gets the old process id in `LANCAST_RESTART_AFTER` and waits up to 10 s for
    it to exit before the single-instance check. (A helper process per session would also work,
    but means passing frames between processes.)
  - Only `ndi-config.v1.json` settings are affected (discovery; also machine name, adapters,
    multicast, which LANcast copies from the system file). Frame rate, resolution, audio and NDI
    groups are per session (sender options, capture options) and were never frozen.
  - While sending, the UI shows "Discovery: automatic (mDNS)" or each server with "connected" /
    "connecting…" (first 5 s) / "NOT connected". The SDK has no sender API for this, so LANcast
    checks its own established TCP connections (`GetExtendedTcpTable`,
    `TCP_TABLE_OWNER_PID_CONNECTIONS`, IPv4; learn.microsoft.com, iphlpapi, Windows Vista+). An IP
    is matched by address and port, a host name by port only (no DNS lookup).
  - The CLI takes `--discovery SERVERS` (`""` = mDNS) and logs the connection state with the
    status.

### D42. Confirmations as native Windows dialogs (2026-10-31)
- **Problem:** the egui modals (quit while sending, event link) looked like part of the canvas,
  not like Windows dialogs.
- **Decision:** task dialogs (`TaskDialogIndirect`, comctl32; learn.microsoft.com,
  "TaskDialogIndirect function": Windows Vista+, needs Common Controls v6 via the app manifest).
  Main instruction, content, footer, system icon (warning; shield for a verified event signature),
  custom buttons; Esc and the close box choose the cancel button.
  - `build.rs` embeds a manifest with only the Common-Controls 6.0 dependency (winresource; it is
    linked into every target, examples included). No `supportedOS` or DPI entries, so OS
    compatibility and DPI handling stay as before (`os_caps` uses `RtlGetVersion` anyway).
  - `TaskDialogIndirect` is resolved with `GetProcAddress` at the call: without v6 comctl32 a
    static import would keep the exe from starting. Fallback: `MessageBoxW` with OK/Cancel.
  - The dialog runs on its own thread with the main window as owner: modal for the user (the owner
    is disabled), while egui keeps drawing preview and meter. The answer arrives through a channel
    and wakes egui. The event link dialog applies the link as shown, even if another one arrives
    meanwhile.
  - Task dialogs follow the light system dialog style, not LANcast's dark theme.
  - Checked visually with a temporary example (both dialogs, manifest present).

### D43. The CLI obeys the event too (2026-10-31)
- **Finding:** the CLI ignored the event entirely: limits, groups, discovery and the event
  edition's send block could all be bypassed with `LANcast.exe <hwnd> …`.
- **Decision:** the event logic moved from the UI to `event_state.rs` (event in force from the
  saved settings, bundled `LANcast.event`, `enforce()`). The CLI loads `LANcast.toml`, takes a
  bundled event the GUI has not applied yet (without saving it), and applies the enforced values
  on top of its options, logging a warning for each value the event overrules ("overruled by the
  event: frame rate 30 fps instead of 60"). The personal user name (D38) prefixes the stream
  name. An event edition without a valid event refuses to send with the GUI's reason.
- **Verified** (non-event build, event from a plain link in a portable `LANcast.toml`): fps, size,
  border and discovery were overruled with warnings, and the enforced server was connected. The
  event-edition path (signature, send block) is the GUI's code, but not run through the CLI yet.

### D44. Configuration address: the event configuration from a URL (2026-11-01)
- **Requirement (user):** in organizer and event editions, the signed link can name a URL. LANcast
  loads the event configuration from there when the link is clicked, and from then on at every
  start, before anything else. The configuration from the URL wins over the link's.
- **Decisions (with the user):** the URL may serve another event (an organizer edition moves to the
  next event by itself); reject expired configurations and replays of older ones; no HTTPS
  requirement; also refresh every 5 minutes, and a cast in progress keeps its settings until the
  next Send.
- **Format:** two optional fields in the signed payload (`distro::EventPayload`), so payloads from
  before stay valid and older LANcast versions ignore them (serde ignores unknown fields):
  - `source`: the URL, `http://` or `https://` with a host, at most 1024 characters, no spaces
    (`distro::check_source`). In the payload rather than in `enforced`: it is not a setting, and
    being signed means only the organizer can set or change it, so a forged link can't point an
    edition at another server.
  - `issued`: Unix seconds, set by `lancast-event sign` on every signature.
  - The URL serves a normal signed `LANcast.event` (TOML), exactly what `lancast-event sign`
    writes. Nothing new on the website; the organizer uploads a file.
- **Trust:** the file at the URL is verified like a link: the signature for the compiled-in key,
  not expired (a configuration valid only later is accepted, as links are, D28), and **signed
  later** (`issued` larger) than the one in force (`event_state::fetched_link`). So plain HTTP on
  an event LAN is fine (as for the update mirror, D37): someone on the network can neither forge a
  configuration nor replay an older one with looser limits. The same file again counts as
  unchanged. A configuration without `issued` counts as 0.
- **Stored state:** none new. The URL is read from the stored signed configuration
  (`event_signed`), checking only its signature, so an expired configuration still names the place
  of the next one. A loaded configuration replaces `event_signed`; its own `source` moves the
  address, and without one LANcast stops loading.
- **When:**
  - *Link clicked:* the controller loads the URL on a thread before handing the link to the UI. The
    dialog shows the loaded configuration with "Loaded from <host>, the event's configuration
    address". It need not be newer than the link, since the user confirms it. The link's personal
    id (D38) stays if it belongs to the loaded event. If loading fails, the dialog shows the link's
    own settings and says so.
  - *Startup and every 5 minutes* (`app/event_source.rs`): loaded on a thread, checked and applied
    in the UI thread **without asking**, since it is signed by the same organizer as the
    configuration in force. Asking each time would only teach people to click Apply. A change that
    only repeats the event (same enforced values, D36) is taken silently; otherwise
    `apply_link` (defaults once, personal id dropped on another `event_id`) plus a notice "Event
    configuration for … updated from <host>", with "It applies at the next Send" during a cast.
    The controller hands settings to a session only when it starts, so a running cast is not
    changed.
  - *Send waits for the first load after the start* (`send_block`: "loading the event
    configuration from <host>…"), at most `SOURCE_TIMEOUT` (5 s), so no cast starts with
    settings about to be replaced. Later refreshes don't block.
  - *Problems:* offline shows an info notice once ("the saved one stays in force"); a rejected
    file shows a warning. The same problem is not shown again at every refresh.
  - *CLI* (D43): loads once at the start, applies in memory without saving (like the bundled
    file), and warns on problems.
- **Silent repeats never go back:** `take_repeated_link` replaces the stored configuration only with
  one signed at the same time or later. Otherwise a landing-page link signed before `source` was
  added would silently drop the address again. Such a link with different enforced values still
  asks, and applying it is the user's choice.
- **Normal edition:** ignores `source` (it can't verify the file, so anyone could change its
  settings through it).
- **HTTP:** `update::fetch_text` (ureq with SChannel, redirects followed), shared with the update
  check. Bodies above 64 KB are rejected.
- **Verified** (event edition built with a test key, portable copy in `target\agent-source`, a
  local `python -m http.server`):
  - Stored v1 (30 fps) with `source`, server serving v2 (60 fps, signed later): at the start,
    loaded and applied without a dialog, saved, the `border` default applied once, notice shown.
  - Restart: "unchanged". Server replaying v1: "rejected: … not newer than the one in force", v2
    kept. Server stopped: info notice "Could not load … the saved one stays in force", and Send
    not blocked after the failed attempt.
  - Fresh copy, v1 link clicked: the dialog showed v2's 60 fps with "Loaded from
    127.0.0.1:8765"; Apply saved v2; the next start found it unchanged.
  - Refresh: v3 (45 fps) signed and served after the start was loaded and saved at the
    5-minute check.
  - Unit tests: optional fields (old payloads still parse and verify), URL rules, accept/reject
    rules (same, newer, older, without `issued`, expired, other key, not valid yet).

### D45. Dates in the user's format; configurable refresh interval (2026-11-01)
- **Dates (user):** the link dialog showed "valid 2026-11-01 to 2026-11-05", the settings panel
  "(valid until 2026-11-05)", and the banners "valid from …" / "expired on …", all in the stored
  ISO form. Everything shown now uses the user's short date format (`src/locale.rs`):
  `GetDateFormatEx` with `LOCALE_NAME_USER_DEFAULT` (a null locale name) and `DATE_SHORTDATE`,
  no explicit format, so it follows *Region → Short date* in the Windows settings. Available
  since Vista; the return value counts the terminating NUL, and 0 means failure
  (https://learn.microsoft.com/windows/win32/api/datetimeapi/nf-datetimeapi-getdateformatex).
  Needs the windows-rs feature `Win32_Globalization`. On the dev machine (de-CH, `dd.MM.yyyy`)
  the dialog showed "valid 01.11.2026 to 05.11.2026". Stored and signed dates stay `YYYY-MM-DD`,
  the logs too, and so does the organizer tool, whose input format is ISO. LANcast shows no other
  dates or times. Other platforms keep ISO (D32).
- **Refresh interval (user: make it configurable):** set by the **organizer**, signed with the
  configuration: `refresh_minutes` in `event.toml` and the payload, 0–1440, default 5, `0` = only at
  startup and when a link is clicked. Not a participant setting: the organizer knows the server and
  how often the configuration changes, and participants have no reason to poll more or less often.
  `lancast-event sign` refuses it without a `source` or above 1440.
- **Scheduling** (`app/event_source.rs`): `EventState` now carries the source and interval of the
  configuration in force (signature checked, even if expired). When either changes, e.g. after a
  link is applied or a loaded configuration sets another interval, the next load counts from that
  moment. The first load after the start is unchanged. The UI asks for a repaint at the next load,
  so it doesn't depend on the 60 s date re-check. The dialog names the interval: "LANcast loads it
  from there at every start and every minute".
- **Verified** (test edition, `refresh_minutes = 1`): link clicked → dialog with Swiss dates and
  "every minute"; Apply; a configuration signed afterwards was loaded one minute later, and the
  settings panel showed "(valid until 05.11.2026)" and the new limit.

### D46. Collapsed settings; "Go live" button (2026-11-01)
- **User:** the settings had grown overwhelming; collapse them, and make the start button centered,
  bigger and called "Go live".
- **Settings** (`settings_panel` in `app/ui.rs`): the framed panel uses egui's `CollapsingState`
  with a custom header, so the event name, its validity and "Leave event" stay visible when
  collapsed; the title is clickable too. Collapsed by default; the state is kept in `LANcast.toml`
  (`settings_open`), since eframe runs without persistence and egui's memory is not saved.
- **Go live:** "Send" became "Go live" (and "Go live with system audio" / "Go live without audio"
  when game-only audio is unavailable, SPEC §3.1), 20 pt bold, at least 220×44, centered in the
  panel; Stop uses the same button. Go live is filled green and Stop red, with white text
  (fills darker than the status colors, for contrast); a disabled Go live stays grey, so it
  doesn't look clickable. Texts that referred to the "Send" button were reworded.
  "Sending …" in the status line and the tray's "Stop sending" are unchanged: they describe the
  state, not the button.
- **First hint:** "Select a window above to see its live preview." (empty preview area) is 20 pt
  in the theme's strong text color (white in the dark theme) instead of small and weak.

### D47. A dropped personal name stays, marked with its event (2026-11-02)
- **Case:** a configuration loaded from the `source` (D44) names another `event_id`, e.g. when the
  organizers point last year's configuration address at next year's event. The personal id (D38)
  belongs to its event, so it is dropped. Until now LANcast then silently sent under the
  participant's own name; the only notice was "Event configuration for … updated from <host>."
  (came up with netgame-site #1497).
- **Previous name** (user: keep who it was last time, but it must be confirmed again, the name may
  have changed): the name moves to `event_user_previous` in `LANcast.toml`, with the event it was
  confirmed for, and is used marked with that event: `PC (Alice [NetGame 2026] - war3)`. The label
  is the signed event name, else its `event_id`; no new field in the configuration or the link.
  User's choice among "unconfirmed", "?" and the event; the event says the most to the organizers.
  Brackets avoid parentheses nested in NDI's `PC (…)`.
- **Rules** (`event_state::switch_event_user`, shared by GUI and CLI, D43): a personal link sets the
  name and ends the previous one; the same event keeps the id; another event moves a verified id
  to the previous name, and keeps an existing previous name if there is no id (two event switches
  without a link). The name field shows it with "(not confirmed)" and a "Use my own name" button,
  for participants without a personal link for the new event; that button is the only way to drop
  it by hand, since organizer and event editions have no "Leave event" (D28). `leave_event` (normal
  edition only) clears it with the other event fields, which never holds one.
- **Notice** (`loaded_notice` in `app/ui.rs`): when applying a loaded configuration dropped the id,
  it adds "Your name for <event> is not confirmed yet, so LANcast uses "Alice [NetGame 2026]".
  Open your personal link on the event website to confirm it."
- **No format change:** the new event's personal link restores the name, since a link's id is kept
  when it matches the loaded event (D44).

### D48. Discovery servers are checked again (2026-11-02)
- **User:** a discovery server started after LANcast stayed "NOT reachable". The check ran only at
  startup, when an event link or configuration was applied, and when the user left the discovery
  field; with the server set by the event the field is locked, so only a restart helped. This
  happens at events too, whenever participants start LANcast before the server is up.
- **Recheck** (`recheck_discovery` in `app/controller.rs`): a server found not reachable is checked
  again every 15 s, both LANcast's own (or the event's) and the one from NDI Access Manager. A
  check takes at most about 1.5 s per server (TCP connect), so rechecks never overlap. Reachable
  servers are not polled.
- **Go live** checks all of them again, so the label shows the state as of going live.
- **Display and log:** a recheck keeps the last result shown instead of "checking…", so the label
  doesn't flicker; only a change is logged.
- The label stays informational: NDI connects to the discovery server itself when sending.

### D49. Not live without the discovery server (2026-11-02)
- **User:** with a discovery server enforced by the event and not reachable, the participant
  should see that going live won't work, and while casting, that they are not live. With a
  discovery server, NDI stops announcing via mDNS, so such a stream reaches nobody, while LANcast
  looks like it is sending. The check is the TCP connect NDI itself needs (port 5959), so "not
  reachable" means NDI cannot register either.
- **Block** (`unreachable_event_server` in `app/ui.rs`): when the event's discovery servers were
  checked and found not reachable, `send_block` gives the reason, so "Go live" is disabled with
  "Sending is disabled: the event's discovery server … is not reachable. LANcast checks again
  every 15 seconds." (user: keep it short). It goes through `Settings::send_blocked`, so the
  tray's start entry and the controller refuse too (as for D28/D44).
- **Checked every 15 s:** LANcast's own or the event's servers are checked every 15 s whether or
  not they were reachable (D48 rechecked only unreachable ones), so a server that goes away
  blocks "Go live" within 15 s; the one from NDI Access Manager still only while unreachable.
  First seen in a test: the server was stopped after LANcast started, "Go live" was still allowed
  because the last check said reachable, and the check at Go live came too late.
- **At Go live** (`start_checked` in `app/controller.rs`): with servers set by the event
  (`Settings::required_servers`), the controller checks them before it starts the cast (at most
  about 1.5 s per server) and does not start if they are not reachable. The result updates the
  server's status, so the "Sending is disabled" banner shows it and goes away by itself once the
  server is back; a notice would stay and contradict the green "reachable" (seen in a test, the
  server was restarted right before "Go live"). Meanwhile, and while NDI starts,
  `AppState::going_live` shows a disabled "Going live…" button.
- **While casting** (`Sending::reaching_nobody`): once NDI had its 5 s to connect and none of the
  discovery servers in use is connected, the cast reaches nobody. Then:
  - a red banner above Stop: "NOT LIVE: the discovery server … is not reachable.";
  - the badge on the cast window says "NOT LIVE" (dark grey, light red text, grey border); during
    the first seconds while NDI connects it is a grey "LIVE", connected a red "LIVE"
    (`LiveBadge` in `app/carousel.rs`);
  - the tray shows the error icon with "LANcast – NOT live: discovery server … not reachable" and
    notifies once ("LANcast is NOT live"); the log records when it is live again.
  This applies to any discovery server in use, also one the user set: the stream reaches nobody
  either way. The cast is not stopped: NDI reconnects when the server is back, and the badge and
  banner follow.
- **One state while live:** the status line shows NDI's own connections (every second), the
  settings LANcast's check (every 15 s), so after a server restart they disagreed for up to 15 s
  ("connected" next to "NOT reachable", seen in a test). While sending, NDI's connections now also
  set the settings' reachability of the same servers (`live_reachability`): reachable when all are
  connected, not reachable when the cast reaches nobody, else unchanged.
- **Not blocked:** while the first check runs ("checking…"), mDNS, a server the user typed in (they
  can change it) and the one from NDI Access Manager ("Ignore for LANcast" exists, D14): these keep
  the red label only.

### D50. The configuration address in the settings, with "Check now" (2026-11-02)
- **User:** see in the settings which configuration address is in use and when it was last
  loaded, and load it on demand. Until now only the link dialog named the host and the log the
  loads; an unchanged result is silent (D44).
- **Row "Event"** in the settings grid (organizer and event editions only, `event_source_settings`
  in `app/ui.rs`), two lines like the discovery server and NDI groups rows: "Provided
  configuration <full URL>" as a link that opens it in the browser, to see quickly what is served (user; longer
  than 60 characters it is cut with "…"; hover: the full URL and the interval), with a
  "Check now" button, and below
  it, small, "Last checked 14:32: unchanged / updated / not reachable / rejected" (the last two
  amber, the reason on hover) "· next check in 4 minutes". Without a `source`: "Set by the event
  link; no configuration address." It lives in the settings body, not in the collapsed header,
  which is full already (D46). A first version on one wrapping line broke up in the narrow grid
  column (seen by the user).
- **Check now** starts the same load as the timer (`SourceLoader::start`), so the result goes
  through the same checks and is applied the same way (D44), and the next timed load counts from
  then. Disabled while a load runs ("Checking…"). Repeated problems still give no new notice; the
  row shows them.
- **Time** in the user's format, like the dates (D45): `locale::time_now` uses `GetTimeFormatEx`
  with `LOCALE_NAME_USER_DEFAULT` (null), `TIME_NOSECONDS`, a null time (= the current local time)
  and a null format (= the locale's), available since Vista; 0 means failure
  (https://learn.microsoft.com/windows/win32/api/datetimeapi/nf-datetimeapi-gettimeformatex).
  When the check was on an earlier day, the short date comes first (`locale::today`, the same
  `GetDateFormatEx` call as D45 with a null date). Other platforms: `HH:MM UTC`, no date.
  Intervals use the dialog's wording ("every minute", `minutes`). Not stored: the row shows the
  loads of this run only.

### D51. Event limits keep the participant's choice; the notice names what changed (2026-11-02)
- **Seen by the user:** an event edition at the 30 fps limit loaded a configuration with
  `fps = 60` while casting. The settings showed "30 fps (event limit 60)", and the notice only said
  "… updated from <host>. It applies the next time you go live", so nothing explained why it stayed
  at 30. Cause: the UI loop capped the user's own choice in place (`fps_cap.min(limit)`, the same
  for `max`) every frame, and that capped value was saved. A limit lowered once destroyed the
  choice, and raising it gave nothing back.
- **Now:** the choice (`fps_cap`, `max_width`/`max_height` in `LANcast.toml`) is kept as the user
  set it. The limit applies only where the value is used: `effective_settings` (via
  `event_state::enforce`) for the cast. The fields edit the choice itself, also above the limit
  (frame rate up to 120, every resolution preset; user: setting 120 just snapped back to 60
  without a word, in a first version whose field range stopped at the limit). The note next to the
  field says "(event limit 60)", and when the choice is above it, in amber, "(event limit 60:
  sends 60 fps)", with a hover hint that the choice is kept and used if the limit is raised. A
  raised limit therefore applies at the next Go live without anything to do. Choices already
  capped by earlier versions stay as saved.
- **Notice:** a loaded configuration names the enforced values that changed, with the labels of
  the link dialog: "Event configuration for NetGame 2026 updated from localhost:4002: Max. frame
  rate 60 fps (was 30 fps). Your cast keeps its settings; the new ones apply the next time you go
  live." (`value_changes`; "(new)" and "no longer set (was …)" for values added or removed). No
  arrows: egui's default font has no "→" and showed a box (seen by the user); a test keeps
  arrows out of `app/ui.rs`. Without changed enforced values
  (e.g. only defaults or the name) the notice is as before.
- **Never during a cast (user: players are sensitive to performance changes):** as in D44, the
  controller only stores new settings while a session runs (`Command::Settings`); a session gets
  its settings when it starts, and the preview is not restarted while sending. The notice used to
  say "It applies the next time you go live"; it now says that the cast keeps its settings.

### D52. A readable light theme (2026-11-07)
- **Seen by the user** on a machine with the Windows light app theme: text hard to read, poor
  contrast. egui follows the system theme, but the status colors (amber, red, blue, green) were
  constants chosen for the dark theme, e.g. amber `#EBA000` on the light panel (gray 248) is about
  2:1. egui's light text is gray 80, and weak text is that at 60 % alpha (about 2.5:1). The
  carousel drew the dimmed tiles while casting in fixed dark grays (fill 22, title 95), so they
  were dark blocks with unreadable titles on the light background.
- **Now:** `app/theme.rs`. `Palette::of(ui)` gives the status colors of the current theme; the
  dark ones are unchanged, the light ones are darker (amber `#A05A00`, red `#B91E19`, blue
  `#005FC8`, green `#147D32`), each at least 4.5:1 on the light panel (WCAG AA for normal text,
  https://www.w3.org/TR/WCAG21/#contrast-minimum; checked by a test). `theme::install` sets the
  light visuals once at start (`Context::set_visuals_of(Theme::Light, …)`, so following the
  system theme keeps working): text gray 30, weak text gray 95 (about 6:1), links, warnings and
  errors in the light palette. The carousel picks light grays for dimmed and normal tiles and
  fades dimmed icons instead of darkening them.
- **Unchanged:** the preview box and its message stay dark in both themes (it shows video), as do
  the Go live / Stop fills with white text and the meter colors.
- **Theme setting (user):** "Theme: System default / Light / Dark" in the Window row of the
  settings, `theme = "system" | "light" | "dark"` in `LANcast.toml` (default `system`). It maps to
  egui's `ThemePreference` (`theme::apply`) and applies at once, also while casting (it only
  changes LANcast's own window). An unknown value reads as `system` (`#[serde(other)]`) instead of
  making the whole file invalid. Checked with a portable copy at `theme = "light"`: text, the
  carousel and the settings are readable.

### D53. Search in the carousel: type to jump to a window (2026-11-07)
- **User:** a quick way to find a window in the carousel: a search field, and typing starts the
  search. Search, not filter (user, after a first version that hid the windows that did not
  match): the carousel scrolls to the first match and keeps all windows.
- **Field** right of "Choose the window to cast" (`Carousel::search_field`), hint "Search: just
  type". Typed text (`egui::Event::Text`) while no widget has the keyboard
  (`Memory::focused() == None`) is taken out of the input, replaces the search (a new search, not
  appended to an old one) and focuses the field with the cursor at the end, so the next keys go
  there as usual. Text fields such as the name keep their own typing.
- **Match:** every whitespace-separated word occurs in the title or the exe name, ignoring case;
  the first such window in carousel order (most recently used first) wins. When the search
  changes, the carousel scrolls the shortest way until the match is visible (`scroll_into_view`,
  as when casting starts) and outlines the tile in the Windows accent color (`Palette::accent`;
  first amber, then teal, neither liked by the user, who suggested the Windows blue). Without a match the search text turns
  red. Enter selects the match like a click; Esc clears the search.
- **Several matches (user: how to go through them):** Down / Up in the field step to the next /
  previous match, wrapping around, and scroll it into view; "2 of 5" next to the field shows
  where you are (only with more than one match). The keys are taken out of the input before the
  field is drawn, as a single-line field would otherwise move its cursor to the start or end.
  The match shown is kept by window handle (`current_match`), so the 2 s refresh does not move it;
  if it closes or no longer matches, the first match is shown. A new search starts at the first
  match. No arrow glyphs in the counter: egui's default font has none (D51); the test for that
  now covers `carousel.rs` and all four arrows. So that people find the keys (user), small up /
  down buttons with drawn triangles (`step_button`) sit between the counter and the field and do
  the same as the keys.
- **Enter, then Tab, focuses Go live (user).** egui moves the focus on Tab itself: with nothing
  focused (the field lost it on Enter) it gives it to the first focusable widget of the frame.
  After Enter picked a window (`tab_to_go_live`), the next Tab is taken in `focus_go_live` and
  the (first) Go live button requests the focus after egui's choice, so Enter or Space there goes
  live. Focusing anything else first cancels it. The Go live and Stop fills hide egui's focus
  look, so a focused one gets a ring in the accent color (`focus_ring`). Not tried with real keys
  here (keys cannot be sent to a test window, see below).
- **After going live the focus is on Stop (user).** The Go live button disappears when clicked, and
  egui drops the focus of a widget that is gone; `start` sets `focus_stop`, and the Stop button
  requests the focus once when it appears, with the ring. Enter or Space then stops, so the user
  can go live and stop from the keyboard.
- **Accent color:** `UISettings::GetColorValue` with `UIColorType::Accent` and the shades
  `AccentDark3` … `AccentLight3` (WinRT, Windows 10 1507 / 10.0.10240.0, UniversalApiContract v1;
  https://learn.microsoft.com/uwp/api/windows.ui.viewmanagement.uicolortype,
  https://learn.microsoft.com/uwp/api/windows.ui.viewmanagement.uisettings.getcolorvalue; the
  pages name no restriction for desktop apps). windows-rs features `UI` and `UI_ViewManagement`,
  no new crate. Microsoft's color page only says the shades are "optimized for contrast in both
  light and dark modes" and names no shade per theme
  (https://learn.microsoft.com/windows/apps/design/style/color), so `pick_accent` takes the accent
  itself if it has 3:1 contrast to the panel (WCAG 2.1 1.4.11, non-text contrast), else the first
  darker (light theme) or lighter (dark theme) shade that does. The Windows default `#0078D4`
  passes in both themes (about 4.3:1 light, 3.8:1 dark) and is the fallback if the call fails
  (logged). Read once at the first use; a changed accent applies at the next start
  (`ColorValuesChanged` exists, but its page does not say it covers the accent). Checked: the
  test copy outlined the match in `#0078D4`, the user's accent (`HKCU\...\DWM\AccentColor`).
- **While casting** the field is disabled and cleared: the selection is locked (D22).
- **Checked** with a portable copy: the search "notepad" scrolled a Notepad window from outside
  the four visible tiles into view and outlined it. Keys could not be sent to the test window
  (Windows blocked bringing it to the front; posted `WM_CHAR` messages are ignored by winit), so
  the test set the search text through a temporary hook; typing itself was not tried.

### D54. Select the window cast last at the next start (2026-11-07)
- **User:** LANcast should remember the application it cast last and, when started again, select
  that window if it is open.
- **Stored** at Go live (`LancastApp::start`) as `[last_cast]` in `LANcast.toml`: `process`
  (lowercase exe name, the key of the game names) and `title`. Window handles do not survive a
  restart of the game or of Windows, so the window is found again by these.
- **Found** (`Carousel::find_last_cast`): a window of that exe with the same title, else the most
  recently used window of that exe (titles change, e.g. Spotify shows the song, a game its map).
  The tile is scrolled into view and selected like a click, which starts the preview and fills
  in the remembered game name. It does not go live: casting stays the user's decision.
- **Until the first selection:** the app keeps looking at each carousel refresh, so a game started
  after LANcast is still selected when its window appears. Any selection (automatic or by the
  user), or a selection already made, ends it for this run.
- **Checked** with a portable copy with `last_cast` set to an Explorer window: at start it was
  selected with its preview and the game name "explorer".

### D55. LANcast checks the firewall and allows itself on every network type (2026-11-13)
Sources: https://learn.microsoft.com/en-us/windows/win32/api/netfw/nn-netfw-inetfwpolicy2,
https://learn.microsoft.com/en-us/windows/win32/api/netfw/nf-netfw-inetfwpolicy2-get_currentprofiletypes
(Windows Vista and later; "Multiple profiles can be returned in the profiles bitmask"),
https://learn.microsoft.com/en-us/windows/win32/api/netfw/nn-netfw-inetfwrule.

- **Report:** a participant who updated from an old LANcast (also after uninstall + new install)
  was listed on the discovery server, but receivers got no picture. On the developer PC, at the
  same gateway, it worked.
- **Findings** (`toolsirewall.ps1`, committed before this change): the developer PC's LAN is
  classified **Public** (Windows' default for a new network). The setup's rule (Domain+Private,
  D25/D40) never applied there; LANcast worked only through the Public rules Windows had created
  when its prompt was once answered with "Allow access". Without such a rule, or with a block
  rule from a cancelled prompt, Windows blocks silently: it asks only for an exe without any rule.
  So the setup's rule fails at nearly every LAN party. The participant's machine is not checked
  yet; a Public network without an allow rule is the likely cause.
- **Decision:** reverses D40's "the rule stays on Domain+Private". The inbound rule covers all
  profiles (`profile=any`): the setup's, and the one LANcast sets itself. The rule is limited to
  LANcast.exe, and LANcast only listens while casting, so a Public network exposes no more than
  "Allow access" on the prompt does. Switching the network to Private would change the system for
  every program; LANcast does not do that.
- **Check** (`firewall::check`, at startup, every 30 s and at Go live): `INetFwPolicy2` lists the
  active profiles, whether the firewall is on for each, and the rules. Rules count when inbound,
  enabled and for this exe (path compared case-insensitively, `%VAR%` expanded). A profile is
  blocked if a block rule applies, or if no allow rule covers TCP and UDP (NDI 6 uses reliable
  UDP, D10; the prompt creates one rule per protocol). Rules without a program (port rules) and
  third-party firewalls are not considered. With several active networks every profile must be
  allowed, so a Public VPN or virtual adapter also triggers the warning; the fix covers it.
  Reading needs no admin rights: checked as a standard process (0.2 s with ~1,000 rules). The
  documentation does not say which operations need admin.
- **Dialog (user):** a banner alone is too easy to miss; it must be "in your face". If the first
  check finds LANcast blocked, a native dialog (D42, shield icon) says so at startup: "Allow
  LANcast" / "Not now". The banner stays, with "Allow LANcast in the firewall". **Go live** while
  blocked shows the dialog again; "Allow LANcast" goes live once the fix has worked, while "Not now",
  a cancelled UAC prompt or a failed fix means no cast. "Start sending" in the tray shows the
  window with a notice instead. A failed check (unknown state) never blocks casting.
- **Fix:** "Allow LANcast" starts the same exe with `--allow-firewall` through `ShellExecuteEx`
  "runas" (UAC prompt), waits and checks again. The helper does what the setup does (`netsh …
  delete rule name=all program=<exe>`, then `add rule name=LANcast … profile=any`), so block rules
  go too. It does not log: the log file belongs to the running LANcast, and starting a logging
  LANcast rotates it. "Cancel" on the UAC prompt leaves everything as it was. If the rule is added
  but the check still finds LANcast blocked (a group policy or another firewall), the banner says
  so. This works for every install mode and for ZIP copies.
- **Pitfall:** `INetFwRules::_NewEnum` yields the rules as `VT_DISPATCH`; windows-rs converts only
  `VT_UNKNOWN` to `IUnknown`, so the first version skipped every rule and still reported LANcast
  as blocked after the fix. Rules are taken as `IDispatch`, and reading no rule at all is an error.
- **CLI:** `LANcast --firewall` prints the result of the check.
- **Updates:** the silent setup of an update (D37) runs the firewall task again, so all-users
  installs get the new rule with the next update.
- **Checked:** on the developer PC (Public network), with a test copy: `--firewall` reported
  "blocked on Public (no allow rule for TCP and UDP)"; "Allow LANcast in the firewall" with the UAC
  prompt added the rule `LANcast` (inbound, allow, all profiles, any protocol); `--firewall` then
  reported "receivers can connect" (after the VT_DISPATCH fix). Unit tests for the rule
  evaluation. Not yet checked: the dialog flow, and the participant's PC.
- **Error report (2026-11-13):** on the developer PC "Allow LANcast" for a test build failed with
  only "changing the firewall failed (exit code 1)": a process started through `ShellExecuteEx`
  "runas" cannot hand its output back. By hand, netsh said "Nicht behebbarer Fehler in der Windows
  Defender Firewall (0x8032000a)", i.e. `FWP_E_IN_USE` (`certutil -error`). The firewall event log
  showed the rule as added (event 2097), but it was only in the persistent store
  (`Get-NetFirewallRule -PolicyStore PersistentStore`), not in the active one, so `INetFwPolicy2`,
  `netsh … show rule` and our check did not see it, and `netsh … delete rule` did not find it
  either; every attempt left another such rule. Rules for other paths were applied normally.
  Microsoft documents no cause; a Windows restart is the usual remedy (not verified).
  - The parent passes a report file (`--allow-firewall "<temp>\LANcast-firewall-<pid>.txt"`); the
    helper writes its error there, and the banner and the log show it instead of the exit code.
  - netsh's output is decoded from the OEM code page (its hidden console's), so localized
    messages keep their umlauts; stderr is included.
  - For `0x8032000a` the message adds: "Windows Firewall saved the rule but could not apply it;
    restart Windows and try again." (`firewall::explain`, also for `LANcast --allow-firewall` run
    by hand).
  - **Checked:** a test build in a new folder showed the same failure, now with netsh's message
    and the hint in the banner and the log; so on that PC no new rule could be applied, not just
    one path. Still open: whether a restart clears it.

### D56. UWP apps in the window list: the frame, with the app's process (2026-11-13)
Sources: https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-enumwindows (Remarks),
https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-findwindowexw,
https://learn.microsoft.com/windows/win32/api/dwmapi/ne-dwmapi-dwmwindowattribute (`DWMWA_CLOAKED`).

- **Problem (user report):** the Windows Media Player ("Medienwiedergabe", a UWP app) could not be
  found in the carousel. Measured with the player open:
  - **Windowed:** the top-level window is an `ApplicationFrameWindow` of `ApplicationFrameHost.exe`;
    the app's content is a child `Windows.UI.Core.CoreWindow` of `Microsoft.Media.Player.exe`. The
    list showed the frame as "ApplicationFrameHost.exe": wrong icon and source name, and process
    loopback on the frame host's PID records nothing (D13).
  - **Full screen:** the same frame (same HWND, popup style without `WS_CAPTION`, `WS_EX_TOPMOST`)
    is no longer returned by `EnumWindows`; the docs: "For Windows 8 and later, EnumWindows
    enumerates only top-level windows of desktop apps." `FindWindowEx(NULL, …)` still finds it. The
    CoreWindow becomes a top-level window with the same title, likewise invisible to `EnumWindows`.
  - **Cloaking:** in full screen the frame is cloaked by the shell (`DWM_CLOAKED_SHELL`) whenever
    another window is in front, i.e. always while the user picks a window in LANcast. The
    full-screen CoreWindow is cloaked even when the player is in front.
- **WGC, measured with `wgc_window` on both HWNDs at once (2560×1440):** the frame delivers ~30 fps
  (the video's rate) while the player is in front, the CoreWindow only a single frame. In the
  background (cloaked) neither delivers frames, like a minimized window.
- **Decision:**
  - The list adds `ApplicationFrameWindow`s found with `FindWindowExW` that `EnumWindows` missed
    (appended after the Z-ordered windows).
  - A frame takes PID and exe of its app: the child CoreWindow, else a top-level CoreWindow with the
    same title, from a process other than the frame host. Without one (suspended app) it stays
    ApplicationFrameHost as before. Video always captures the frame.
  - A cloaked window stays hidden, except a full-screen frame (no `WS_CAPTION`) whose app was
    found. A maximized or windowed frame that is cloaked (e.g. suspended Settings) stays hidden.
  - A cloaked window counts as minimized (`WindowState::Minimized`, `WindowInfo::minimized`): the
    cast shows "Window minimized – last frame stays on air" while the full-screen app is in the
    background instead of the "no frames" hint.
- **Checked:** `LANcast --list` lists the player as `Microsoft.Media.Player.exe` "Medienwiedergabe"
  windowed and full screen, also while in the background; Settings in the background stays hidden.
  The player's audio session belongs to `Microsoft.Media.Player.exe` itself (`IAudioSessionControl2::
  GetProcessId`); `process_loopback` on that PID recorded the video's sound (peak −19.3 dBFS).

### D57. Diagnostics panel and log for stuttering streams (2026-11-14)
Sources: https://learn.microsoft.com/uwp/api/windows.graphics.capture.direct3d11captureframe.systemrelativetime,
https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-enumdisplaysettingsw,
https://learn.microsoft.com/windows/win32/api/wingdi/ns-wingdi-devmodew (`dmDisplayFrequency`),
https://learn.microsoft.com/windows/win32/api/winuser/nf-winuser-monitorfromwindow,
https://learn.microsoft.com/windows/win32/api/netioapi/nf-netioapi-getiftable2,
https://learn.microsoft.com/windows/win32/api/netioapi/ns-netioapi-mib_if_row2,
https://learn.microsoft.com/windows/win32/api/processthreadsapi/nf-processthreadsapi-getsystemtimes,
https://learn.microsoft.com/windows/win32/api/processthreadsapi/nf-processthreadsapi-getprocesstimes.

- **Problem (user report):** at the LAN, some senders arrive at the receiver visibly stuttering
  while the game runs smoothly on the sender; most senders are fine. All are wired at 1 Gbit/s.
  Refresh rates differ widely between the PCs. Candidates: uneven pacing on displays that are not
  a multiple of the cap (D8), frames dropped while the clocked NDI send blocks (`VIDEO_QUEUE` 2), a
  busy GPU delaying the readback, a busy CPU, or a degraded link. The log could not tell them
  apart: the GUI did not log the capture counters at all.
- **Decision:** a "Diagnostics" toggle button (`diagnostics` in `LANcast.toml`, default off; CLI
  `--diagnostics`): at the right of the collapsed settings header, or at the bottom right of the
  open settings. While on and sending, the controller takes a snapshot every second
  (`diagnostics::Probe`), shows it in a separate window "LANcast diagnostics" (an egui
  viewport; closing it turns the diagnostics off), laid out for screenshots, and logs one
  `diagnostics` line every 5 s. A panel under the preview was tried first: with the settings or
  banners open, the main window had only ~130 pt left for preview and panel. The snapshot holds:
  - Display: refresh rate of the monitor showing the game (`MonitorFromWindow` →
    `EnumDisplaySettingsW`, integer Hz, so 59.94 Hz shows as 59), the cap, and refreshes per frame.
  - Frames/s: captured (every WGC frame, before the cap) → picked (handed to NDI) → sent by NDI.
  - Gaps between frames, min / avg / max ± standard deviation, for the frames handed to NDI and
    for all captured frames, over the last 2 s (panel) or 5 s (log). Taken from the frame's
    `SystemRelativeTime` (when the compositor made it), not the callback time, so a busy thread
    does not distort them; the callback time is the fallback. "Hitches" are sent gaps over 1.5
    periods of the cap: there a receiver at that rate shows a frame twice.
  - A bar graph of the sent gaps of the last 2 s with the cap's period as a line; hitches amber.
  - Skipped frames: over the cap (pacer) and dropped because the NDI queue was full.
  - GPU readback (incl. scaling) avg and max, and the longest blocked `send_video_async`.
  - CPU: LANcast's share of all logical processors (like Task Manager) and the system load.
  - Network: the connected physical adapter (`GetIfTable2`, hardware and not a filter
    interface, `IfOperStatusUp`) with the most outgoing bytes since the last sample, its link
    speed, Wi-Fi flag, outgoing Mbit/s and send errors + discards.
    Without traffic, the routed adapter instead (D58).
  - Amber marks values that point at a problem: hitches, dropped frames, a readback longer than
    the period, system CPU ≥ 90 %, Wi-Fi, a link under 1 Gbit/s, send errors.
- All measurements are read-only OS queries and counters in LANcast's own threads; nothing
  touches the game (CLAUDE.md). The per-frame cost is two counter updates and a short mutex hold.
- **Reference measurement (2026-11-14), a PC whose stream looks flawless at the consumer**
  (Rocket League in the menu, 2560×1440 on 144 Hz, cap 60): captured 78 fps (gaps 6.9 / 12.9 /
  13.9 ms), sent 59.3 fps with gaps 6.9 / 16.7 / 27.8 ms ±6.8 and 28 "hitches" in 2 s; nothing
  dropped, readback 3.8 ms avg, CPU 68 %. So uneven gaps of this size, and the hitch count as
  defined here, do not by themselves make a stream look bad; a first reading that blamed them was
  wrong. Next: the same panel from a PC whose stream does stutter, to compare.

### D58. A slow network link lowers the resolution; size and frame rate change while live (2026-11-14)
Sources: https://learn.microsoft.com/windows/win32/api/iphlpapi/nf-iphlpapi-getbestinterface,
https://learn.microsoft.com/windows/win32/api/netioapi/nf-netioapi-getifentry2,
https://learn.microsoft.com/windows/win32/api/netioapi/ns-netioapi-mib_if_row2 (`TransmitLinkSpeed`,
`InterfaceAndOperStatusFlags`); NDI bandwidth: D6.

- **Problem:** at the LAN one sender's diagnostics (D57) showed its adapter at 100 Mbit/s. Full NDI
  at 1080p60 needs up to 132 Mbit/s (D6), so such a link cannot carry the stream; the game itself
  needs well under 1 Mbit/s and runs fine, so nobody notices the link. LANcast is meant to just
  work: no warning, but a stream that fits. Separately, during a live show the resolution could
  not be lowered without Stop, because all video settings were locked while sending.
- **Lower the resolution, keep the frame rate (decided with the user):** on a big screen in front
  of a crowd, choppy motion at 30 fps is more visible than a softer 720p picture; 720p60 is the
  usual broadcast choice for fast games. 1080p30 and 720p60 need about the same bandwidth.
- **Estimate:** 132.14 Mbit/s × pixel rate / (1920 × 1080 × 60), on the max. size (the bounding
  box, so wide windows are estimated high). The stream may take 70 % of the link (NDI peaks in
  busy scenes; audio, game and other traffic). If the max. size does not fit, the largest smaller
  16:9 step that fits is sent (1440p, 1080p, 900p, 720p, 540p, 360p), at least 360p. 100 Mbit/s at
  60 fps → 1280×720 (~59 Mbit/s); at 30 fps 1080p fits (~66 Mbit/s); 1 Gbit/s keeps 1440p60.
- **Which link:** `GetBestInterface` towards the discovery server(s) (host names resolved; loopback
  skipped), else towards the mDNS group 224.0.0.251 (routed on a LAN without a default gateway too),
  else the fastest connected physical adapter. The adapter counts only if it is physical
  (`HardwareInterface`, not a filter interface) and up; a VPN or virtual switch gives "unknown",
  and unknown never lowers anything. Checked at start, when the discovery setting changes and every
  15 s, in the background; logged when it changes.
- **Settings:** behind "Max. resolution" an amber note "(network 100 Mbit/s: sends 1280×720)" with
  the adapter and the estimate on hover; below it "Keep it on a slow network link"
  (`keep_resolution`, CLI `--keep-resolution`) sends the chosen size anyway (note: "kept"). The
  cut applies after any event limit (D51).
- **While live:** max. resolution, frame rate and the override stay editable while sending. The
  controller hands the new values (event limit and link cut applied) to the session; the capture
  thread reads them per frame (`LiveOptions`), restarts the pacer for a new frame rate and builds
  new NDI frames, since NDI clocks by the frame's rate. The source stays up; receivers see the
  size change. Border and cursor still need a new session. `MinUpdateInterval` keeps the value of
  the start (half the period of the frame rate then), so raising the frame rate above twice the
  start value is capped by WGC until the next send. (Obsolete since D59: 1 ms for every rate.)
- **Diagnostics (D57):** the network row showed the busiest adapter; without traffic (no receiver)
  that was simply the first one, possibly an unused adapter. It now shows the busiest adapter only
  with real traffic (≥ 1 Mbit/s), else the routed one from above.
- **Checked (2026-11-14):** unit tests for the estimate and the steps, and for size and rate
  changing on the next frame; on the developer machine the routed link is "Ethernet Mainboard
  Main", 1 Gbit/s (no cut); with a faked 100 Mbit/s link the settings show the note and the
  checkbox (screenshot).

### D59. Pacing on the refresh grid: nearest frame per tick, every refresh delivered (2026-11-18)
Sources: https://learn.microsoft.com/uwp/api/windows.graphics.capture.graphicscapturesession.minupdateinterval,
https://learn.microsoft.com/uwp/api/windows.graphics.capture.direct3d11captureframe.systemrelativetime; D8, D57.

- **Why the sender's display matters:** WGC captures what the desktop compositor composes, once
  per display refresh, not the game's own frames. A game rendering 300 fps is still sampled at the
  refresh rate; all gaps measured in D57 screenshots and here were whole multiples of the refresh
  period (4.17 ms at 240 Hz, 6.94 ms at 144 Hz). 60 fps can only be even when the refresh rate is a
  multiple of 60; on 144 Hz the gaps must mix 2 and 3 refreshes.
- **Measured before (2026-11-15, 144 Hz, browser page drawing on every refresh = even 144 fps
  source, D57 diagnostics):**
  - cap 40: WGC delivered 72 fps (`MinUpdateInterval` 12.5 ms rounds up to every 2nd refresh); sent
    gaps 13.9–34.7 ms, ±5.6 ms.
  - cap 60: WGC delivered only 72 fps (8.3 ms rounds up to 13.9 ms), so the pacer had to skip whole
    slots: sent gaps 6.9/13.9/27.8 ms, ±5.6 ms, about 12 hitches per second. LANcast itself made an
    even source uneven.
- **Decision (with the user):** no per-display rate (e.g. 72 fps on 144 Hz): the show output runs
  at 60 Hz and would have to drop the surplus itself, which judders the same. The cap stays the
  target, best the show output's rate (usually 60); LANcast gets as close to even as the sender's
  display allows:
  - `MinUpdateInterval` = 1 ms (where supported): every refresh up to 1000 Hz is delivered.
    Surplus frames cost no readback (dropped before `frame.buffer()`), only a callback. Replaces the
    half-period prefilter of D8 and removes the D58 caveat about raising the rate while live.
  - The pacer works on the compositor timestamps (`SystemRelativeTime`), not on the callback time.
    It keeps an ideal schedule (one tick per period, restarted after a stall of more than one
    period) and takes the frame nearest to each tick: a frame is skipped when the next one, expected
    after the same gap as the last, will be nearer. Each frame is at most half a refresh off its tick
    (±3.5 ms at 144 Hz instead of up to a whole refresh); with a multiple (60/120/240 Hz) every gap is
    exactly one period. Sources slower than the cap pass through.
  - Diagnostics: the display row turns amber with "(uneven)" when refreshes per frame are not a
    whole number. The frame rate setting's tooltip and the event example recommend the show
    output's rate.
- **Measured after (same setup, 2026-11-18):** WGC delivers 143–144 fps; cap 60: sent gaps
  13.9/16.7/20.8 ms ±3.4 ms, 0 hitches; cap 40: 20.8/25.0/27.8 ms ±3.4 ms; cap 72: 13.9 ms ±0.8 ms
  (every 2nd refresh); cap 90: 6.9–13.9 ms ±3.4 ms. Remaining outliers matched gaps of the source
  itself. Unit tests: exact gaps for 60 fps on 60/120/240 Hz and 40 fps on 240 Hz, only 2- or
  3-refresh gaps for 60 fps on 144/165 Hz, at most half a refresh off each tick, pass-through of
  slower sources, restart after a stall.
- **Not addressed:** a 144/165 Hz sender still mixes 2 and 3 refreshes at 60 fps. Blending the
  two nearest frames by time would make it even at the cost of a slight double image in fast
  motion; only worth trying if it is visible on the projector. Sources that themselves deliver
  unevenly (the 240 Hz PC in D57 captured only ~30 fps with 25–67 ms gaps) are passed on as they are.

### D60. Sharing a browser tab: a Chromium extension (idea, deferred, 2026-11-29)
Sources: https://developer.chrome.com/docs/extensions/reference/api/tabCapture,
https://bugzilla.mozilla.org/show_bug.cgi?id=1391223,
https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/tabs/captureTab,
https://fxdx.dev/cdp-retirement-in-firefox/,
https://chromium.googlesource.com/openscreen/+/HEAD/cast/docs/USING.md.

- **Goal (user request):** show HTML/CSS/JS animations, or any browser tab, on the projector. The
  sharer keeps working on the same PC: the tab runs in the background, ideally even with the
  browser minimized, and without browser UI.
- **Today:** WGC captures the whole browser window (UI included, only the visible tab, not while
  minimized). Audio already works through the process tree (D13).
  - Workaround 1: a Browser Source in OBS on the central machine (no LANcast needed).
  - Workaround 2: `msedge --app=URL --user-data-dir=...` gives a window without browser UI that can
    be covered, but not minimized.
- **Browser internals:** in `getDisplayMedia`, "window" and "screen" use the same OS capture as
  LANcast. "Tab" takes the frames from the browser's own compositor. An outside process can only
  get those frames if the browser offers them.
  - Chromium extension: `chrome.tabCapture` gives a stream with video and audio.
  - DevTools Protocol `Page.startScreencast`: still images only, no audio, needs a debug port.
  - Firefox: no tabCapture equivalent (`tabs.captureTab` gives still images only). CDP was removed
    in Firefox 141.
- **Rejected:**
  - *CEF / an embedded browser in LANcast:* a separate profile without history, password manager
    or logins. Not convenient enough (user decision).
  - *LANcast as a Cast receiver:* Cast is not WebRTC (CastV2 control on TLS port 8009, encrypted
    RTP). Chrome only accepts receivers with a Google-signed device certificate ("Cast built-in"
    licensing). Open Screen's self-signed certificates need a developer flag on every client.
- **Decision:** if it is picked up, build a Chromium extension (Chrome, Edge, …). The user clicks
  its icon, `chrome.tabCapture` takes the tab in an MV3 offscreen document, and the extension
  streams to LANcast over a localhost WebSocket. LANcast sends it as an NDI source.
  - Native messaging only for control messages: JSON makes it unsuitable for video.
  - Video: raw frames first (720p30 ≈ 110 MB/s, 1080p30 ≈ 250 MB/s). If that's too much, H.264 via
    WebCodecs and a decode with Media Foundation.
  - Audio: PCM over the same socket.
  - The local server accepts only localhost and only the extension, so no web page can feed video
    in.
  - Distribution: store, or loaded unpacked from the ZIP (Chrome warns at every start).
- **First step, a prototype:** does capture keep running when the browser is minimized? (A captured
  tab counts as visible; to be confirmed.) Also measure the frame rate of raw frames over the
  WebSocket, and test audio.
- **Deferred** (user decision 2026-11-29).

### Open items after M0
- Check visually: test pattern and tone in NDI Studio Monitor (pick the source from the ☰ menu).
  Also check the yellow border during `wgc_window`.
- Process loopback on Windows 10: no test machine, so built against the docs (D13).
- Discord isolation and lip sync: M2.
- Resolume as receiver: does it accept NDI audio, and at which level convention (D17)?
