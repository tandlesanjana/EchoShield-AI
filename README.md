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

EchoShield AI is a **team project developed for the Smart India Hackathon problem statement SIH26052**. It explores adaptive speech enhancement for defence communication, where clear voice transmission can be affected by changing and overlapping environmental sounds.

In field environments, communication audio may contain **engine and vehicle noise, helicopter or rotor noise, wind, alarms, sudden impulsive sounds and mixed background noise**. These sounds can mask important speech. A single fixed noise-reduction method may not perform consistently when the acoustic environment changes.

The project explores a hybrid approach that brings together **AI-based speech enhancement, noise-condition analysis and adaptive digital signal processing (DSP)**. The goal is to improve speech intelligibility while adapting the processing approach to different noise conditions.

The current repository contains a **partially implemented prototype** of this approach. The sections below distinguish the intended system design from modules currently present in the code.

## 🎯 Proposed approach

The proposed system is designed around two possible audio inputs:

- **Primary microphone:** captures the speaker's voice along with surrounding noise.
- **Optional reference microphone:** captures environmental noise that may help an adaptive filter estimate and reduce unwanted sound.

The primary audio is prepared for processing, including time-frequency analysis. The system can then use information about the acoustic environment to guide different noise-reduction methods.

The approach combines two complementary paths:

1. **AI-based speech enhancement:** DeepFilterNet is used as the speech-enhancement foundation to estimate a cleaner speech signal from noisy audio.
2. **Adaptive DSP:** an NLMS-based adaptive filter is intended to estimate noise using a suitable reference signal and reduce its contribution from the primary audio.

Noise classification and impulse protection are additional parts of the design. A fusion stage is intended to combine the outputs according to the current acoustic condition, followed by audio reconstruction.

## 🔄 Intended processing flow

```text
Primary microphone ──> Audio preprocessing ──> Noise analysis
                                                   │
                         ┌─────────────────────────┤
                         │                         │
                  AI speech enhancement      Adaptive DSP (NLMS)
                         │                  (when reference is available)
                         └────────────┬────────────┘
                                      │
                              Adaptive fusion
                                      │
                              Audio reconstruction
                                      │
                              Enhanced speech output

Optional reference microphone ──> Reference signal for adaptive DSP
```

This diagram represents the **intended architecture**. It is not a claim that every stage is already connected in a working end-to-end application.

## ⚙️ Main technical components

| Component | Purpose | Current implementation |
|---|---|---|
| DeepFilterNet enhancement | AI-based enhancement to reduce background noise while retaining speech. | Existing enhancement pipeline present. |
| Noise classification | Groups noise into stationary, non-stationary and impulsive categories to describe changing acoustic conditions. | Three-class module implemented in `noise_classifier.py`. |
| Impulse protection | Handles sudden, high-energy audio peaks that may require different treatment from continuous background noise. | `InstantaneousImpulseLimiter` present in the custom model. |
| Adaptive filtering | Uses Normalized Least Mean Squares (NLMS), an adaptive filter that updates its coefficients based on the input signal. | Sub-band NLMS implementation present in `adaptive_dsp.py`. |
| AI/DSP fusion | Intended to combine AI enhancement and adaptive-filter outputs based on operating conditions. | `AdaptiveFusionController` prototype present; logic requires correction and validation. |
| Reference-channel processing | Provides a noise reference for adaptive filtering in the proposed two-microphone design. | Custom model accepts a reference spectrum; physical second-microphone capture is not verified. |

### Why combine AI enhancement and adaptive filtering?

AI-based enhancement can learn patterns in speech and noise, while adaptive filtering can respond to noise represented in a suitable reference signal. The project explores combining these strengths rather than relying on only one processing method.

The noise classifier is intended to provide information about the surrounding acoustic condition, while impulse protection addresses sudden peaks. The fusion stage is intended to coordinate the enhancement paths. The effectiveness of this combined approach still needs to be established through integration and testing.

## 🚧 Current implementation status

EchoShield is a **partial software prototype**, not a completed real-time defence communication product.

- The repository includes a DeepFilterNet-based enhancement pipeline and separate modules for noise classification, impulse limiting and sub-band NLMS adaptive filtering.
- A custom model and an AI/DSP fusion controller are present, but the custom modules are not verified as fully connected to the standard recording and inference application flow.
- The custom model can accept a reference spectrum. When a physical reference is not supplied, the current code can estimate one internally; this is not equivalent to capturing a synchronized second microphone.
- The fusion logic requires correction and validation before its outputs can be treated as a reliable combined result.
- Deployment on Jetson or other edge hardware, integration with defence headsets or radio equipment, and complete real-time testing have not been verified.

## 📊 Evaluation approach

The system's effectiveness should be evaluated using noisy and clean speech samples across different noise conditions. Relevant measures include:

- **SNR (Signal-to-Noise Ratio):** compares the level of the desired speech signal with background noise.
- **SI-SDR (Scale-Invariant Signal-to-Distortion Ratio):** measures the quality of an enhanced signal against a clean reference.
- **STOI (Short-Time Objective Intelligibility):** estimates speech intelligibility.
- **PESQ (Perceptual Evaluation of Speech Quality):** estimates perceived speech quality.
- **Processing latency:** measures the time required to process audio, which is important for real-time communication.

These are proposed evaluation measures. **No final end-to-end benchmark values or verified real-time latency results are currently claimed.**

## 🛠️ Technology

**Python · DeepFilterNet · PyTorch · Digital Signal Processing (DSP) · Adaptive Filtering · NLMS**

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
