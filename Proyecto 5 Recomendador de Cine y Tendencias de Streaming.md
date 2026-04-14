

**Objetivo:** Analizar qué géneros están en auge y construir un motor de recomendación personalizado.

- **Fuente de Datos:** [The Movie Database (TMDB) API](https://developer.themoviedb.org/docs/getting-started).
    
- **Stack:** Databricks (Unity Catalog, Spark MLLib, Databricks SQL).
    

### 🛠️ División de Tareas

|**Rol**|**Responsabilidad en el Proyecto**|
|---|---|
|**Data Engineer**|Realiza una **Ingesta Incremental** (solo las películas nuevas cada día). Implementa **Unity Catalog** para asegurar que el analista solo vea datos anonimizados de usuarios (si los hubiera) pero el científico vea todo.|
|**Data Scientist**|Implementa un **Sistema de Recomendación** (Filtrado Colaborativo) usando la librería **Surprise** o **Spark MLLib**. Evalúa el modelo mediante métricas de precisión y recall.|
|**Data Analyst**|Crea un dashboard sobre el "Market Share" de los géneros. Responde preguntas como: "¿Están perdiendo popularidad las películas de superhéroes frente al terror?".|