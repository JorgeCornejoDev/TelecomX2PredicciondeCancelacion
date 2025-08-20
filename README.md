# 📊 Telecom X – Predicción de Cancelación de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.9-blue.svg) 
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange.svg)
![SMOTE](https://img.shields.io/badge/SMOTE-Balanced-green.svg)
![Status](https://img.shields.io/badge/Project-Completed-success.svg)

## 📌 Descripción
Este proyecto desarrolla un **pipeline de Machine Learning** para predecir la cancelación de clientes (*churn*) en **Telecom X**.  
La empresa enfrenta una tasa significativa de bajas y busca anticiparse a la pérdida de clientes, identificando los factores clave que influyen en la cancelación y proponiendo **estrategias de retención basadas en datos**.

## 🎯 Objetivos
- Preparar y limpiar los datos (tratamiento de nulos, eliminación de columnas irrelevantes, codificación de variables).  
- Balancear las clases mediante **SMOTE** para mejorar la detección de clientes en riesgo.  
- Entrenar y evaluar modelos de clasificación:
  - **Regresión Logística**
  - **Random Forest**
- Analizar métricas de desempeño (Accuracy, Precision, Recall, F1, ROC-AUC, PR-AUC).  
- Identificar los **principales factores de riesgo y protección** asociados al churn.  
- Proponer **estrategias de retención** basadas en los resultados obtenidos.

## 🛠️ Tecnologías y librerías
- **Python 3.9+**
- **Pandas / NumPy** – Manipulación de datos  
- **Matplotlib / Seaborn** – Visualización  
- **Scikit-Learn** – Modelos clásicos de ML  
- **Imbalanced-Learn (SMOTE)** – Balanceo de clases  
- **XGBoost** (opcional) – Modelos de boosting  
- **SHAP / LIME** (opcional) – Interpretabilidad  


## 📈 Resultados principales
- **Mejor modelo inicial:** *Regresión Logística + SMOTE*  
  - ROC-AUC: **0.833**  
  - Recall: **0.765**  
  - F1: **0.614**  
- **Factores de riesgo:** contrato mensual, altos cargos mensuales, método de pago inestable (electronic check), falta de soporte.  
- **Factores de protección:** antigüedad alta (tenure), contratos largos (1–2 años), soporte técnico/seguridad, autopago con tarjeta.  

## 🧠 Estrategias de retención propuestas
1. **Migrar contratos mensuales** a planes de permanencia con beneficios.  
2. **Revisar clientes con facturas altas** → bundles con mejor relación costo/valor.  
3. **Programa de fidelización temprana** para clientes nuevos.  
4. **Mejoras en soporte técnico** y canales de autogestión.  
5. **Incentivar métodos de pago automáticos** para reducir fricción en cobros.  

## 🚀 Próximos pasos
- Ajuste de **umbrales de decisión** según costo de error (FN vs FP).  
- Probar modelos de **boosting** (XGBoost/LightGBM).  
- **Interpretabilidad avanzada (SHAP/LIME)** para justificar predicciones individuales.  
- Integración de un **motor de alertas de retención**.