# Loom Fault Classifier from Vibration Data

## Overview
A machine learning project that classifies loom vibration recordings into four conditions: normal, bearing wear, belt slip, and misalignment.

## Dataset
- 207 usable recordings
- 201 labelled recordings
- 6 unlabelled recordings predicted
- 4 fault/operating classes
- 12 engineered numerical features

## Features
Time-domain: RMS, peak, crest factor, kurtosis, zero-crossing rate.

Frequency-domain: running speed, spectral centroid, four frequency-band energy shares, spectral flatness.

## Model
Random Forest Classifier with balanced class weights.

## Validation Results

| Validation | Macro-F1 |
|---|---:|
| GroupKFold (4 folds, grouped by loom) | 0.68 |

GroupKFold provides a more realistic estimate of performance on previously unseen looms. The model achieved 83% accuracy, but belt-slip recall was only 0.05.

## Important Features
1. Running speed (0.262)
2. Energy at 500–1000 Hz (0.143)
3. RMS vibration (0.124)

## Error Analysis
Reviewed 15 misclassified recordings using waveforms and frequency spectra. Belt-slip was the most frequent source of errors, often being classified as normal.

## Prediction
Generated predictions for all 6 unlabelled recordings in `uninspected_predictions.csv`.

## Limitations
The model struggles to identify belt-slip reliably. The dataset is limited, and results should not be used for real-world machinery safety decisions.

## Files
- `features.csv` — engineered feature dataset
- `cleaning_log.md` — data cleaning record
- `error_review.md` — misclassification review
- `uninspected_predictions.csv` — unlabelled predictions
- Notebook — complete workflow and evaluation
