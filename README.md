# Predicción de Rendimiento de Cultivos (Crop Yield Prediction)

**Predicción del rendimiento agrícola combinando variables climáticas, pesticidas y datos de 4 fuentes independientes**

## Descripción del Proyecto

Este proyecto desarrolla un modelo de regresión para predecir el **rendimiento agrícola (hg/ha)** basándose en:
- **Variables climáticas**: temperatura promedio anual, precipitación anual
- **Factores agrícolas**: uso de pesticidas, tipo de cultivo, ubicación geográfica
- **Dimensión temporal**: datos históricos 1990-2013

El pipeline combina datos de **4 fuentes independientes** en un dataset unificado de 28,242 registros de 101 países y 10 cultivos diferentes.

## Dataset

### Fuentes de Datos
| Fuente | Rows | Columnas Clave |
|--------|------|---|
| `yield.csv` | 56,717 | Area, Item, Year, Value |
| `rainfall.csv` | 6,727 | Area, Year, average_rain_fall_mm_per_year |
| `pesticides.csv` | 4,349 | Area, Year, Value |
| `temp.csv` | 71,311 | country, year, avg_temp |

### Dataset Final
- **Registros**: 28,242 (después de merge inner join)
- **Período**: 1990-2013
- **Países**: 101
- **Cultivos**: 10 (Maize, Rice, Wheat, etc.)
- **Características**: 6 features + 1 target

### Características
| Feature | Tipo | Descripción |
|---------|------|---|
| `Area` | Categórico | País (101 valores únicos) |
| `Item` | Categórico | Tipo de cultivo (10 valores únicos) |
| `Year` | Numérico | Año (1990-2013) |
| `average_rain_fall_mm_per_year` | Continuo | Precipitación anual en mm |
| `pesticides_tonnes` | Continuo | Uso de pesticidas en toneladas |
| `avg_temp` | Continuo | Temperatura promedio anual en °C |
| **Target**: `hg_ha_yield` | Continuo | Rendimiento en hectogramos por hectárea |

## Pipeline de Procesamiento

### 1. Ingesta de Datos
- Lectura de 4 archivos CSV independientes
- Validación de tipos de datos y columnas

### 2. Limpieza
- Filtrado de "Yield" en yield.csv
- Conversión de columnas de precipitación a float64
- Eliminación de valores nulos
- Standardización de nombres de columnas

### 3. Integración
- Merge secuencial por (Area, Year) usando **inner join**
- Retención solo de registros con datos completos en las 4 fuentes
- Reducción de 56,717 registros originales → 28,242 registros finales

### 4. Preparación para Modelado
```python
# Encoding de variables categóricas
LabelEncoder: Area (101 categorías) → [0, 100]
LabelEncoder: Item (10 categorías) → [0, 9]

# Escalado (solo para Linear Regression)
StandardScaler: normalización de features numéricas

# División de datos
Train: 80% (22,593 registros)
Test: 20% (5,649 registros)
```

## Modelos Desarrollados

### Desempeño Comparativo

| Modelo | RMSE_train | RMSE_test | MAE_test | R²_train | R²_test | Diagnóstico |
|--------|-----------|----------|----------|----------|---------|---|
| **Random Forest** | 4,350.68 | 10,065.59 | 4,067.13 | 1.00 | **0.9859** | ✅ Buen ajuste |
| **XGBoost** | 11,830.63 | 14,005.99 | 7,954.96 | 0.98 | 0.9726 | ✅ Buen ajuste |
| Linear Regression | 81,479.41 | 80,920.08 | 62,159.34 | 0.08 | 0.0855 | ❌ Underfitting |

### Modelo Seleccionado: Random Forest

**Hiperparámetros:**
```python
n_estimators=200
max_depth=15
random_state=42
```

**Métricas de Test:**
- **R² = 0.9859** — Explica 98.59% de la varianza en rendimiento
- **RMSE = 10,065.59 hg/ha** — Error promedio en predicción
- **MAE = 4,067.13 hg/ha** — Desviación absoluta promedio

**Diagnóstico de Overfitting:**
- Δ R² = 0.01 (R²_train - R²_test) → Overfitting leve pero controlado
- El modelo memorizó el train (R²_train=1.0) pero generaliza bien al test

---

## Análisis de Importancia de Features

### Ranking Consensual (RF vs XGBoost)

Ambos modelos producen el **mismo ranking exacto**, señal fuerte de que refleja relaciones reales del dominio:

| Rank | Feature | RF Importancia | XGB Importancia | Interpretación |
|------|---------|----------------|-----------------|---|
| 1 | **Item** (cultivo) | 0.610 | 0.460 | Tipo de cultivo domina ampliamente |
| 2 | **avg_temp** | 0.184 | 0.235 | Temperatura crítica para ciclo de crecimiento |
| 3 | **pesticides_tonnes** | 0.121 | 0.181 | Proxy del nivel tecnológico agrícola |
| 4 | **average_rain_fall_mm_per_year** | 0.060 | 0.092 | Lluvia importante pero variable por cultivo |
| 5 | **Area** (país) | 0.020 | 0.024 | Diferencias en sistemas agrícolas nacionales |
| 6 | **Year** | 0.005 | 0.008 | Tendencia temporal débil en 1990-2013 |

