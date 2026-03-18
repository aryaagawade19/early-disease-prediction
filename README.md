# 🩺 ML-Based Early Disease Prediction System

A complete end-to-end machine learning pipeline that predicts diseases from blood sample biomarkers.

---

## 📁 Files Included

| File | Description |
|------|-------------|
| `streamlit_app.py` | Interactive web app for predictions |
| `disease_prediction_model/` | Folder containing pre-trained models and scaler |
| `requirements.txt` | Python dependencies for deployment |

---

The model is pre-trained and ready for deployment. The artifacts are stored in `disease_prediction_model/`.

---

## 🌐 PART B — Run Streamlit Web App

### Prerequisites — Install dependencies
```bash
pip install streamlit scikit-learn xgboost lightgbm imbalanced-learn joblib shap matplotlib pandas numpy
```

### Step 1: Get the model files
After running the Colab notebook, extract `disease_prediction_model.zip`.
Your folder structure should look like:
```
your_project/
├── streamlit_app.py
├── disease_prediction_model/
│   ├── model.pkl
│   ├── scaler.pkl
│   ├── label_encoder.pkl
│   └── feature_names.json
```

### Step 2: Run locally
```bash
streamlit run streamlit_app.py
```
Opens at: http://localhost:8501

### Step 3: Deploy to Streamlit Cloud (Free!)
1. Push your project to a GitHub repo
2. Go to [share.streamlit.io](https://share.streamlit.io) → **New app**
3. Select your repo + `streamlit_app.py`
4. Click **Deploy** — live URL in ~2 minutes!

---

## 🖥️ Streamlit App Features

| Feature | Detail |
|---------|--------|
| **Biomarker Input** | 24 sliders organized into 4 tabs (Blood Cell, Metabolic, Cardiovascular, Liver) |
| **Prediction Result** | Color-coded disease card with confidence % and risk level |
| **Probability Bars** | Visual breakdown of all 6 class probabilities |
| **Recommendations** | Disease-specific health tips |
| **Top Risk Factors** | Highlights highest biomarker values |
| **Chart** | Matplotlib probability bar chart |
| **Report Export** | Download full patient report as .txt |

---

## 🧬 Dataset Details

| Property | Value |
|----------|-------|
| Rows | 486 patients |
| Features | 24 blood biomarkers |
| Target | Disease (6 classes) |
| Missing values | None |
| Feature range | 0.0 – 1.0 (normalized) |

**Disease classes:**
- 🍬 Diabetes (294 samples)
- 🩸 Anemia (84 samples)
- 🧬 Thalassemia (48 samples)
- ❤️ Heart Disease (39 samples)
- 💊 Thrombocytopenia (16 samples)
- ✅ Healthy (5 samples)

**Biomarkers used:**
Glucose, Cholesterol, Hemoglobin, Platelets, White Blood Cells, Red Blood Cells, Hematocrit, MCV, MCH, MCHC, Insulin, BMI, Systolic BP, Diastolic BP, Triglycerides, HbA1c, LDL, HDL, ALT, AST, Heart Rate, Creatinine, Troponin, C-reactive Protein

---

## ⚠️ Disclaimer
This system is for **educational and research purposes only**. It is not a substitute for professional medical diagnosis. Always consult a licensed physician for medical advice.
