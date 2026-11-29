# ❤️ Heart Disease Prediction

A machine learning project that predicts whether a person is at risk of heart disease based on medical attributes such as age, blood pressure, cholesterol and heart rate.

> ⚠️ **Disclaimer:** This project is for educational purposes only. It is not a medical device and must not be used for real diagnosis. Always consult a qualified doctor.

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Dataset](#-dataset)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Model & Results](#-model--results)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🔍 Overview

Heart disease is one of the leading causes of death worldwide. Early detection can greatly improve treatment outcomes. This project trains machine learning models on patient data to classify whether a person is likely to have heart disease.

## 📊 Dataset

- **Source:** [e.g., UCI Heart Disease / Kaggle Heart Disease Dataset]
- **Records:** [number of rows]
- **Target:** `target` (1 = heart disease, 0 = no heart disease)

| Feature | Description |
|---------|-------------|
| age | Age in years |
| sex | Sex (1 = male, 0 = female) |
| cp | Chest pain type |
| trestbps | Resting blood pressure (mm Hg) |
| chol | Serum cholesterol (mg/dl) |
| fbs | Fasting blood sugar > 120 mg/dl |
| restecg | Resting ECG results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression induced by exercise |
| slope | Slope of peak exercise ST segment |
| ca | Number of major vessels colored by fluoroscopy |
| thal | Thalassemia |

*(Edit this table to match your dataset's columns.)*

## ✨ Features

- Data cleaning and preprocessing
- Exploratory data analysis with visualizations
- Training and comparison of multiple ML models
- Model evaluation (accuracy, precision, recall, F1-score, confusion matrix)
- Prediction on new patient data

## 🛠 Tech Stack

- Python 3.x
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook
- *(Add Flask / Streamlit if you built a web app)*

## 📁 Project Structure

```
Heart-diseaes-prediction/
│
├── data/                  # Dataset files
├── notebooks/             # Jupyter notebooks
├── model/                 # Saved trained model (.pkl)
├── app.py                 # Web app (if any)
├── requirements.txt       # Dependencies
└── README.md
```

*(Update to match your actual folders.)*

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/dhruvitakola555/Heart-diseaes-prediction.git
   cd Heart-diseaes-prediction
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

## 🚀 Usage

**Run the notebook:**
```bash
jupyter notebook
```
Open the notebook and run all cells.

**Or run the app (if applicable):**
```bash
python app.py
```

## 📈 Model & Results

| Model | Accuracy |
|-------|----------|
| Logistic Regression | [xx%] |
| Random Forest | [xx%] |
| KNN | [xx%] |
| SVM | [xx%] |

**Best model:** [model name] with **[xx%]** accuracy.

*(Replace with your real results. Add screenshots of the confusion matrix or app here.)*

## 🔮 Future Improvements

- Hyperparameter tuning
- Try ensemble / deep learning models
- Deploy as a web app
- Train on a larger, more diverse dataset

## 👤 Author

1. Dhruvit Akola  
2. Sathiya Dharmik  
3. Nakum Sanket  
4. Devang Satodiya 
5. Patel Akshat  
6. Patel Krishn 


GitHub:  [@dhruvitakola555](https://github.com/dhruvitakola555)@
         [@sathiyadharmik74](https://github.com/sathiyadharmik74-eng/Aiml.git)@
         [@devang8107](https://github.com/devang8107-ui/AIML-PROJECT.git)@
         [@krishnapatel5355](https://github.com/krishnapatel5355-svg/AIML-PROJECT.git)@
         [@sanketnakum14](https://github.com/sanket1412-sn/AIML-PROJECT.git)@
         [@patelakshat9102006](https://github.com/patelakshat910/AIML-PROJECT.git)@

---

⭐ If you found this project useful, consider giving it a star!