### Insights Clave

**`Item` (Tipo de Cultivo) - Variable Dominante:**
- Una hectárea de papas produce **órdenes de magnitud** más hg que una de soya
- Explica el 61% de la varianza en RF → es más determinante que cualquier factor climático
- Implica que **el cultivo debe ser una variable obligatoria** en cualquier modelo predictivo

**Variables Climáticas:**
- Temperatura > Lluvia en importancia
- Temperatura afecta directamente el ciclo de crecimiento
- Lluvia tiene efectos más variables dependiendo del cultivo específico

**Pesticidas como Proxy de Desarrollo:**
- Tercera variable más importante
- Correlaciona con nivel tecnológico agrícola de un país
- Países con más recursos = más pesticidas = mayor rendimiento

**País y Año - Bajo Impacto:**
- País: diferencias ya capturadas por otras variables
- Año: período 1990-2013 sin tendencia temporal fuerte

---

## Requisitos

```
python>=3.8
numpy
pandas
matplotlib
scikit-learn
xgboost
```

### Instalación
```bash
pip install numpy pandas matplotlib scikit-learn xgboost
```

## Uso

### Ejecutar el Pipeline Completo
```bash
jupyter notebook main.ipynb
```

El notebook ejecuta sequencialmente:
1. **Sección 1**: Ingesta de 4 archivos → validación de shapes
2. **Sección 2**: Limpieza individual de cada fuente
3. **Sección 3**: Merge por (Area, Year)
4. **Sección 4**: Encoding y split train-test
5. **Sección 5**: Entrenamiento de 3 modelos
6. **Sección 6**: Diagnóstico de overfitting
7. **Sección 7**: Feature importance
8. **Sección 8-9**: Análisis y conclusiones

### Usar el Modelo Entrenado para Predicciones

```python
# Cargar el dataset y modelo
import pandas as pd
from sklearn.preprocessing import LabelEncoder
from sklearn.ensemble import RandomForestRegressor

# Preparar datos (siguiendo el pipeline del notebook)
df = pd.read_csv("data/yield.csv")  # + merge de otras fuentes
le_area = LabelEncoder()
le_item = LabelEncoder()

X_new = pd.DataFrame({
    'Area': le_area.fit_transform(['Argentina']),
    'Item': le_item.fit_transform(['Maize']),
    'Year': [2013],
    'average_rain_fall_mm_per_year': [1200.0],
    'pesticides_tonnes': [500.0],
    'avg_temp': [18.5]
})

# Predicción
prediccion = modelo_rf.predict(X_new)
print(f"Rendimiento predicho: {prediccion[0]:.0f} hg/ha")
```

## Resultados y Conclusiones

### ✅ Logros Principales
1. **Dataset robusto**: Integración exitosa de 4 fuentes → 28,242 registros limpios
2. **Modelo de alta precisión**: R² = 0.9859 en test set
3. **Interpretabilidad**: Feature importance revela relaciones claras con dominio agrícola
4. **Generalización**: Delta R² = 0.01 indica buen balance entre ajuste y generalización

### 📊 Conclusión
**Random Forest es el modelo seleccionado** para predicción de rendimiento agrícola:
- Supera a XGBoost (R² 0.9859 vs 0.9726)
- Ampliamente superior a regresión lineal (R² 0.9859 vs 0.0855)

La falla de Linear Regression demuestra que **las relaciones entre predictores y rendimiento no son lineales**. Variables categóricas como tipo de cultivo y país tienen **interacciones complejas** que solo los modelos basados en árboles pueden capturar.

### 🎯 Recomendaciones
1. **Incluir obligatoriamente el tipo de cultivo** en futuras versiones — sin él, el modelo pierde ~61% de capacidad explicativa
2. **Investigar cultivo × clima**: ¿Por qué Item domina? ¿Hay interacciones específicas cultivo-temperatura?
3. **Expandir datos**: Incluir más años recientes (post-2013) para capturar tendencias de cambio climático
4. **Productivización**: Serializar el modelo y exponerlo como API REST para predicciones en producción

---

## Estructura de Archivos

```
crop_yield_prediction/
├── main.ipynb              # Notebook principal con pipeline completo
├── paper.pdf              # Documentación teórica/metodología
├── README.md              # Este archivo
├── data/
│   ├── yield.csv          # Datos de rendimiento (56,717 registros)
│   ├── rainfall.csv       # Datos de precipitación (6,727 registros)
│   ├── pesticides.csv     # Datos de pesticidas (4,349 registros)
│   └── temp.csv           # Datos de temperatura (71,311 registros)
└── models/                # (futuro) Modelos entrenados serializados
```

## Autor
Proyecto de Machine Learning enfocado en predicción agrícola basada en datos climáticos y de pesticidas.

## Licencia
Especificar según necesidades del proyecto.
