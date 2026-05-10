# JARVIS — Acoustic Topology

A voice-reactive AI assistant with generative particle art.
Built with pure Canvas2D + Claude AI + Web Speech API.

## Live Demo
Deploy to Vercel for instant live URL.

## Setup
1. Open `index.html` in Chrome / Edge
2. Enter your Anthropic API key in the yellow panel
3. Say **"Hey JARVIS"** or press **Space** to activate
4. Talk or type — JARVIS responds with voice + particle art

## Deploy to Vercel (2 ways)

### Option A — Drag & Drop
1. Go to vercel.com/new
2. Drag this entire folder into the upload area
3. Click Deploy

### Option B — CLI
```bash
npm i -g vercel
cd jarvis-acoustic-topology
vercel
```

## Get API Key
1. console.anthropic.com → Sign up
2. Settings → API Keys → Create Key
3. Copy key (starts with sk-ant-…)
4. Paste into the yellow panel in the app

## Features
- 🎙 Voice activation — say "Hey JARVIS"
- 🔊 Text-to-speech AI replies
- 🌌 1400 particle orbital art reacts to voice state
- ⌨️ Text input fallback
- 🌱 Seeded generative art (explore seeds)
- 💾 Save canvas as PNG
- 🔑 API key saved in localStorage

## Tech Stack
- Pure HTML5 Canvas2D (no dependencies)
- Claude Sonnet 4 via Anthropic API
- Web Speech Recognition API
- SpeechSynthesis API
- Vanilla JavaScript

## License
MIT
