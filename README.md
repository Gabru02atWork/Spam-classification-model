# 📱 SMS Spam Detection

A machine learning-based system to classify SMS messages as either **Spam** or **Ham (not spam)**. The model uses Natural Language Processing (NLP) techniques to preprocess text data and various classifiers to achieve high accuracy in spam detection.

## 🚀 Features

- **Text Preprocessing**: 
  - Lowercasing
  - Tokenization
  - Stopword removal
  - Stemming (PorterStemmer)
- **Feature Extraction**: TF-IDF Vectorization
- **Multiple Classifiers**: Naive Bayes, Logistic Regression, SVM, Random Forest, and more
- **Performance Evaluation**: Accuracy, Precision, and Confusion Matrix
- **Data Visualization**: Word clouds, bar charts, correlation heatmaps

## 📊 Dataset

The dataset used is the [SMS Spam Collection](https://archive.ics.uci.edu/ml/datasets/sms+spam+collection), which contains 5,572 SMS messages labeled as spam or ham. After removing duplicates, 5,169 messages remain.

## 🛠️ Technologies Used

- Python 3.x
- Pandas & NumPy
- Scikit-learn
- NLTK
- Matplotlib & Seaborn
- WordCloud

## 📈 Model Performance

| Model | Accuracy | Precision |
|-------|----------|-----------|
| Bernoulli Naive Bayes | **97.88%** | **98.33%** |
| Random Forest | 97.49% | 98.28% |
| Extra Trees | 97.58% | 96.69% |
| SVC | 97.29% | 96.61% |
| Multinomial Naive Bayes | 97.00% | 100.00% |
| KNN | 90.52% | 100.00% |

## 🧠 How It Works

1. **Data Cleaning**: Remove unnecessary columns and duplicates
2. **Text Preprocessing**: Clean and normalize text data
3. **Feature Extraction**: Convert text to numerical features using TF-IDF
4. **Model Training**: Train multiple classifiers on the processed data
5. **Evaluation**: Compare models based on accuracy and precision

## 📁 Project Structure
