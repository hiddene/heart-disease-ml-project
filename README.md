# heart-disease-ml-project
Análisis y modelo de ML para predicción de enfermedad cardíaca — SQL + Python"

# Heart Disease ML Project

Análisis exploratorio y modelo de Machine Learning para predecir la presencia de enfermedad cardíaca en pacientes, usando el dataset clásico Cleveland Heart Disease.

## 🎯 Objetivo

Explorar los factores clínicos asociados a la enfermedad cardíaca y construir un modelo de clasificación capaz de predecir el diagnóstico a partir de variables como edad, colesterol, tipo de dolor de pecho, y resultados de pruebas de esfuerzo.

## 🛠️ Stack

- **SQL Server (SSMS)** — carga de datos y análisis exploratorio inicial
- **Python (Google Colab)** — visualización y modelado
  - `pandas` — manipulación de datos
  - `seaborn` / `matplotlib` — visualización
  - `scikit-learn` — modelo de árbol de decisión

## 📊 Dataset

296 pacientes, 13 variables predictoras + diagnóstico (0 = sin enfermedad, 1 = con enfermedad). Dataset limpio: sin valores nulos ni duplicados.

## 🔍 Hallazgos principales

- **Tipo de dolor de pecho (`cp`)** es la variable más reveladora: la angina "típica" tiene la *menor* proporción de diagnóstico positivo (27.7%), mientras que dolores atípicos o asintomáticos superan el 70-80% — un patrón contraintuitivo pero clínicamente conocido.
- **Frecuencia cardíaca máxima (`thalach`)** está asociada positivamente al diagnóstico, otro resultado no del todo intuitivo.
- El dataset muestra una proporción de diagnóstico más alta en mujeres (74.7%) que en hombres (44.3%), invirtiendo la epidemiología general — probablemente por sesgo de selección de la muestra clínica.
- La variable con mayor correlación con el diagnóstico es `ca` (cantidad de vasos coloreados por fluoroscopia), consistente con su rol como raíz del árbol de decisión entrenado.S

## 🤖 Modelo

Árbol de decisión (`DecisionTreeClassifier`, `max_depth=4`) entrenado sobre un split 80/20 estratificado.

| Métrica | Valor |
|---|---|
| Accuracy (test) | 77% |
| Recall — clase "con enfermedad" | 84% |

Se priorizó el **recall de la clase positiva** por sobre la accuracy general: en un contexto de diagnóstico médico, un falso negativo (decirle "sano" a alguien enfermo) es más grave que un falso positivo.

## 📁 Contenido del repo

- `heart_disease_analysis.ipynb` — notebook completo con EDA, visualizaciones y modelo
- `heart_disease_cleveland_clean.csv` — dataset limpio utilizado

## 📌 Próximos pasos

- Comparar contra Random Forest y regresión logística
- Ajustar hiperparámetros con validación cruzada
