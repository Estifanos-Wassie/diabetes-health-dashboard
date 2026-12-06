# 🩺 Diabetes Health Dashboard

An interactive **Streamlit** web app for exploring and visualizing the **Pima Indians Diabetes dataset**. You can preview the data, check its quality, view summary statistics, and build charts without writing any code.

![Diabetes Health Dashboard](diabetes_image.png)

---

## 📊 Dataset

The app uses `diabetes.csv`, which has **768 patient records** and **9 columns**:

| Column | Description |
|--------|-------------|
| `Pregnancies` | Number of times pregnant |
| `Glucose` | Plasma glucose concentration |
| `BloodPressure` | Diastolic blood pressure (mm Hg) |
| `SkinThickness` | Triceps skin fold thickness (mm) |
| `Insulin` | 2-hour serum insulin (mu U/ml) |
| `BMI` | Body mass index (kg/m²) |
| `DiabetesPedigreeFunction` | Diabetes likelihood score based on family history |
| `Age` | Age in years |
| `Outcome` | Target variable: `1` = diabetic, `0` = not diabetic |

---

## ✨ Features

You switch between three pages from the sidebar.

### 📘 Introduction
- Preview the data, using a slider to show 5–20 rows
- Missing-value check for each column
- Total rows, columns and missing values shown as metric cards
- Button that shows summary statistics on demand

### 📊 Data Exploration
- The full dataset as a table
- Column data types
- Summary statistics (mean, std, min, max, quartiles)

### 📈 Visualization
- **Bar Chart**: pick any two numeric variables for the X and Y axes
- **Line Chart**: plot one variable against another, sorted by X
- **Correlation Heatmap**: correlations between all numeric features, with values labeled on each cell

---

## 🛠️ Tech Stack

- **Python 3.11**
- **Streamlit**: web app framework
- **Pandas** and **NumPy**: data loading and processing
- **Matplotlib** and **Seaborn**: charts

---

## 🚀 Getting Started

### Run locally

```bash
git clone https://github.com/Estifanos-Wassie/diabetes-health-dashboard.git
cd diabetes-health-dashboard
pip install -r requirements.txt
streamlit run app.py
```

Then open **http://localhost:8501** in your browser.

### Run in GitHub Codespaces

The repo includes a dev container. Open it in a Codespace and it installs the requirements and starts the app on port **8501** for you.

---

## 📁 Project Structure

```
diabetes-health-dashboard/
├── .devcontainer/
│   └── devcontainer.json   # Codespaces / dev container setup
├── app.py                  # Streamlit dashboard
├── diabetes.csv            # Dataset
├── diabetes_image.png      # Header image
├── requirements.txt        # Python dependencies
└── README.md
```

---

## 👤 Author

**Estifanos Wassie**: [GitHub](https://github.com/Estifanos-Wassie)
