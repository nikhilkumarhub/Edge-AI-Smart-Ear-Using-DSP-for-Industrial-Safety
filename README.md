# Edge-AI Smart Ear Using DSP for Industrial Safety

An ESP32-based acoustic monitoring prototype that uses digital signal processing (DSP) and an Edge Impulse machine-learning model to distinguish normal (**GOOD**) and faulty (**BROKEN**) motor sounds locally.

> **Project status:** This repository is being populated from the project poster, presentation and previously shared implementation notes. Firmware source, the exported Edge Impulse model, raw audio data and reproducible build files still need to be added. Reported evaluation figures below are not independently reproduced by this repository.

## Project overview

Industrial motors can develop mechanical faults that change their acoustic signatures. Continuous manual inspection is slow, while cloud-based monitoring adds network dependence and latency. Smart Ear explores a low-cost, offline approach: capture machine audio, extract useful acoustic features, and classify the machine condition on an ESP32.

**Processing pipeline**

`INMP441 microphone → ESP32 I²S audio capture → DSP / MFCC features → Edge Impulse inference → GOOD / BROKEN result`

The intended deployment runs inference on the ESP32 without requiring cloud connectivity.

## Hardware

| Component | Purpose |
|---|---|
| ESP32 development board | Audio capture and on-device inference |
| INMP441 I²S microphone | Digital machine-audio input |
| USB cable | Programming and serial monitoring |
| Breadboard and jumper wires | Prototype wiring |

### Microphone connections

The project presentation documents these ESP32 connections:

| INMP441 signal | ESP32 GPIO |
|---|---:|
| SCK / BCLK | GPIO 26 |
| WS / LRCLK | GPIO 32 |
| SD / DATA | GPIO 33 |
| GND | GND |
| VDD | 3.3 V |

Tie the L/R channel-select pin to the level required by the selected I²S channel configuration. Verify the actual board and microphone module pin labels before powering the circuit.

## Software and tools

- Arduino IDE (ESP-IDF was also listed as a development environment)
- Edge Impulse Studio and its ESP32-compatible Arduino deployment library
- DSP concepts: filtering, FFT and MFCC feature extraction
- C/C++ for ESP32 firmware

## Results and validation

Detailed observations from the supplied Edge Impulse MFCC, training-set explorer and mixed-audio prediction screenshots are recorded in [docs/validation.md](docs/validation.md).

## Reported project results

The project presentation and poster report:

| Measurement | Reported value |
|---|---:|
| Dataset duration | 8 min 30 s |
| Classes | GOOD and BROKEN |
| Feature windows | 850 |
| MFCC processing time | 561 ms |
| Inference time | 4 ms |
| Peak RAM during inference | 12.5 KB |
| Flash usage | 45.7 KB |
| Physical motor test | 1 minute, 155 MFCC frames |

The team-provided Edge Impulse screenshots show visibly separated GOOD/BROKEN feature clusters, cepstral-coefficient (MFCC) features, and a mixed recording whose prediction changes from GOOD to BROKEN around the transition. The displayed timeline gives GOOD = 1.00 through timestamp 2,000, then BROKEN = 0.98 at 2,500 and BROKEN = 1.00 from 3,000 onward. These are qualitative project results; see [visual result interpretation](docs/validation.md#visual-result-interpretation).

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   └── validation.md
├── firmware/
│   └── README.md
├── model/
│   └── README.md
├── dataset/
│   └── README.md
├── images/
│   └── README.md
└── .gitignore
```

## Getting started

1. Install Arduino IDE and the ESP32 board support package.
2. Connect the INMP441 microphone using the GPIO mapping above.
3. Export the trained Edge Impulse model as an Arduino library.
4. Add the exported library to the project and place the firmware source in `firmware/`.
5. Configure the I²S sample rate and frame length to match the model's input requirements.
6. Build and flash the firmware, then open Serial Monitor to inspect the predicted class and confidence.
7. Validate using separate normal and faulty recordings before testing on a physical motor.

The exact sample rate, model-generated header name, window size and inference settings must match the actual Edge Impulse export; they are intentionally not guessed here.

## Team

RV College of Engineering, Bengaluru — Electronics

- Aryan Dhaked — 1RV24ET009
- Aditya Narayan Tiwari — 1RV24ET005
- Aman Soni — 1RV24EC021
- Nikhil Kumar — 1RV24EC136

## References

1. T.-T.-H. Le, A. A. Adiputra, J. Yun, and H. Kim, “Anomaly Detection in Industrial Machine Sounds Using High-Frequency Features and Gate Recurrent Unit Networks,” *IEEE Access*, 2025. https://doi.org/10.1109/ACCESS.2025.3565812
2. J. Yan et al., “Transformer and Graph Convolution-Based Unsupervised Detection of Machine Anomalous Sound Under Domain Shifts,” *IEEE Transactions on Emerging Topics in Computational Intelligence*, 2024. https://doi.org/10.1109/TETCI.2024.3377728
3. A. N. Alzahrani and M. A. Alqahtani, “Anomalous Sound Detection for Industrial Machines Using Acoustical Features Related to Timbral Metrics,” *IEEE Access*, 2023. https://doi.org/10.1109/ACCESS.2023.3294334

## Scope and limitations

This prototype demonstrates acoustic classification for the tested GOOD/BROKEN motor conditions. Performance can change with microphone placement, motor type, speed, load, background noise and differences between training and deployment environments. It should not be used as a certified industrial safety system without broader validation.

## License

No license has been added yet. Until a license is chosen, reuse and redistribution are not automatically granted.
