# breast cancer detection using machine learning

a machine learning classification project using the breast cancer wisconsin dataset to predict whether a tumor is **malignant** or **benign**.

the project explores the basic machine learning workflow, from loading and preparing a real-world dataset to training a classification model, evaluating its performance, and making predictions.

> **note:** this project is for learning and experimentation only. it is not intended for medical diagnosis or clinical use.

## what this project does

the model uses measurements describing characteristics of breast tumor cells to classify observations into two categories:

* **0 → malignant (cancerous)**
* **1 → benign (non-cancerous)**

the project follows a simple machine learning pipeline:

```text
dataset
   ↓
feature / target separation
   ↓
train-test split
   ↓
model training
   ↓
prediction
   ↓
evaluation
```

## dataset

the project uses the **breast cancer wisconsin dataset** available through `sklearn.datasets`.

* **samples:** 569
* **features:** 30
* **task:** binary classification
* **target:** malignant or benign

the features contain numerical measurements describing characteristics of cell nuclei from breast tissue samples.

## model

the project uses **Gaussian Naive Bayes (`GaussianNB`)** as the classification model.

the model is trained using 80% of the dataset and evaluated on the remaining 20%.

```python
test_size=0.2
random_state=42
```

## result

the model achieved an accuracy of approximately:

**97.37%**

on the test set.

accuracy is used here as a basic measure of model performance and should not be interpreted as evidence of clinical reliability.

## tools & libraries

* **python**
* **pandas** — data handling
* **scikit-learn** — dataset, model training, data splitting, and evaluation
* **google colab** — development environment

## how to run

1. open `breast_cancer_prediction.ipynb`
2. open the notebook in **Google Colab**
3. run the cells from top to bottom
4. view the dataset, model training output, evaluation result, and example prediction

## what i learned

through this project, i practiced:

* working with a real world dataset
* separating features and target variables
* splitting data into training and testing sets
* training a classification model
* making predictions using a trained model
* evaluating basic model performance
* documenting an ML project on GitHub

## limitations

this is a small educational machine learning project using a single dataset and a single classification algorithm.

the evaluation is limited to accuracy, and the model has not been validated for real world or clinical use.


