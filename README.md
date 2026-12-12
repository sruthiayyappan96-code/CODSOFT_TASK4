# 📩 CODSOFT Task 4: Spam SMS Detection

Machine learning project completed as part of my **CODSOFT Machine Learning Internship**.

## 🎯 Objective
Classify SMS messages as **spam** or **ham** (legitimate) using text classification.

## 📊 Dataset
- `spam.csv` (Kaggle SMS Spam Collection), 5,572 messages
- `v1`: label (ham or spam), `v2`: message text
- About 13% of messages are spam (imbalanced data)
- After removing duplicates, 5,169 messages remain

## 🧠 Approach
1. Load the data (`encoding="latin-1"`) and keep the two useful columns
2. Remove duplicate messages and convert labels to 0 (ham) and 1 (spam)
3. Explore the data: class balance, message length, most common words
4. Split 80% training and 20% test (stratified)
5. Convert text to numbers with **TF-IDF**
6. Train and compare three models
7. Evaluate with accuracy, precision, recall, F1-score and confusion matrices
8. Test the models on new messages

## 🤖 Models Used
| Model | Accuracy | Spam Precision | Spam Recall | Spam F1 |
|---|---|---|---|---|
| Naive Bayes | ~0.97 | ~0.99 | ~0.74 | ~0.85 |
| Logistic Regression | ~0.98 | ~0.92 | ~0.89 | ~0.90 |
| Support Vector Machine (SVM) | ~0.98 | ~0.97 | ~0.89 | ~0.92 |

*(Update these numbers with the results from your own notebook.)*

## 🔍 Key Findings
- Spam messages are longer and contain more numbers (phone numbers, prices)
- Words like *free*, *claim*, *prize* and *call* are strong spam signals
- SVM gave the best balance of precision and recall

## 🛠️ Tools & Libraries
Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter Notebook

## 📁 Files
```
CODSOFT_TASK4/
├── Spam Sms Detection.ipynb
├── spam.csv
└── README.md
```

## ▶️ How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```
Open `Spam Sms Detection.ipynb` and choose **Kernel → Restart & Run All**.

## 👤 Author
**Sruthi**
GitHub: [sruthiayyappan96-code](https://github.com/sruthiayyappan96-code)
