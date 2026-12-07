# CMP-6026A Audiovisual Processing

Speaker-dependent audio-visual speech recognition of 20 words in clean and noisy conditions.

## Contents
- `AVSR_speech_recognition.ipynb`: full pipeline (data labelling, feature extraction, visual-only, noise corruption, audio-visual recognition)
- `figures/`: output plots and results table

## Pipeline
1. Data collection and labelling
2. Feature extraction: MFCC (audio), mouth ROI with DCT/PCA and lip shape (visual)
3. Visual-only recognition
4. Noise corruption (white, pink, brown at multiple SNRs)
5. Audio-visual recognition (early and late integration)

## Tools
Python, OpenCV, scikit-image, TensorFlow, MediaPipe (mouth ROI cropping only)

## Run
1. Place the `visual/` data folder next to the notebook
2. Set `SPEAKERS` and `WORDS` in the config cell
3. Run all cells top to bottom
