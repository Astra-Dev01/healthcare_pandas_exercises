# 🏥 Healthcare Pandas Exercises

Basic **data analysis exercises with Pandas** applied to a healthcare context. The repository combines a Jupyter notebook with small datasets of patients, medical consultations and treatments, stored in different formats (JSON and CSV).

## 📌 Purpose

Practice loading, exploring, cleaning and combining data with Pandas through a realistic healthcare scenario: patients, consultations and a treatment catalog.

## 📁 Repository structure

| File | Description |
|---|---|
| `healthcare_pandas_exercises.ipynb` | Notebook containing the Pandas exercises. |
| `pacientes.json` | Patient data: `id_paciente`, `nombre`, `ciudad`, `paciente_cronico`. |
| `consultas_medicas.csv` | Medical consultations records. |
| `catalogo_tratamientos.csv` | Treatment catalog. |

## 🧩 Data model

The three datasets represent related entities of the domain:

- **Patients**: who receives care (identified by `id_paciente`).
- **Medical consultations**: care events linked to patients.
- **Treatment catalog**: reference list of available treatments.

This structure makes it possible to practice combining sources (`merge`/`join`) and group-based analysis.

## 🛠️ Tech stack

- Python
- Pandas
- Jupyter Notebook

## 🚀 Getting started

1. Clone the repository:
```bash
   git clone https://github.com/Astra-Dev01/healthcare_pandas_exercises.git
   cd healthcare_pandas_exercises
```
2. Install the dependencies:
```bash
   pip install pandas jupyter
```
3. Open the notebook:
```bash
   jupyter notebook healthcare_pandas_exercises.ipynb
```

> Keep the data files in the same folder as the notebook so the file paths work correctly.

## ⚠️ Note about the data

The data is fictional and intended for educational purposes. Some records contain missing values (for example, a patient with no city), which allows practicing data cleaning.

## 🔮 Possible improvements

- Add a `requirements.txt` for reproducibility.
- Document each exercise with its statement and solution.
- Expand the datasets and add visualizations (Matplotlib/Seaborn).

## 👤 Author

Developed by [Astra-Dev01](https://github.com/Astra-Dev01).
