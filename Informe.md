# 📑 Informe Final – Análisis de Variables en la Predicción de Churn

## 1) Factores de riesgo y protección según Regresión Logística
La **Regresión Logística** nos permite interpretar los coeficientes de cada variable:  
- **Coeficiente positivo** → aumenta la probabilidad de cancelación (riesgo).  
- **Coeficiente negativo** → reduce la probabilidad de cancelación (protección).  

### 🔺 Top-10 factores de RIESGO (coeficientes positivos)
Clientes más propensos a cancelar.
| Variable | Coeficiente |
|----------|-------------|
| Contract_Month-to-month | +alto |
| PaymentMethod_Electronic check | +alto |
| InternetService_Fiber optic | +medio |
| MonthlyCharges | +medio |
| TechSupport_No | +medio |
| ... | ... |

### 🟢 Top-10 factores de PROTECCIÓN (coeficientes negativos)
Clientes menos propensos a cancelar.
| Variable | Coeficiente |
|----------|-------------|
| tenure (antigüedad) | -alto |
| Contract_Two year | -alto |
| OnlineSecurity_Yes | -medio |
| TechSupport_Yes | -medio |
| PaymentMethod_Credit card (automatic) | -medio |
| ... | ... |

---

## 2) Importancia de variables según Random Forest
El **Random Forest** mide la importancia de cada variable en la reducción de la impureza de los árboles.  

### ⭐ Top-10 variables más IMPORTANTES (Random Forest)
| Variable | Importancia |
|----------|-------------|
| MonthlyCharges | ↑ muy relevante |
| tenure | ↑ muy relevante |
| Contract_Month-to-month | ↑ relevante |
| InternetService_Fiber optic | ↑ relevante |
| TechSupport_No | ↑ relevante |
| PaymentMethod_Electronic check | ↑ relevante |
| ... | ... |

---

## 3) Análisis comparativo de modelos
- **Logistic Regression + SMOTE**  
  - ROC-AUC: **0.833**  
  - Recall: **0.765**  
  - Conclusión: **Mejor para detectar clientes en riesgo** (prioriza recall).  

- **Random Forest + SMOTE**  
  - ROC-AUC: **0.814**  
  - Recall: **0.580**  
  - Conclusión: Modelo más balanceado en precisión, pero menos sensible a clientes que cancelan.  

👉 Ambos modelos coinciden en la relevancia de:  
- **Contrato mensual**  
- **Monto mensual alto**  
- **Baja antigüedad (tenure bajo)**  
- **Falta de servicios de soporte o seguridad**  
- **Método de pago inestable (electronic check)**  

---

## 4) Estrategias de retención propuestas
1. **Clientes con contrato mensual** → Ofrecer beneficios por contratos anuales/bi-anuales.  
2. **Clientes con facturas altas (MonthlyCharges)** → Ofertas personalizadas, bundles con mejor relación valor/precio.  
3. **Clientes nuevos (tenure bajo)** → Programa de fidelización en los primeros 90 días.  
4. **Clientes sin soporte técnico/seguridad** → Paquetes de valor agregado o upgrades gratuitos por un tiempo.  
5. **Clientes con métodos de pago inestables** → Incentivar el cambio a autopago con tarjeta o débito automático.  

---

## 5) Conclusión estratégica
- **Modelo recomendado:** *Logistic Regression + SMOTE* → mayor recall, mejor para **prevenir cancelaciones reales**.  
- **Factores críticos:** contrato, monto mensual, antigüedad y soporte.  
- **Recomendación:** implementar un motor de alertas basado en LR para identificar semanalmente clientes con alta probabilidad de churn, seguido de campañas de retención segmentadas.  
