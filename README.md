<!-- EchoShield AI | SIH Project README -->

<div align="center">

# 🛡️ EchoShield AI

`🎙️ AUDIO INPUT` ━━━ `〰️ SIGNAL ANALYSIS` ━━━ `⚙️ ADAPTIVE FILTERING` ━━━ `🔊 CLEARER SPEECH`

### AI/ML-Enabled Adaptive Noise Cancellation System for Defence Communication

**An AI/ML-enabled adaptive noise-cancellation framework for clearer defence communication.**

![Hackathon](https://img.shields.io/badge/India%E2%80%93Japan%20Hackathon-2026%20Finalist-0F766E?style=for-the-badge)
![Domain](https://img.shields.io/badge/AI%20%2F%20ML-Audio%20Signal%20Processing-2563EB?style=for-the-badge)
![Application](https://img.shields.io/badge/Application-Defence%20Communication-B45309?style=for-the-badge)
![Signal Processing](https://img.shields.io/badge/Focus-Audio%20%7C%20DSP%20%7C%20AI-0EA5E9?style=for-the-badge)
![Prototype](https://img.shields.io/badge/Implementation-Partial%20Prototype-F59E0B?style=for-the-badge)

*Team Echo Shield · MLR Institute of Technology and Management*

</div>

---

## 01 · 🛡️ Project overview

Defence communication can be affected by engine rumble, 🚁 helicopter rotor noise, vehicle vibrations, wind, alarms, sirens, impulsive sounds and mixed interference. These changing acoustic conditions can make speech difficult to understand. These conditions can change rapidly with location and operating state, making a single fixed noise-suppression technique insufficient.

**EchoShield AI** proposes an acoustic-state-aware hybrid system that combines acoustic-state estimation, impulse protection, AI-based speech enhancement and reference-based adaptive digital signal processing (DSP). Its goal is to characterize changing acoustic conditions and dynamically combine complementary enhancement paths to improve speech intelligibility.

A primary microphone captures speech and environmental noise. An optional reference microphone captures noise correlated with the interference in the primary channel. The system synchronizes and preprocesses the audio, extracts time-frequency or sub-band features, estimates the acoustic state, detects high-energy transients, and processes the protected signal through AI and adaptive-DSP paths. A system-state vector informs a fusion controller before signal reconstruction and communication output.

The design targets streaming execution on an embedded edge platform such as NVIDIA Jetson Orin or an equivalent device. Performance is to be established through controlled experiments; this README does not claim unmeasured numerical improvements.

## 02 · 📌 Project details

| | |
|---|---|
| **Project** | EchoShield AI |
| **Project title** | AI/ML-Enabled Adaptive Noise Cancellation System for Defence Communication |
| **Technical focus** | AI/ML-Enabled Adaptive Noise Cancellation for Defence Communication |
| **Hackathon** | India–Japan Hackathon 2026 |
| **Achievement** | Finalist |
| **Team** | Team Echo Shield |
| **Institution** | MLR Institute of Technology and Management (MLRITM), Hyderabad |
| **Problem statement ID** | SIH26052 |

## 03 · 🎧 The challenge

Defence communication systems must extract intelligible speech from signals affected by stationary, non-stationary, impulsive and mixed interference. Existing approaches face different limitations:

- **Spectral subtraction** can introduce musical noise and speech distortion.
- **Wiener filtering** may become less effective when noise statistics change rapidly.
- **Conventional adaptive noise cancellation** depends on a useful reference signal containing noise correlated with the primary input.
- **AI-based speech enhancement** may leave residual noise or distort speech when real-world conditions differ from training data.
- **Embedded deployment** must balance processing quality with latency, processor utilization, memory and power constraints.

EchoShield AI addresses this challenge through an integrated architecture that estimates the current acoustic state, protects against impulsive events, processes audio through complementary AI and adaptive-DSP paths, and dynamically fuses their outputs.

## 04 · 🎯 Objectives and scope

### Objectives

- Develop a modular framework for real-time defence speech enhancement.
- Support a primary microphone and an optional correlated-noise reference microphone.
- Identify stationary, non-stationary, impulsive, mixed and transitional acoustic states.
- Detect high-energy transient events and reduce their adverse effect on downstream processing.
- Integrate a suitable real-time AI enhancement model such as DeepFilterNet3 or an equivalent.
- Implement LMS, NLMS or sub-band NLMS for reference-based adaptive cancellation.
- Estimate path reliability and dynamically fuse AI and DSP outputs.
- Validate enhancement quality, intelligibility and real-time performance using objective measures.

### Scope

The proposed scope includes audio preprocessing, time-frequency feature extraction, acoustic-state estimation, impulse detection, AI speech enhancement, reference-based adaptive filtering, reliability-aware fusion and audio reconstruction. The target is an embedded edge platform. Integration with a headset, radio or intercom depends on compatible hardware and interfaces and is treated as a further integration stage.

### Design limitations

- Adaptive ANC depends on the correlation and quality of the reference microphone signal.
- AI performance depends on model selection, training data, sample rate and mismatch between training and deployment noise.
- Impulse protection must be tuned to avoid suppressing useful speech transients.
- Latency and embedded-resource suitability must be established through measurement on the target device.
- Numerical performance improvements must not be claimed until controlled testing of the integrated system is complete.

## 05 · 🧭 System at a glance

The diagram summarizes the **proposed SIH system architecture** and the flow from acoustic input to enhanced communication output.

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

*This is the proposed project-level architecture from the synopsis. It is not a claim that every block is already implemented in the current repository.*

## 06 · ⚙️ Proposed methodology

### 1. Multi-channel audio acquisition

A primary microphone captures speech mixed with environmental noise. An optional reference microphone captures correlated environmental noise. The channels are digitized, synchronized, buffered and divided into aligned frames. Sample rate, channel count, amplitude range, frame length and hop length are validated at the input boundary.

### 2. Preprocessing and feature extraction

The incoming audio is normalized and represented using the Short-Time Fourier Transform (STFT), Equivalent Rectangular Bandwidth (ERB) or sub-band analysis. Magnitude, phase, spectral and statistical descriptors support acoustic-state estimation and enhancement.

### 3. Acoustic-state classification

The acoustic-state engine estimates whether the current environment is stationary, non-stationary, impulsive, mixed or transitional. Potential indicators include frame-energy variation, spectral flux, crest factor, kurtosis, zero-crossing behaviour and sub-band energy. These indicators may initially be used as diagnostic features or classifier inputs; their thresholds and labels require validation against representative recordings.

### 4. Impulse protection

High-energy transient events are detected using signal-level and statistical indicators. Controlled soft limiting, attenuation, masking or dynamic gain scheduling can help prevent severe transients from unnecessarily affecting downstream enhancement. The protection stage must also be tested for speech attenuation and artifacts.

### 5. Parallel enhancement paths

- **AI path:** DeepFilterNet3 or an equivalent real-time speech-enhancement model estimates an enhanced speech representation.
- **Adaptive-DSP path:** LMS, NLMS or sub-band NLMS estimates and cancels correlated interference when a sufficiently useful reference signal is available. If the reference is absent, poorly aligned or unreliable, reference-dependent cancellation should be bypassed or down-weighted.

### 6. System-state estimation and dynamic fusion

A system-state vector combines acoustic class, impulse state, residual-noise estimates, AI/DSP confidence, reference quality and adaptive-filter error. The fusion controller uses this information to adjust the relative contribution of the two enhancement paths.

A representative fusion expression is:

`S_{out}(t,f)=\alpha_{AI}(t,f)S_{AI}(t,f)+\alpha_{DSP}(t,f)S_{DSP}(t,f)`

where:

`\alpha_{AI}(t,f)+\alpha_{DSP}(t,f)=1`

The weights should be bounded and smoothed over time to avoid abrupt switching. The exact rule-based, reliability-based or learned weighting strategy is an implementation choice and must be tested. A weighted sum alone does not guarantee better speech quality.

### 7. Reconstruction and communication output

The fused representation is converted back to time-domain audio using inverse STFT, sub-band synthesis or an equivalent reconstruction method. The enhanced signal is intended for a headset, radio, speaker, vehicle intercom or other communication interface.

## 07 · 🧠 Algorithms and technical concepts

| Module | Technique / model | Role |
|---|---|---|
| AI speech enhancement | DeepFilterNet3 or equivalent | Learned speech enhancement |
| Coarse spectral representation | ERB filterbank and gain masking | Perceptually motivated spectral processing |
| Fine speech reconstruction | Complex filtering / complex linear prediction | Preserve speech detail and harmonic structure |
| Adaptive noise cancellation | LMS / NLMS / sub-band NLMS | Cancel correlated interference using a reference |
| Acoustic-state engine | Energy, spectral flux, crest factor, kurtosis and sub-band features | Characterize changing acoustic conditions |
| Impulse protection | Transient detection and controlled gain | Reduce the effect of high-energy impulses |
| Dynamic fusion | State- and confidence-driven weighting | Combine AI and DSP outputs |

### Adaptive filtering principle

The adaptive-DSP path receives a primary signal containing desired speech plus noise and a reference signal containing noise correlated with the interference. The adaptive filter estimates the correlated component, which is subtracted from the primary signal. LMS updates filter coefficients using the error and reference input; NLMS normalizes the update using reference-signal energy. Filter length, step size, stability and convergence must be tuned experimentally.

## 08 · 🧩 Functional architecture and requirements

The design is divided into modules with explicit interfaces:

| Module | Responsibility |
|---|---|
| M1 · Acoustic input | Accept primary and optional reference microphone signals. |
| M2 · Audio acquisition | Synchronize channels, buffer frames and align signals. |
| M3 · Preprocessing | Normalize audio and calculate time-frequency/sub-band features. |
| M4 · Acoustic-state engine | Estimate stationary, non-stationary, impulsive, mixed or transitional state. |
| M5 · Impulse protection | Detect and handle short-duration high-energy events. |
| M6 · AI enhancement | Generate enhanced speech using a suitable real-time model. |
| M7 · Adaptive DSP / ANC | Estimate correlated noise using LMS/NLMS and produce a DSP output. |
| M8 · System-state estimation | Combine state, residual noise, reference quality and path confidence. |
| M9 · State-driven fusion | Dynamically combine AI and DSP outputs using bounded weights. |
| M10 · Signal reconstruction | Perform inverse transform/sub-band synthesis and optional post-filtering. |
| M11 · Communication output | Deliver enhanced audio to a headset, speaker, intercom or file. |
| M12 · Edge platform | Provide runtime scheduling, compute, memory and interface support. |

### Functional requirements

| ID | Requirement |
|---|---|
| FR1 | Accept primary speech-plus-noise audio from a file or supported audio input. |
| FR2 | Support an optional reference-noise channel. |
| FR3 | Synchronize channels, buffer frames and normalize input. |
| FR4 | Extract STFT, ERB or sub-band features and temporal/spectral indicators. |
| FR5 | Estimate acoustic state and detect high-energy transient events. |
| FR6 | Run an AI speech-enhancement model. |
| FR7 | Run LMS/NLMS adaptive cancellation when a suitable reference is available. |
| FR8 | Estimate path reliability and construct a system-state vector. |
| FR9 | Fuse outputs with bounded and smoothed weights. |
| FR10 | Reconstruct enhanced audio and log configuration and metrics. |

### Non-functional requirements

- **Real-time operation:** measure end-to-end latency under streaming conditions.
- **Speech quality:** assess SNR improvement, SI-SDR, STOI and PESQ.
- **Robustness:** test stationary, non-stationary, impulsive and mixed-noise conditions.
- **Maintainability:** use modular components and clear interfaces.
- **Reproducibility:** record dataset, model version, sample rate and processing parameters.
- **Resource efficiency:** measure processor/GPU utilization, memory and power on target hardware.

## 09 · 💻 Technology stack

The following technologies are identified in the project design. Their integration and deployment status should be verified against the current source code.

| Area | Technologies / frameworks |
|---|---|
| AI and model development | Python, PyTorch 2+ |
| Model export and edge inference | ONNX, TensorRT, TorchScript |
| Audio and numerical processing | NumPy, SciPy |
| High-performance audio processing | Rust, C/C++, FFI |
| Audio I/O | SoundDevice, PortAudio |
| Embedded target | NVIDIA Jetson Orin or equivalent edge platform |
| Optimization options | FP16 / INT8 inference, quantization, pruning, operator fusion |

## 10 · 📂 Dataset description

The planned data workflow uses clean speech combined with environmental-noise recordings to create noisy-clean training and evaluation pairs.

- **Potential sources:** licensed clean-speech datasets and environmental-noise recordings.
- **Noise categories:** engine, rotor, vehicle, wind, siren/alarm, impulsive, urban/field and defence-related recordings where available.
- **Preparation:** resampling, normalization, segmentation, noise mixing, SNR adjustment and augmentation.
- **Representations:** time-domain audio, STFT/ERB/sub-band features, magnitude and phase information, and reference-channel features where available.
- **Dataset size and split:** to be finalized after dataset selection and experimental preparation.

Separate validation and test material should be maintained where possible to assess performance across different acoustic conditions. No final dataset size or train/validation/test split is claimed at this stage.

## 11 · 📊 Experimental setup and evaluation

### Planned hardware and setup

- Primary microphone for speech-plus-noise capture.
- Optional reference microphone for correlated environmental noise.
- Synchronized USB/I2S audio interface or suitable ADC/audio codec.
- NVIDIA Jetson Orin or an equivalent edge processor as the intended embedded target.
- Headset, radio, speaker, vehicle intercom or equivalent audio output.
- Python-based development, with C/C++ components where required for efficient embedded execution.

Development may begin on a standard computer using offline audio files, followed by streaming and embedded integration. A file-based prototype alone does not establish real-time hardware performance.

### Evaluation metrics

| Metric | Purpose |
|---|---|
| **SNR / SNR improvement** | Measure the change in signal-to-noise conditions after enhancement. |
| **SI-SDR / SI-SNR** | Assess speech reconstruction and signal fidelity. |
| **STOI** | Estimate speech intelligibility. |
| **PESQ / WB-PESQ** | Evaluate perceptual speech quality, where applicable. |
| **End-to-end latency** | Measure delay from input-frame availability to output availability. |
| **Processor utilization** | Measure computational load on the target device. |
| **Memory usage** | Characterize runtime memory requirements. |
| **Power consumption** | Assess embedded deployment requirements. |

Latency should include buffering, transforms, inference and reconstruction—not only model inference. Average and high-percentile latency, dropped-frame counts, processor use, memory and power should be recorded with the device and workload identified.

### Baseline and ablation comparison

Use identical speech clips, noise recordings, mixture SNRs and evaluation settings wherever possible. Compare:

1. Noisy input.
2. Classical baseline such as spectral subtraction or Wiener filtering.
3. AI enhancement path alone.
4. Adaptive-DSP / ANC path alone, when a suitable reference exists.
5. AI and DSP combined using fixed weights.
6. Hybrid fusion with state information but without impulse protection.
7. Full proposed pipeline with acoustic-state estimation, impulse protection and state-driven fusion.

This ablation strategy helps determine whether each additional module provides measurable benefit rather than merely increasing system complexity. Comparisons must clearly state when methods use different input assumptions, such as the availability of a reference microphone.

## 12 · Testing and validation plan

| Test ID | Scenario | Validation objective |
|---|---|---|
| TC-01 | Clean speech with no added noise | Check for artifacts, level errors and alignment problems. |
| TC-02 | Stationary background noise | Compare suppression and speech quality with noisy input. |
| TC-03 | Changing engine/vehicle-like noise | Check state updates and fusion stability. |
| TC-04 | Wind-like low-frequency noise | Measure residual noise and speech preservation. |
| TC-05 | Controlled short high-energy transient | Check transient detection and speech attenuation. |
| TC-06 | Mixed stationary and impulsive noise | Evaluate mixed-state processing and artifacts. |
| TC-07 | Reference channel unavailable | Verify ANC bypass and fallback behaviour. |
| TC-08 | Poorly correlated reference | Verify reduced DSP reliance when reference quality is low. |
| TC-09 | AI model mismatch / low confidence | Check output stability and fusion fallback. |
| TC-10 | Streaming load on edge platform | Measure latency, dropped frames, processor and memory use. |

### Validation workflow

- Unit-test framing, overlap-add reconstruction, resampling, feature extraction, adaptive-filter updates, state-vector construction, fusion-weight normalization and output writing.
- Test adaptive filtering with synthetic signals where the primary/reference noise relationship is known.
- Verify that fusion weights remain within bounds, sum to one when both paths are active, and handle missing or invalid path outputs.
- Test module boundaries for consistent sample rate, frame length, hop length, numeric range and timing metadata.
- Conduct longer streaming tests for dropped frames, buffer underruns, memory growth, crashes and unstable fusion.
- Supplement objective metrics with documented listening inspections where feasible. Informal listening should not be described as a formal user study.

### Reproducibility

Each experiment should have a unique run identifier and record:

- Dataset source, license, file identifiers, noise type and mixture SNR.
- Sample rate, channel mapping, frame size, hop size and preprocessing settings.
- AI model version, adaptive-filter type, filter length, step size and fusion rule.
- Device, software versions and runtime configuration.
- Enhanced audio, metric values, processing duration, warnings and notes about observed artifacts.

The same inputs and settings should be used for baseline and proposed methods. Results should be reported across multiple clips and conditions, including variability where the sample size permits.

## 13 · Risks and mitigation

| Risk | Mitigation |
|---|---|
| Primary/reference channel misalignment | Use a synchronized interface, verify alignment with test signals and document delay compensation. |
| Reference channel is unrelated to primary noise | Monitor reference quality and bypass or reduce the adaptive path when unsuitable. |
| Model incompatibility or deployment failure | Verify sample-rate/runtime requirements early and benchmark before edge optimization. |
| Speech distortion from aggressive suppression | Compare against clean references, inspect difficult clips and tune attenuation conservatively. |
| Excessive processing latency | Profile each stage, measure high-percentile latency and minimize unnecessary copies. |
| Incompatible module frame sizes or scaling | Define and enforce a shared audio contract at module boundaries. |
| Missing input, invalid samples or model errors | Validate inputs, log failures and provide safe fallback or clear termination behaviour. |
| Fusion instability | Bound and smooth weights, handle invalid outputs and log weight trajectories. |

## 14 · Expected results

The project aims to achieve:

- Improved speech intelligibility across changing acoustic conditions.
- Reduced residual interference and improved SNR / SI-SDR compared with noisy input.
- Better perceived speech quality, assessed using PESQ where applicable.
- Reduced impact of short-duration, high-energy impulsive events without unnecessary speech removal.
- More stable enhancement through state-aware selection and fusion of AI and adaptive-DSP outputs.
- A modular processing pipeline suitable for optimization and eventual embedded edge deployment.

These are design and validation targets, not measured outcomes. Final results will depend on the selected dataset, model, hardware and experimental conditions. No numerical improvement or real-time performance claim is made until the integrated prototype has been tested.

## 15 · Literature review and research gap

| Reference | Technique / contribution | Relevance to EchoShield |
|---|---|---|
| Widrow et al. (1975), *Adaptive Noise Cancelling: Principles and Applications* | Foundational reference-based adaptive noise cancellation. | Provides the basis for reference-channel LMS/NLMS processing. |
| Valin (2018), *A Hybrid DSP/Deep Learning Approach to Real-Time Full-Band Speech Enhancement* | Combines neural networks with conventional signal processing for real-time enhancement. | Supports the hybrid AI/DSP design principle. |
| Schröter et al. (2023), *DeepFilterNet: Perceptually Motivated Real-Time Speech Enhancement* | Perceptually motivated real-time speech enhancement. | Provides a candidate AI enhancement backbone. |
| Kim et al. (2024), *Zero-Shot Test-Time Adaptation via Knowledge Distillation for Personalized Speech Denoising and Dereverberation* | Explores test-time adaptation for speech denoising and dereverberation. | Relevant to adaptation under changing acoustic conditions. |
| Grinstein et al. (2025), *Controlling the Parameterized Multi-channel Wiener Filter Using a Tiny Neural Network* | Uses a small neural network to control a parameterized multi-channel Wiener filter. | Relevant to learned control of conventional filtering. |
| Wahab et al. (2025), *Lightweight Adaptive Deep Learning for Efficient Real-Time Speech Enhancement on Edge Devices* | Addresses lightweight speech enhancement for edge execution. | Relevant to embedded efficiency and real-time constraints. |
| Jodwal et al. (2024), *Performance Analysis of Speech Enhancement Techniques* | Comparative discussion of speech-enhancement methods. | Provides context for classical filtering baselines. |

### Research gap and project contribution

The reviewed work provides foundations for adaptive cancellation, hybrid DSP/deep-learning enhancement and real-time speech processing. The proposed project contribution is the system-level coordination of acoustic-state estimation, impulse protection, parallel AI and reference-based DSP paths, confidence estimation and dynamic fusion.

The contribution is an integrated architecture and a planned validation method—not the invention of LMS, NLMS or deep speech enhancement individually, and not a claim that the proposed combination has already outperformed existing methods. Its value must be assessed through baseline comparisons and ablation experiments.

## 16 · 🚧 Current implementation status

EchoShield is currently a **partially implemented prototype**. The repository contains custom modules for several core ideas in the proposed architecture, but these modules are not yet fully connected to the normal recording and inference application flow. The full multi-microphone, real-time defence communication system should therefore not be described as complete.

### What is present in the code

| Component | Repository evidence | Status |
|---|---|---|
| DeepFilterNet-based speech enhancement | Existing DeepFilterNet model and audio-enhancement pipeline | 🟢 Present |
| Acoustic noise classification | `noise_classifier.py` — three output classes: stationary, non-stationary and impulsive | 🟢 Module implemented |
| Impulse protection | `InstantaneousImpulseLimiter` used by the custom model | 🟢 Module integrated in custom model |
| Adaptive filtering | `adaptive_dsp.py` — sub-band NLMS implementation | 🟢 Module implemented |
| AI + DSP fusion | `AdaptiveFusionController` in `deepfilternet_defense.py` | 🟡 Prototype implementation |
| Optional reference-channel input | Custom model accepts `ref_spec`; a real second-microphone capture path is not verified in the app | 🟡 Partial |
| Complete custom-model inference flow | Standard app entry points still use the regular `df.enhance.init_df()` loading path; custom `DefenseDfNet` integration is not verified | 🟡 In progress |
| Jetson / embedded deployment | No verified target-device deployment results in this repository review | ⚪ Planned / unverified |
| Full-system benchmark results | No verified completed end-to-end SNR, SI-SDR, STOI, PESQ or latency results | ⚪ Pending validation |

### Important implementation notes

- The custom defence modules exist in the source code, but their presence alone does not mean the complete system is running in the user-facing application.
- When no physical reference spectrum is supplied, the current custom model creates an internal estimated reference from the noisy input and DeepFilterNet output. This is not equivalent to capturing a synchronized second microphone.
- The current fusion controller's AI and DSP coefficients do not always sum to one. The fusion rule needs correction and testing before its output can be described as normalized reliability-aware fusion.
- Jetson Orin support, radio/headset integration, real-time performance and numerical enhancement gains remain targets for future integration and experimental validation.

### Development status at a glance

`🟢 Implemented modules` → `🟡 Integration and verification` → `⚪ Hardware deployment and evaluation`

The architecture diagram earlier in this README represents the **intended project design**. The table above describes the current code status. This distinction is intentional so that the documentation stays technically honest and easy to explain during a project review or interview.


## 17 · 🔭 Conclusion and future enhancements

EchoShield AI proposes a hybrid, acoustic-state-aware approach to speech enhancement for defence communication. By coordinating acoustic analysis, impulse protection, AI-based enhancement and reference-based adaptive DSP, the system aims to respond more intelligently to changing noise conditions than a single fixed processing method.

The state-driven fusion controller is the central integration concept: it uses information about the acoustic environment and the reliability of each processing path to combine their outputs. The design also considers latency, compute, memory and power constraints required for eventual embedded deployment. Its effectiveness will be established through controlled experiments and objective speech-quality and real-time performance evaluation.

### Future enhancements

1. **Advanced AI enhancement:** evaluate improved DeepFilterNet variants or lightweight neural architectures.
2. **Acoustic-state estimation:** improve classification and state-transition handling using representative recordings.
3. **Adaptive filtering:** explore sub-band NLMS and variable-step-size adaptive filters.
4. **Multi-microphone processing:** investigate beamforming and spatial noise suppression.
5. **Impulse protection:** improve transient detection while preserving speech details.
6. **Embedded optimization:** evaluate quantization, model compression and efficient inference on Jetson-class devices.
7. **Comprehensive evaluation:** compare classical, AI-only, DSP-only and hybrid methods across representative datasets.
8. **Communication integration:** investigate suitable digital radio, headset and intercom interfaces, subject to security and hardware requirements.
9. **Model adaptation:** evaluate adaptation to vehicle, aircraft, wind and other operational noise conditions.
10. **Power-efficient processing:** optimize the pipeline for low latency and resource-constrained edge devices.

## 18 · 📖 Abbreviations

| Abbreviation | Meaning |
|---|---|
| AI | Artificial Intelligence |
| ANC | Adaptive Noise Cancellation |
| CPU / GPU | Central Processing Unit / Graphics Processing Unit |
| DSP | Digital Signal Processing |
| ERB | Equivalent Rectangular Bandwidth |
| FFI | Foreign Function Interface |
| LMS | Least Mean Squares |
| NLMS | Normalized Least Mean Squares |
| PESQ | Perceptual Evaluation of Speech Quality |
| SI-SDR | Scale-Invariant Signal-to-Distortion Ratio |
| SI-SNR | Scale-Invariant Signal-to-Noise Ratio |
| SNR | Signal-to-Noise Ratio |
| STOI | Short-Time Objective Intelligibility |
| STFT | Short-Time Fourier Transform |

## 19 · 📚 References

1. Widrow, B. et al. (1975). *Adaptive Noise Cancelling: Principles and Applications.* Proceedings of the IEEE, 63(12), 1692–1716.
2. Valin, J. (2018). *A Hybrid DSP/Deep Learning Approach to Real-Time Full-Band Speech Enhancement.* IEEE MMSP 2018.
3. Schröter, H. et al. (2023). *DeepFilterNet: Perceptually Motivated Real-Time Speech Enhancement.* Interspeech 2023.
4. Kim, S. et al. (2024). *Zero-Shot Test-Time Adaptation via Knowledge Distillation for Personalized Speech Denoising and Dereverberation.* The Journal of the Acoustical Society of America, 155(2), 1353–1367.
5. Grinstein, E. et al. (2025). *Controlling the Parameterized Multi-channel Wiener Filter Using a Tiny Neural Network.* IEEE WASPAA 2025.
6. Wahab, F. E. et al. (2025). *Lightweight Adaptive Deep Learning for Efficient Real-Time Speech Enhancement on Edge Devices.* IEEE Transactions on Consumer Electronics, 71(4), 12086–12095.
7. Jodwal et al. (2024). *Performance Analysis of Speech Enhancement Techniques.*

*Verify final bibliographic metadata, page numbers and DOI links against the original publications before using this list in a formal academic submission.*

---

<div align="center">

**ECHOSHIELD AI**

*Clearer speech. Smarter acoustic awareness. Stronger communication.*

<sub>Team Echo Shield · India–Japan Hackathon 2026 Finalist · MLRITM</sub>

</div>
