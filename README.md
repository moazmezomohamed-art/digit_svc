# Digit Classification with a Linear SVM

Classifies handwritten digits (0-9) using a Support Vector Machine with a linear kernel.

## Dataset
scikit-learn's built-in `digits` dataset: 1,797 samples, each an 8x8 grayscale image flattened into 64 features.

## Model
`SVC(kernel='linear')`, trained on an 80/20 train/test split (`random_state=70`).

## Result
Test accuracy: **98.89%**

## How to run
Open the notebook in Jupyter or Google Colab and run all cells. Dependencies: `scikit-learn`, `matplotlib`.

## Related projects
- [CNN with TensorFlow](https://github.com/moazmezomohamed-art/digit_tensor-flow)
- [Decision Tree](https://github.com/moazmezomohamed-art/digit_decision-tree)
