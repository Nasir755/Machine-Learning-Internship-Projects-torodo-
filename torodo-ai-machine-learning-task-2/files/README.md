# Task 2: Loom Fault Classifier from Vibration Data

Classifies 2-second loom vibration recordings as `normal`, `bearing_wear`, `belt_slip` or `misalignment`. 201 usable recordings; data is synthetic.

## Results (random forest)

| Method | Macro-F1 | Spread (std) |
|---|---|---|
| Baseline: always `normal` (loom folds) | 0.190 | 0.010 |
| Scheme A: shuffled 5-fold | 0.963 | 0.046 |
| Scheme B: grouped by loom, 4-fold | **0.952** | 0.044 |

Scheme B got 97.0% accuracy (6 wrong of 201).

![Confusion matrix](confusion_matrix.png)

## Most important features

1. **Energy at 500-1000 Hz:** worn bearings make sharp, fast bursts with high frequencies.
2. **Running speed (strongest 5-40 Hz peak):** belt slip can lower it; misalignment moves the strongest peak to about 20 Hz, twice the beat.
3. **Spectral centroid:** shows whether vibration is mostly slow shaking or fast ringing.

## Why A and B differ

Scheme A can put recordings of the same loom in both training and testing, so the model may recognise the loom itself. Scheme B tests only on unseen looms. The engineer should believe **B**, because the mill will use the model on new looms. Here the gap is small (0.011), smaller than the spread between folds, so it is weak evidence.

## Confusions and a fix

Mistakes are mostly faults called `normal`: belt slip (3), bearing wear (2), misalignment (1). For belt slip, add a feature for how much the time between beats wanders.

## Limitation

One month of short, hand-held recordings, labelled by a technician's judgement, with few looms per fault. Real performance may be lower.

## Files

`Task2_Loom_Fault_Classifier.ipynb`, `features.csv`, `cleaning_log.md`, `uninspected_predictions.csv`, `error_review.md`.
