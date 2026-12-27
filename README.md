<!-- EchoShield AI | SIH project -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=165&color=0:101820,50:1D3A43,100:2C6670&text=EchoShield%20AI&fontColor=F4F1EA&fontSize=46&fontAlignY=48&desc=Adaptive%20Audio%20Enhancement%20%7C%20SIH26052&descAlignY=76&descSize=15" width="100%" alt="EchoShield AI — adaptive audio enhancement" />

### 🛡️ AI/ML-Enabled Adaptive Noise Cancellation System for Defence Communication

![Hackathon](https://img.shields.io/badge/India%E2%80%93Japan%20Hackathon-2026%20Finalist-0F766E?style=for-the-badge)
![SIH](https://img.shields.io/badge/SIH%20Problem%20ID-26052-2563EB?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Partial%20Prototype-D97706?style=for-the-badge)

**Team Echo Shield · MLR Institute of Technology and Management, Hyderabad**

</div>

---

## 🎧 About the project

EchoShield AI is a **team SIH project** focused on improving speech clarity in noisy defence communication environments. Sounds such as engine noise, helicopter rotors, wind and sudden loud impacts can make speech difficult to hear.

The repository contains a partially implemented speech-enhancement prototype with DeepFilterNet-based enhancement and additional modules for noise classification, impulse limiting, adaptive filtering and AI/DSP fusion.

## ⚙️ What is present in the code?

| Component | What it does | Current status |
|---|---|---|
| DeepFilterNet enhancement | Provides the existing speech-enhancement pipeline. | 🟢 Present |
| Noise classifier | Classifies noise as stationary, non-stationary or impulsive. | 🟢 Module implemented |
| Impulse limiter | Limits sudden high-energy audio peaks in the custom model. | 🟢 Present in custom model |
| Adaptive DSP | Includes a sub-band NLMS adaptive-filter implementation. | 🟢 Module implemented |
| AI/DSP fusion | Contains a controller intended to combine AI and DSP outputs. | 🟡 Prototype |
| Reference-channel processing | The custom model accepts a reference spectrum, but a real second-microphone input path is not verified. | 🟡 Partial |

## 🧩 How the main ideas fit together

- **Noise classification:** identifies the broad type of background noise.
- **Impulse limiting:** reduces sudden, high-energy peaks in the custom model.
- **AI enhancement:** uses the existing DeepFilterNet-based speech-enhancement code.
- **Adaptive filtering:** uses sub-band NLMS to estimate noise when a suitable reference signal is available.
- **Fusion:** the prototype controller is intended to combine the AI and DSP paths.

These are repository modules; they should not be interpreted as a fully integrated end-to-end application yet.

## 🚧 Current implementation status

EchoShield is a **partial prototype**, not a completed real-time defence communication system.

- The custom modules are not yet verified as fully connected to the normal recording and inference application flow.
- The reference spectrum currently supported by the custom model is not the same as capturing audio from a physical second microphone.
- The fusion logic still needs correction and testing.
- Jetson/embedded deployment, headset or radio integration, and complete performance testing have not been verified.
- No final SNR, SI-SDR, STOI, PESQ or latency improvement figures are claimed.

## 🛠️ Technology

**Python · DeepFilterNet · PyTorch · Digital Signal Processing (DSP) · Adaptive Filtering**

## 🏁 Project recognition

**India–Japan Hackathon 2026 — Finalist**

- Team: Echo Shield
- Institution: MLR Institute of Technology and Management (MLRITM), Hyderabad
- Problem statement ID: **SIH26052**

---

<div align="center">

*Exploring clearer communication through adaptive audio processing.*

<sub>Team Echo Shield · SIH Project · Partial Prototype</sub>

</div>
