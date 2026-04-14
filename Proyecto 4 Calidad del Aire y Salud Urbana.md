

**Objetivo:** Monitorear la contaminación en tiempo real para predecir "alertas ambientales" en ciudades específicas.

- **Fuente de Datos:** [OpenAQ API](https://openaq.org/) (Datos globales de calidad del aire totalmente abiertos).
    
- **Stack:** Microsoft Fabric (Real-Time Intelligence, OneLake, Power BI).
    

### 🛠️ División de Tareas

|**Rol**|**Responsabilidad en el Proyecto**|
|---|---|
|**Data Engineer**|Configura un **Eventstream en Fabric** para capturar datos de sensores en tiempo real. Utiliza un **Notebook de Spark** para normalizar unidades de medida (unificar microgramos vs partes por millón) en el Lakehouse.|
|**Data Scientist**|Crea un modelo de **Series Temporales** (como LSTM o Prophet) para predecir los niveles de $PM_{2.5}$ en las próximas 24 horas basándose en datos históricos.|
|**Data Analyst**|Diseña un **Reporte en Tiempo Real** que alerte a las autoridades de salud cuando la predicción supere los límites legales de contaminación.|