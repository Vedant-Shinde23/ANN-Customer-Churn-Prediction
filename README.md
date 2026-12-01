# ANN Customer Churn Prediction

## 📌 Project Overview

This project uses an **Artificial Neural Network (ANN)** to predict whether a bank customer is likely to leave the bank (customer churn).

The model analyzes customer information and predicts the possibility of churn. A Streamlit web application provides an interactive interface where users can enter customer details and receive predictions.

## 🎯 Project Objective

- Predict whether a customer is likely to leave the bank.
- Apply Artificial Neural Networks to a real-world classification problem.
- Understand the complete machine learning workflow, from data preprocessing to model deployment.
- Build an interactive web application for making predictions.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Data Visualization:** Matplotlib
- **Web Application:** Streamlit
- **Development Environment:** Jupyter Notebook, VS Code

## 🧠 Model Details

An Artificial Neural Network is used for binary classification.

The project workflow includes:

1. Data loading and exploration
2. Data preprocessing
3. Encoding categorical features
4. Feature scaling
5. Building the ANN model
6. Model training and validation
7. Model evaluation
8. Saving the trained model and preprocessing objects
9. Integrating the model into a Streamlit application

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

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Vedant-Shinde23/ANN-Customer-Churn-Prediction.git
```

### 2. Navigate to the project folder

```bash
cd ANN-Customer-Churn-Prediction
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

For macOS/Linux:

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
python -m pip install -r requirements.txt
```

## 🚀 Run the Application

Start the Streamlit application using:

```bash
python -m streamlit run app.py
```

The application will open in your web browser.

## 📊 Application Features

- Interactive customer information input
- Customer churn prediction
- ANN-based prediction system
- User-friendly Streamlit interface

## 📁 Important Files

| File | Description |
|---|---|
| `app.py` | Streamlit application |
| `model.h5` | Trained ANN model |
| `scaler.pkl` | Saved feature scaler |
| `label_encoder_gender.pkl` | Saved gender encoder |
| `onehot_encoder_geo.pkl` | Saved geography encoder |
| `experiments.ipynb` | Model experimentation |
| `prediction.ipynb` | Prediction workflow |
| `requirements.txt` | Project dependencies |

## 👨‍💻 Author

**Vedant Shinde**

GitHub: [Vedant-Shinde23](https://github.com/Vedant-Shinde23)

---

This project was developed as a practical application of Artificial Neural Networks and deep learning for customer churn prediction.
