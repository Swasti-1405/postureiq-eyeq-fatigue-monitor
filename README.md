# postureiq-eyeq-fatigue-monitor
Real-time, browser-based computer vision app that monitors posture and fatigue via webcam, with per-session reports and corrective feedback


# PostureIQ / EyeQ: Real-Time Fatigue Monitoring Web App

A browser-based computer vision application that monitors posture and fatigue
in real time through a webcam, and gives per-session reports with corrective
feedback. Everything runs in the browser; no video is uploaded or stored.

**Live demo:** [your Vercel link]

![Demo screenshot](assets/demo.png)

## Features
- Real-time tracking of neck angle, shoulder tilt and forward head posture
- Eye-related fatigue indicators: blink rate and eye level
- Per-session report summarizing posture and fatigue over time
- Corrective feedback prompts when posture degrades
- Runs fully client-side [confirm this is true for your app]

## How it works
[2-4 lines: which library detects landmarks (e.g. MediaPipe / TensorFlow.js),
how you compute each metric, e.g. neck angle from ear-shoulder landmarks,
blink rate from eye aspect ratio, and how thresholds were chosen]

## Tech stack
[Frontend framework, CV library, deployment: Vercel]

## Run locally
```
git clone https://github.com/[username]/postureiq-eyeq-fatigue-monitor.git
cd postureiq-eyeq-fatigue-monitor
npm install
npm run dev
```
Open the local URL and allow webcam access.
[Adjust to your actual setup]

## Validation
Output validation against clinical ground truth is being carried out
in collaboration with a clinical team. [Add results only if you are cleared
to share them.]

## Roadmap
- IMU sensor integration for improved posture measurement
- [Other planned work]

## Limitations
[1-2 honest lines, e.g. sensitivity to lighting and camera angle,
 single-person detection only]

## Author
Swastika S, B.E. Biomedical Engineering, SSN College of Engineering
[LinkedIn link]
