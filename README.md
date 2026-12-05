# 🩺 HEALIX – Smart Disease Prediction Chatbot

**HEALIX** is an AI-powered Smart Disease Prediction Chatbot designed to assist users in understanding potential health conditions based on their symptoms. It uses Machine Learning and Natural Language Processing (NLP) techniques to analyze user inputs and predict possible diseases.

The application provides an interactive interface where users can enter their symptoms and receive prediction results through a simple and user-friendly chatbot experience.

## 🚀 Key Features

- **Disease Prediction:** Predicts potential diseases based on user-provided symptoms.
- **Machine Learning:** Uses Logistic Regression for disease classification.
- **Natural Language Processing:** Utilizes TF-IDF (Term Frequency–Inverse Document Frequency) for text feature extraction.
- **Interactive Interface:** Built with Streamlit for a simple and responsive user experience.
- **Instant Results:** Processes symptom descriptions and displays prediction results.
- **User-Friendly Design:** Makes AI-based disease prediction accessible through an easy-to-use interface.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Machine Learning | Disease prediction |
| Logistic Regression | Classification algorithm |
| NLP | Text processing |
| TF-IDF | Feature extraction |
| Streamlit | Web application interface |
| Pandas | Data manipulation |
| Scikit-learn | Model training and prediction |

## ⚙️ How It Works

1. **User Input:** The user enters symptoms into the chatbot.
2. **Text Processing:** NLP techniques process the input.
3. **Feature Extraction:** TF-IDF converts text into numerical features.
4. **Disease Classification:** The trained Logistic Regression model analyzes the extracted features.
5. **Prediction:** The application displays the predicted condition.

## 📂 Project Structure

```text
HEALIX/
│
├── app.py                  # Streamlit application
├── model/                  # Trained ML model files
├── dataset/                # Disease and symptom dataset
├── requirements.txt        # Project dependencies
├── README.md               # Project documentation
└── .gitignore              # Git ignored files
```

*Note: The project structure may vary depending on the actual implementation.*

## 💻 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/HEALIX.git
```

### 2. Navigate to the Project Directory

```bash
cd HEALIX
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your default browser.

## 🧠 Machine Learning Approach

HEALIX uses the following ML/NLP pipeline:

- **Algorithm:** Logistic Regression
- **Text Vectorization:** TF-IDF
- **Task:** Multiclass disease classification
- **Input:** User-provided symptoms
- **Output:** Predicted disease category

## 🎯 Project Objectives

- Explore practical applications of Artificial Intelligence in healthcare.
- Apply Machine Learning techniques to symptom-based disease prediction.
- Implement NLP for processing user-provided symptom descriptions.
- Develop an interactive healthcare-oriented application.

## 🔮 Future Enhancements

- Integration of advanced NLP models.
- Improved prediction accuracy using additional machine learning algorithms.
- Personalized health recommendations.
- Integration of a medical knowledge base.
- Enhanced chatbot conversations.
- Deployment on a cloud platform.

## ⚠️ Disclaimer

HEALIX is an educational AI/ML project and is not a substitute for professional medical advice, diagnosis, or treatment. Its predictions should not be used for making medical decisions. Always consult a qualified healthcare professional.

## 👨‍💻 Author

**Karan Jaiswal**

B.Tech – Computer Science and Engineering

Institute of Engineering and Management, Kolkata

---

⭐ If you find this project interesting, consider giving the repository a star!
