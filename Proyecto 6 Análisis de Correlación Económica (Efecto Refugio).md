
**Objetivo:** Comparar la volatilidad de las acciones tecnológicas frente al Oro y Bitcoin en periodos de crisis.

- **Fuente de Datos:** [Alpha Vantage API](https://www.alphavantage.co/) (Free tier para acciones, forex y crypto).
    
- **Stack:** Híbrido (Azure Data Factory para la orquestación, Databricks para el cálculo pesado).
    

### 🛠️ División de Tareas

| **Rol**            | **Responsabilidad en el Proyecto**                                                                                                                                                                    |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Data Engineer**  | Construye un pipeline en **Azure Data Factory** que dispare notebooks de Databricks. Maneja la lógica de "Backfill" (recuperar datos de los últimos 5 años) sin duplicar registros en la capa Silver. |
| **Data Scientist** | Realiza un **Análisis de Correlación de Pearson** móvil. Identifica qué activos se comportan de forma inversa (cuando uno baja, el otro sube) para sugerir diversificación de cartera.                |
| **Data Analyst**   | Construye un panel de **Gestión de Riesgos**. Visualiza el "Drawdown" máximo de una cartera hipotética durante eventos históricos (como el inicio de una guerra o pandemia).                          |