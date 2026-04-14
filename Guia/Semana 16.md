## Semana 16: Infraestructura como Código (IaC) y CI/CD

_Objetivo: Automatizar todo para que un error humano no tire el sistema._

- **Lunes: Introducción a Terraform.** Aprender el lenguaje HCL. Entiende por qué es mejor escribir código para crear un servidor que hacerlo dando clics en una consola web.
    
- **Martes: Terraform State y Recursos.** Cómo Terraform recuerda qué ha creado y cómo actualizar la infraestructura sin destruirla.
    
- **Miércoles: Variables y Módulos.** Crear código reutilizable para que puedas levantar un entorno de "Pruebas" y uno de "Producción" idénticos.
    
- **Jueves: Fundamentos de CI/CD.** El concepto de _Pipeline_. Entender que cada vez que haces un `git push`, el sistema debe probar, construir y desplegar automáticamente.
    
- **Viernes: GitHub Actions.** Creación de flujos de trabajo (.yml) para automatizar el testeo de tu código y la creación de imágenes de Docker.
    
- **Sábado (Laboratorio):** Crea un pipeline en GitHub que, al detectar un cambio en tu código, construya una imagen de Docker, la suba a Docker Hub y (opcionalmente) notifique que el despliegue fue exitoso.