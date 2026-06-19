# 🛒 Supermarket Sales Classification using Decision Tree

## 📌 Project Overview

This project uses a **Decision Tree Classifier** to predict whether a supermarket transaction belongs to the **High Sales** or **Low Sales** category. The target variable was created by comparing each transaction's sales amount with the median sales value, converting the problem into a binary classification task.

The project demonstrates a complete machine learning workflow, including data preprocessing, feature engineering, model training, evaluation, visualization, and model serialization.

---

## ⚙️ Process Performed

* Loaded and explored the supermarket sales dataset.
* Verified that the dataset contained no missing values.
* Created a new target column named **`High_Sales`** based on the median of the `Sales` column.
* Removed non-informative and target-related columns such as `Invoice ID`, `Date`, `Time`, `Sales`, `Tax 5%`, `cogs`, `gross income`, and `gross margin percentage`.
* Encoded categorical features using **Label Encoding**.
* Split the dataset into training and testing sets.
* Trained a **Decision Tree Classifier** with appropriate hyperparameters.
* Evaluated the model using Accuracy, Confusion Matrix, Precision, Recall, and F1-score.
* Visualized the decision tree and analyzed feature importance.
* Saved the trained model using `joblib` for future use.

---

## 📊 Model Performance

* **Algorithm:** Decision Tree Classifier
* **Accuracy:** **99%**

### Confusion Matrix

| Actual \ Predicted | Low Sales | High Sales |
| ------------------ | --------: | ---------: |
| **Low Sales**      |       100 |          0 |
| **High Sales**     |         2 |         98 |

The model achieved excellent performance with only two misclassifications on the test set, indicating strong predictive capability for this classification task.

---

## 🏁 Conclusion

The Decision Tree model successfully classified supermarket transactions into high and low sales categories with **99% accuracy**. This project provided practical experience in preprocessing, categorical encoding, feature engineering, classification modeling, evaluation, and model persistence using Python and scikit-learn. It serves as a solid demonstration of applying Decision Trees to a business-oriented dataset.
