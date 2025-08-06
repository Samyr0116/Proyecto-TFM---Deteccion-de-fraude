# Trabajo Fin de Máster: Uso de algoritmos de machine learning para la detección de anomalías en transferencias bancarias digitales.
Este proyecto implementa un sistema híbrido de detección de fraudes en transferencias digitales, integrando un autoencoder no supervisado con algoritmos supervisados como XGBoost, Random Forest, LightGBM y Regresión Logística. El sistema aprovecha el error de reconstrucción (MSE) como variable explicativa y aplica técnicas de rebalanceo como SMOTE. Se evalúan métricas como F1-score y recall, y se aplican técnicas de interpretabilidad (SHAP, Permutation Importance).

# Objetivo del proyecto
Diseñar y evaluar un enfoque híbrido que combine autoencoders y modelos supervisados para la detección de fraude en transferencias bancarias digitales, incorporando el error de reconstrucción como variable explicativa y analizando su impacto en la capacidad predictiva y la interpretabilidad de los modelos.

# Dataset
- Fuente: Credit Card Fraud Detection (Kaggle).
- Registros: 284,807 transacciones, con solo 0.17% de fraudes.
- Características: Anonimizadas mediante PCA.
- Variables derivadas: Hour, MSE (error reconstrucción).

# Modelos y técnicas
- Modelos supervisados: XGBoost, Random Forest, LightGBM, Logistic Regression.
- Modelo no supervisado: Autoencoder entrenado con transacciones legítimas.
- Rebalanceo: SMOTE, class_weight, scale_pos_weight.
- Interpretabilidad: SHAP, Permutation Importance.

# Resultados
- Mejor modelo: XGBoost (base + MSE), con F1-score = 0.8681, Precision = 0.9404, Recall = 0.8061.
- La inclusión del MSE mejoró el rendimiento y la interpretabilidad en la mayoría de modelos.
- SMOTE incrementó el recall pero redujo precisión en algunos modelos.
- Los modelos ponderados generaron más falsos positivos.

# Conclusiones
- Los enfoques híbridos permiten combinar la capacidad de detección de autoencoders con el poder clasificatorio de los modelos supervisados.
- El uso del MSE mejora la capacidad predictiva y la explicación del modelo.
- El estudio demuestra la efectividad del aprendizaje automático en contextos de fraude digital con desbalance extremo.

# Recomendaciones futuras
- Validar el enfoque en contextos reales o con nuevos tipos de fraude.
- Explorar autoencoders más complejos y datos con etiquetas adicionales (canal, geolocalización, frecuencia).
- Implementar detección en tiempo real con flujos de datos (streaming).
- Fortalecer la explicabilidad con LIME u otros métodos.

