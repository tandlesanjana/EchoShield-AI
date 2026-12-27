<!-- EchoShield AI | SIH Project README -->

<div align="center">

# ◈ EchoShield AI

### AI-Based Acoustic Threat Detection and Classification System for Defence Personnel

**An AI/ML-enabled adaptive noise-cancellation framework for clearer defence communication.**

![Hackathon](https://img.shields.io/badge/India%E2%80%93Japan%20Hackathon-2026%20Finalist-0F766E?style=for-the-badge)
![Domain](https://img.shields.io/badge/AI%20%2F%20ML-Audio%20Signal%20Processing-2563EB?style=for-the-badge)
![Application](https://img.shields.io/badge/Application-Defence%20Communication-B45309?style=for-the-badge)

*Team Echo Shield · MLR Institute of Technology and Management*

</div>

---

## 01 · Project overview

Defence personnel often communicate in acoustic environments affected by engines, rotor noise, vehicles, wind, alarms, sirens, impulsive events and mixed interference. These conditions can change rapidly with location and operating state, making a single fixed noise-suppression technique insufficient.

**EchoShield AI** proposes an acoustic-state-aware hybrid system that combines environmental sound classification, impulse protection, AI-based speech enhancement and reference-based adaptive digital signal processing (DSP). Its goal is to identify changing acoustic conditions and dynamically combine complementary enhancement paths to improve speech intelligibility.

The proposed system uses a primary microphone to capture speech and environmental noise, with an optional reference microphone to capture correlated noise. An acoustic-state engine characterizes the environment, while AI and adaptive-DSP paths process the signal. A state-driven fusion controller combines their outputs before reconstruction and communication output.

## 02 · Project details

| | |
|---|---|
| **Project** | EchoShield AI |
| **Project title** | AI-Based Acoustic Threat Detection and Classification System for Defence Personnel |
| **Technical focus** | AI/ML-Enabled Adaptive Noise Cancellation for Defence Communication |
| **Hackathon** | India–Japan Hackathon 2026 |
| **Achievement** | Finalist |
| **Team** | Team Echo Shield |
| **Institution** | MLR Institute of Technology and Management (MLRITM), Hyderabad |
| **Problem statement ID** | SIH26052 |

## 03 · Problem statement

Defence communication systems must extract intelligible speech from signals affected by stationary, non-stationary, impulsive and mixed interference. Existing approaches face different limitations:

- **Fixed filtering** may not adapt effectively when acoustic conditions change.
- **Conventional adaptive noise cancellation** depends on a useful reference signal containing noise correlated with the primary input.
- **AI-based speech enhancement** may leave residual noise or distort speech when real-world conditions differ from training data.
- **Embedded deployment** must balance processing quality with latency, processor utilization, memory and power constraints.

EchoShield AI addresses this challenge through an integrated architecture that estimates the current acoustic state, protects against impulsive events, processes audio through complementary AI and adaptive-DSP paths, and dynamically fuses their outputs.

## 04 · Key objectives

- Classify acoustic conditions as stationary, non-stationary, impulsive, mixed or transitional.
- Detect high-energy transient events and reduce their impact on downstream processing.
- Integrate an AI-based speech-enhancement path using DeepFilterNet3 or an equivalent real-time model.
- Use LMS, NLMS or sub-band NLMS adaptive filtering when a useful correlated reference signal is available.
- Estimate the reliability of the AI and DSP paths using acoustic and processing information.
- Dynamically combine enhancement outputs to improve speech intelligibility.
- Evaluate speech quality and real-time feasibility for an embedded edge platform such as NVIDIA Jetson Orin or an equivalent device.

## 05 · System at a glance

The diagram below summarizes the **proposed SIH system architecture** and the flow from acoustic input to enhanced communication output.

```mermaid
flowchart TD
    A["🎙️ Primary microphone<br/>Speech + environmental noise"]
    R["Optional reference microphone<br/>Correlated environmental noise"]
    B["Audio acquisition<br/>Synchronization · buffering · framing"]
    C["Preprocessing and analysis<br/>STFT · ERB · sub-band features"]
    D["Acoustic-state engine<br/>Stationary · non-stationary · impulsive · mixed"]
    E["Impulse protection<br/>Transient detection · controlled gain"]
    F["AI enhancement path<br/>DeepFilterNet3 / equivalent model"]
    G["Adaptive DSP path<br/>LMS · NLMS · sub-band NLMS"]
    H["System-state vector<br/>State · confidence · residual noise · reference quality"]
    I["State-driven fusion controller<br/>Dynamic AI / DSP contribution weights"]
    J["Signal reconstruction<br/>iSTFT / sub-band synthesis"]
    K["🔊 Enhanced speech<br/>Headset · radio · intercom"]
    L["Evaluation<br/>SNR · SI-SDR · STOI · PESQ · latency"]

    A --> B
    R --> B
    B --> C --> D --> E
    E --> F
    E --> G
    R --> G
    D --> H
    F --> H
    G --> H
    H --> I
    F --> I
    G --> I
    I --> J --> K --> L

    style A fill:#102A43,stroke:#38BDF8,color:#FFFFFF
    style R fill:#163A50,stroke:#38BDF8,color:#FFFFFF
    style B fill:#163A50,stroke:#38BDF8,color:#FFFFFF
    style C fill:#164E63,stroke:#22D3EE,color:#FFFFFF
    style D fill:#115E59,stroke:#5EEAD4,color:#FFFFFF
    style E fill:#115E59,stroke:#5EEAD4,color:#FFFFFF
    style F fill:#0F766E,stroke:#5EEAD4,color:#FFFFFF
    style G fill:#0F766E,stroke:#5EEAD4,color:#FFFFFF
    style H fill:#164E63,stroke:#22D3EE,color:#FFFFFF
    style I fill:#0F766E,stroke:#5EEAD4,color:#FFFFFF
    style J fill:#163A50,stroke:#38BDF8,color:#FFFFFF
    style K fill:#102A43,stroke:#38BDF8,color:#FFFFFF
    style L fill:#102A43,stroke:#38BDF8,color:#FFFFFF
```

*This is the proposed project-level architecture from the synopsis. It is not a claim that every module is already implemented in the current repository.*

## 06 · Proposed methodology

### 1. Multi-channel audio acquisition
A primary microphone captures speech mixed with environmental noise. An optional reference microphone captures correlated environmental noise. The channels are digitized, synchronized, buffered and divided into aligned frames.

### 2. Preprocessing and feature extraction
The incoming audio is normalized and represented using STFT, ERB or sub-band analysis. Magnitude, phase, spectral and statistical descriptors support acoustic-state estimation and enhancement.

### 3. Acoustic-state classification
The acoustic-state engine estimates whether the current environment is stationary, non-stationary, impulsive, mixed or transitional. Potential indicators include energy variation, spectral flux, crest factor, kurtosis, zero-crossing behaviour and sub-band energy.

### 4. Impulse protection
High-energy transient events are detected using signal-level and statistical indicators. Controlled soft limiting, attenuation or dynamic gain scheduling can help prevent severe transients from unnecessarily affecting downstream enhancement.

### 5. Parallel enhancement paths
- **AI path:** DeepFilterNet3 or an equivalent real-time speech-enhancement model estimates an enhanced speech representation.
- **Adaptive-DSP path:** LMS, NLMS or sub-band NLMS estimates and cancels correlated interference when a sufficiently useful reference signal is available.

### 6. System-state estimation and dynamic fusion
A system-state vector combines acoustic state, impulse information, residual-noise estimates, AI/DSP confidence, reference quality and adaptive-filter error. The fusion controller uses this information to adjust the relative contribution of the two enhancement paths.

A representative fusion expression is:

`S_{out}(t,f)=\alpha_{DF}(t,f)S_{DF}(t,f)+\alpha_{DSP}(t,f)S_{DSP}(t,f)`

where:

`\alpha_{DF}(t,f)+\alpha_{DSP}(t,f)=1`

The exact rule-based, reliability-based or learned weighting strategy is to be selected and validated during implementation.

### 7. Reconstruction and communication output
The fused representation is converted back to time-domain audio using inverse STFT, sub-band synthesis or an equivalent reconstruction method. The enhanced signal is intended for a headset, radio, speaker, vehicle intercom or other communication interface.

## 07 · Algorithms and technical concepts

| Module | Technique / model | Role |
|---|---|---|
| AI speech enhancement | DeepFilterNet3 or equivalent | Learned speech enhancement |
| Coarse spectral suppression | ERB filterbank and gain masking | Broad-band noise reduction |
| Fine speech reconstruction | Complex filtering / complex linear prediction | Preserve speech detail and harmonic structure |
| Adaptive noise cancellation | LMS / NLMS / sub-band NLMS | Cancel correlated interference using a reference |
| Acoustic-state engine | Energy, spectral flux, crest factor, kurtosis and sub-band features | Characterize changing acoustic conditions |
| Impulse protection | Transient detection and controlled gain | Reduce the effect of high-energy impulses |
| Dynamic fusion | State- and confidence-driven weighting | Combine AI and DSP outputs |

## 08 · Technology stack

The following technologies are identified in the project design. Their integration and deployment status should be verified against the current source code.

| Area | Technologies / frameworks |
|---|---|
| AI and model development | Python, PyTorch |
| Model export and edge inference | ONNX, TensorRT, TorchScript |
| Audio and numerical processing | NumPy, SciPy |
| High-performance audio processing | Rust, C/C++, FFI |
| Audio I/O | SoundDevice, PortAudio |
| Embedded target | NVIDIA Jetson Orin or equivalent edge platform |
| Optimization options | FP16 / INT8 inference, quantization, pruning, operator fusion |

## 09 · Dataset description

The planned data workflow uses clean speech combined with environmental-noise recordings to create noisy-clean training and evaluation pairs.

- **Potential sources:** Licensed clean-speech datasets and environmental-noise recordings.
- **Noise categories:** Engine, rotor, vehicle, wind, siren/alarm, impulsive, urban/field and defence-related recordings where available.
- **Preparation:** Resampling, normalization, segmentation, noise mixing, signal-level adjustment and augmentation.
- **Representations:** Time-domain audio, STFT/ERB/sub-band features, magnitude and phase information, and reference-channel features where available.
- **Dataset size and split:** To be finalized after dataset selection and experimental preparation.

Separate validation and test material will be maintained where possible to assess performance across different acoustic conditions. No final dataset size or train/validation/test split is claimed at this stage.

## 10 · Experimental setup and evaluation

### Planned setup

- Primary microphone for speech-plus-noise capture.
- Optional reference microphone for correlated environmental noise.
- Audio interface or ADC/audio codec with USB and/or I2S connectivity.
- NVIDIA Jetson Orin or an equivalent edge processor as the intended embedded target.
- Headset, radio, speaker, vehicle intercom or equivalent audio output.
- Python-based development, with C/C++ components where required for efficient embedded execution.

### Evaluation metrics

| Metric | Purpose |
|---|---|
| **SNR / SNR improvement** | Measure the change in signal-to-noise conditions after enhancement. |
| **SI-SDR / SI-SNR** | Assess speech reconstruction and signal fidelity. |
| **STOI** | Estimate speech intelligibility. |
| **PESQ / WB-PESQ** | Evaluate perceptual speech quality, where applicable. |
| **End-to-end latency** | Assess real-time readiness of the streaming pipeline. |
| **Processor utilization** | Measure computational load on the target device. |
| **Memory usage** | Characterize runtime memory requirements. |
| **Power consumption** | Assess embedded deployment requirements. |

The planned comparison includes noisy input, individual AI and adaptive-DSP paths, and the complete fused system. Ablation experiments may be used to examine the contributions of acoustic-state analysis, impulse protection and dynamic fusion.

## 11 · Expected results

The project aims to achieve:

- Improved speech intelligibility across changing acoustic conditions.
- Reduced residual interference and improved SNR / SI-SDR compared with noisy input.
- Better perceived speech quality, assessed using PESQ where applicable.
- Reduced impact of short-duration, high-energy impulsive events without unnecessary speech removal.
- More stable enhancement through state-aware selection and fusion of AI and adaptive-DSP outputs.
- A modular processing pipeline suitable for optimization and eventual embedded edge deployment.

These are design and validation targets, not measured outcomes. Final results will depend on the selected dataset, model, hardware and experimental conditions.

## 12 · Literature review and research gap

| Reference | Technique / contribution | Research gap addressed by EchoShield |
|---|---|---|
| Grinstein et al. (2025), *Controlling the Parameterized Multi-channel Wiener Filter using a Tiny Neural Network* | Neural control of a multi-channel Wiener filter for low-latency noise suppression. | Defence-oriented acoustic-state awareness and reference-based adaptive ANC. |
| Jodwal et al. (2024), *Performance Analysis of Speech Enhancement Techniques* | Comparison of Wiener, Kalman and LMS filtering methods. | Coordinated deep-learning enhancement and adaptive filtering. |
| Schröter et al. (2023), *DeepFilterNet: Perceptually Motivated Real-Time Speech Enhancement* | Efficient real-time speech enhancement using deep filtering and psychoacoustic features. | Integration with reference-based ANC and dynamic acoustic-state control. |
| Valin (2018), *A Hybrid DSP/Deep Learning Approach to Real-Time Full-Band Speech Enhancement* | Combines DSP and neural speech enhancement for real-time processing. | Defence-specific acoustic-state classification and state-driven fusion. |
| Widrow et al. (1975), *Adaptive Noise Cancelling: Principles and Applications* | Foundational reference-based adaptive noise cancellation. | AI-based acoustic-state awareness and intelligent combination of processing paths. |

## 13 · Work plan

| Phase | Activity | Duration |
|---|---|---:|
| 1 | Literature survey | 2 weeks |
| 2 | Data collection | 2 weeks |
| 3 | Model development | 4 weeks |
| 4 | Testing and evaluation | 3 weeks |
| 5 | Documentation | 2 weeks |

## 14 · Current repository implementation

The current GitHub repository includes a Python-based speech-enhancement codebase using a **DeepFilterNet-based pipeline**, along with audio-processing utilities and a browser interface.

The synopsis describes the broader proposed EchoShield architecture, including acoustic-state classification, impulse protection, a reference-based LMS/NLMS path, system-state estimation, dynamic fusion and embedded deployment. These should be treated as proposed or planned components unless their implementation is present and tested in this repository.

DeepFilterNet and its contributors should be credited for the upstream code where applicable. The project documentation and implementation will be kept aligned as the prototype develops.

## 15 · Conclusion

EchoShield AI proposes a hybrid, acoustic-state-aware approach to speech enhancement for defence communication. By coordinating acoustic analysis, impulse protection, AI-based enhancement and reference-based adaptive DSP, the system aims to respond more intelligently to changing noise conditions than a single fixed processing method.

The state-driven fusion controller is the central integration concept: it uses information about the acoustic environment and the reliability of each processing path to combine their outputs. The design also considers the latency, compute, memory and power constraints required for eventual embedded deployment. Its effectiveness will be established through controlled experiments and objective speech-quality and real-time performance evaluation.

## 16 · References

1. Grinstein et al. (2025). *Controlling the Parameterized Multi-channel Wiener Filter using a Tiny Neural Network.*
2. Jodwal et al. (2024). *Performance Analysis of Speech Enhancement Techniques.*
3. Schröter et al. (2023). *DeepFilterNet: Perceptually Motivated Real-Time Speech Enhancement.*
4. Valin (2018). *A Hybrid DSP/Deep Learning Approach to Real-Time Full-Band Speech Enhancement.*
5. Widrow et al. (1975). *Adaptive Noise Cancelling: Principles and Applications.*

---

<div align="center">

**ECHOSHIELD AI**

*Clearer speech. Smarter acoustic awareness. Stronger communication.*

<sub>Team Echo Shield · India–Japan Hackathon 2026 Finalist · MLRITM</sub>

</div>
