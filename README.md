# Clinical tabular neural network

A small PyTorch neural network that predicts coronary stenosis (yes/no) from five clinical variables: age, sex, LDL, smoking and diabetes. It is compared with logistic regression on held-out patients.

**The data are simulated.** This is a demonstration of the workflow, and the results say nothing about real patients.

## What the notebook covers

- Simulating a cohort of 800 patients (600 training, 200 test)
- Scaling with training-set statistics only, to avoid data leakage
- Training a network with one hidden layer (57 parameters)
- Evaluating it against a majority-class baseline and logistic regression

## Results

| Model | Test accuracy |
|---|---|
| Majority class | 50.0% |
| Logistic regression | 67.5% |
| Neural network | 69.5% |

The difference between the network and logistic regression is 4 of 200 test patients, too small to conclude that the network is better.

## How to run

[Open the notebook in Google Colab](https://colab.research.google.com/github/lidaprogramer/clinical-tabular-neural-network/blob/main/clinical_tabular_neural_network.ipynb) and choose Runtime > Run all. No GPU is needed.

To run it locally:

```bash
pip install torch scikit-learn numpy pandas matplotlib jupyter
jupyter notebook clinical_tabular_neural_network.ipynb
```

Results may differ slightly between PyTorch versions.

## Limitations

Simulated data, a single train/test split, and accuracy as the only metric. A clinical study would also need discrimination (AUC), calibration, confidence intervals and external validation.
