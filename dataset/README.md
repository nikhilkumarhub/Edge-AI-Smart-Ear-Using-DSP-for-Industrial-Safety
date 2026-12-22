# Dataset

The project presentation reports a dataset containing **8 minutes 30 seconds** of audio, split into two classes:

- `GOOD/` — normal motor operation.
- `BROKEN/` — faulty motor operation.

It reports 850 feature windows. The original WAV files were not included in the shared repository materials, so this directory intentionally contains no fabricated sample data.

## Recommended organization

```text
dataset/
├── GOOD/
│   └── *.wav
├── BROKEN/
│   └── *.wav
└── manifest.csv
```

## Manifest fields

For each recording, document filename and label; motor identifier; operating speed and load if known; microphone placement and distance; sample rate, channel count and bit depth; duration; date/session identifier; and background-noise/fault notes.

Keep recordings from the same physical session together when creating train/validation/test splits. Avoid placing adjacent windows from one recording in both training and test sets, as that can inflate evaluation performance.

## Privacy and size

Do not commit large recordings or recordings containing speech without checking consent and repository size. Consider Git LFS or a documented external dataset location for large audio files. Never commit private credentials or personal data.
