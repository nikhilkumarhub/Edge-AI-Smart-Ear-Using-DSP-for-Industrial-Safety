# System architecture

## Functional flow

1. **Acquisition:** The INMP441 captures machine sound and sends digital audio to the ESP32 over I²S.
2. **Framing:** Firmware collects audio samples in windows compatible with the model input.
3. **DSP / feature extraction:** The documented pipeline uses filtering, FFT and MFCC features to represent the acoustic signal.
4. **Inference:** The Edge Impulse model evaluates the feature input on the ESP32.
5. **Decision:** The application reports the predicted condition as GOOD or BROKEN, with the available confidence values.
6. **Alerting:** The device can expose the result over serial; a production alert interface should be documented when its implementation is added.

## Hardware interface

| Signal | ESP32 GPIO |
|---|---:|
| I²S BCLK / SCK | 26 |
| I²S WS / LRCLK | 32 |
| I²S data input (SD) | 33 |
| Power | 3.3 V |
| Ground | GND |

The project firmware previously discussed uses I²S port 1, 16-bit mono samples, the model's `EI_CLASSIFIER_FREQUENCY`, a 2048-sample buffer and the right-channel I²S format. The exact settings must be checked against the final exported model and current firmware before use. A previously discussed ×32 software amplification factor should not be assumed optimal; gain must be validated to avoid clipping.

## Model integration

The actual generated Arduino library and its inference header are not yet committed here. Firmware must include the generated model header and use the model's declared sample frequency, frame length and classifier API rather than hard-coded assumptions.

## Deployment boundary

Audio acquisition, feature processing and inference are intended to execute locally on the ESP32. Edge Impulse Studio is used for model development and export; cloud access is not required for runtime inference after deployment.

## Known gaps

- Firmware source and exact model export are not present yet.
- Model training configuration and train/test split are not documented in the shared material.
- No automated build or hardware-in-the-loop test is configured.
- Alert behavior beyond serial prediction output needs source-level confirmation.
