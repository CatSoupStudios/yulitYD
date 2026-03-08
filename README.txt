=====================================
  Yullit - YouTube Video Downloader
=====================================

A premium desktop app to download your favorite YouTube videos in the quality you choose.

Built with Electron + Vite + TypeScript.


FEATURES
--------
- Paste any YouTube link and get video info instantly
- Choose from multiple quality options (video or audio-only)
- Real-time download progress with speed and ETA
- Beautiful glassmorphism UI with floating hearts
- Custom frameless window with title bar controls
- Hidden secret puzzle for a special someone 💜


TECH STACK
----------
- Electron 34
- Vite 6
- TypeScript (strict)
- yt-dlp (via ytdlp-nodejs)
- FFmpeg (bundled)


GETTING STARTED
---------------
1. Install dependencies:
   npm install

2. Run in development mode:
   npm run dev

3. Build the installer (.exe):
   npm run build

The installer and unpacked app will be in the /release folder.


PROJECT STRUCTURE
-----------------
electron/          Electron main process (window, IPC, yt-dlp service)
src/               Renderer (UI, styles, logic)
  ├── main.ts      App entry point
  ├── styles/      CSS with design tokens and glassmorphism
  ├── services/    API bridge (Electron ↔ Renderer)
  └── utils/       Formatters and helpers
index.html         Main HTML shell


LICENSE
-------
MIT

Made with 💜 by CatSoup Studios
