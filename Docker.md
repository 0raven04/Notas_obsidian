##  1. ¿Qué es y para qué sirve?

Es un archivo de configuración en formato **YAML** que utiliza **Docker Compose**. Su función es definir y correr aplicaciones multi-contenedor. En lugar de escribir comandos gigantes de `docker run` en Terminal, pones todo aquí y solo ejecutas `docker compose up`.

---

##  2. Explicación de sus partes (Línea por línea)

| **Parte**                   | **Función Técnica**                                                                                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`services:`**             | El inicio de todo. Aquí listas los "programas" que quieres que vivan en tu proyecto (ej. base de datos, backend, frontend).                                             |
| **`db:`**                   | El nombre interno del servicio. Puedes ponerle como quieras (ej. `base_datos`).                                                                                         |
| **`image: mariadb:latest`** | Le dice a Docker que descargue la última versión oficial de MariaDB desde Docker Hub.                                                                                   |
| **`container_name:`**       | El nombre que verás al escribir `docker ps`.                                                                                                                            |
| **`restart: always`**       | Si tu laptop se reinicia o el proceso falla, Docker levantará el contenedor automáticamente.                                                                            |
| **`environment:`**          | **Variables de entorno.** Son los ajustes de configuración inicial. Aquí defines la contraseña del `root` y el nombre de la DB inicial.                                 |
| **`ports: "3306:3306"`**    | **Mapeo de puertos.** `[Tu Laptop]:[El Contenedor]`. El primer 3306 es el puerto en tu Fedora para que conectes herramientas como DBeaver o TablePlus.                  |
| **`volumes:`**              | **Persistencia.** Mapea una carpeta local (`./data`) a la carpeta interna donde MariaDB guarda los datos. Sin esto, si borras el contenedor, ¡pierdes tu base de datos! |

services:
  db:
    image: mariadb:latest
    container_name: observatorio_db
    restart: always
    environment:
      MARIADB_ROOT_PASSWORD: root_password
      MARIADB_DATABASE: huaquechula_db
    ports:
      - "3306:3306"
    volumes:
      - ./data:/var/lib/mysql

---

##  3. ¿Cómo editarlo para tus necesidades?

Puedes personalizarlo así:

- **Cambiar Passwords:** Nunca uses `root_password` en algo real. Cámbialo por algo seguro.
    
- **Añadir más servicios:** Puedes agregar un servicio de `phpmyadmin` debajo de `db` para gestionar la base de datos gráficamente.
    
- **Versiones específicas:** En lugar de `latest`, usa versiones fijas (ej. `mariadb:10.6`) para que tu código no se rompa si MariaDB se actualiza.
    

---

##  4. ¿Es la forma estándar o tiene extras?

Este código es una **forma estándar robusta**.

- **Lo indispensable:** `image` y `ports`.
    
- **Lo extra pero necesario:** `volumes` (indispensable para bases de datos) y `restart`.
    
- **Qué le falta:** Redes internas (`networks`). Si añades un servicio de **Laravel**, lo ideal es que ambos estén en la misma red privada para que no tengas que exponer los puertos de la DB al mundo.
    

---

## 5. ¿Cómo crear uno para cualquier proyecto?

1. Crea una carpeta nueva para tu proyecto: `mkdir mi-sistema && cd mi-sistema`.
    
2. Crea el archivo: `touch docker-compose.yml`.
    
3. Ábrelo en **VS Code** y define tus servicios.
    
4. En la terminal, corre: `docker compose up -d` (`-d` es para que corra en segundo plano y te deje seguir usando la terminal).
    

---

##  6. ¿Cuándo y por qué se crea?

**¿Cuándo?**

- Al iniciar cualquier proyecto nuevo de **Laravel, Django o FastAPI**.
    
- Cuando necesitas una herramienta que no quieres instalar "sucio" en tu sistema (como un servidor de Redis o una versión vieja de PHP).
    

**¿Por qué?**

- **Portabilidad:** Si le pasas tu carpeta de proyecto a un compañero, él solo corre `docker compose up` y tendrá exactamente la misma base de datos y configuración que tú.
    
