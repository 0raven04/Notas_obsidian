## Semana 14: Fundamentos de Kubernetes (K8s)

_Objetivo: Aprender a gestionar cientos de contenedores de forma automática._

- **Lunes: Arquitectura de K8s.** Entiende el **Control Plane** (API Server, Scheduler, etcd) y los **Worker Nodes** (Kubelet, Container Runtime).
    
- **Martes: Objetos Básicos (Pods y Deployments).** Aprende por qué nunca debes desplegar un Pod solo, sino usar un _Deployment_ para que el sistema sea "autocurativo".
    
- **Miércoles: Exposición de Servicios.** Diferencia entre `ClusterIP`, `NodePort` y `LoadBalancer`. Configuración de un **Ingress** para manejar el tráfico web.
    
- **Jueves: Configuración y Secretos.** Uso de _ConfigMaps_ y _Secrets_ para inyectar variables de entorno sin exponer contraseñas en el código.
    
- **Viernes: Almacenamiento y Recursos.** Definición de límites de CPU y RAM para tus contenedores y uso de _Persistent Volumes_.
    
- **Sábado (Laboratorio):** Instala **Minikube** o **Kind** en tu Fedora/Arch y despliega tu aplicación de la semana pasada, pero ahora escalándola a 3 réplicas.