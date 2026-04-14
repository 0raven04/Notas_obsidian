## Semana 13: Virtualización y Contenedores

_Objetivo: Empaquetar tus aplicaciones para que corran igual en tu laptop que en un servidor profesional._

- **Lunes: Virtualización vs. Contenedores.** Entiende la diferencia técnica entre una VM (máquina virtual) y un contenedor (uso del kernel de Linux, Namespaces y Cgroups).
    
- **Martes: Dominio del Dockerfile.** Instrucciones `FROM`, `RUN`, `COPY`, `ENTRYPOINT` y `CMD`. Aprende a crear imágenes ligeras usando imágenes base como _Alpine_.
    
- **Miércoles: Persistencia y Redes en Docker.** Manejo de **Volumes** y **Bind Mounts**. Creación de redes virtuales con `docker network`.
    
- **Jueves: Docker Compose.** Orquestación local de múltiples contenedores. Cómo levantar una base de datos, un backend y un frontend con un solo comando.
    
- **Viernes: Optimización y Seguridad.** Escaneo de vulnerabilidades en imágenes y uso de _Multi-stage builds_ para reducir el tamaño final de la imagen.
    
- **Sábado (Laboratorio):** Toma la API que hiciste en el Mes 2 y crea un archivo `docker-compose.yml` que levante la API y una base de datos PostgreSQL, asegurándote de que los datos no se borren al apagar el contenedor.