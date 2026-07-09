# Clasificación de Coberturas de la Tierra y Análisis Multitemporal en la Laguna de Sonso mediante XGBoost y SHAP

Este repositorio contiene el flujo de trabajo desarrollado en Python para el procesamiento, modelamiento predictivo y análisis de  de las coberturas la Laguna de Sonso (Valle del Cauca), abarcando un periodo histórico desde 1985 hasta 2025. 

El núcleo del proyecto integra técnicas avanzadas de **Machine Learning** y **Cloud Computing** para automatizar el monitoreo ambiental frente a las presiones antrópicas.

## 🚀 Arquitectura del Pipeline y Contenido del Cuaderno

El Jupyter Notebook está estructurado de manera modular siguiendo las mejores prácticas recomendadas por usuarios de GitHub y en literatura académica:

1. **Preprocesamiento de Datos:**
   * Conexión y descarga de los conjuntos de datos espectrales procesados previamente en *Google Earth Engine* (Landsat/Sentinel).
   * Construcción de variables y cálculo de índices espectrales clave (ej. NDVI).

2. **Análisis Estadístico Reductor (PCA):**
   * Aplicación de *Análisis de Componentes Principales* para evaluar el solapamiento espectral entre coberturas.
   * Justificación matemática y metodológica para la fusión de las clases original "Vegetación arbórea" y "Herbazal" en la macro-clase **"Vegetación terrestre"**.

3. **Entrenamiento y Calibración del Modelo (XGBoost):**
   * División de datos en conjuntos de entrenamiento y test.
   * Configuración y optimización de hiperparámetros del algoritmo de gradiente aumentado *XGBoost* para clasificación multiclase.

4. **Validación y Métricas de Rendimiento:**
   * Generación automática de la **Matriz de Confusión**.
   * Cálculo de métricas globales de rendimiento, logrando una **Exactitud Global de 0.84** y un **Índice Kappa de 0.79**.

5. **Explicabilidad del Modelo (SHAP - SHapley Additive exPlanations):**
   * Implementación de valores SHAP para romper el enfoque de "caja negra" del modelo.
   * Gráficos de importancia global de variables (destacando el rol del NDVI y la banda Blue en la discriminación de coberturas).

6. **Exportación para Análisis Multitemporal:**
   * Generación de archivos ráster clasificados listos para su composición cartográfica final en QGIS para los años 1985, 1988, 1989, 2002 y 2025.

## 🛠️ Tecnologías y Librerías Principales
* **Modelamiento:** `xgboost`
* **Explicabilidad:** `shap`
* **Métricas y Machine Learning:** `scikit-learn`
* **Manipulación de Datos:** `pandas`, `numpy`
* **Visualización:** `matplotlib`, `seaborn`
* **Análisis Espacial (Opcional si usas):** `rasterio`, `geopandas`
