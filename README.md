# Protein Localization Classification

A PyTorch neural network that predicts where in the cell a protein is located, based on 8 measurements derived from its sequence.

## Result

**62.6% accuracy** on the test data, with 10 possible classes.

## Data

[Yeast, UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/110/yeast): 1,484 proteins, 8 numerical features and no missing values. The notebook downloads the data automatically.

## Method

- **Split:** 70% training and 30% testing, keeping the proportion of each class.
- **Network:** 8 inputs, hidden layers of 64, 32 and 16 neurons with ReLU, and 10 outputs.
- **Training:** 1,000 epochs with SGD (learning rate 0.15, momentum 0.9) and cross-entropy loss.
- **Reproducibility:** fixed random seeds.

## Limitations and next steps

- The classes are imbalanced, so accuracy alone is not enough: per-class F1 and a confusion matrix are still needed.
- The network has not been compared with a simpler model, such as logistic regression.
- The result comes from a single split; cross-validation is still needed.

## Usage

```bash
pip install torch pandas numpy scikit-learn ucimlrepo notebook
jupyter notebook SuperPerceptron.ipynb
```
