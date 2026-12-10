# PulseFlow — Bio-Adaptive Focus & Burnout Guard

> **Built for Presage SmartSpectra SDK Challenge: Round 2**  
> **Category:** Productivity

PulseFlow is an Electron desktop productivity companion powered by the **SmartSpectra Node SDK** (`@smartspectra/node-sdk`). It monitors your live pulse rate and breathing rate locally from your webcam to protect deep focus and automatically intervene before stress leads to burnout.

---

## Key Features

- **Privacy & Data Consent Modal**  
  Displayed on startup to clearly explain that all camera frames are processed locally on-device in memory by the SmartSpectra engine—no video or audio is ever recorded, saved, or uploaded. Camera monitoring stays gated until consent is accepted.

- **Bio-Adaptive Focus Dashboard**  
  Displays live **Pulse (BPM)**, **Breathing Rate (BR/min)**, real-time physiological waveforms, and an adaptive **Focus Status**:
  - **Deep Focus** when pulse `< 85 BPM`
  - **High Stress Detected** when pulse `>= 85 BPM`

- **Bio-Adaptive 25-Minute Pomodoro Timer**  
  A built-in `25:00` Pomodoro focus timer with progress tracking that **automatically pauses** when high stress (`>= 85 BPM`) is detected and resumes once your pulse settles back below the threshold.

- **Automatic Box-Breathing Stress Intervention**  
  When high stress is detected, the interface smoothly transitions into a **calming blue theme** and launches an animated **4-4-4-4 Box-Breathing** overlay (**Inhale 4s → Hold 4s → Exhale 4s → Hold 4s**) to guide recovery.

- **Demo Stress Simulator**  
  Includes a subtle **Demo: Simulate Stress Spike** toggle in the header so evaluators can test the `96 BPM` high-stress response, Pomodoro auto-pause, calming blue theme, and Box-Breathing overlay even with a static camera feed.

---

## Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- A webcam connected to your machine
- A **Presage SmartSpectra API key** from [physiology.presagetech.com](https://physiology.presagetech.com/)

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Your API Key

Open `renderer.js` and replace the placeholder `'YOUR_PRESAGE_API_KEY'` with your Presage API key:

```js
const API_KEY = 'YOUR_PRESAGE_API_KEY';
```

### 3. Build & Run

```bash
npm start
```

`npm start` bundles `renderer.js` into `dist/renderer.bundle.js` via `esbuild` and launches the Electron app.
