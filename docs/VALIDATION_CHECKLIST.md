# Validation checklist

Complete these checks before publishing model metrics or describing the model as validated.

## Data and labels
- [ ] Confirm how PTB-XL annotation fields are parsed.
- [ ] Distinguish missing annotations from confirmed clean recordings.
- [ ] Document the exact definition of the target label.
- [ ] Check class balance and label counts.

## Splitting and leakage
- [ ] Document the train, validation, and test split.
- [ ] Confirm patient-level separation where patient identifiers are available.
- [ ] Fit scalers, feature selectors, thresholds, and model choices on training data only.
- [ ] Keep the test partition untouched until final evaluation.

## Signal processing
- [ ] Confirm the sampling frequency for every record.
- [ ] Check filter cutoff frequencies against the Nyquist limit.
- [ ] Do not apply a 50 Hz notch at a 100 Hz sampling rate.
- [ ] Compare waveform morphology before and after filtering.
- [ ] Document filter order, cutoffs, and edge handling.

## Evaluation
- [ ] Report class-wise precision, recall, and F1.
- [ ] Include a confusion matrix and ROC-AUC where appropriate.
- [ ] Compare against a simple baseline.
- [ ] Report the test-set size and class distribution.
- [ ] Do not select preprocessing based only on the model's predicted artifact probability.

## Repository hygiene
- [ ] Remove all tokens, passwords, and credential-bearing URLs.
- [ ] Clear notebook outputs before committing.
- [ ] Exclude raw ECG data and private files.
- [ ] Ensure the notebook runs from a documented clean environment.
