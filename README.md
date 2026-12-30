# scenecast
Web-based 3D motion graphics editor with video export, built on Three.js.
# SceneCast

A web-based editor for 3D motion graphics that exports to video.

## Features
- Build 3D scenes in the browser with Three.js
- Keyframe animation for objects, cameras, and lighting
- Server-side rendering and export to MP4 or GIF

## Stack
- Frontend: React, Vite, Three.js
- Backend: Node.js, Express, Playwright (headless rendering), FFmpeg (encoding)

## Getting started
1. Clone the repo
2. `npm install` in both `/client` and `/server`
3. Install FFmpeg on your system
4. Run `npm run dev` in each folder
5. Open http://localhost:5173

## Roadmap
- [ ] Timeline editor
- [ ] Preset scene library
- [ ] Batch export queue
- [ ] Shareable project links

## License
MIT