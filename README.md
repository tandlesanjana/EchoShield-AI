# EchoShield AI

**Speech enhancement prototype for defence communication**

EchoShield AI is a hackathon project exploring ways to improve speech intelligibility in noisy communication environments. This repository contains a Python-based audio-enhancement implementation with a browser interface and command-line utilities for processing recordings.

> **Implementation note:** The code currently present in this repository uses a DeepFilterNet-based speech-enhancement pipeline. It should not be described as an LMS/NLMS adaptive-noise-cancellation implementation unless those algorithms are added to, and verified in, this codebase. The repository documentation below describes the implementation that is actually included.

## Project context

- **Project:** AI/ML-Enabled Adaptive Noise Cancellation for Defence Communication
- **Project identity:** EchoShield AI
- **Hackathon:** India–Japan Hackathon 2026 — Finalist
- **Team:** Team Echo Shield
- **Problem statement/reference:** SIH26052 (include this identifier only where it matches the official problem-statement record)

The project addresses the challenge of maintaining clear voice communication in environments affected by background noise. The repository provides a speech-enhancement prototype intended for experimentation and demonstration; it is not a certified defence or operational communications system.

## What is included in this repository

- **Audio enhancement:** Python utilities that run the included DeepFilterNet-based enhancement pipeline.
- **Web interface:** A browser-based interface for submitting audio and comparing input and enhanced output.
- **Microphone recording:** A utility to record microphone audio and save the original and processed recordings.
- **Live audio processing:** A script for experimenting with microphone-stream enhancement and virtual audio routing.
- **Batch processing:** A command-line utility for processing audio files or folders.

Feature availability and performance depend on the local environment, audio devices, model files, and configuration.

## Technical overview

The current implementation is based on DeepFilterNet-style neural speech enhancement. It processes audio using a learned filtering model rather than a verified LMS/NLMS adaptive-filter pipeline.

The broader project concept explores adaptive noise reduction for communication scenarios. Any additional components—such as LMS/NLMS filtering, STFT-based analysis, acoustic-state estimation, adaptive fusion, or defence-specific integration—should be documented here only after they are implemented and tested in this repository.

## Repository structure

```text
EchoShield-AI/
├── EchoShield/             # Speech-enhancement package
├── models/                 # Model assets/configuration
├── web_app.py              # Browser-based interface
├── record_and_enhance.py   # Microphone recording and enhancement
├── live_deepfilter.py      # Live microphone processing
├── run_deepfilter.py       # Command-line file/folder processing
├── requirements.txt        # Python dependencies
├── assets/                 # Project assets
└── README.md
```

The repository may contain additional supporting folders and build files; consult the source tree for the current complete layout.

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/tandlesanjana/EchoShield-AI.git
cd EchoShield-AI
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Some features may require additional system audio dependencies or compatible audio devices. Check the relevant script and dependency documentation for platform-specific requirements.

## Running the application

### Browser interface

```bash
python web_app.py
```

If the application reports a local URL, open that address in your browser.

### Record and enhance microphone audio

```bash
python record_and_enhance.py
```

See the script's help output for supported recording options:

```bash
python record_and_enhance.py --help
```

### Live microphone enhancement

```bash
python live_deepfilter.py --help
```

Live routing depends on the audio devices and virtual audio drivers installed on your computer.

### Process an audio file

```bash
python run_deepfilter.py --help
```

Use the command-line options shown by the script for input files, folders, and output locations.

## Evaluation

Speech-enhancement quality should be evaluated using reproducible test recordings and clearly stated test conditions. Relevant measures for this project may include:

- **SNR:** signal-to-noise ratio.
- **SI-SNR:** scale-invariant signal-to-noise ratio.
- **STOI:** short-time objective intelligibility.
- **PESQ:** perceptual evaluation of speech quality, where applicable and used in accordance with its licensing and usage requirements.

No latency, CPU-utilization, or quality-improvement figures are claimed here. Add numerical results only after running documented tests and recording the hardware, sample rate, test data, baseline, and measurement procedure.

## Team and contributions

**Team Echo Shield** — India–Japan Hackathon 2026 finalist.

Add each team member's name and their actual contribution here. Do not attribute the entire codebase or upstream model implementation to an individual unless that accurately reflects the work.

## Acknowledgements and third-party components

This repository includes a DeepFilterNet-based speech-enhancement codebase. DeepFilterNet and its contributors should be credited for the upstream work. Review the applicable upstream notices and retain all required copyright and license notices when using or modifying those components.

This repository includes MIT and Apache 2.0 license files. Refer to those files and the notices accompanying individual third-party components for the applicable terms; do not assume one license automatically covers every asset or dependency.

## Limitations

- This is a prototype for research and demonstration, not a certified defence communications product.
- Real-time performance and audio quality have not been independently benchmarked in this README.
- The current code should not be represented as implementing algorithms or integrations that are not present and tested in the repository.

## License

See the repository's `LICENSE-MIT`, `LICENSE-APACHE`, and `LICENSE` files, along with third-party notices, for licensing details.
