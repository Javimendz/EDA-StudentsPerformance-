# Proyecto RA2 – Análisis Exploratorio de Datos (EDA)

Curso de Especialización en Inteligencia Artificial

**Autores:** Mara Romero y Francisco Javier Méndez Terrones

## Descripción

Análisis exploratorio del dataset **Students Performance in Exams** (1000 alumnos, 8 variables).
El objetivo es predecir si un alumno obtiene **70 o más en matemáticas** (clasificación binaria).

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `RA2_Mara_Romero_FranciscoJavier_Mendez.ipynb` | Notebook de Colab ejecutado con todo el análisis |
| `StudentsPerformance.csv` | Dataset utilizado |
| `RA2_Mara_Romero_FranciscoJavier_Mendez.txt` | Transcripción del vídeo |

## Puntos desarrollados

1. Extracción de datos
2. Variables, tipos de datos y tipo de problema
3. Datos missing (simulación e imputación con media y moda)
4. Codificación de variables categóricas (one-hot encoding)
5. Distribución de variables (histogramas, asimetría y curtosis)
6. Valores anómalos (boxplots y método IQR)
7. Correlación entre variables
8. Ingeniería de variables (`humanities_avg`, `read_write_diff`)
9. Normalización y estandarización
10. Importancia de variables (Random Forest)
11. Balanceo de clases con SMOTE y comparación de resultados

## Cómo ejecutarlo

1. Abrir el notebook en [Google Colab](https://colab.research.google.com/).
2. Subir `StudentsPerformance.csv` a la sesión de Colab.
3. Ejecutar todas las celdas (*Entorno de ejecución → Ejecutar todas*).

## Vídeo

Explicación del proyecto en YouTube: https://youtu.be/9YkIXkV46F8

## Tecnologías

Python · Google Colab · pandas · NumPy · matplotlib · seaborn · scikit-learn · imbalanced-learn
