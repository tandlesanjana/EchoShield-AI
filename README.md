<!-- EchoShield AI | SIH Project README -->

<div align="center">

# ◈ EchoShield AI

### AI/ML-Enabled Adaptive Noise Cancellation for Defence Communication

**Clear and reliable voice communication in high-noise environments.**

![India–Japan Hackathon](https://img.shields.io/badge/India%E2%80%93Japan%20Hackathon-2026%20Finalist-0F766E?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-AI%20%2F%20ML-2563EB?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Adaptive%20Noise%20Cancellation-B45309?style=for-the-badge)

*Team Echo Shield · MLR Institute of Technology and Management*

</div>

---

## 01 · Project overview

Communication in defence environments can be affected by changing and intense background noise. Such interference can reduce speech clarity, make commands harder to understand, and affect the reliability of voice communication.

**EchoShield AI** is an AI/ML-enabled adaptive noise-cancellation project focused on improving speech intelligibility in noisy communication environments. The project explores an adaptive audio-processing pipeline that analyses incoming sound, estimates the acoustic environment, and applies noise-reduction techniques to produce clearer speech.

## 02 · Project details

| | |
|---|---|
| **Project title** | AI/ML-Enabled Adaptive Noise Cancellation for Defence Communication |
| **Project name** | EchoShield AI |
| **Hackathon** | India–Japan Hackathon 2026 |
| **Achievement** | Finalist |
| **Team** | Team Echo Shield |
| **Institution** | MLR Institute of Technology and Management (MLRITM), Hyderabad |
| **Problem statement ID** | SIH26052 |

## 03 · The challenge

Traditional noise-reduction approaches can struggle when the surrounding acoustic environment changes. Defence communication scenarios may involve different kinds of interference, varying noise levels, and changing signal conditions.

The project focuses on these core challenges:

- **Dynamic background noise:** Noise conditions can change over time.
- **Speech intelligibility:** Important spoken information needs to remain understandable.
- **Adaptive processing:** Noise reduction should respond to changing acoustic conditions.
- **Reliable communication:** The enhanced output should preserve useful speech information while suppressing unwanted noise.

## 04 · Proposed approach

EchoShield AI explores a multi-stage adaptive noise-cancellation approach:

1. **Audio acquisition** — capture the incoming speech signal along with surrounding noise.
2. **Signal analysis** — use time-frequency analysis, including STFT, to examine signal characteristics.
3. **Feature extraction** — derive relevant audio features to help characterise the incoming signal.
4. **Acoustic-state estimation** — estimate the current noise and acoustic conditions.
5. **Adaptive noise cancellation** — explore adaptive filtering techniques such as LMS/NLMS to update filtering behaviour in response to signal conditions.
6. **Adaptive fusion and output** — combine relevant processing outputs to generate enhanced speech.

## 05 · System at a glance

The following diagram represents the **proposed SIH project architecture** and its processing flow.

```mermaid
flowchart TD
    A["🎙️ Incoming speech + environmental noise"]
    B["Audio acquisition and preprocessing"]
    C["STFT-based signal analysis"]
    D["Audio feature extraction"]
    E["Acoustic-state estimation"]
    F["Adaptive noise cancellation<br/>LMS / NLMS"]
    G["Adaptive fusion"]
    H["🔊 Enhanced speech output"]
    I["Evaluation<br/>SNR · SI-SNR · STOI · PESQ"]

    A --> B --> C --> D --> E
    E --> F
    C --> F
    F --> G --> H --> I

    style A fill:#102A43,stroke:#38BDF8,color:#FFFFFF
    style B fill:#163A50,stroke:#38BDF8,color:#FFFFFF
    style C fill:#164E63,stroke:#22D3EE,color:#FFFFFF
    style D fill:#164E63,stroke:#22D3EE,color:#FFFFFF
    style E fill:#115E59,stroke:#5EEAD4,color:#FFFFFF
    style F fill:#0F766E,stroke:#5EEAD4,color:#FFFFFF
    style G fill:#115E59,stroke:#5EEAD4,color:#FFFFFF
    style H fill:#163A50,stroke:#38BDF8,color:#FFFFFF
    style I fill:#102A43,stroke:#38BDF8,color:#FFFFFF
```

*This diagram describes the proposed project-level architecture. It should not be read as confirmation that every block is implemented in the current repository code.*

## 06 · Signal-processing concepts

| Component | Purpose in the proposed approach |
|---|---|
| **STFT** | Analyse how the audio signal's frequency content changes over time. |
| **Feature extraction** | Capture useful characteristics of the audio signal. |
| **Acoustic-state estimation** | Estimate changing environmental and noise conditions. |
| **LMS / NLMS** | Adaptive-filtering techniques considered for updating noise-cancellation behaviour. |
| **Adaptive fusion** | Combine processing information to support the enhanced output. |

## 07 · Evaluation strategy

The project considers objective speech-enhancement and intelligibility measures to assess the quality of the processed signal.

| Metric | Evaluation focus |
|---|---|
| **SNR** | Signal-to-noise ratio |
| **SI-SNR** | Scale-invariant signal-to-noise ratio |
| **STOI** | Short-time objective speech intelligibility |
| **PESQ** | Perceptual evaluation of speech quality |

Numerical results should be added only when supported by recorded experiments, a defined baseline, test audio, and documented measurement conditions.

## 08 · Project outcome

**EchoShield AI was selected as a finalist at the India–Japan Hackathon 2026.**

The project brought together signal-processing and AI/ML concepts to explore adaptive noise cancellation for defence communication. The work focused on the challenge of maintaining speech clarity in changing acoustic environments.

## 09 · Repository implementation note

This GitHub repository currently contains a Python-based speech-enhancement codebase using a **DeepFilterNet-based neural enhancement pipeline**, together with audio-processing utilities and a browser interface.

The repository implementation and the proposed SIH architecture above are not yet a one-to-one match. In particular, the presence of LMS/NLMS, STFT-based processing, acoustic-state estimation, or adaptive fusion in the project concept does not by itself mean those components are implemented in the current code.

As the codebase is aligned with the SIH prototype, update this section and the implementation documentation to describe only the components that are actually present and tested. DeepFilterNet and its contributors should be credited for the upstream code where applicable.

## 10 · Team

**Team Echo Shield**  
MLR Institute of Technology and Management · Hyderabad

India–Japan Hackathon 2026 Finalist.

Add the team roster and each member's verified contribution here.

---

<div align="center">

**ECHOSHIELD AI**

*Clearer speech. Stronger communication.*

<sub>AI/ML-Enabled Adaptive Noise Cancellation for Defence Communication · SIH26052</sub>

</div>
