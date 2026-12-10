<div align="center">

# Subtitler

**Generate, edit and burn subtitles into your videos with AI that runs entirely in your browser. No uploads, no servers, no sign-up.**

[![Build and Type Check](https://github.com/singhuday09/subtitler/actions/workflows/main.yml/badge.svg)](https://github.com/singhuday09/subtitler/actions/workflows/main.yml)
[![ReScript](https://img.shields.io/badge/ReScript-11-E6484F?logo=rescript&logoColor=white)](https://rescript-lang.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev)
[![Whisper](https://img.shields.io/badge/AI-Whisper-ffcc00)](https://huggingface.co/docs/transformers.js)

[Features](#features) •
[How It Works](#how-it-works) •
[Getting Started](#getting-started) •
[Usage](#usage) •
[Project Structure](#project-structure) •

</div>

---

## About

Subtitler is a web app that automatically transcribes a video with OpenAI's **Whisper** speech-recognition model and lets you style the subtitles, then export them as an `.srt` / `.vtt` file or **burn them directly into the video**.

Everything runs **locally on your device**. The AI model runs in the browser with [Transformers.js](https://huggingface.co/docs/transformers.js) (on WebGPU when available, otherwise WebAssembly), and video decoding and encoding use the browser's native **WebCodecs** API. Your video never leaves your computer.


## Features

- 🎙️ **Automatic transcription** with Whisper, word-level timestamps included
- 🔒 **100% private and on-device:** no uploads, no backend, works offline after the model is downloaded
- ⚡ **GPU-accelerated** with WebGPU, falling back to WebAssembly on unsupported browsers
- 🧠 **Choose your model:** trade speed for accuracy

  | Model | Download size |
  | --- | --- |
  | Tiny | ~152 MB |
  | Base | ~291 MB |
  | Small | ~586 MB |
  | Medium | ~769 MB |
  | **Turbo** (large-v3-turbo, default) | ~561 MB |

- 🌍 **~100 languages** supported for transcription
- ✏️ **Subtitle editor:** edit text, split and add cues, and fine-tune timings on a visual timeline
- 🎨 **Styling:** font family and weight, size, color, outline (stroke), alignment, background box, position on screen, and an option to hide punctuation
- ✨ **Word-by-word animation:** highlight the active word with a background, font color or "pop" scale effect (great for Reels/Shorts-style captions)
- 🎬 **Burn-in video export** with a choice of container and codecs (depending on browser support):
  - **Formats:** MP4, WebM, MOV
  - **Video codecs:** H.264 (AVC), H.265 (HEVC), VP9, VP8, AV1
  - **Audio codecs:** AAC, Opus, MP3, Vorbis, FLAC
- 📄 **Subtitle file export:** SRT and WebVTT
- ⌨️ **Keyboard shortcuts** (including Vim-style `h` / `j` / `k` / `l`)
- 💾 **Remembers your style preferences** between sessions
- 📱 **Installable as a PWA**

## How It Works

```
 ┌──────────────┐   audio (16 kHz)   ┌──────────────────────────┐
 │  Your video  │ ─────────────────▶ │  Whisper (Web Worker)    │
 │  (dropped in)│                    │  Transformers.js         │
 └──────┬───────┘                    │  WebGPU / WASM           │
        │                            └────────────┬─────────────┘
        │                                         │ text + word timestamps
        ▼                                         ▼
 ┌──────────────┐                    ┌──────────────────────────┐
 │  WebCodecs   │ ◀───────────────── │  Editor (ReScript/React) │
 │  decode +    │   styled frames    │  timeline, styles,       │
 │  encode      │                    │  Konva canvas preview    │
 └──────┬───────┘                    └────────────┬─────────────┘
        ▼                                         ▼
  video with burned-in subtitles            .srt / .vtt file
```

1. **Decode:** the video's audio track is extracted and resampled to 16 kHz with the Web Audio API.
2. **Transcribe:** a Web Worker loads the selected Whisper model from the Hugging Face Hub (cached by the browser afterwards) and streams back text with word-level timestamps.
3. **Edit:** the transcript is split into subtitle cues you can edit, retime and style, with a live canvas preview.
4. **Render:** a render worker draws subtitles onto every frame and re-encodes the video with [Mediabunny](https://mediabunny.dev) and WebCodecs.

## Tech Stack

| Area | Tools |
| --- | --- |
| Language | [ReScript](https://rescript-lang.org) 11 + TypeScript (interop via genType) |
| UI | [React 19](https://react.dev), [Tailwind CSS](https://tailwindcss.com), [Headless UI](https://headlessui.com), [Radix UI](https://www.radix-ui.com) |
| Canvas | [Konva](https://konvajs.org) / react-konva |
| AI | [@huggingface/transformers](https://huggingface.co/docs/transformers.js) (Whisper, ONNX) |
| Video | WebCodecs, [Mediabunny](https://mediabunny.dev), Web Audio API |
| Build | [Vite](https://vitejs.dev), vite-plugin-pwa, React Compiler |
| Testing | rescript-test, [Vitest](https://vitest.dev) (browser mode with Playwright) |
| CI / Hosting | GitHub Actions, [Vercel](https://vercel.com) |

## Browser Support

Subtitler relies on modern web APIs, so a recent **Chromium-based browser** (Chrome, Edge, Brave, Arc) works best.

| API | Required? | Used for |
| --- | :---: | --- |
| `VideoDecoder` (WebCodecs) | ✅ Required | Decoding and rendering video |
| `AudioContext` | ✅ Required | Extracting audio for transcription |
| WebGPU | Recommended | Fast transcription (falls back to WASM, which is slower) |
| `showSaveFilePicker` | Optional | Choosing where to save exported files |

If your browser is missing a required API, the app shows a "browser not supported" screen. Available export codecs also depend on what your browser can encode.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org) **22.x**
- [Yarn](https://classic.yarnpkg.com) (the project uses `yarn.lock`)

### 1. Clone the repo

```bash
git clone https://github.com/singhuday09/subtitler.git
cd subtitler
```

### 2. Install dependencies

```bash
yarn install
```

This also runs `patch-package` to apply the patch in `patches/`.

### 3. Start the dev server

```bash
yarn dev
```

This runs the ReScript compiler in watch mode and the Vite dev server together. Open the URL Vite prints (usually <http://localhost:5173>).

### 4. Build for production

```bash
yarn build     # compile ReScript + build with Vite
yarn preview   # preview the production build locally
```

The output in `dist/` is a static site, so it can be hosted on any static host. `vercel.json` is included for one-click deploys on Vercel.

## Usage

1. **Drop a video** onto the landing page (or click to pick a file).
2. **Pick a language and model**, then start transcription. The first run downloads the model, and later runs use the cached copy.
3. **Edit the subtitles** in the list on the side: fix typos, split long cues or add new ones.
4. **Style them** in the style editor: font, colors, outline, background, position and word animation.
5. **Export:**
   - **Render video** to burn the subtitles in (choose format and codecs), or
   - **Download SRT / VTT** to use the subtitles in another editor or player.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Space` | Play / pause |
| `→` or `l` | Seek forward |
| `←` or `h` | Seek back |
| `↑` or `k` | Jump to previous subtitle |
| `↓` or `j` | Jump to next subtitle |
| `i` or `Enter` | Edit current subtitle |
| `Home` or `⌘ ←` | Jump to start |
| `End` or `⌘ →` | Jump to end |
| `⌘ ↑` / `⌘ ↓` | Volume up / down |
| `m` | Mute |
| `f` | Toggle fullscreen |
| `r` | Start rendering |

## Project Structure

```
subtitler/
├── public/                      # Icons, fonts, PWA manifest
├── patches/                     # patch-package fixes for dependencies
├── src/
│   ├── Main.tsx                 # App entry point
│   ├── BrowserNotSupported.tsx  # Feature detection screen
│   ├── bindings/                # ReScript bindings for Web APIs and libraries
│   ├── codecs/                  # Decoding, subtitle renderer, render worker
│   ├── hooks/                   # Shared hooks (sticky state, dimensions, codecs…)
│   ├── screens/
│   │   ├── LandingDropzone.tsx  # Video upload screen
│   │   └── editor/              # Main editor: timeline, cue list, style editor, dock
│   ├── transcriber/             # Whisper Web Worker + model constants
│   ├── ui/                      # Reusable UI components
│   └── utils/subtitleExport.ts  # SRT / VTT export
├── tests/                       # ReScript unit tests
├── rescript.json                # ReScript compiler config
├── vite.config.ts
└── vitest.config.ts
```


## Testing

```bash
yarn test          # ReScript unit tests (subtitles, text, timestamps, utils)
npx vitest         # browser tests for the render worker (Chromium via Playwright)
```

CI runs on every push and pull request to `main`. It compiles ReScript, type-checks TypeScript, checks formatting and runs the tests.
