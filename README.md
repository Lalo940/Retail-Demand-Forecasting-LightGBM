# 📊 Optimización de Pronósticos en Retail con Machine Learning (LightGBM)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15DW8yJ-p2Gp4KWacA3CmBIDHD6xnUK0U?usp=sharing)

## 🎯 Contexto y Desafío
En el sector retail, los errores de pronóstico se traducen directamente en costos por exceso de inventario o pérdidas por quiebres de stock. El objetivo de este proyecto fue desarrollar un modelo predictivo avanzado capaz de entender estacionalidades agresivas, tendencias dinámicas y anomalías macroeconómicas en un dataset real de ventas de la industria, superando las limitaciones de los métodos tradicionales de planeación.

## 🛠️ Herramientas y Proceso
* **Entorno:** Python en Google Colab.
* **Algoritmo Principal:** LightGBM Regressor (Gradiente Descendiente basado en Árboles de Decisión).
* **Ingeniería de Características (Feature Engineering):** * Variables de calendario (Mes, Año) para capturar ciclos anuales.
  * Rezagos históricos (`lags` de 1, 2 y 12 meses) para dar contexto de inercia de demanda.
  * Estadísticas móviles (`rolling mean` y `rolling std` de 3 y 6 meses) evitando el *data leakage*.
* **Estrategia de Validación:** División temporal estricta (*Time Series Split*) aislando los últimos 24 meses del histórico como conjunto de prueba (Test) para simular un escenario real de negocio.

## 📈 Resultados y Métricas de Negocio
A diferencia de los enfoques puramente teóricos, el modelo fue evaluado bajo los KPI estándar de la cadena de suministro (*Supply Chain*):

* **WAPE (Weighted Absolute Percentage Error):** **5.09%** ➡️ Demuestra una precisión sobresaliente en el volumen total proyectado.
* **BIAS (Sesgo de Pronóstico):** **-4.52% (Sub-pronóstico)** ➡️ Alerta una ligera tendencia conservadora del modelo en picos de demanda alta, lo cual permite al Demand Planner tomar la decisión estratégica de implementar un stock de seguridad (*safety stock*) controlado para mitigar riesgos de desabasto.

## 📁 Estructura del Repositorio
* `Proyecto_1_Forecasting_Demand_LightGBM.ipynb`: Código fuente documentado paso a paso con la extracción, ingeniería de variables, entrenamiento del modelo y visualizaciones.
