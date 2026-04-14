
**Objetivo:** Evaluar cómo las condiciones climáticas afectan los tiempos de entrega o la demanda de productos.

- **Fuente de Datos:** [OpenWeatherMap API](https://openweathermap.org/api).
    
- **Stack:** Híbrido (Azure Databricks para procesamiento, Fabric para visualización).
    

### 🛠️ División de Tareas

|**Rol**|**Responsabilidad en el Proyecto**|
|---|---|
|**Data Engineer**|Crea un proceso de ingesta que combine datos históricos de ventas (locales) con datos climáticos de la API. Optimiza las tablas usando `Z-ORDER` por "Ciudad" y "Fecha" para acelerar las consultas.|
|**Data Scientist**|Desarrolla un modelo de **Clustering** para agrupar ciudades por "riesgo climático". Determina qué factores (lluvia, viento, nieve) tienen mayor correlación con el retraso de pedidos mediante importancia de variables.|
|**Data Analyst**|Diseña una solución de **Storytelling**. No solo muestra el clima, sino que recomienda a los gerentes de logística qué rutas evitar o cuántos conductores adicionales asignar según el pronóstico para los próximos 5 días.|