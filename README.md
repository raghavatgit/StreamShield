<p align="center">
  <img src="./docs/header.svg" width="100%" alt="StreamShield. A bright desk with two screens: the chat on yours, and not on the shared one" />
</p>

<p align="center">
  <a href="https://github.com/raghavatgit/StreamShield/releases/latest"><strong>Download for Windows</strong></a> &nbsp; · &nbsp;
  <a href="#test-a-recording"><strong>Test a recording</strong></a> &nbsp; · &nbsp;
  <a href="#build-from-source"><strong>Build</strong></a>
</p>

**StreamShield** keeps selected apps visible on your monitor while asking Windows to leave them out of supported screen shares and recordings. You can keep your notes open beside a presentation and check exactly what your audience will see.

<p align="center"><sub>In the picture, your monitor keeps the chat. The shared screen beside it doesn’t show it.</sub></p>

> [!IMPORTANT]
> Capture methods vary. Use a test window with harmless content first. Keep sensitive information off the shared display if you cannot verify the result.

## Choose a download

Use x64 Windows 11 or Windows 10 version 2004 (build 19041) or later, with WebView2. The [v0.2.6 release](https://github.com/raghavatgit/StreamShield/releases/tag/v0.2.6) includes a portable `streamshield.exe`, a setup wizard ending in `x64-setup.exe` and an MSI package.

StreamShield requests administrator access and loads a helper DLL into the selected app to set [Windows display affinity](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-setwindowdisplayaffinity). Use it only with apps you control and have permission to modify. Some apps may block the helper. Leave their protections in place.

## Test a recording

1. Open a sample document and start StreamShield. Find the app by name or window title and turn on its shield.
2. In **Settings → Capture Mask Mode**, choose **Transparent** to show the desktop behind the window, or **Black Mask** to cover its contents with a blank rectangle. Check what sits behind a transparent window.
3. Make a short recording with the same capture source you plan to share. Move the window, open a second one and play the recording back. For a call, check the view from another device.
4. Listen to the recording too. The shield controls video. Use the speaker button for per-app mute. **Private headphone routing** uses a separate virtual stream device and headphone output.

The tray menu and desktop widgets give quick access to the controls. The background watcher looks for reopened apps. Repeat the test after changing capture software, switching sources or restarting an app.

**Still visible?** Stop sharing and switch to sharing just the intended window. For a compatibility report, include the Windows build, capture app, source type and mask mode. Send security concerns through the [private reporting instructions](./SECURITY.md).

## Build from source

Install the [Tauri Windows prerequisites](https://v2.tauri.app/start/prerequisites/) including Rust with MSVC, C++ Build Tools, the Windows SDK and WebView2. With Node.js LTS and npm, start at the repository root.

```powershell
cd tauri-app
npm ci
npm run tauri -- build
```

The [React interface](./tauri-app/src) and [Rust backend](./tauri-app/src-tauri/src) build together. The app embeds the checked-in `shield_dll.dll` separately from the [helper source](./shield_dll). The executable goes to `target/release/streamshield.exe` and installers to `target/release/bundle/` at the workspace root.

See the [architecture notes](./ARCHITECTURE.md) for design context. Contributions are welcome, especially reproducible capture compatibility reports.

<p align="center">
  <a href="https://github.com/raghavatgit/Aegis-Raksha"><img src="./docs/next.svg" width="100%" alt="Next stop: Aegis-Raksha" /></a>
</p>

[Raghav Goyal](https://github.com/raghavatgit) · [Issues](https://github.com/raghavatgit/StreamShield/issues) · [MIT license](./LICENSE)
