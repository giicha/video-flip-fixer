<div align="center">
   <p>
     <img src="icon/icon.png" alt="logo" width="80">
   </p>
   <h1>Video flip fixer</h1>
    
  <p>
    <img src="https://img.shields.io/github/issues/giicha/video-flip-fixer" />
    <img src="https://img.shields.io/github/license/giicha/video-flip-fixer" />
    <img src="https://img.shields.io/github/downloads/giicha/video-flip-fixer/total?label=github%20downloads" />
  </p>
 
</div>

Application built with Python 3 and PyQt6. This tool performs **lossless (no re-encoding)** resetting of video orientation metadata matrices (such as the Apple iPhone `-display_rotation` flag) in just a fraction of a second.

It uses an advanced **Web Deployment / Bundled Hybrid Architecture** powered by `static-ffmpeg` to achieve complete autonomy and offline capability without requiring any pre-installed global system dependencies.

<div align="center">
   <p>
     <img src="images\video-flip-fixer-screenshot.png" alt="Video flip fixer GUI screenshot" width="450">
   </p>
</div>

## Key Features

- **100% Lossless & Instant:** Resets hidden rotation metadata flags (0°) while perfectly copying original video and audio streams (`-c copy`). Processing a 500MB file takes less than 0.5 seconds.
- **Cross-Platform & Zero-Dependency:** Bundles full-production `ffmpeg` and `ffprobe` binaries internally within standalone builds for **Windows** (`.exe`) and **macOS** (native `.dmg` installers for both Apple Silicon and Intel).
- **Robust Offline Capability:** Once compiled or deployed, the application operates in a completely isolated air-gapped environment. It never makes stealthy update checks or network calls during runtime.
- **Professional Camera Support:** Enhanced block-by-block streaming metadata parser securely resolves complex or non-standard index definitions (`moov` / `tkhd` atoms) found at the very end of heavy cinema files (Sony, RED, ARRI, iPhone 15 Pro+ ProRes).
- **Automated Multi-OS CI/CD Releases:** Fully integrated with GitHub Actions. Pushing a version tag automatically compiles and attaches release assets for Windows and macOS (`arm64` & `x86_64`) to your repository.

## Download & Installation

Pre-built standalone releases are available on the **Releases** page:

- **Windows (x64):** Download `video-flip-fixer-vX.X.X.exe` and run it directly — no installation required.
- **macOS (Apple Silicon — M1/M2/M3/M4):** Download `video-flip-fixer-vX.X.X_macos_arm64.dmg`, open it, and drag the app into **Applications**.
- **macOS (Intel):** Download `video-flip-fixer-vX.X.X_macos_x86_64.dmg`, open it, and drag the app into **Applications**.

> **macOS First Launch Note:** Because the macOS builds are unsigned, Gatekeeper may block the first launch. Right-click (or `Control`-click) `video-flip-fixer.app` in **Applications**, choose **Open**, and confirm, or remove the quarantine attribute via Terminal:
> ```bash
> xattr -cr /Applications/video-flip-fixer.app
> ```

## Core Component Architectures

### 1. Graphical Interface (`main.py`)
Implements an asynchronous PyQt6 thread workflow (`QThread`). Heavy operations (file I/O execution, metadata extraction, structural cloning) are completely decoupled from the main thread, keeping the GUI smoothly responsive and preventing accidental OS freezes during batch operations.

### 2. Cross-Platform Video Processing Engine (`core.py`)
Bypasses restrictive wrapper abstractions by executing clean, low-level `subprocess` operations (applying `CREATE_NO_WINDOW` on Windows to suppress console popups). It dynamically resolves bundled binary paths across platforms using `sys._MEIPASS` and `sys.executable`.

### 3. Cloud Packaging Specifications (`build_release.py` & `packaging/macos.spec`)
Automates the discovery of platform-specific `ffmpeg` and `ffprobe` binaries and embeds them directly into the standalone Windows `.exe` and macOS `.app` bundle inside an internal `bin/` directory.

## Local Development & Setup

