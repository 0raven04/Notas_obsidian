
**Objetivo:** Detectar comportamientos inusuales en los precios de criptomonedas y predecir tendencias a corto plazo.

- **Fuente de Datos:** [CoinGecko API](https://www.coingecko.com/en/api) (No requiere clave para endpoints públicos).
    
- **Stack:** Databricks (Workflows, Unity Catalog, MLflow, Databricks SQL).
    

### 🛠️ División de Tareas

|**Rol**|**Responsabilidad en el Proyecto**|
|---|---|
|**Data Engineer**|Diseña la **Medallion Architecture**. Implementa un proceso de streaming ligero con **Spark Structured Streaming** para capturar precios. Gestiona la gobernanza y permisos de las tablas usando **Unity Catalog**.|
|**Data Scientist**|Realiza un Análisis Exploratorio de Datos (EDA) para identificar _outliers_. Entrena un modelo de regresión o series temporales (Prophet o XGBoost) para predecir el precio de la siguiente hora, registrando experimentos en **MLflow**.|
|**Data Analyst**|Escribe consultas en **Databricks SQL** para calcular métricas de volatilidad y retorno de inversión (ROI). Construye un **AI/BI Dashboard** con alertas automáticas cuando el precio se desvía del modelo del científico.|