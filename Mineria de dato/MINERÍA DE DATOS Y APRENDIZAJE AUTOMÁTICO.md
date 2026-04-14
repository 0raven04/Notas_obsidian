# Inteligencia de Negocios y Analítica

## 1.1 Definición de Business Intelligence (BI)

La **Inteligencia de Negocios** es un término paraguas que abarca aplicaciones, infraestructura, herramientas y mejores prácticas que facilitan el acceso y análisis de la información.

> [!QUOTE] Definición del TDWI
> 
> "La combinación de tecnología, herramientas y procesos que permiten transformar datos almacenados en **información**, esta información en **conocimiento** y este conocimiento dirigido a un **plan o estrategia comercial**."

### Objetivos estratégicos:

- Optimizar la utilización de recursos.
    
- Monitorear el cumplimiento de objetivos.
    
- Mejorar la capacidad de toma de decisiones para obtener mejores resultados.
    
- **Proceso clave:** Convertir datos en conocimiento.
    

---

## 1.2 Business Analytics y Big Data

### Business Analytics (BA)

Se define como la comprensión de soluciones para construir modelos de análisis y simulaciones. A diferencia del BI tradicional, se enfoca más en **predecir estados futuros**.

- **Herramientas comunes:** OLAP (Procesamiento analítico en línea), estadísticas, minería de datos e Inteligencia Artificial (Machine Learning y Deep Learning).
    
- **Relación:** El BA se suele integrar como un subconjunto dentro de la Inteligencia de Negocios.
    

### Big Data

Es una tendencia tecnológica (_buzzword_) que refiere a colecciones de datos (tradicionales y digitales) que, por su volumen y complejidad, **no pueden ser procesados por sistemas de gestión de bases de datos tradicionales**.

---

## 1.3 Arquitectura de un Sistema de Negocios

La arquitectura se centra en capturar, acceder, almacenar, procesar y visualizar los datos. Se compone de capas que aseguran la calidad y el flujo de la información.

### Arquitectura de 5 capas (Ong et al., 2011)

1. **Capa de fuentes de datos:** (Internas y externas como partners, internet, gobiernos).
    
2. **Capa de proceso ETL:** (Extract, Transform, Load).
    
3. **Capa de Almacenamiento** (Data Warehouse).
    
4. **Capa de Análisis.**
    
5. **Capa de Presentación/Visualización.**
    

> [!IMPORTANT] Proceso ETL
> 
> Se centra en la **Extracción** de la fuente, **Transformación** (limpieza y normalización) y **Carga** en el sistema de destino.

---

## 🔗 Blockchain en los Negocios

Es un **libro mayor compartido e inmutable** para registrar transacciones y seguimiento de activos.

### Elementos Clave:

- **Tecnología de contabilidad distribuida:** Todos los participantes tienen acceso al mismo registro; se elimina la duplicación.
    
- **Registros inmutables:** No se pueden alterar. Los errores se corrigen con una nueva transacción visible, nunca borrando la anterior.
    
- **Contratos inteligentes:** Programas que se ejecutan automáticamente cuando se cumplen condiciones predeterminadas (ej. pagos automáticos).
    

### ¿Cómo funciona?

1. Cada transacción es un **bloque de datos**.
    
2. Cada bloque se conecta al anterior y al posterior, creando una **cadena irreversible**.
    
3. La seguridad aumenta con cada bloque añadido (inmutabilidad).
    

---

## 📈 Big Data Analytics

Proceso de inspeccionar y modelar Big Data para descubrir información relevante.

| **Tipo de Analítica** | **Pregunta Clave**  | **Descripción**                                                             |
| --------------------- | ------------------- | --------------------------------------------------------------------------- |
| **Descriptive**       | ¿Qué pasó?          | Usa datos históricos para entender el pasado.                               |
| **Predictive**        | ¿Qué pasará?        | Usa algoritmos y datos históricos para predecir futuros.                    |
| **Prescriptive**      | ¿Qué debemos hacer? | Identifica la mejor estrategia para optimizar resultados y reducir riesgos. |

### Niveles de Madurez:

- **Basic Analytics:** Reportes estándar y salidas básicas. (Práctica estándar hoy en día).
    
- **Advanced Analytics:** Modelos sofisticados que proveen conocimientos antes inalcanzables.


### Regresión lineal 
Es una tecnica 

> [!IMPORTANT] VARIABLES
> 
> Y Es la variable que deseamos PREDECIR o ESTIMAR 
X 

> [!example] Ejemplo
> eseamos predecir el sueldo mensual en funcion a la edad de n trabajador limeño
> Sueldo Y
> Edad x

![[img_1.png]]


---
# Big Data & Data Mining

## Casos de Uso de Big Analytics

- **Prevención de crímenes:** Modelado predictivo para identificar zonas de alto riesgo.
    
- **Previsión de ventas:** Análisis de tendencias de consumo y demanda.
    
- **Salud mental:** Análisis del estado de ánimo de pacientes con depresión.
    
- **Nacimientos prematuros:** Identificación de factores de riesgo mediante datos clínicos.
    

## Metodologías y Algoritmos

- **Series temporales y Data Mining:** Para análisis de datos secuenciales.
    
- **Máquinas de Vectores de Soporte (SVM):** Clasificación y regresión avanzada.
    
- **K-vecinos más cercanos (K-NN):** Algoritmo basado en proximidad.
    

---

## Fases del Proceso de Minería de Datos

Estas seis fases permiten la evaluación del proceso, los resultados y su posible integración.

1. **Definición del problema o selección de datos específicos**
    
    - Los profesionales determinan los objetivos según el proyecto.
        
    - La problemática se conceptualiza en términos técnicos de _Data Mining_.
        
