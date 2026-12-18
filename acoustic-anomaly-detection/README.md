# Acoustic Anomaly Detection for Predictive Maintenance

An unsupervised autoencoder that detects machine faults from sound alone. It is trained only on a healthy machine, so it needs no fault labels, and it uses a feature pipeline designed to run one frame at a time on embedded hardware.

Built by team **Dihgu Kaka Ki Chai** for an Arduino UNO Q edge-AI challenge (Aug 2026).

📄 **[Read the technical report (PDF)](docs/Acoustic_Anomaly_Detection_Report.pdf)**

## Results

| Measurement | Result |
|---|---|
| MIMII pump benchmark (id_00, 6 dB) | **0.91 AUC**, in line with the published baseline |
| Live hardware test, steady-state false alarms | **0.7%** of decision windows |
| Detection / recovery latency (live) | 3.4 s / 1.7 s |
| Inference cost | 0.086 ms per decision (0.27% of one core) |

The live test ran MIMII pump audio through a loudspeaker, captured it with an INMP441 MEMS microphone on an ESP32, and streamed it over UART to the Arduino UNO Q, which ran feature extraction, inference and alarm logic.

## Key findings

- **Adaptive normalisation silently inverts detection.** A per-band moving average adapts to sustained faults and subtracts them away, dropping AUC to 0.26. A frozen offset, set once at commissioning, fixes this and is still streamable.
- **Thresholds calibrated on training data are badly optimistic.** The trainer's threshold produced 84% false alarms on genuinely held-out healthy audio; recalibrating on held-out data brought this to 0%.
- **Detection is spectral, not loudness.** Faulty clips were 3.9 dB louder, but level-matching them left AUC unchanged.
- **The rig needs a warm-up.** A reversed-order run showed that elevated scores in the first ~7 minutes come from the signal chain, not the audio.

## System

```
Machine audio → INMP441 (I²S, 16 kHz) → ESP32 (capture, 16-bit) → UART 921600 baud
             → Arduino UNO Q (64-band log-mel × 5 frames → autoencoder 320-64-64-8-64-64-320 → alarm latch)
```

Section 3.2 of the report explains why capture runs on an ESP32 rather than the UNO Q's STM32U585: its I²S-capable SAI pins sit on a mixed-voltage board-to-board connector that can't be reached without a carrier board.

## Team

Achyuth · Arihant Randhawa · Diganta Das · Nirja Parhi

**My role (Arihant):** proposed the project as an offshoot of my speech-denoising work, oversaw data collection and hardware testing on the loudspeaker replay rig, and wrote the technical report.
