**Predicción Conformal aplicada a clasificación (MNIST)**

Este repositorio muestra, de forma práctica y reproducible, cómo aplicar predicción conformal sobre un modelo de clasificación estándar.
A partir de probabilidades softmax, se construyen conjuntos de predicción que contienen la clase verdadera con una garantía estadística controlada por un parámetro de riesgo α, sin hacer supuestos sobre la distribución de los datos.

El notebook recorre todo el flujo: entrenamiento del modelo base, calibración conformal, análisis del trade-off entre cobertura y tamaño de conjunto, visualizaciones y ejemplos individuales que ilustran cómo el conjunto de clases se adapta a la incertidumbre del modelo.
