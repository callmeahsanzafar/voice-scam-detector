# Voice Scam Detector — Educational Demo

A single-file, offline web page that explores simple audio features which can
differ between flat synthetic tones and naturally varied speech, paired with a
practical safety checklist in Urdu and English.

> **Demo only — not proof.** This project has no trained model, no labelled
> dataset and no measured accuracy. It cannot prove a voice is real or
> AI-generated and must never be the only reason to trust or reject a caller.
> Modern voice cloning can sound natural; a real voice on a poor phone line
> can look "synthetic" here. Defensive / educational use only.

## Problem

Voice-cloning scams impersonate a family member or official and pressure the
victim to send money urgently. Awareness alone is hard to practise, so this
demo gives students a hands-on way to *see* basic audio features (waveform,
spectrum, pitch movement, pauses) while teaching the verification habits that
actually protect people: call back on a known number, ask a family code word,
and never send money on voice alone.

## Features

- **Record** a few seconds via the microphone (Web Audio API + MediaRecorder),
  with a graceful fallback message if permission is denied or the browser
  blocks microphone access (common on some `file://` setups).
- **Upload** an audio file (WAV/MP3/etc. as supported by the browser).
- **Two generated samples** that need no microphone: a flat "robotic" tone and
  a pitch-varied tone with pauses, both synthesised in the browser. They are
  simple tones — not real speech and not a real cloned voice.
- **Waveform and spectrum** drawn on canvas.
- **Feature extraction** in plain JavaScript:
  - pitch estimate per frame (autocorrelation, 60–400 Hz) and its variation,
  - spectral flatness (geometric ÷ arithmetic mean of spectrum magnitudes),
  - pause pattern (quiet-frame fraction and regularity of quiet runs),
  - zero-crossing rate and its stability.
- **Heuristic score** with per-feature bars, clearly labelled as a demo
  heuristic — not a probability and not an accuracy claim.
- **Urdu (RTL) + English safety checklist**: verify the caller, family code
  word, call back on a known number, never send money on voice alone, confirm
  with another person, keep evidence.
- **Private by design**: audio is processed locally; nothing is uploaded.

## How to run

No build step, no dependencies, no internet needed.

1. Open `index.html` in a modern browser (double-click it — `file://` works).
2. Click **Robotic sample** or **Varied sample** to see the meters react, or
   record / upload your own short clip.
3. Read the score together with the limits banner and the checklist.

Microphone note: browsers usually require a secure context and permission for
microphone access. If recording is blocked from `file://`, serve the folder
locally (for example `python3 -m http.server`) and open it via
`http://localhost:8000`, or simply use upload / samples.

## Tech

- HTML + inline CSS + inline vanilla JavaScript in one self-contained file.
- Web Audio API (`AudioContext`, `decodeAudioData`, oscillator-free sample
  synthesis into an `AudioBuffer`), `MediaRecorder`, Canvas 2D.
- No CDN, no libraries, no network calls.

## Honest limits

- Hand-weighted heuristic; thresholds were chosen so the two generated tones
  separate visibly. That is a teaching illustration, not validation.
- Pitch estimation can fail on noise, music, echo, or multiple speakers.
- Phone compression, background noise and very short clips move every meter.
- A high score does not mean "scammer" and a low score does not mean "safe".
  Do not use this to accuse any person.

## Future scope

- Replace heuristics with a properly trained and evaluated model on a
  consented, labelled dataset, reporting precision/recall and error cases.
- Better pitch tracking (e.g. YIN), formant and prosody features, and
  robustness tests against phone codecs and background noise.
- On-device inference (e.g. WebAssembly / ONNX Runtime Web) with the same
  local-only privacy property.
- Accessibility: larger text, screen-reader announcements of results, and
  additional regional-language checklists reviewed by native speakers.
- A guided "practice a scam call" training mode for family awareness sessions.

## Screenshots

<!-- Placeholder: add screenshots here, e.g. ![Main screen](screenshots/main.png) -->
_Screenshots to be added: main screen, robotic-sample result, varied-sample
result, Urdu checklist._
