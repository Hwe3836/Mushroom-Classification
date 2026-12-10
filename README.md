# Mushroom Classification
Harrison Eilers — DATA 3402

This project compares logistic regression and a decision tree for edible-versus-poisonous mushroom classification using the [Kaggle mushroom challenge](https://www.kaggle.com/competitions/playground-series-s4e8).

## Overview

The decision tree reached 98.36% accuracy and an MCC of 0.9669 on my local test set. This project uses data from Kaggle’s Binary Prediction of Poisonous Mushrooms competition. The goal is to predict whether a mushroom is edible or poisonous using characteristics such as cap shape, gill color, and stem measurements. I explored the data, handled missing values and rare categories, and compared logistic regression with a decision tree. I chose the decision tree based on its validation results. After training a separate copy on all the labeled data, I submitted its predictions to Kaggle and received a public MCC of 0.94786 and a private MCC of 0.94840. The top leaderboard score on kaggle was 0.98537. My private score was 0.03697 below the top leaderboard MCC, which shows I still had strong results but leaves room for improvement.

## Summary of Work Done

### Data

The labeled dataset contains 3,116,945 rows and 22 columns, including 20 input features, an ID column, and the target column. 3 input features are numerical and 17 are categorical. The target uses e for edible mushrooms and p for poisonous mushrooms. About 54.71% of the examples are poisonous and 45.29% are edible.

I used 1,870,167 rows for training, 623,389 for validation, and 623,389 for testing. Each split kept similar proportions of edible and poisonous mushrooms. Kaggle provided another 2,077,964 rows without labels for the competition submission.

#### Preprocessing and Cleaning

I removed the ID column from the model inputs and encoded edible as 0 and poisonous as 1. Missing numerical values were filled with training medians, and numerical features were standardized. Missing categorical values were labeled “Missing.” I used one-hot encoding and grouped categories appearing fewer than 100 times in the training data. This increased the number of input columns from 20 to 144.

Some categories contained unusual entries, and several columns had many missing values. I kept these columns and handled them through preprocessing rather than dropping large amounts of data. I also kept extreme numerical measurements because their size alone did not establish that they were errors. All preprocessing was fitted using only the training data during model evaluation.

#### Data Visualization

I compared cap diameter, stem height, and stem width using a pair plot of 5,000 randomly selected mushrooms. The edible and poisonous mushrooms overlapped considerably, so these measurements did not clearly separate the classes on their own.
![Pair plot comparing mushroom measurements](images/Pair_plot.png)

Categorical comparisons showed other useful differences. Cap-shape category b appeared in 14.44% of poisonous mushrooms but only 5.12% of edible mushrooms. Gill-color category w was more common among edible mushrooms, while category n was more common among poisonous mushrooms.

| Feature | Category | % of edible mushrooms | % of poisonous mushrooms |
| --- | --- | ---: | ---: |
| Cap shape | b | 5.12% | 14.44% |
| Gill color | w | 37.72% | 23.40% |
| Gill color | n | 10.98% | 22.78% |

These percentages show how common each category was within each class.


### Problem Formulation

The inputs were 20 mushroom characteristics, and the output was a binary prediction: edible or poisonous. I compared logistic regression as a baseline with a decision tree that could capture more complex relationships between features.

Logistic regression used a maximum of 1,000 iterations. The decision tree used a maximum depth of 15 and required at least 20 samples per leaf. I kept these settings fixed and chose between the models using validation performance.

### Training

I trained both models in Google Colab using scikit-learn pipelines. Training took about 1.2 minutes for logistic regression and 2.8 minutes for the decision tree, including preprocessing. Both models used the same training and validation splits.

Missing values and unusual category entries were the main preparation challenges. The pipeline handled missing values and grouped rare categories without learning preprocessing settings from the validation or test data.

After choosing and evaluating the decision tree, I trained a separate copy on all 3,116,945 labeled rows for the Kaggle submission. This took about 4.9 minutes.

### Performance Comparison

I used accuracy, precision, recall, F1, ROC AUC, and Matthews correlation coefficient (MCC). MCC is the competition metric and considers all four outcomes in the confusion matrix. A value of 1 indicates perfect predictions, while 0 indicates no correlation between predictions and actual labels.

The table below compares validation results. Precision, recall, and F1 refer to poisonous mushrooms.

| Model | Accuracy | Precision | Recall | F1 | ROC AUC | MCC |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Logistic regression | 0.8508 | 0.8678 | 0.8581 | 0.8629 | 0.9268 | 0.6994 |
| Decision tree | 0.9837 | 0.9852 | 0.9850 | 0.9851 | 0.9919 | 0.9671 |

I chose the decision tree because it performed better on every validation metric. On the local test set, it reached 98.36% accuracy, a ROC AUC of 0.9917, and an MCC of 0.9669. It correctly identified 98.46% of poisonous mushrooms.
![Decision tree confusion matrix](images/Confusion_matrix.png)

The tree correctly classified most mushrooms, but it still labeled 5,244 poisonous mushrooms as edible.

The final model received a public Kaggle MCC of 0.94786 and a private MCC of 0.94840. These scores were lower than the local test MCC. The Kaggle model was retrained on all labeled data, so these results also come from a different fitted model.

### Conclusions

I found the decision tree performed better than logistic regression on every validation metric. Its local test accuracy was 98.36%, and its Kaggle private MCC was 0.94840. But it still labeled 5,244 poisonous mushrooms as edible in the local test set. I dont think this model should be used to decide whether a real mushroom is safe to eat.

### Future Work

I would try other classifiers, such as random forests or boosted trees, and compare their validation results. I would also investigate unusual category values more closely and repeat the evaluation with different splits to see how consistent the results are.

## How to Reproduce Results

Open the Mushroom_Data_Exploration.ipynb in Google Colab. Download and extract train.csv, test.csv, and sample_submission.csv from the kaggle competition’s data page, then upload them to the Colab session.

Run the notebook cells from top to bottom. It explores the data, prepares the features, trains both models, compares validation results, and evaluates the decision tree on the local test set. It then trains a separate decision tree on all labeled data and creates submission.csv for Kaggle.

### Overview of Files in the Repository

Mushroom_Data_Exploration.ipynb contains the data exploration, preprocessing, model training, evaluation, and submission code. README.md explains the project and how to reproduce it. The raw datasets are not included in the repository though. 

### Software Setup

The notebook uses Python, pandas, NumPy, Matplotlib, and scikit-learn. It was run in Google Colab. The download cell also uses google.colab.files.

## Citations

The dataset and competition: [Kaggle: Binary Prediction of Poisonous Mushrooms](https://www.kaggle.com/competitions/playground-series-s4e8).

The models and preprocessing tools: [scikit-learn](https://scikit-learn.org/).
