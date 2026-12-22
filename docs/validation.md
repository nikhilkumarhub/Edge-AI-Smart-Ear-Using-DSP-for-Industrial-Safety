# Validation and reported results

This document transcribes evaluation details reported in the project presentation and poster. Raw recordings, model export and test scripts are not currently included, so the figures are not independently reproducible from this repository yet.

## Dataset and feature analysis

- Reported dataset duration: **8 minutes 30 seconds**.
- Labels: **GOOD** and **BROKEN**.
- Reported number of feature windows: **850**.
- Edge Impulse feature explorer screenshots show the two classes occupying distinguishable regions in the displayed feature space.
- MFCC visualizations are included in the presentation; MFCC features represent changes in the machine's acoustic characteristics.

## Reported on-device metrics

| Metric | Value shown in presentation |
|---|---:|
| MFCC processing time | 561 ms |
| Inference time | 4 ms |
| Peak RAM usage during inference | 12.5 KB |
| Flash usage | 45.7 KB |

The 561 ms MFCC processing figure is a separate processing measurement and should not be conflated with the 4 ms model inference time.

## Mixed recording test

The presentation describes a mixed input containing approximately 3 seconds of GOOD motor sound followed by 3 seconds of BROKEN motor sound. The prediction timeline shows a transition around 2.5 seconds.

## Physical motor test

The presentation reports a one-minute test on a physical motor in the Electrical Department laboratory, with 155 MFCC frames analyzed. It reports that classified samples aligned with the trained feature clusters and that no major drift or misalignment was observed.

## What is needed for reproducibility

To independently verify these results, add:

- Original GOOD and BROKEN audio recordings, or a documented source and access procedure.
- Dataset manifest with sample rate, duration, recording conditions and labels.
- Edge Impulse project configuration and exported model library (subject to its license).
- Firmware revision and exact ESP32 board details.
- Test scripts/logs and raw serial output.
- A repeatable measurement procedure for latency, RAM and flash.
- Confusion matrix, per-class precision/recall, false-positive rate and test-set details.

Do not describe the reported values as a validated accuracy percentage: the shared slides do not provide a complete confusion matrix or a clearly specified held-out test protocol.