2. **Análisis y exploración de propiedades**
    
    - Recolección, descripción y exploración de los datos seleccionados mediante herramientas típicas de análisis.
        
3. **Transformación de entradas o preparación de datos**
    
    - Limpieza y preprocesamiento de los datos para su posterior uso.
        
4. **Modelado y evaluación**
    
    - Se eligen modelos de representación adecuados según los datos y la aplicación.
        
    - Se realiza una evaluación implícita. Esta fase es **iterativa**: puede repetirse hasta que el resultado sea satisfactorio.
        
5. **Extracción de conocimiento**
    
    - Se extrae información vital de los modelos aprobados.
        
    - Se cuestiona el valor real del conocimiento obtenido y sus posibles implementaciones.
        
6. **Interpretación e implementación**
    
    - Los resultados se exportan a bases de datos o plataformas especializadas.
        
    - El cliente determina su utilidad y, de ser aceptados, se inicia el proceso de integración.
        

---
# Análisis de Texto y Procesamiento de Lenguaje Natural (PLN)

El lenguaje natural (como el español) es el mecanismo de entrada de datos más importante y eficiente de los seres humanos, superando incluso a la visión. Por ello, su comprensión es una de las tareas clave para dotar de inteligencia a los agentes computacionales.

### Aplicaciones Principales

- **Clasificación de Correo:** Lectura y filtrado automático de millones de emails para detectar _spam_.
- **Análisis de Sentimiento:** Clasificación de tuits o reseñas como **positivos** o **negativos**.
    
- **Sistemas de Respuesta Compleja:** Ejemplo notable es **IBM Watson**, capaz de procesar lenguaje complejo para responder preguntas.
    

### El Proceso de Análisis

Para que una máquina "entienda" el texto, generalmente sigue estos niveles de análisis:

1. **Análisis Morfológico:** Identificación de la estructura interna de las palabras (raíces, prefijos, sufijos).
    
2. **Análisis Sintáctico:** Determinación de la estructura de las oraciones y las relaciones entre palabras.
    
3. **Análisis Semántico:** Extracción del significado real y la intención detrás de las palabras.
    
4. **Análisis Pragmático:** Interpretación del contexto y cómo este afecta al significado.
    

Aquí tienes una versión adaptada para **Obsidian**, corrigiendo la ortografía, mejorando la estructura con Markdown y añadiendo una tabla clara. He incluido etiquetas (`tags`) y enlaces internos sugeridos para que aproveches el potencial de tu base de conocimientos.

---

# Árboles de Decisión y Bosques Aleatorios

> [!ABSTRACT] Definición
> 
> Un **árbol de decisión** es un algoritmo de aprendizaje supervisado utilizado tanto para **clasificación** como para **regresión**. Es fundamental para identificar las características más influyentes en un conjunto de datos.

## 🌟 Características Principales

- **Intuitivo:** Su representación gráfica facilita la interpretación del flujo de decisiones.
    
- **Multidimensional:** Permite manipular datos complejos con buena precisión.
    
- **Sin Normalización:** No requiere escalado de datos (como estandarización), ya que cada atributo se maneja de forma independiente.
    
- **Versátil:** Útil para mostrar cómo fluye un proceso basado en reglas lógicas.
    

---

## Estructura y Funcionamiento

El árbol se compone de una serie de **nodos** que aplican reglas de decisión evaluando los atributos de las muestras. Dependiendo de si los valores superan un umbral, las muestras se dividen en **ramas** o subconjuntos.

### Tipos de Separación de Atributos

1. **Discreto:** Se crea una rama para cada valor posible del atributo.
    
    - _Ejemplo:_ Color {Rojo, Verde, Azul}.
        
2. **Continuo:** El atributo $A$ se compara con un valor umbral (frecuentemente el punto medio entre instancias), generando salidas tipo $A < umbral$ o $A \geq umbral$.
    
3. **Discreto y Binario:** La separación se reduce a dos resultados posibles (Sí/No).
    

### Proceso de Construcción (Recursivo)

Para construir el árbol, se siguen estos pasos de forma iterativa:

1. **Selección:** Escoger un atributo del conjunto de datos.
    
2. **Cálculo de Importancia:** Determinar qué atributo es más significativo para separar los datos, buscando la **máxima pureza** en los nodos resultantes (usando métricas como la _Entropía_ o el _Índice Gini_).
    
3. **División:** Partir el conjunto original hasta que todas las muestras en un nodo pertenezcan a la misma clase (**Nodos Hoja**).
    

---

##  Ejemplo Práctico: Aprobación de Préstamos

A continuación, se presenta un conjunto de datos para predecir si un préstamo será aprobado basado en si el cliente tiene casa propia e ingresos anuales.

|**ID Cliente**|**Tiene Casa**|**Ingreso Anual**|**Aprobado**|
|---|---|---|---|
|1|NO|Bajo|**NO**|
|2|SI|Medio|**SI**|
|3|SI|Alto|**SI**|
|4|NO|Alto|**SI**|
|5|SI|Bajo|**SI**|
|6|NO|Bajo|**NO**|
|7|NO|Medio|**NO**|
|8|SI|Alto|**SI**|
|9|NO|Alto|**SI**|
|10|NO|Bajo|**NO**|

### Esquema de Reglas Sugerido

Para este caso, el árbol podría estructurar las reglas así:

1. **¿Tiene Casa?**
    
    - **SÍ** $\rightarrow$ Préstamo Aprobado (Alta probabilidad).
        
    - **NO** $\rightarrow$ Evaluar **Ingreso Anual**:
        
        - Alto $\rightarrow$ Aprobado.
            
        - Medio/Bajo $\rightarrow$ Rechazado.
            

