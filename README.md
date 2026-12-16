<div align="center">

# 📧 Spam Mail Prediction

### 🛡️ Machine Learning-Based Spam Detection Using NLP

Paste any email or SMS and instantly find out whether it's **Spam** or **Ham** (not spam), with a confidence score and word-level explanations.

<br>

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Click_Here-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://zeeshanspam-mail-prediction-804.streamlit.app/)

<br>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-TF--IDF-8A2BE2?style=flat-square)
![Accuracy](https://img.shields.io/badge/Accuracy-97.76%25-success?style=flat-square)
![Status](https://img.shields.io/badge/Status-Live-success?style=flat-square)

</div>

---

## 🌐 Live Demo

👉 **[Try the app here: zeeshanspam-mail-prediction-804.streamlit.app](https://zeeshanspam-mail-prediction-804.streamlit.app/)**

> 💤 If the app has been inactive, Streamlit may put it to sleep. Click **"Yes, get this app back up!"** and give it a few seconds to wake up.

---

## 📖 Overview

Spam messages are a common problem in digital communication. They often contain unwanted ads, suspicious offers, fraudulent requests and misleading information.

This project uses **Natural Language Processing (NLP)**, **TF-IDF text vectorization** and a **Multinomial Naive Bayes** classifier to analyze message content and predict whether a message is spam or legitimate.

Enter a message in the web app and instantly get:

- ✅ A **Spam / Ham** prediction
- 📊 A **confidence percentage**
- 🎯 A visual **spam-likelihood gauge**
- 🔍 An **explanation of the influential words**

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🚨 | **Spam / Ham Classification** | Automatically identifies spam and legitimate messages |
| 📈 | **Prediction Confidence** | Shows the confidence percentage for every prediction |
| 🎯 | **Spam Likelihood Gauge** | Visualizes the spam probability with an interactive gauge |
| 🔍 | **Word Explainability** | Highlights the words that influenced the model's decision |
| 🧪 | **Sample Messages** | Ready-to-use spam and ham examples for quick testing |
| 🖥️ | **Interactive Interface** | Simple, user-friendly Streamlit web application |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Python** | Core programming language |
| **Pandas & NumPy** | Data manipulation and numerical computation |
| **Scikit-learn** | Model development and evaluation |
| **TF-IDF** | Converts text messages into numerical features |
| **Multinomial Naive Bayes** | Classification algorithm |
| **Streamlit** | Web application |
| **Plotly** | Interactive visualizations |
| **Pickle / Joblib** | Saving and loading the trained model |

---

## 🧠 Machine Learning Pipeline

```
📥 Raw Messages  →  🧹 Preprocessing  →  🔤 TF-IDF Features  →  🤖 Naive Bayes  →  📏 Evaluation  →  🚀 Streamlit App
```

1. **Data Preprocessing:** cleaning and preparing the message dataset
2. **Feature Extraction:** applying TF-IDF to convert text into numerical features
3. **Model Training:** training a Multinomial Naive Bayes classifier
4. **Model Evaluation:** measuring performance with classification metrics
5. **Deployment:** integrating the trained model into a Streamlit app

---

## 📊 Dataset

| Parameter | Details |
|---|---|
| **Dataset Size** | 5,572 messages |
| **Target Variable** | Category |
| **Classes** | Spam / Ham |
| **Train / Test Split** | 80% / 20% |
| **Feature Extraction** | TF-IDF |
| **Vocabulary Size** | 8,440 features |
| **Algorithm** | Multinomial Naive Bayes |

---

## 🏆 Model Performance

The model achieved **97.76% accuracy** on the held-out test set.

| Metric | Spam | Ham |
|---|---|---|
| **Precision** | 100% | 97% |
| **Recall** | 83% | 100% |
| **F1-Score** | 91% | Not specified |

> 📌 **Note:** Spam precision is 100%, so legitimate messages are rarely flagged as spam. The 83% spam recall means some spam messages can still slip through as ham. Improving recall is the main goal for future work.

---

## 📂 Project Structure

```
Spam-Mail-Prediction/
│
├── app.py                      # Streamlit application
├── Spam_Mail_Detection.ipynb   # Model training notebook
├── spam_ham_model.pkl          # Trained model (pickle)
├── spam_ham_model.joblib       # Trained model (joblib)
├── tfidf_vectorizer.pkl        # Saved TF-IDF vectorizer
├── mail_data.csv               # Dataset
├── requirements.txt            # Dependencies
└── README.md                   # Documentation
```

---

## 🚀 Run Locally

**1. Clone the repository**
```bash
git clone https://github.com/Zeeshan608/Spam-Mail-Prediction.git
cd Spam-Mail-Prediction
```

**2. Create a virtual environment**
```bash
python -m venv .venv
```

Activate it on **Windows**:
```powershell
.venv\Scripts\activate
```

Activate it on **macOS / Linux**:
```bash
source .venv/bin/activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Start the app**
```bash
streamlit run app.py
```

Then open **http://localhost:8501** in your browser. 🎉

---

## 📓 Model Training

The full development process is in [`Spam_Mail_Detection.ipynb`](Spam_Mail_Detection.ipynb), which covers:

- Data loading and preprocessing
- Exploratory Data Analysis (EDA)
- TF-IDF feature extraction
- Model training and evaluation
- Saving the trained model and vectorizer

The notebook also includes imports for experimenting with other algorithms, such as Logistic Regression and Support Vector Machines (SVM).

---

## 🔮 Future Improvements

- [ ] Experiment with advanced NLP techniques
- [ ] Evaluate additional machine learning algorithms
- [ ] Improve spam detection recall
- [ ] Support larger and more diverse datasets
- [ ] Explore real-time email integration

---

## ⚠️ Disclaimer

This project is built for **educational and demonstration purposes** using a public dataset. Its predictions are not guaranteed to catch every spam message and should not replace professional email security solutions.

---

## 👨‍💻 Author

**Zeeshan Ahmad**
Software Engineering Student | Machine Learning & AI Enthusiast

[![GitHub](https://img.shields.io/badge/GitHub-Zeeshan608-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Zeeshan608)

---

<div align="center">

### ⭐ Found this useful? Try the live app and give the repo a star! ⭐

Made with ❤️ and Python

</div>