To run the project locally from source using Visual Studio Code, follow these environment installation steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com<your-username>/video-flip-fixer.git
   cd video-flip-fixer
   ```

2. **Install Python environment dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Or install manually: `pip install PyQt6 static-ffmpeg pyinstaller` on Windows, or `pip install PyQt6==6.4.2 PyQt6-Qt6==6.4.2 PyQt6-sip static-ffmpeg pyinstaller==6.13.0` on macOS).*

3. **Verify engine integrity:**
   Run the main entry script directly from your terminal:
   ```bash
   python main.py
   ```
   *Note: On your first local launch, `static-ffmpeg` will securely fetch verified, official production binaries for your OS.*

## CI/CD Deployment via GitHub Actions

The compilation process is fully handled in the cloud using GitHub-hosted Windows and macOS runners (`windows-latest`, `macos-latest` for `arm64`, and `macos-15-intel` for `x86_64`).

To release a new version with automated platform builds (`video-flip-fixer-v1.0.0.exe`, `video-flip-fixer-v1.0.0_macos_arm64.dmg`, and `video-flip-fixer-v1.0.0_macos_x86_64.dmg`):

1. **Commit and push your clean workspace changes:**
   ```bash
   git add .
   git commit -m "Release stable cross-platform build"
   git push origin main
   ```

2. **Create and publish a version tag:**
   ```bash
   git tag -a v1.0.0 -m "Version 1.0.0 Release"
   git push origin v1.0.0
   ```

3. **Monitor Cloud Pipelines:**
   Navigate to the **Actions** tab on your GitHub repository page. The automated workflows will spin up Windows and macOS runners in parallel, validate bundle structures, package the installers, and attach all three binaries to a single **GitHub Release** automatically.

## Technical Specifications

- **UI Framework:** PyQt6 (Qt 6.x; pinned to `6.4.2` on macOS for broad Apple Silicon & Intel compatibility)
- **Binary Stream Core:** FFmpeg / FFprobe (Full Essentials Build Layer)
- **Compilation Engine:** PyInstaller 6.x+
- **Target OS Deployment:**
  - Windows 10 / 11 (`x64`)
  - macOS (`arm64` Apple Silicon & `x86_64` Intel)
- **Metadata Target:** `tkhd` atom display transformation matrix coordinates (Resetting translation maps to uniform identity grids)

## FFmpeg Method Explanation

FFmpeg allows resetting or removing the display rotation metadata of a video file without re-encoding the video and audio streams via the command line using the following command:

```bash
ffmpeg -display_rotation 0 -i input.mp4 -c copy output.mp4
```

Here is the breakdown of how each part of the command works:
- **`-display_rotation 0`**: Sets the rotation metadata in the output file to 0 degrees. Placed before the input file to override how the input orientation is interpreted. Commonly used to fix videos that play sideways or upside down due to camera orientation tags.
- **`-i input.mp4`**: Specifies the path to the input video file.
- **`-c copy`**: Chooses the stream copy mode. Instead of decoding and re-encoding the video and audio tracks, FFmpeg copies the data packets directly, ensuring maximum speed and zero quality loss.
- **`output.mp4`**: Specifies the name of the modified output file.

Or for batch processing on Windows:

```bat
@echo on
set in=in
set out=out
for %%i in (%in%\*.*) do (
    echo "%%i"
    echo "%out%\%%~ni.*"
    ffmpeg -display_rotation 0 -i "%%i" -c copy "%out%\%%~ni.mp4"
)
```
## License

This repository is distributed under the terms of the **MIT License**. You are free to copy, modify, distribute, or use this extension setup commercially, provided the original author credits remain intact. See the `LICENSE` file for details.

<div align="center">

## Support the Project

If this plugin saves you time and helps you keep track of your calculations, consider supporting its further development! Any contribution is highly appreciated.

💵 **USDT (TRC-20):** `TS1x5AR87CipqAqF3bb7sqePBKqRLFEc4Q`

🪙 **Bitcoin (BTC):** `bc1qpamcvn5le907jkt5zhhd4c2r783489nts72m8m`

💎 **Ethereum (ETH):** `0x354dc4b9cEC4fC05021Cd26734B8cc839390e5af`

</div>
