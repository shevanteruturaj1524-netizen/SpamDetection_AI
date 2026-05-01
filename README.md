# 📩 Spam Message Classification using Machine Learning

This project demonstrates a simple Natural Language Processing (NLP) pipeline to classify messages as **Spam** or **Not Spam** using Python and Scikit-learn.

---

## 🎯 Objective

To build a machine learning model that can automatically detect whether a message is spam or not using text classification techniques.

---

## 🧠 Concepts Covered

* Data Preparation using Pandas
* Train-Test Split
* Text Feature Extraction (Bag of Words)
* Naive Bayes Classification
* Model Evaluation (Accuracy, Precision, Recall, F1-score)
* Real-time User Input Prediction

---

## 📊 Dataset

* Custom dataset created manually
* Total samples: **100 messages**

  * 50 Spam messages
  * 50 Not Spam messages

---

## ⚙️ Technologies Used

* Python 🐍
* Pandas
* Scikit-learn

---

## 🔄 Workflow

1. **Data Creation**

   * Messages labeled as spam (1) or not spam (0)

2. **Data Preprocessing**

   * Convert text data into numerical format using `CountVectorizer`
   * Remove stop words (common words like "the", "is", etc.)

3. **Train-Test Split**

   * 80% training data
   * 20% testing data

4. **Model Training**

   * Algorithm used: **Multinomial Naive Bayes**

5. **Model Evaluation**

   * Accuracy Score
   * Classification Report

6. **User Interaction**

   * Accepts custom message input
   * Predicts whether it is Spam or Not Spam

---

## 📈 Output Example

```
Accuracy: 1.0

precision    recall  f1-score   support
0       1.00      1.00      1.00         8
1       1.00      1.00      1.00        12
```

---

## ▶️ How to Run

1. Install required libraries:

   ```bash
   pip install pandas scikit-learn
   ```

2. Run the notebook or Python script:

   ```bash
   jupyter notebook
   ```

3. Execute all cells

4. Enter custom messages:

   ```
   Enter your message: Win a free iPhone
   Result: SPAM 🚫
   ```

---

## 💡 Example Inputs

| Message                 | Prediction |
| ----------------------- | ---------- |
| "Win a free iPhone now" | Spam 🚫    |
| "Let's meet tomorrow"   | Not Spam ✅ |

---

## 🚀 Features

* Simple and easy-to-understand implementation
* Real-time prediction using user input
* Lightweight model (fast execution)
* Beginner-friendly NLP project

---

## 📌 Limitations

* Uses a small custom dataset
* May not generalize well to real-world data
* No advanced preprocessing (stemming, lemmatization, etc.)

---

## 🔮 Future Improvements

* Use larger real-world datasets
* Apply TF-IDF instead of CountVectorizer
* Try advanced models (Logistic Regression, SVM, Deep Learning)
* Deploy as a web app using Flask

---

## 👨‍💻 Author

*Ruturaj Shevante*

---

## 📄 License

This project is for educational purposes only.
