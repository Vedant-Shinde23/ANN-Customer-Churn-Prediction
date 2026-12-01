# ANN Customer Churn Prediction

## 📌 Project Overview

This project uses an **Artificial Neural Network (ANN)** to predict whether a bank customer is likely to leave the bank (Customer Churn).

The model analyzes customer information and predicts the possibility of customer churn. A web application developed using Streamlit provides an interactive interface where users can enter customer details and receive predictions.

## 🎯 Project Objectives

- Predict whether a bank customer is likely to leave the bank.
- Apply Artificial Neural Networks to a real-world classification problem.
- Understand the complete deep learning workflow.
- Perform data preprocessing and feature engineering.
- Train and evaluate an ANN model.
- Deploy the trained model using Streamlit.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Data Visualization:** Matplotlib
- **Web Application:** Streamlit
- **Development Environment:** Jupyter Notebook, VS Code
- **Version Control:** Git and GitHub

## 🧠 Model Details

An Artificial Neural Network is used to perform binary classification.

The project follows these steps:

1. Data Loading and Exploration
2. Data Preprocessing
3. Handling Categorical Features
4. Feature Scaling
5. Building the ANN Architecture
6. Model Training
7. Model Validation
8. Model Evaluation
9. Saving the Trained Model
10. Integrating the Model with Streamlit

## 📂 Project Structure

```text
ANN-Customer-Churn-Prediction/
│
├── app.py
├── Churn_Modelling.csv
├── experiments.ipynb
├── prediction.ipynb
│
├── model.h5
├── scaler.pkl
├── label_encoder_gender.pkl
├── onehot_encoder_geo.pkl
│
├── requirements.txt
├── .gitignore
└── README.md
```

## 📁 Important Files

| File | Description |
|---|---|
| app.py | Streamlit web application |
| Churn_Modelling.csv | Customer churn dataset |
| experiments.ipynb | Model experimentation and training |
| prediction.ipynb | Prediction workflow |
| model.h5 | Saved trained ANN model |
| scaler.pkl | Saved feature scaler |
| label_encoder_gender.pkl | Saved gender encoder |
| onehot_encoder_geo.pkl | Saved geography encoder |
| requirements.txt | Required Python libraries |
| .gitignore | Files ignored by Git |

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Vedant-Shinde23/ANN-Customer-Churn-Prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd ANN-Customer-Churn-Prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For macOS/Linux:

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

## 🚀 Run the Application

Run the following command to start the Streamlit application:

```bash
python -m streamlit run app.py
```

The application will open in your web browser.

## 🌐 Live Application

The Customer Churn Prediction application is deployed using Streamlit Community Cloud.

**Live Demo:** [Open Customer Churn Prediction Application](https://ann-customer-churn-predictiongit-perndnzeesykjtmgbvtzqh.streamlit.app)

## ✨ Application Features

- Interactive customer information input.
- Geography and gender selection.
- Customer details such as age, balance, credit score and tenure.
- ANN-based customer churn prediction.
- User-friendly Streamlit interface.

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Artificial Neural Networks and Deep Learning.
- Data preprocessing and feature scaling.
- Categorical data encoding.
- Model training and validation.
- Saving and loading trained machine learning models.
- Building interactive applications using Streamlit.
- Deploying machine learning applications.

## 👨‍💻 Author

**Vedant Shinde**

GitHub: [Vedant-Shinde23](https://github.com/Vedant-Shinde23)

---

*Developed as a practical implementation of Artificial Neural Networks for a real-world customer churn prediction problem.*
