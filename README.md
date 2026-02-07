# Análisis Estadístico de Factores de Riesgo Cardiovascular

## Descripción del Proyecto
Este proyecto analiza un conjunto de datos clínicos (`cardio.csv`) para identificar los principales determinantes de salud cardiovascular y predecir riesgos asociados. Se aplicaron técnicas de **estadística inferencial** y **modelos de regresión** para entender cómo variables como la presión arterial, el colesterol y el hábito de fumar impactan en el Índice de Masa Corporal (BMI) y el riesgo de enfermedad coronaria.

## Objetivos
* **Limpiar y preparar los datos**, gestionando valores atípicos (outliers) mediante el Rango Intercuartil (IQR).
* **Determinar la relación** entre variables clínicas (presión sistólica, glucosa) y demográficas.
* **Construir modelos predictivos** para estimar el BMI y la probabilidad de enfermedad coronaria.

## Tecnologías Utilizadas
* **Python** (Pandas, NumPy)
* **Statsmodels** (Regresión Lineal Múltiple, Regresión Logística, Pruebas de Hipótesis)
* **Matplotlib / Seaborn** (Visualización de datos)

## Metodología y Resultados

### 1. Tratamiento de Datos
Se realizó una limpieza exhaustiva eliminando outliers en variables críticas como `sysBP` (Presión Sistólica) y `BMI`, asegurando la robustez de los modelos estadísticos posteriores.

### 2. Modelado Estadístico
* **Regresión Lineal Múltiple:** Se modeló el **BMI** en función de variables como edad, colesterol y presión sanguínea.
    * *Hallazgo:* El modelo explicó una varianza significativa, destacando la fuerte correlación entre la presión sistólica y el BMI.
* **Comparación por Género:** Se segmentó el modelo entre hombres y mujeres.
    * *Resultado:* El modelo ajustó mejor para los **hombres**, sugiriendo que en el grupo femenino existen otras variables latentes (posiblemente hormonales) no incluidas en el dataset que afectan el BMI.

### 3. Predicción de Riesgo (Clasificación)
Se implementó una **Regresión Logística** para predecir la probabilidad de sufrir una enfermedad coronaria (`TenYearCHD`) a 10 años, identificando los factores de riesgo más ponderantes.

## Cómo ejecutar este proyecto
1. Clona el repositorio.
2. Instala las dependencias: `pip install pandas matplotlib seaborn statsmodels`.
3. Ejecuta el notebook `Prueba-Modulo3.ipynb`.
