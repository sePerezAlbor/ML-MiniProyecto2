# **Contextualización**

## **Predicción del precio y clasificación de autos usados**

Este proyecto forma parte del curso de *Machine Learning* de la Universidad del Norte y corresponde al Proyecto Integrador 2. El objetivo es desarrollar modelos supervisados de **regresión** y **clasificación binaria**, utilizando **regresión lineal regularizada** (Ridge y Lasso) y **regresión logística**, con ajuste de hiperparámetros mediante **GridSearchCV**.

### **Objetivo general**

1. **Estimar el precio de un vehículo usado** a partir de sus principales características técnicas, operativas y de mercado.  
2. **Clasificar la demanda del vehículo** mediante la creación de una variable binaria *HighDemand*, definida en función de la mediana de los precios.

### **Contexto aplicado**

Las plataformas de compra-venta de autos usados requieren herramientas predictivas que permitan valorar de forma rápida y confiable los vehículos y anticipar su nivel de demanda. Con datos históricos de ventas es posible entrenar modelos que apoyen a compradores y vendedores en la toma de decisiones informadas.

### **Enfoque metodológico**

El proyecto incluye el **preprocesamiento de datos**, la construcción de la variable *HighDemand*, el entrenamiento de modelos con **validación cruzada** y la evaluación de su desempeño usando métricas adecuadas (MAE, RMSE, R² para regresión; accuracy, precision, recall, F1-score, ROC-AUC y matriz de confusión para clasificación). También se generarán visualizaciones que respalden el análisis y permitan comparar los resultados de los modelos.

### **Resultado esperado**

Un notebook modular y documentado que presente el preprocesamiento, los mejores hiperparámetros encontrados con GridSearchCV, los resultados de las métricas y un análisis crítico sobre las variables más influyentes en la predicción de precios y demanda.
