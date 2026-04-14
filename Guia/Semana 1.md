## Semana 1: Administración Avanzada de Linux

_Objetivo: Dominar el sistema para que actúe exactamente como tú quieres._

- **Lunes: Permisos y Seguridad de Archivos.** No solo `chmod`. Estudia los bits especiales (**SUID, SGID, Sticky Bit**) y las **Listas de Control de Acceso (ACLs)**.
    
- **Martes: El Corazón de Systemd.** Aprende a crear tus propios `.service` y `.timer`. Entiende los _targets_ y cómo gestionar dependencias entre servicios.
    
- **Miércoles: SSH como un Pro.** Configuración del `sshd_config`, endurecimiento (hardening), túneles SSH y redireccionamiento de puertos (_Port Forwarding_).
    
- **Jueves y Viernes: Bash Scripting de nivel Ingeniero.** Variables de entorno, condicionales complejos, bucles y, sobre todo, **RegEx** (expresiones regulares) para procesar logs.
    
- **Sábado (Laboratorio):** Crea un script que monitoree el uso de CPU/RAM y, si excede un límite, envíe una notificación y guarde los últimos 20 procesos en un log rotativo.