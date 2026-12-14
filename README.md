# ECG Signal Quality Assessment using Machine Learning

An educational project exploring signal-quality assessment for 12-lead ECG recordings using the PTB-XL dataset.

**Status:** Development and validation in progress. No model-performance claims are published until the evaluation pipeline has been checked.

## Objective

Explore signal-derived features for identifying ECG recordings with dataset-annotated signal artifacts. This is not a clinical diagnostic tool.

## Planned workflow

1. Load ECG recordings and metadata from PTB-XL.
2. Extract signal-quality features.
3. Compare preprocessing approaches.
4. Train a Random Forest baseline with leakage-aware data splitting.
5. Evaluate on a held-out test partition and document limitations.

## Dataset

Use the publicly available PTB-XL dataset from PhysioNet. Follow its access and citation requirements. Raw ECG data is not included in this repository.

## Validation requirements

- Describe the target as dataset-annotated artifact detection. Missing artifact annotations do not prove a recording is clean.
- Treat heuristic features such as high-frequency energy as imperfect indicators, not definitive quality measurements.
- Fit and select features, filters, thresholds, and models using training/validation data only. Keep the test set held out.
- Check patient-level split integrity where patient identifiers are available.
- Respect the sampling frequency and Nyquist limit when designing filters. A 50 Hz notch is not suitable at 100 Hz sampling.
- Check that preprocessing preserves ECG waveform morphology.

## Repository status

The original notebook is being reviewed for credential removal, output clearing, and reproducibility before it is committed. The notebook and final source modules will be added after those checks.

## Environment

Install the dependencies with:

```bash
pip install -r requirements.txt
```

## Limitations

This is an exploratory student project. It has not been clinically validated and should not be used for medical decisions.

## License

No license has been selected. Until one is added, reuse and redistribution are not granted by default.
