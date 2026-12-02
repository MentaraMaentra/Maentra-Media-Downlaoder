# Maentra Media Downloader

A branded Windows 11 desktop downloader built with Python, PySide6 and yt-dlp. Use only for content you own or have permission to download, and follow the source site's terms.

## Install on Windows

Send and run the standalone `MaentraMediaDownloader-Installer.exe` in this project folder. This is the installer, not the app EXE. Its wizard lets you choose the install folder, installs the bundled application, and adds a Start menu shortcut plus an optional desktop shortcut. The default is `%LOCALAPPDATA%\Programs\Maentra Media Downloader`. Python is not required on the target PC. The app can later be uninstalled through Windows Settings → Apps.

## Appearance

The app uses a dark background, orange titles and controls, and white regular text.

## FFmpeg

The installer includes FFmpeg and Node.js, plus yt-dlp's JavaScript challenge scripts. This lets YouTube expose current formats and lets the app merge separate video and audio streams without asking the recipient to install extra tools. FFmpeg is a separate GPL-licensed executable; third-party notices and license files are installed in the app's `third_party` folder.

## Use

Paste a video URL, analyze it, choose a resolution, and add it to the sequential download queue. Downloads are saved into the selected folder; history and preferences persist in the current Windows user profile. Double-click history to open its video. Cancel stops the active job. yt-dlp merges streams without re-encoding where possible.

## Build the Windows installer

On Windows, install Python 3.12 and Inno Setup 6, then run `build_windows.bat`. It builds the app with PyInstaller, creates the installer, and copies it to the project folder. The `tools` folder must contain the bundled FFmpeg and Node.js runtimes. Windows packaging must be built on Windows.

The installer is per-user and does not require administrator rights. It creates a Start menu shortcut and includes an optional desktop shortcut. Settings and download history are stored in the user's app data and are retained after uninstall.

## Troubleshooting

- If video analysis fails, check the URL and update yt-dlp by installing the latest Maentra Media Downloader release.
- If a merge fails, install FFmpeg or add its `bin` folder to PATH.
- Logs and preferences are stored in `%APPDATA%\Maentra Media Downloader`.