- **Orden:** Evitas llenar tu Fedora de servicios corriendo en segundo plano que consumen RAM y CPU innecesariamente cuando no estás programando.
    
- **Pruebas:** Puedes crear y destruir bases de datos en segundos sin miedo a romper tu sistema operativo.
    


##  Comandos

Comandos esenciales para gestionar el entorno de desarrollo.

- **Iniciar contenedores (segundo plano):**
    
    `./vendor/bin/sail up -d`
    
- **Apagar contenedores (manteniendo datos):**
    
    `./vendor/bin/sail stop`
    
- **Apagar y remover contenedores/redes:**
    
    `./vendor/bin/sail down`
    
- **Estado de los servicios:**
    
    `docker ps` o `docker ps -a`
    
- **Estadísticas de recursos (RAM/CPU):**
    
    `docker stats`
    

##  Gestión de Dependencias y Artisan

Siempre ejecutar a través de Sail para mantener consistencia con la versión de PHP del contenedor.

- **Instalar paquetes con Composer (Ignorando restricciones de PHP):**
    
    `./vendor/bin/sail composer require <package-name> --ignore-platform-req=php`
    
- **Ejecutar Migraciones:**
    
    `./vendor/bin/sail artisan migrate`
    
- **Crear Controlador:**
    
    `./vendor/bin/sail artisan make:controller API/AuthController`
    
- **Listado de Rutas:**
    
    `./vendor/bin/sail artisan route:list`
    

## Base de Datos (MariaDB/MySQL)

Mantenimiento e importación de datos.

- **Acceso directo a la CLI de MariaDB:**
    
    `./vendor/bin/sail mariadb`
    
- **Importar volcado SQL (.sql):**
    
    `cat archivo.sql | docker exec -i <nombre_contenedor_db> mariadb -u sail --password=password <nombre_db>`
    
- **Verificar tablas rápidamente:**
    
    `./vendor/bin/sail mariadb -e "SHOW TABLES;"`
    

##  Solución de Errores y Permisos

Protocolos para resolver conflictos comunes en sistemas Linux/Fedora.

### 1. Permisos de Archivos (Host)

Ejecutar en la raíz del proyecto si los archivos no son legibles por Docker.

```
sudo chown -R $USER:$USER .
sudo chmod -R 755 .
sudo chmod -R 777 storage bootstrap/cache
```

### 2. Conflictos de Seguridad (SELinux)

Si el contenedor no puede leer `composer.json` o carpetas montadas.

- **Etiquetado manual:** `sudo chcon -Rt svirt_sandbox_file_t .`
    
- **Configuración en `docker-compose.yml`:** Añadir el sufijo `:z` (compartido) o `:Z` (privado) a los volúmenes.
    
    `- '.:/var/www/html:z'`
    

### 3. Puertos Ocupados (3306)

Si el contenedor de DB no inicia (`Restarting`), liberar el puerto en el sistema anfitrión.


```
sudo systemctl stop mariadb
sudo systemctl stop mysql
```

### 4. Diagnóstico

- **Logs en tiempo real:**
    
    `./vendor/bin/sail logs -f <nombre_servicio>`
    
- **Limpieza total de caché de Docker:**
    
    `docker system prune`
    

##  Alias Recomendado

Agregar a `.bashrc` o `.zshrc` para simplificar la sintaxis.


```
alias sail='[ -f sail ] && sh sail || sh vendor/bin/sail'
```

---

**URL de acceso local:** `http://localhost`

**Puerto DB predeterminado:** `3306`

> [!TIP] Regla de Oro No pueden existir dos servicios escuchando en el mismo puerto del **Host** (tu Fedora) simultáneamente.

- **localhost**: Es la interfaz de red en bucle (`127.0.0.1`). Siempre es la misma para todos tus proyectos locales.
    
- **Mapeo de Puertos**: Es lo que permite que Docker reciba una petición en `localhost:8080` y la redirija al puerto `80` interno de un contenedor específico.