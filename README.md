<!-- EchoShield AI | README -->
<div align="center">

# ◈ EchoShield AI

### AI-powered speech enhancement for clearer communication in noisy environments

**A speech-enhancement prototype developed in the context of defence communication.**

![Python](https://img.shields.io/badge/Python-audio%20processing-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Project](https://img.shields.io/badge/Project-prototype-0F766E?style=for-the-badge)
![Hackathon](https://img.shields.io/badge/India%E2%80%93Japan%20Hackathon-2026%20Finalist-B45309?style=for-the-badge)

*Turning noisy audio into clearer speech.*

</div>

---

## 01 · Mission

In high-noise communication environments, background sound can make spoken messages difficult to understand. **EchoShield AI** explores speech enhancement techniques that help reduce unwanted noise and improve speech clarity.

This repository contains a Python-based audio-enhancement implementation, supported by a browser interface and command-line utilities for experimenting with recorded and microphone audio.

> **Implementation transparency**
> The code currently in this repository uses a **DeepFilterNet-based neural speech-enhancement pipeline**. It is not currently documented as an implemented LMS/NLMS adaptive-filter system. The README describes the code available in this repository rather than presenting planned concepts as completed features.

## 02 · Project identity

| | |
|---|---|
| **Project title** | AI/ML-Enabled Adaptive Noise Cancellation for Defence Communication |
| **Project name** | EchoShield AI |
| **Hackathon** | India–Japan Hackathon 2026 — Finalist |
| **Team** | Team Echo Shield |
| **Reference** | SIH26052 — use where it matches the official problem-statement record |

## 03 · System at a glance

The current repository workflow can be viewed at a high level as:

```mermaid
flowchart LR
    A["🎙️ Noisy audio input"] --> B["Audio input / recording"]
    B --> C["DeepFilterNet-based enhancement"]
    C --> D["Enhanced speech output"]
    D --> E["Listen, compare & evaluate"]

    style A fill:#102A43,stroke:#38BDF8,color:#FFFFFF
    style B fill:#163A50,stroke:#38BDF8,color:#FFFFFF
    style C fill:#0F766E,stroke:#5EEAD4,color:#FFFFFF
    style D fill:#163A50,stroke:#38BDF8,color:#FFFFFF
    style E fill:#102A43,stroke:#38BDF8,color:#FFFFFF
```

*This is a conceptual view of the current audio-enhancement workflow, not a low-level architecture or a claim that every stage is implemented as a separate module.*

## 04 · Capabilities in this repository

| Capability | What it is used for |
|---|---|
| **Audio enhancement** | Run the included DeepFilterNet-based speech-enhancement pipeline. |
| **Browser interface** | Submit audio and compare the input with the enhanced output. |
| **Microphone recording** | Record microphone audio and save original and processed recordings. |
| **Live audio experimentation** | Experiment with microphone-stream enhancement and virtual audio routing. |
| **Batch processing** | Process audio files or folders using command-line utilities. |

Feature availability depends on your operating system, audio devices, model assets and local configuration.

## 05 · Technology

- **Language:** Python
- **Speech enhancement:** DeepFilterNet-based neural enhancement
- **Interface:** Browser-based application
- **Workflow:** Microphone input, audio-file processing and output comparison

The broader project theme is adaptive noise reduction for communication scenarios. Concepts such as LMS/NLMS filtering, STFT-based analysis, acoustic-state estimation and adaptive fusion should be added to the implementation description only when they are present in the code and have been tested.

## 06 · Repository map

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

Refer to the repository's current source tree for the complete list of files and supporting folders.

## 07 · Run locally

### 1. Clone

```bash
git clone https://github.com/tandlesanjana/EchoShield-AI.git
cd EchoShield-AI
```

### 2. Create a virtual environment

**Windows · PowerShell**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux · macOS**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Some features may require additional system audio dependencies or compatible audio devices.

### 4. Launch

**Browser interface**
```bash
python web_app.py
```

If the application prints a local URL, open it in your browser.

**Record and enhance microphone audio**
```bash
python record_and_enhance.py --help
```

**Experiment with live microphone enhancement**
```bash
python live_deepfilter.py --help
```

**Process audio files or folders**
```bash
python run_deepfilter.py --help
```

Use each script's help output to check the available options for your environment.

## 08 · Evaluation approach

Speech enhancement should be assessed with repeatable audio samples and documented test conditions. Relevant evaluation measures include:

| Metric | What it helps assess |
|---|---|
| **SNR** | Signal strength relative to background noise |
| **SI-SNR** | Scale-invariant reconstruction quality |
| **STOI** | Estimated speech intelligibility |
| **PESQ** | Perceptual speech quality, where applicable and used under its licensing requirements |

No performance, latency or CPU-utilization figures are claimed in this README. Add results only after running reproducible tests and documenting the hardware, sample rate, dataset, baseline and measurement procedure.

## 09 · Team Echo Shield

**India–Japan Hackathon 2026 · Finalist**

This project was developed as a team effort. Add the team roster and each member's verified contribution here so that the work is credited accurately.

## 10 · Acknowledgements

This repository includes a DeepFilterNet-based speech-enhancement codebase. Credit the DeepFilterNet project and its contributors for the upstream work, and retain the copyright and license notices required by the applicable components.

Review the repository's MIT and Apache 2.0 license files, along with third-party notices, for the terms that apply to each component.

## 11 · Scope & limitations

- EchoShield AI is a prototype for experimentation and demonstration.
- It is not a certified defence or operational communications product.
- Real-time performance and enhancement quality have not been independently benchmarked in this README.
- Only algorithms and integrations present in the tested source code should be described as implemented.

---

<div align="center">

**ECHOSHIELD AI**  
*Clearer speech. Stronger communication.*

<sub>Built by Team Echo Shield · India–Japan Hackathon 2026 Finalist</sub>

</div>
