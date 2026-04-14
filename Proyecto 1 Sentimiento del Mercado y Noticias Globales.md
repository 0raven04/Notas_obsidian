

**Objetivo:** Analizar cómo las noticias globales afectan la percepción de marcas o sectores específicos en tiempo real.

- **Fuente de Datos:** [NewsAPI](https://newsapi.org/) (Gratuita para desarrollo).
    
- **Stack:** Microsoft Fabric (Data Factory, Synapse Data Science, Power BI).
    

### 🛠️ División de Tareas

|**Rol**|**Responsabilidad en el Proyecto**|
|---|---|
|**Data Engineer**|Configura un **Pipeline en Data Factory** para extraer noticias cada hora. Almacena el JSON crudo en el **OneLake** (capa Bronze) y usa Spark para limpiar el texto y guardarlo como tabla Delta (capa Silver).|
|**Data Scientist**|Accede a la capa Silver desde un **Notebook de Synapse Data Science**. Aplica un modelo de Procesamiento de Lenguaje Natural (NLP) para asignar un _sentiment score_ a cada noticia. Guarda los resultados en la capa Gold.|
|**Data Analyst**|Utiliza **Power BI** conectado directamente al Lakehouse. Crea un dashboard que correlacione el volumen de noticias con la positividad/negatividad por país y categoría.|