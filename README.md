# 🏥 ICU Mortality Prediction Using LIME and SHAP

## 📌 Project Overview

This project focuses on developing an **Explainable Artificial Intelligence (XAI) system** to predict mortality risk among Intensive Care Unit (ICU) patients using machine-learning techniques.

The system analyzes clinical data, including vital signs, laboratory results, and demographic information, to predict patient mortality risk. To improve transparency and interpretability, it integrates **LIME (Local Interpretable Model-Agnostic Explanations)** and **SHAP (SHapley Additive exPlanations)** to explain the model's predictions and identify the most influential clinical features.

## 🎯 Objectives

- Predict ICU patient mortality risk using machine-learning algorithms.
- Identify important clinical features associated with mortality predictions.
- Apply LIME to explain individual patient predictions.
- Use SHAP to understand global and local feature contributions.
- Improve the transparency and interpretability of AI-based healthcare predictions.

## ⚙️ Project Workflow

1. **Data Collection:** Obtain ICU patient clinical data.
2. **Data Preprocessing:** Handle missing values, encode categorical variables, and normalize numerical features.
3. **Feature Selection:** Identify relevant clinical attributes.
4. **Model Training:** Train a machine-learning classification model.
5. **Mortality Prediction:** Predict mortality risk for individual patients.
6. **Model Explainability:** Apply LIME and SHAP to interpret predictions.
7. **Visualization:** Display feature importance and prediction explanations.

## 🧠 Explainable AI Techniques

### 1. LIME (Local Interpretable Model-Agnostic Explanations)

- Explains individual patient predictions.
- Identifies features contributing positively or negatively to a prediction.
- Provides locally interpretable explanations.

### 2. SHAP (SHapley Additive exPlanations)

- Identifies the contribution of individual features to predictions.
- Provides global feature importance analysis.
- Helps visualize how clinical attributes influence model outputs.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Scikit-learn | Machine learning |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| LIME | Local model explanations |
| SHAP | Global and local explanations |
| Jupyter Notebook | Development environment |

## 📊 Key Features

- ICU patient mortality risk prediction.
- Clinical data preprocessing and analysis.
- Machine-learning-based classification.
- Individual prediction explanations using LIME.
- Feature contribution analysis using SHAP.
- Visualization of important clinical features.

## 📂 Project Structure

```text
ICU-Mortality-Prediction-Using-LIME-and-SHAP/
│
├── dataset/
│   └── ICU_patient_data.csv
│
├── notebooks/
│   └── ICU_Mortality_Prediction.ipynb
│
├── README.md
│
└── requirements.txt
```

*Note: Adjust the folder structure according to the actual files in your repository.*

## 🚀 Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/your-username/your-repository.git
```

**2. Navigate to the project directory**

```bash
cd your-repository
```

**3. Install the required libraries**

```bash
pip install pandas numpy scikit-learn matplotlib seaborn lime shap jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open the project notebook and execute the cells.

## 📈 Expected Outcomes

- Prediction of ICU patient mortality risk.
- Identification of significant clinical risk factors.
- Local explanations of individual predictions using LIME.
- Global and local feature importance visualizations using SHAP.
- Improved understanding of machine-learning predictions in critical-care settings.

## 🔮 Future Scope

- Explore advanced machine-learning and deep-learning models.
- Integrate real-time ICU patient monitoring data.
- Develop a user-friendly web-based prediction interface.
- Evaluate model performance on larger and external clinical datasets.
- Improve model generalizability and clinical validation.

## ⚠️ Disclaimer

This project is developed for educational and research purposes only. Its predictions are not clinically validated and should not be used as a substitute for professional medical judgment or clinical decision-making.

## 👩‍💻 Project Domain

**Machine Learning | Explainable AI | Healthcare | Predictive Analytics**

## ⭐ Acknowledgement

This project demonstrates how Explainable Artificial Intelligence techniques such as LIME and SHAP can make machine-learning-based healthcare predictions more transparent and interpretable.

If you find this project useful, consider giving the repository a ⭐ star!
