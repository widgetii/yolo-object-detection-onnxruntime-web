# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Dev Commands

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start Vite dev server with HMR |
| `npm run build` | Production build to `dist/` |
| `npm run lint` | ESLint |
| `npm run preview` | Preview production build locally |
| `npm run deploy` | Deploy to GitHub Pages via gh-pages |

## Architecture

Browser-based YOLO object detection using ONNX Runtime Web. All inference runs client-side via Web Workers.

### Data Flow

```
User Input (image/video/camera)
  → App.jsx (state management, orchestration)
    → useInferenceWorker hook → inference-pipeline-worker.js (Web Worker)
      → model-loader.js (load/cache ONNX model)
      → img-preprocess.js (RGBA→RGB via OpenCV, resize, normalize to [0,1] tensor)
      → inference-pipeline.js (run model, post-process, NMS)
    → render-overlay.js (draw bboxes on canvas)
    → UI components (ResultsTable, ModelStatus)
```

For video files, a separate `video_process_worker.js` handles the full demux→decode→infer→encode→mux pipeline using MP4Box, WebCodecs VideoDecoder/VideoEncoder, and mp4-muxer.

### Key Modules

- **`src/App.jsx`** — Main React component. Holds all state, config object, and orchestrates the three input modes (image, video, camera). Config includes `inputShape`, `iouThreshold` (0.35), `scoreThreshold` (0.45), `backend` (wasm/webgpu), `imgszType` (dynamic/zeroPad).
- **`src/utils/inference-pipeline.js`** — Core inference logic: preprocess → run ONNX session → extract predictions → filter by score → NMS. Coordinate mapping uses ratios to convert from tensor space back to original image resolution.
- **`src/utils/img-preprocess.js`** — Two preprocessing modes: **dynamic** (resize maintaining aspect ratio, dims divisible by 32) and **zeroPad** (resize to 640×640 with padding). Also contains the color palette for rendering.
- **`src/utils/inference-pipeline-worker.js`** — Web Worker that caches InferenceSessions by `"modelName_backend"` key. Handles `LOAD_MODEL` (with warm-up run) and `INFERENCE` messages.
- **`src/utils/video_process_worker.js`** — Web Worker for offline video processing. Queue-based frame processing to prevent decoder backlog.
- **`src/utils/render-overlay.js`** — Draws bounding boxes with semi-transparent fill, border, and adaptive text labels on canvas.

### Hooks

- **`useInferenceWorker`** — Creates/manages the inference Web Worker. Messages: `LOAD_MODEL`, `INFERENCE` → responses: `MODEL_LOADED`, `RESULT`.
- **`useVideoProcessWorker`** — Manages the video processing Web Worker with status/completion callbacks.
- **`useWebcam`** — Enumerates cameras, manages `getUserMedia`, handles errors with fallback.

### Tech Stack

- React 19 with React Compiler (automatic memoization)
- onnxruntime-web (WebGPU or WASM backends)
- OpenCV.js for image preprocessing
- TailwindCSS v4 for styling
- Vite (rolldown-vite) — `onnxruntime-web` excluded from dep optimization
- Models in `public/models/` (YOLO11n/s/m, YOLO12n/s in ONNX format, opset=12 for WebGPU)

### WebGPU Notes

WebGPU requires Chrome with `chrome://flags/#enable-unsafe-webgpu` enabled. WASM backend is the fallback. Models must be exported with `opset=12` for WebGPU compatibility.
