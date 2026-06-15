# Aerial GCP Pose Estimation

This repository contains a notebook-based solution for the aerial Ground Control Point assignment.

## Folder Structure

- `notebooks/01_eda.ipynb` - exploratory data analysis, annotation checks, sample visualizations, and marker crops
- `notebooks/02_data_preparation.ipynb` - cleaned records, train/validation split, and label metadata
- `notebooks/03_train_validate.ipynb` - multi-task heatmap model training and validation metrics
- `notebooks/04_inference_submission.ipynb` - test-set inference and `predictions.json` generation
- `eda_outputs/` - annotated image visualizations from EDA
- `marker_crops/` - cropped GCP marker examples
- `training_logs/` - data split and training history JSON files
- `models/` - saved model checkpoints
- `submission/` - final `predictions.json`

## Run Order

1. Run `notebooks/01_eda.ipynb`
2. Run `notebooks/02_data_preparation.ipynb`
3. Run `notebooks/03_train_validate.ipynb`
4. Run `notebooks/04_inference_submission.ipynb`

## Model Summary

The model is a lightweight multi-task CNN designed to run on CPU. It predicts:

- a low-resolution heatmap for GCP center localization
- a shape class for `Cross`, `Square`, or `L-Shaped`

Validation reports PCK at 10, 25, and 50 pixels, plus macro F1 for shape classification.

## Output

The inference notebook writes:

```text
submission/predictions.json
```

The JSON format matches the training labels:

```json
{
  "project/survey/gcp_id/image.JPG": {
    "mark": {
      "x": 1024.5,
      "y": 850.2
    },
    "verified_shape": "L-Shaped"
  }
}
```
