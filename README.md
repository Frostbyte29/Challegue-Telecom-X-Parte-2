# Telecom X — Predicción de Deserción de Clientes (Parte 2)

## Descripción

Este proyecto es la **Parte 2** del análisis de Telecom X. Mientras que en la Parte 1 se realizó el proceso completo de ETL y análisis exploratorio, en esta segunda etapa aplicamos modelos de Machine Learning para predecir qué clientes tienen mayor probabilidad de abandonar el servicio e identificar los factores que más influyen en esa decisión.

## Estructura del repositorio

```
├── TelecomX_LATAM_Parte2.ipynb   # Notebook principal
├── TelecomX_Parte1_Tratado.csv   # Dataset limpio generado en la Parte 1
├── Graficos/                      # Gráficos generados
│   ├── Proporcion_Desercion.png
│   ├── Correlacion_Desercion.png
│   ├── Matriz_Correlacion_ML.png
│   ├── Analisis_Dirigido_Numericas.png
│   ├── Analisis_Dirigido_Categoricas.png
│   ├── Matrices_Confusion.png
│   ├── CM_Random_Forest.png
│   ├── CM_Regresion_Logistica.png
│   ├── CM_XGBoost.png
│   ├── Comparacion_Modelos.png
│   ├── Importancia_RandomForest.png
│   ├── Coeficientes_RegresionLogistica.png
│   └── Importancia_XGBoost.png
└── README.md
```

## Proceso realizado

### 1. Preparación de los Datos

- Carga del CSV tratado en la Parte 1 (7,032 registros, 25 columnas)
- Eliminación de columnas sin valor predictivo (ID_Cliente, Cargo_Diario, auxiliares de visualización)
- Encoding de variables categóricas: binario para servicios (Yes/No => 1/0) y One-Hot para multicategoría
- Verificación de la proporción de cancelación (26.6% de deserción, desbalance ~3:1)
- Balanceo de clases con SMOTE solo sobre el conjunto de entrenamiento
- Normalización con StandardScaler integrado en un Pipeline para la Regresión Logística

### 2. Correlación y Selección de Variables

- Ranking de las 20 variables más correlacionadas con la deserción
- Matriz de correlación de variables numéricas principales
- Test Chi-Cuadrado para validar estadísticamente la relevancia de las variables categóricas
- Análisis dirigido con boxplots (variables numéricas) y countplots (variables categóricas) según estado de deserción

### 3. Modelado Predictivo

- Separación 80/20 con estratificación antes de cualquier transformación
- Entrenamiento de 4 modelos de clasificación:

| Modelo                         | Rol                                              | Normalización     |
| ------------------------------ | ------------------------------------------------ | ----------------- |
| DummyClassifier                | Baseline de referencia                           | No aplica         |
| Random Forest                  | Clasificador basado en árboles                   | No requiere       |
| Regresión Logística (Pipeline) | Clasificador lineal con StandardScaler integrado | Sí (vía Pipeline) |
| XGBoost                        | Clasificador de gradient boosting                | No requiere       |

### 4. Interpretación y Conclusiones

- Métricas de evaluación: Accuracy, Precision, Recall y F1-Score
- Comparación contra el baseline (DummyClassifier)
- Matrices de confusión por modelo
- Verificación de overfitting (score train vs test)
- Validación cruzada con 5 folds
- Análisis de importancia de variables para los 3 modelos principales (feature*importances* y coeficientes)

## Hallazgos principales

Los tres modelos coinciden en los factores clave de deserción:

1. **Contrato mensual** — principal predictor de abandono
2. **Antigüedad baja** — los primeros meses son el período crítico
3. **Cargos mensuales altos** — percepción de precio vs valor percibido
4. **Cheque electrónico** — método de pago asociado a mayor riesgo
5. **Fibra óptica sin servicios adicionales** — genera insatisfacción

## Recomendaciones

- Implementar un sistema de alerta temprana para identificar clientes con mayor probabilidad de deserción
- Diseñar un programa de onboarding para los primeros 90 días, especialmente para clientes de fibra óptica con contrato mensual
- Ofrecer incentivos para migrar de contratos mensuales a anuales: descuentos, servicios adicionales o meses bonificados
- Promover métodos de pago automáticos sobre cheque electrónico
- Revisar la propuesta de valor de la fibra óptica: incluir soporte técnico y seguridad online como parte del paquete base
- Crear un programa de fidelización que recompense la permanencia

## Cómo ejecutar

Para ejecutar este notebook en Google Colab, sigue los siguientes pasos:

1. Abrir `TelecomX_LATAM_Parte2.ipynb` en Google Colab
2. Subir el archivo `TelecomX_Parte1_Tratado.csv` cuando se solicite
3. Ejecutar todas las celdas en orden
4. Los graficos se generan automaticamente y se guardan en la carpeta `Graficos/`.

## Tecnologías

- **Python** - Lenguaje principal
- **Pandas** - Manipulación y análisis de datos
- **NumPy** - Operaciones numéricas
- **Matplotlib / Seaborn** - Visualización de datos
- **Scikit-learn** - Modelos de ML (Pipeline, StandardScaler, cross_val_score)
- **XGBoost** - Modelo de gradient boosting
- **Imbalanced-learn** - Balanceo de clases (SMOTE)
- **Google Colab** - Entorno de ejecución

## Relación con la Parte 1

Este análisis depende directamente del dataset generado en la Parte 1.

- [Challegue-Telecom-X](https://github.com/Frostbyte29/Challegue-Telecom-X)

---

## Autor

**Carlos Emilio Hurtado Rojas**

GitHub: [Frostbyte29](https://github.com/Frostbyte29)
LinkedIn: [Carlos Emilio Hurtado Rojas](https://www.linkedin.com/in/carlos-emilio-hurtado-rojas-29943621b)
