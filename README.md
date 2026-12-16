# 📧 Spam Mail Prediction

### AI-Powered Spam Detection Using Machine Learning & NLP

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.10+-blue?logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit&logoColor=white](https://img.shields.io/badge/Framework-Streamlit-FF4B4B?logo=streamlit\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/ML-Scikit--Learn-F7931E?logo=scikitlearn&logoColor=white](https://img.shields.io/badge/ML-Scikit--Learn-F7931E?logo=scikitlearn\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Accuracy-97.76%25-success](https://img.shields.io/badge/Accuracy-97.76%25-success)" />   \<img src="[https://img.shields.io/badge/License-MIT-green](https://img.shields.io/badge/License-MIT-green)" /> \</p>

\<p align="center">   \<b>A Machine Learning-powered web application that intelligently classifies email and SMS messages as Spam or Ham using Natural Language Processing (NLP).\</b> \</p>

\<p align="center">   \<a href="[https://zeeshanspam-mail-prediction-804.streamlit.app/](https://zeeshanspam-mail-prediction-804.streamlit.app/)">     \<img src="[https://img.shields.io/badge/🚀\_LIVE_DEMO-Try_Application-FF4B4B?style=for-the-badge](https://img.shields.io/badge/🚀_LIVE_DEMO-Try_Application-FF4B4B?style=for-the-badge)" />   \</a>   \<a href="[https://github.com/Zeeshan608/Spam-Mail-Prediction](https://github.com/Zeeshan608/Spam-Mail-Prediction)">     \<img src="[https://img.shields.io/badge/GitHub-View_Repository-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-View_Repository-181717?style=for-the-badge\&logo=github)" />   \</a> \</p>

---

## 🌐 Live Application

**Try the application directly in your browser!**

🔗 **Live Demo:** [https://zeeshanspam-mail-prediction-804.streamlit.app/](https://zeeshanspam-mail-prediction-804.streamlit.app/)

No local installation is required to try the deployed application.

---

## 📌 Project Overview

Spam messages are a common problem in digital communication. They often contain unwanted advertisements, misleading offers, fraudulent requests, and potentially harmful content.

**Spam Mail Prediction** is a Machine Learning project designed to automatically identify whether a given email or SMS message is legitimate (Ham) or unwanted (Spam).

The application uses Natural Language Processing (NLP) techniques to convert text into numerical features using **TF-IDF (Term Frequency–Inverse Document Frequency)** and then applies a **Multinomial Naive Bayes classifier** to predict the message category.

The trained model is integrated into an interactive Streamlit web application, allowing users to enter messages and receive instant predictions along with confidence scores and visual explanations.

---

## ✨ Key Features

| Feature                   | Description                                           |
| ------------------------- | ----------------------------------------------------- |
| 🎯 Instant Classification | Predicts whether a message is Spam or Ham.            |
| 📊 Confidence Score       | Displays the confidence percentage of the prediction. |
| 📈 Spam Likelihood Gauge  | Provides a visual representation of spam probability. |
| 🔍 Explainability Panel   | Highlights words that influenced the prediction.      |
| ⚡ Quick Test Examples     | Includes sample Spam and Ham messages for testing.    |
| 🎨 Modern Interface       | Clean, interactive, card-based Streamlit design.      |
| 🚀 Live Deployment        | Accessible online through Streamlit Community Cloud.  |

---

## 🖥️ Application Preview

\<p align="center">
&#x20; \<img src="assets/screenshot.png" alt="Spam Mail Prediction Application Screenshot" width="95%">
\</p>

\<p align="center">
&#x20; \<i>Spam Mail Prediction – Interactive web application interface.\</i>
\</p>

---

## ⚙️ How It Works

The application follows a simple Natural Language Processing and Machine Learning pipeline.

```text
        User Input
             |
             ▼
      Text Preprocessing
             |
             ▼
       TF-IDF Vectorizer
             |
             ▼
    Numerical Text Features
             |
             ▼
  Multinomial Naive Bayes Model
             |
             ▼
      Prediction Result
             |
       ┌─────┴─────┐
       ▼           ▼
      SPAM        HAM
       |           |
       └─────┬─────┘
             |
             ▼
   Confidence & Visualization
```

### 1. Text Preprocessing

The input messages are processed and prepared for machine learning prediction.

### 2. Feature Extraction – TF-IDF

The `TfidfVectorizer` converts textual messages into numerical feature vectors based on the importance of words in the dataset. English stop words are removed.

### 3. Model Prediction – Multinomial Naive Bayes

The trained Multinomial Naive Bayes classifier analyzes the extracted features and predicts whether the message belongs to the Spam or Ham category.

### 4. Result Visualization

The application displays the predicted category, confidence percentage, spam-likelihood gauge, and an explanation of influential words.

---

## 🧠 Machine Learning Model Details

| Component          | Description             |
| ------------------ | ----------------------- |
| Algorithm          | Multinomial Naive Bayes |
| Feature Extraction | TF-IDF                  |
| Vectorizer         | TfidfVectorizer         |
| Stop Word Removal  | English                 |
| Target Variable    | Category (Spam / Ham)   |
| Dataset Size       | 5,572 messages          |
| Training Set       | 80%                     |
| Testing Set        | 20%                     |
| Vocabulary Size    | 8,440 features          |

---

## 📊 Model Performance

The model was evaluated on a held-out test dataset to measure its classification performance.

### Overall Accuracy

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Model_Accuracy-97.76%25-brightgreen?style=for-the-badge](https://img.shields.io/badge/Model_Accuracy-97.76%25-brightgreen?style=for-the-badge)" />
\</p>

### Evaluation Metrics

| Metric    | Spam |  Ham |
| --------- | ---: | ---: |
| Precision | 100% |  97% |
| Recall    |  83% | 100% |
| F1-Score  |  91% |    — |

**Accuracy: 97.76%**

The model demonstrates strong performance on the test dataset. Spam recall of 83% indicates that some spam messages may still be classified as legitimate messages.

---

## 🛠️ Technology Stack

| Technology              | Purpose                                   |
| ----------------------- | ----------------------------------------- |
| Python                  | Core programming language                 |
| Pandas                  | Dataset handling and data manipulation    |
| NumPy                   | Numerical operations                      |
| Scikit-learn            | Machine Learning and model evaluation     |
| TF-IDF                  | Text feature extraction                   |
| Multinomial Naive Bayes | Message classification                    |
| Streamlit               | Interactive web application               |
| Plotly                  | Interactive spam-likelihood visualization |
| Pickle / Joblib         | Saving and loading trained models         |

---

## 📂 Project Structure

```text
Spam-Mail-Prediction/
│
├── assets/
│   └── screenshot.png
│
├── app.py
│
├── Spam_Mail_Detection.ipynb
│
├── spam_ham_model.pkl
├── spam_ham_model.joblib
├── tfidf_vectorizer.pkl
│
├── mail_data.csv
├── requirements.txt
│
└── README.md
```

---

## 🚀 Getting Started

Follow these instructions to run the project on your local machine.

### Prerequisites

- Python 3.10 or later
- pip package manager
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Zeeshan608/Spam-Mail-Prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd Spam-Mail-Prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS / Linux:**

```bash
source .venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser, usually at:

```text
http://localhost:8501
```

---

## 🔄 Model Retraining

The complete data preparation, exploratory data analysis, feature extraction, model training, and evaluation workflow is available in:

`Spam_Mail_Detection.ipynb`

You can execute the notebook to reproduce the training process and regenerate the trained model and TF-IDF vectorizer.

The notebook also contains imports for experimenting with alternative algorithms such as Logistic Regression and Support Vector Machines (SVM).

---

## ⚠️ Disclaimer

This project is an educational Machine Learning demonstration trained on a public dataset. Its predictions are not guaranteed to identify every spam message correctly and should not be considered a replacement for professional email security and spam-filtering systems.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

To contribute:

1. Fork this repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Submit a Pull Request.

---

## 👨‍💻 Author

\<p align="center">
&#x20; \<b>Zeeshan Ahmad Akhtar\</b>\<br>
&#x20; Software Engineering Student | Machine Learning & AI Enthusiast
&#x20; \<br>\<br>
&#x20; \<a href="[https://github.com/Zeeshan608](https://github.com/Zeeshan608)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-Zeeshan608-181717?style=for-the-badge&logo=github](https://img.shields.io/badge/GitHub-Zeeshan608-181717?style=for-the-badge\&logo=github)" />
&#x20; \</a>
\</p>

---

## ⭐ Support

If you find this project interesting or useful, consider giving the repository a ⭐ on GitHub.

Your support and feedback are always appreciated!

\<p align="center">
&#x20; \<b>Built with Python, Machine Learning & a passion for Artificial Intelligence. 🚀\</b>
\</p>
