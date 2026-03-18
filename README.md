❤️ Heart Disease Prediction using Decision Tree
📌 Overview

This project uses a Decision Tree Machine Learning algorithm to predict whether a person is likely to have heart disease based on medical attributes.

The model analyzes patient data and provides predictions that can assist in early diagnosis and healthcare decision-making.

🚀 Features

Data preprocessing and cleaning

Handling missing values

Feature selection

Decision Tree model training

Model evaluation and visualization

Easy interpretability of results

🛠️ Technologies Used

Python

NumPy

Pandas

Matplotlib / Seaborn

Scikit-learn

📂 Dataset

The dataset includes important medical features such as:

👤 Age

🚻 Sex

💓 Chest Pain Type

🩺 Resting Blood Pressure

🧪 Cholesterol Level

⚡ Fasting Blood Sugar

📊 Maximum Heart Rate Achieved

📉 ST Depression

🎯 Target (0 = No Disease, 1 = Disease)

(You can mention dataset source like Kaggle if used)

🌳 Model Explanation

The Decision Tree algorithm splits the dataset based on feature values to classify whether a patient has heart disease.

It uses Gini Index to determine the best split:

𝐺
𝑖
𝑛
𝑖
=
1
−
∑
(
𝑝
𝑖
)
2
Gini=1−∑(p
i
	​

)
2

Where:

𝑝
𝑖
p
i
	​

 = probability of each class
