<div align="center">
  <img src="assets/AppIcon.png" width="104" alt="YTDLP Studio icon">
  <h1>YTDLP Studio</h1>
  <p>Videos and music, from a link to your Mac or Windows PC.</p>
  <p><a href="README.md">Português</a> · <strong>English</strong></p>
  <p><a href="https://zainlabs-hub.web.app">ZainLabs Hub</a> · <a href="https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP/releases/latest">Download for macOS</a> · <a href="https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP/releases">Windows beta</a> · <a href="#installation">Installation</a> · <a href="#building-from-source">Build from source</a></p>
</div>

A native desktop app for **macOS** (SwiftUI + AppKit) and **Windows** (WPF / .NET 10, beta). It organizes batch [yt-dlp](https://github.com/yt-dlp/yt-dlp) downloads in a dark, translucent window with native blur and Liquid Glass controls on macOS.

Part of the **[ZainLabs](https://zainlabs-hub.web.app)** ecosystem.

## Installation

### macOS

1. Open the [latest release](https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP/releases/latest).
2. Download `YTDLP-Studio-1.2.0-macOS-arm64.pkg` and follow the installer. It places the app in **Applications**.
3. Alternatively, download the `.dmg`, open it, and drag **YTDLP Studio** to **Applications**.
4. Launch **YTDLP Studio** from Applications or Spotlight.

The installer includes **yt-dlp, FFmpeg, FFprobe and Deno**. The distributed app does not require Python, Homebrew, or a terminal to use. The `.zip` contains the same app for manual installation.

**Signing status:** the app is locally ad-hoc signed; the installer has no Developer ID certificate, and this release is not Apple notarized. macOS may block the first launch. After checking the source and checksum, use **System Settings → Privacy & Security → Open Anyway**, if available. Do not disable Gatekeeper. Organizations requiring notarization may prevent this release from running.

### Windows (Beta)

1. Open the [releases page](https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP/releases) and find the **Windows Beta** release (`windows-v1.3.0-beta.*`).
2. Download `YTDLP-Studio-1.3.0-beta.*-win-x64-Setup.exe` for a per-user installation (Inno Setup) or `YTDLP-Studio-1.3.0-beta.*-win-x64-Portable.zip` to run without installing.
3. The package bundles the app, **yt-dlp, FFmpeg, FFprobe, and Deno**—no Python or manual runtime setup required.

**Signing status:** Windows beta binaries are unsigned; Windows SmartScreen may show a warning on first launch. Verify `SHA256SUMS` and see [windows/packaging/WINDOWS_BETA.md](windows/packaging/WINDOWS_BETA.md) for details and limitations.

### Requirements

| Platform | Requirement |
| --- | --- |
| **macOS** | Apple Silicon (M1 or later), macOS 14+ (Liquid Glass on macOS 26+; validated on macOS 27.2). `arm64` binary. |
| **Windows (Beta)** | Windows 10 version 22H2 (build 19045) or Windows 11, `x64`. |
| **General** | Internet access to source media and free disk space for the app, bundled tools, and downloads. |

## Features

- Add multiple links at once, one per line.
- Run up to **two simultaneous downloads**, with a queue for the rest.
- Navigate between native **Baixar** (Download), **Atividade** (Activity), and **Concluídos** (Completed) tabs.
- View titles, progress, speed, estimated time remaining, cancellation, and errors.
- Choose a destination folder and reveal completed files in Finder / Explorer.
- Inspect the first link's actual source formats through **Formatos do link…** (Link formats).
- Filter resolution, frame rate, source codecs, audio quality, and exact format IDs.
- Dark translucency and blur (respecting **Reduce Transparency** / **Reduce Motion** on macOS, and native backdrop on Windows).

### Formats and quality

| Category | Options |
| --- | --- |
| Video | Original, MP4, MKV, WebM, MOV, AVI, FLV, GIF |
| Audio | Original, MP3, M4A, AAC, Opus, OGG/Vorbis, FLAC, ALAC, WAV, AIFF, MKA |
| Maximum resolution | Best available, 8K, 4K, 1440p, 1080p, 720p, 480p, 360p, 240p, 144p |
| Maximum frame rate | Automatic, 120, 60, 50, 30, 25, 24 fps |
| Audio quality | VBR 0–10 and bitrates from 64 to 320 kbps |
| Source video codecs | Automatic, H.264/AVC, H.265/HEVC, AV1, VP9, VP8, MPEG-4, MPEG-2, Theora, ProRes |
| Source audio codecs | Automatic, AAC, Opus, Vorbis, MP3, FLAC, ALAC, PCM, AC3, EAC3, DTS |

Availability depends on the source website. A codec filter **selects an existing source stream**; it does not re-encode video. Changing a video container uses remuxing and may fail if that container cannot carry the selected codecs. Audio may be converted by FFmpeg; selecting FLAC or WAV cannot restore quality missing from the source. Bitrate settings do not apply to lossless formats in the same way as lossy formats.

For full control, use **Formatos do link…** or the advanced **yt-dlp selector**. Examples: `137+140`, `bv+ba/b`. A manual selector overrides the automatic resolution and codec filters. Storyboards without audio or video are excluded from the format table.

## Usage

1. In **Baixar**, paste one or more HTTP/HTTPS links, one per line.
2. Select **Vídeo** or **Áudio**, output format, quality, and destination.
3. Expand **Codecs e opções avançadas** to filter source streams when needed.
4. Click **Iniciar download** (Start download) or press **⌘ Return** (macOS).
5. Track progress in **Atividade**. Finished files appear in **Concluídos**.

| Shortcut (macOS) | Action |
| --- | --- |
| ⌘ N | Go to a new download |
| ⌘ 1 / ⌘ 2 / ⌘ 3 | Download / Activity / Completed |
| ⌘ Return | Start the batch of links |

## Data and current limitations

- There is no hosted backend or app account. The bundled tools contact the source websites directly.
- The queue and history are **session-only**. Quitting the app resets the list; downloaded files remain on disk.
- Each link is handled as one item; automatic playlist expansion is disabled.
- The UI is in Portuguese; documentation is available in [Portuguese](README.md) and English.
- DRM-protected media, required logins, regional restrictions, and changes to source websites may prevent downloads. The UI does not include login/cookie integration.
- Download only content you own or are authorized to save.

## Building from source

### macOS

Requires Apple Silicon, Xcode 26 or later, and its command-line tools.

```bash
git clone https://github.com/ZainLet/YT-DLP-DOWNLOAD-APP.git
cd YT-DLP-DOWNLOAD-APP
bash build_mac_app.sh
open "YTDLP Studio.app"
```

Development builds use tools available on `PATH`. For that mode, install `yt-dlp`, `ffmpeg`, and `deno`, for example with `brew install yt-dlp ffmpeg deno`.

#### Building the standalone installer (macOS)

Also requires `make`, `clang`, `pkg-config`, `curl`, `tar`, and the macOS packaging tools. Install `pkg-config` with `brew install pkgconf` if necessary.

```bash
bash scripts/prepare_runtime.sh
STUDIO_BUNDLE_TOOLS=1 bash build_mac_app.sh
bash scripts/package_release.sh
bash scripts/check_release.sh
```

Runtime versions are pinned, and downloads are checked against `packaging/runtime-downloads.sha256`. FFmpeg and its libraries are built from the supplied sources with static linking and without GPL/nonfree components. Artifacts appear in `dist/`: `.pkg`, `.dmg`, `.zip`, corresponding third-party sources, and `SHA256SUMS.txt`.

#### Checks (macOS)

```bash
mkdir -p .build/ModuleCache
xcrun swiftc macOS/Sources/DownloadCore.swift macOS/Tests/DownloadCoreChecks.swift \
  -parse-as-library -o .build/download-checks -module-cache-path .build/ModuleCache
.build/download-checks
```

### Windows

Requires **.NET 10 SDK** (with WPF support) on Windows 10/11 x64. See [windows/packaging/SOURCE_BUILD.md](windows/packaging/SOURCE_BUILD.md) for full details.

```powershell
dotnet build windows/YTDLPStudio/YTDLPStudio.csproj -c Release
dotnet run --project windows/YTDLPStudio.Tests/YTDLPStudio.Tests.csproj -c Release
```

To prepare the runtime and package the installer (`Setup.exe` via Inno Setup and `Portable.zip`):

```powershell
powershell -ExecutionPolicy Bypass -File scripts/windows/prepare-runtime.ps1
powershell -ExecutionPolicy Bypass -File scripts/windows/package.ps1
powershell -ExecutionPolicy Bypass -File scripts/windows/test-distribution.ps1
```

## Structure

```text
macOS/Sources/             macOS app (SwiftUI/AppKit) and download core
macOS/Tests/               Command and queue checks (macOS)
windows/YTDLPStudio/       Native Windows WPF app (.NET 10)
windows/YTDLPStudio.Tests/ Windows core tests
windows/packaging/         Inno Setup (.iss), lockfile, and Windows docs
assets/                    Application icon
packaging/                 macOS installer configuration and resources
scripts/                   Portable runtime, packaging, and checks (macOS & Windows)
build_mac_app.sh           macOS .app bundle build script
```

## License

Original YTDLP Studio source code is licensed under the MIT License; see [LICENSE](LICENSE). Third-party components bundled in distributed releases remain subject to their own licenses as described in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [windows/packaging/THIRD_PARTY_NOTICES.md](windows/packaging/THIRD_PARTY_NOTICES.md).

## Third-party credits

Uses [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org), [Deno](https://deno.com), LAME, and Xiph libraries. Design informed by Apple Human Interface Guidelines. This project is independent and not affiliated with Apple, Microsoft, or yt-dlp.
