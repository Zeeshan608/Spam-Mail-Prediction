# Spam Mail Prediction

### Machine Learning-Based Spam Detection Using NLP

Spam Mail Prediction is a Machine Learning web application that automatically classifies email and SMS messages into two categories: **Spam** and **Ham (Not Spam)**.

The application uses Natural Language Processing (NLP), TF-IDF text vectorization, and a Multinomial Naive Bayes classifier to analyze messages and generate predictions with confidence scores.

## Live Demo

Try the application online:

**[Open Spam Mail Prediction App](https://zeeshanspam-mail-prediction-804.streamlit.app/)**

## Project Overview

Spam messages are a common problem in digital communication. They often contain unwanted advertisements, suspicious offers, fraudulent requests, and misleading information.

This project provides a machine learning-based solution that analyzes message content and predicts whether a message is spam or legitimate.

Users can enter a message into the web application and instantly receive a prediction, confidence percentage, visual spam-likelihood gauge, and an explanation of influential words.

## Features

- **Spam/Ham Classification:** Automatically identifies spam and legitimate messages.
- **Prediction Confidence:** Displays the confidence percentage for each prediction.
- **Spam Likelihood Gauge:** Visualizes the spam probability.
- **Word Explainability:** Highlights words that influence the model's prediction.
- **Sample Messages:** Provides ready-to-use spam and ham examples for testing.
- **Interactive Interface:** Simple and user-friendly Streamlit web application.

## Technologies Used

- **Python:** Core programming language.
- **Pandas:** Data manipulation and preprocessing.
- **NumPy:** Numerical computations.
- **Scikit-learn:** Machine learning model development and evaluation.
- **TF-IDF:** Converts text messages into numerical features.
- **Multinomial Naive Bayes:** Classification algorithm.
- **Streamlit:** Web application development.
- **Plotly:** Interactive data visualization.
- **Pickle / Joblib:** Model serialization and loading.

## Machine Learning Approach

The project follows a Natural Language Processing pipeline:

1. **Data Preprocessing:** Cleaning and preparing the message dataset.
2. **Feature Extraction:** Applying TF-IDF to convert text into numerical features.
3. **Model Training:** Training a Multinomial Naive Bayes classifier.
4. **Model Evaluation:** Evaluating performance using classification metrics.
5. **Deployment:** Integrating the trained model into a Streamlit web application.

## Dataset Information

The model was trained using a labeled dataset containing 5,572 messages.

| Parameter | Details |
|---|---|
| Dataset Size | 5,572 messages |
| Target Variable | Category |
| Classification Classes | Spam / Ham |
| Training Data | 80% |
| Testing Data | 20% |
| Feature Extraction | TF-IDF |
| Vocabulary Size | 8,440 features |
| Algorithm | Multinomial Naive Bayes |

## Model Performance

The model achieved **97.76% accuracy** on the held-out test dataset.

| Evaluation Metric | Spam | Ham |
|---|---:|---:|
| Precision | 100% | 97% |
| Recall | 83% | 100% |
| F1-Score | 91% | Not specified |

These results demonstrate strong classification performance. However, the 83% spam recall indicates that some spam messages may still be incorrectly classified as legitimate.

## Project Structure

```text
Spam-Mail-Prediction/
│
├── app.py
├── Spam_Mail_Detection.ipynb
├── spam_ham_model.pkl
├── spam_ham_model.joblib
├── tfidf_vectorizer.pkl
├── mail_data.csv
├── requirements.txt
└── README.md
```

## Installation and Setup

Follow these steps to run the project locally.

**1. Clone the repository**

```bash
git clone https://github.com/Zeeshan608/Spam-Mail-Prediction.git
```

**2. Navigate to the project directory**

```bash
cd Spam-Mail-Prediction
```

**3. Create a virtual environment**

```bash
python -m venv .venv
```

**4. Activate the virtual environment**

Windows:

```bash
.venv\Scripts\activate
```

macOS / Linux:

```bash
source .venv/bin/activate
```

**5. Install the required dependencies**

```bash
pip install -r requirements.txt
```

**6. Run the application**

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

## Model Training

The complete model development process is available in `Spam_Mail_Detection.ipynb`.

The notebook includes:

- Data loading and preprocessing.
- Exploratory Data Analysis (EDA).
- TF-IDF feature extraction.
- Model training and evaluation.
- Saving the trained model and vectorizer.

The notebook also includes imports for experimenting with alternative classification algorithms such as Logistic Regression and Support Vector Machines (SVM).

## Future Improvements

- Experiment with advanced NLP techniques.
- Evaluate additional machine learning algorithms.
- Improve spam detection recall.
- Support larger and more diverse datasets.
- Explore real-time email integration.

## Disclaimer

This project is developed for educational and demonstration purposes using a public dataset. Its predictions are not guaranteed to detect every spam message and should not replace professional email security solutions.

## Author

**Zeeshan Ahmad Akhtar**

Software Engineering Student | Machine Learning & AI Enthusiast

GitHub: [Zeeshan608](https://github.com/Zeeshan608)

---

If you find this project useful, feel free to explore the repository, try the live application, and share your feedback.
