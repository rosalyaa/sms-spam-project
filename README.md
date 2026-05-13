# SMS Spam Detection Using NLP

## Project Overview

This project focuses on detecting spam SMS messages using Natural Language Processing (NLP) and Machine Learning techniques.

The goal of the project is to convert unstructured text messages into structured cleaned data and classify them as spam or ham (normal message).

---

## Dataset Used

- SMS Spam Collection Dataset
- Source: Kaggle

---

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Workflow

1. Data Collection
2. Data Cleaning
3. Text Preprocessing
4. Feature Extraction
5. Model Training
6. Prediction and Evaluation

---

## Preprocessing Steps

The following preprocessing techniques were applied:

- Removed missing values
- Removed duplicate messages
- Converted text to lowercase
- Removed punctuation and special characters
- Removed extra spaces
- Structured unstructured SMS text data

---

## Machine Learning Model

The following techniques were used:

- CountVectorizer
- Logistic Regression

---

## Data Visualization

Graphs created in this project include:

- Spam vs Ham Distribution
- Most Common Words
- Message Distribution Graphs

---

## Model Accuracy

The model achieved approximately:

```text
97% Accuracy
```

(Your accuracy may vary depending on preprocessing and dataset version.)

---

## Sample Predictions

| Message | Prediction |
|---|---|
| Congratulations! You won a free iPhone | Spam |
| Are you coming to class tomorrow? | Ham |

---

## Project Structure

sms-spam-project/
│
├── data/
│   ├── raw/
│   └── cleaned/
│       └── cleaned_spam.csv
│
├── images/
├── spam_detection.ipynb
├── README.md

---

## Future Improvements

- Use TF-IDF Vectorizer
- Try Naive Bayes classifier
- Improve preprocessing pipeline
- Deploy model using Flask or Streamlit

---

## Conclusion

This project demonstrates how NLP and Machine Learning can be used to classify SMS messages into spam and non-spam categories using text preprocessing and supervised learning techniques.