# Edge Impulse model

The project uses Edge Impulse for model development and ESP32 deployment. The shared project material describes GOOD/BROKEN motor-sound classification and MFCC-based audio features.

The exported model library is not included yet. Add the actual Edge Impulse Arduino library only when its export is available and redistribution is permitted.

## Record the following model metadata

- Edge Impulse project and impulse name
- Model type and learning block
- Input sample rate, frame length and channel configuration
- DSP block and MFCC parameters
- Training/validation/test split method
- Class labels and any anomaly threshold
- Export date and library version
- Model size and target-board measurements

## Reported deployment measurements

The presentation reports 4 ms inference time, 12.5 KB peak inference RAM and 45.7 KB flash usage. These should be re-measured from the committed model and firmware before being treated as reproducible results.

Do not add API keys, project credentials or private Edge Impulse tokens to Git.
