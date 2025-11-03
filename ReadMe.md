# 🎬 YouTube Playlist Downloader (C++ + yt-dlp)

A fast, concurrent YouTube playlist downloader built in modern **C++17**, powered by **yt-dlp**.  
This project automatically fetches playlist metadata and downloads all videos in parallel.

---

## 🚀 Features

- 🔗 Download entire YouTube playlists or single videos
- ⚡ Parallel downloads (configurable concurrency)
- 💾 Smart filename formatting (`<index> - <title>.ext`)
- 🧱 Cross-platform support (Windows, Linux, macOS)
- 🐍 Integrates with `yt-dlp` Python backend

---

## 🛠️ Requirements

### Windows
- [Python 3.11+](https://www.python.org/downloads/)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)  
  Install via pip:
  ```bash
  python -m pip install -U yt-dlp

## ⚙️ Build Instructions

### 1. Clone the repository
```
git clone https://github.com/<your-username>/youtube_playlist_downloader.git  
cd youtube_playlist_downloader

### 2. Configure the project
```
cmake -S . -B build -G "Visual Studio 17 2022"
```
### 3. Build
```bash
cmake --build build --config Release
```
The executable will appear under:
```bash
build/Release/yt_playlist_downloader.exe
```
### 4. Usage
```bash
yt_playlist_downloader.exe "<playlist_url>" "<output_directory>" [concurrency]
```
### 5. Example
```bash
yt_playlist_downloader.exe "https://www.youtube.com/playlist?list=PL0AYtrUw-NRQVyeXD5_hpb4I0ZWokMFF-" "downloads" 4
```
### 6. Arguments:
- <playlist_url> — YouTube playlist link

- <output_directory> — Folder to save videos

- [concurrency] (optional) — Number of simultaneous downloads (default = 4)