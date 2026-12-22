# ESP32 firmware

This directory is reserved for the ESP32 application source. The original `.ino` / `.cpp` implementation and generated Edge Impulse library have not been included in the files available for this repository setup, so no placeholder firmware is presented as tested code.

## Required behavior

- Configure I²S input from the INMP441 microphone.
- Capture 16-bit mono audio at the exact frequency required by the exported model.
- Collect the number of samples required by the model's inference window.
- Run the Edge Impulse classifier.
- Print class labels and scores (and anomaly score if the selected model exposes one).
- Keep acquisition and inference timing observable for validation.

## Previously discussed I²S configuration

| Parameter | Previously discussed value |
|---|---|
| I²S port | 1 |
| Sample width | 16-bit |
| Channel | Mono, right channel |
| BCLK | GPIO 26 |
| WS / LRCLK | GPIO 32 |
| Data input | GPIO 33 |
| Buffer | 2048 samples |
| Sample frequency | `EI_CLASSIFIER_FREQUENCY` |

The generated model header name discussed previously was `Motor_new_1_inferencing.h`; confirm that this is the final export before including it. The previously discussed ×32 amplification should be validated for clipping rather than blindly reused.

## Build prerequisites

1. ESP32 Arduino core installed.
2. Edge Impulse Arduino library exported and installed.
3. Correct board selected in Arduino IDE.
4. Microphone wiring verified, including L/R channel selection and 3.3 V supply.
5. Sample frequency and buffer/window length matched to the model.

## Bring-up checklist

- [ ] Confirm I²S samples are non-zero and not saturated.
- [ ] Confirm the selected channel contains microphone audio.
- [ ] Check serial output and inference labels.
- [ ] Test with training-like GOOD and BROKEN recordings.
- [ ] Recheck gain if clipping or weak signal is observed.
- [ ] Record latency and memory measurements on the target board.
