# Tecnologías Emergentes para Control de APIs

**Competencia específica:** Gestionar servicios web y APIs de alta calidad, conforme a estándares de procesos mediante el uso de herramientas y metodologías reconocidas en la industria de la ingeniería de software.

---

## Unidad 1: Modelos de Procesos de Calidad

Los modelos de procesos de calidad son metodologías diseñadas para mejorar la gestión y el desarrollo de software. Proporcionan un marco estructurado para aumentar la eficiencia y la calidad.

### 1.1 Modelos de Procesos

#### MoProSoft (Modelo de Procesos Para La Industria del Software)

Modelo mexicano diseñado para **PyMEs**. Alineado con el estándar internacional **ISO/IEC 15504**.

- **Niveles Organizativos:**
    
    1. Alta Dirección
        
    2. Gerencia
        
    3. Operación
        
- **Principios:**
    
    - Mejora continua y adaptabilidad.
        
    - Procesos claros, simples y documentados.
        
    - Orientación a resultados.
        

#### Niveles de Madurez en MoProSoft

|**Nivel**|**Descripción**|
|---|---|
|1|Procesos iniciales|
|2|Procesos administrados|
|3|Procesos establecidos|
|4|Procesos predecibles|
|5|Optimización continua|

---

### 1.2 Servicios Web y APIs

- **Servicio Web:** API diseñada específicamente para la comunicación entre sistemas a través de la web (HTTP) usando protocolos como SOAP o REST.
    
- **API:** Conjunto de reglas y definiciones que permiten la comunicación entre aplicaciones.
    

#### Protocolos de Comunicación

|**Protocolo**|**¿Usa HTTP?**|**Métodos / Modelo**|**Uso común**|
|---|---|---|---|
|**HTTP**|Sí|GET, POST, PUT...|APIs REST|
|**HTTPS**|Sí|Igual que HTTP|APIs Seguras|
|**WebSocket**|No|Eventos|Tiempo Real|
|**gRPC**|No|RPC|Microservicios|
|**SOAP**|No|XML|Sistemas Legacy|
|**GraphQL**|Sí|POST|APIs Modernas|

#### Métodos HTTP (Operaciones)

> Los métodos HTTP definen las acciones que un cliente puede realizar sobre los recursos de una API.

- `GET`: Consultar datos.
    
- `POST`: Crear nuevo recurso.
    
- `PUT`: Actualizar recurso (completo).
    
- `PATCH`: Actualizar recurso (parcial).
    
- `DELETE`: Eliminar.
    
- `OPTIONS`: Ver métodos permitidos.
    

#### Pasarelas de Pagos

Permiten procesar pagos de forma segura sin almacenar datos sensibles (Cumplimiento **PCI DSS**).

- **Ejemplos:** Stripe, PayPal, Mercado Pago, OpenPay.
    
- **Endpoints comunes:** `POST /payments`, `GET /payments/{id}`, `POST /refunds`.
    

---

### 1.3 CMMI (Capability Maturity Model Integration)

Modelo desarrollado por el **SEI** (Carnegie Mellon) para evaluar y mejorar la capacidad de los procesos.

- **Fundamentos:** Gestión basada en procesos, medición, análisis y reducción de riesgos.
    
- **Estructura de Madurez:**
    
    1. **Inicial:** Procesos caóticos.
        
    2. **Gestionado:** Proyectos básicos controlados.
        
    3. **Definido:** Procesos estandarizados en toda la organización.
        
    4. **Gestionado Cuantitativamente:** Uso de métricas estadísticas.
        
    5. **Optimizado:** Mejora continua proactiva.
        

---

### 1.4 Comparativa de Modelos

|**Característica**|**MoProSoft**|**CMMI**|**ISO/IEC 27001**|
|---|---|---|---|
|**Origen**|México|EE.UU.|Internacional|
|**Enfoque**|PyMEs de Software|General / Gran Escala|Seguridad de Información|
|**Objetivo**|Estandarizar procesos|Calidad y Productividad|Confidencialidad e Integridad|
|**Certificación**|Nacional (México)|Reconocimiento Mundial|Reconocimiento Mundial|

---

## Unidad 2: Servicios Web y APIs

### 2.1 Arquitectura y Anatomía

- **SOA (Arquitectura Orientada a Servicios):** Paradigma donde los componentes son servicios independientes y reutilizables.
    
- **Tipos de APIs:**
    
    - **Privadas:** Uso interno.
        
    - **Públicas:** Disponibles para desarrolladores externos.
        
    - **Asociadas:** Para socios de negocios específicos.
        

#### Anatomía de una petición HTTP

1. **URL:** Dirección del recurso.
    
2. **Método:** Acción (GET, POST, etc.).
    
3. **Encabezados (Headers):** Metadatos (Tokens, Content-Type).
    
4. **Cuerpo (Body):** Datos enviados (JSON/XML).
    

### 2.1.4 XML y JSON

Son los formatos estándar para el intercambio de información entre sistemas:

- **XML (Extensible Markup Language):** Estructura jerárquica basada en etiquetas. Es más robusto pero pesado. Es el estándar utilizado en protocolos **SOAP**.
    
- **JSON (JavaScript Object Notation):** Formato ligero y fácil de leer tanto para humanos como para máquinas. Es el estándar de facto para **APIs REST**.
    

### 2.1.5 REST y Principios de Diseño

**REST (Representational State Transfer)** es un estilo arquitectónico que rige el comportamiento de la mayoría de las APIs modernas bajo estos principios:

1. **Sin estado (Stateless):** Cada petición del cliente al servidor debe contener toda la información necesaria para entenderla; el servidor no guarda sesiones del cliente.
    
2. **Cliente-Servidor:** Separación clara entre la interfaz de usuario y el almacenamiento de datos.
    
3. **Cacheable:** Las respuestas deben definirse como cacheables o no para mejorar el rendimiento.
    
4. **Interfaz Uniforme:** Uso estandarizado de métodos HTTP (GET, POST, etc.) y URIs.
    

---

##  Implementación en Laravel (API REST)

Para crear una API en Laravel, seguimos el patrón **Modelo-Controlador-Ruta**.

### 1. Creación del Modelo y Migración

Primero, generamos el modelo que representará nuestra tabla en la base de datos:

Bash

```
php artisan make:model NombreDelModelo -m
```

_(El flag `-m` crea automáticamente el archivo de migración en `database/migrations`)_.

### 2. Creación del Controlador de API

Para manejar la lógica, creamos un controlador con los métodos de recursos predefinidos:

Bash

```
php artisan make:controller Api/NombreController --api
```

_(El flag `--api` omite los métodos `create` y `edit`, ya que las APIs solo usan procesos de datos, no formularios HTML)_.

### 3. Definición de Rutas

En Laravel, las rutas de API se definen en el archivo `routes/api.php`. Esto les añade automáticamente el prefijo `/api/`.

PHP

```
use App\Http\Controllers\Api\NombreController;
use Illuminate\Support\Facades\Route;

// Ruta automática para todos los métodos (Index, Store, Show, Update, Destroy)
Route::apiResource('recursos', NombreController::class);
```

---

