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

## Visual result interpretation (team-provided screenshots)

The following observations are based on the Edge Impulse screenshots supplied by the project team:

1. **Cepstral coefficient / MFCC heatmap:** The DSP result displays cepstral coefficients over roughly one second. The colour variation across coefficient rows and time frames indicates that the audio is represented as a sequence of changing spectral-envelope features rather than raw waveform samples.
2. **Training-set data explorer:** The GOOD and BROKEN samples form two visibly separated groups in the displayed two-dimensional projection. GOOD samples cluster on the left and BROKEN samples on the right. This is evidence that the extracted features distinguish the two classes in this training-set view; it is not, by itself, proof of generalization to unseen motors or recordings.
3. **Mixed-audio prediction timeline:** The displayed table reports GOOD = 1.00 through timestamp 2,000. At 2,500, BROKEN = 0.98 and GOOD = 0.02. From 3,000 onward, BROKEN = 1.00 in the shown rows. This is consistent with the mixed recording changing from normal to faulty audio around the transition region. The timestamps are the values shown by the tool; their unit and exact relation to seconds should be confirmed from the capture configuration.
4. **MFCC classification scatter:** The displayed MFCC projection shows GOOD and BROKEN samples occupying different regions, with a small number of green classified points visible among the two groups. Those points should be checked against the confusion matrix and raw prediction logs before describing them as errors or correct classifications.

These screenshots support the qualitative claim that the selected MFCC representation separates the two recorded motor conditions and that the model responds to a GOOD-to-BROKEN transition. A rigorous performance claim still requires a held-out test set, confusion matrix, class-wise precision/recall, false-positive rate and tests across separate recording sessions.
