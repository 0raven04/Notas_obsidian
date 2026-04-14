DNS (Domain Name System)

> [!abstract] Propósito
> 
> El DNS es el sistema encargado de traducir nombres de dominio legibles para humanos (ej. `google.com`) en direcciones IP numéricas (ej. `142.250.190.46`). Su objetivo es facilitar la navegación sin que el usuario deba memorizar secuencias complejas de números.

### Funcionamiento

El proceso de resolución se basa en una estructura jerárquica y distribuida:

1. **DNS Recurrente:** El servidor de tu ISP recibe la consulta inicial.
    
2. **Servidores Raíz (.):** Dirigen la consulta al servidor TLD correspondiente.
    
3. **Servidores TLD (Top-Level Domain):** Gestionan extensiones como `.com`, `.org`, `.net`.
    
4. **Servidores Autoritatitvos:** Poseen el registro final (Registro A) y entregan la IP al cliente.
    

###  Protocolos Asociados

- **Puerto:** `53`
    
- **[[UDP]]** Para consultas rápidas y ligeras (la gran mayoría).
    
- **[[TCP]]** Para transferencias de zona entre servidores o respuestas que exceden los 512 bytes.
    
- **Tipos de Registros comunes:** `A` (IPv4), `AAAA` (IPv6), `MX` (Correo), `CNAME` (Alias).
    

###  Caso de Estudio: Caída de Dyn (2016)

Un ataque de denegación de servicio (DDoS) contra el proveedor de DNS **Dyn** demostró la fragilidad de la red. Aunque los servidores de sitios como Twitter o Spotify estaban activos, eran "invisibles" para el mundo porque el sistema de traducción (DNS) no respondía, dejando a millones de usuarios sin acceso.