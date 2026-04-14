
---

##  DHCP (Dynamic Host Configuration Protocol)

> [!abstract] Propósito
> 
> Automatizar la asignación de direcciones IP y otros parámetros de red (máscara, puerta de enlace, DNS) a los dispositivos. Evita la configuración manual y previene conflictos de IPs duplicadas en la red.

###  Funcionamiento (Proceso DORA)

El intercambio de mensajes entre cliente y servidor sigue cuatro pasos:

1. **Discovery (Descubrimiento):** El cliente envía un broadcast buscando un servidor.
    
2. **Offer (Oferta):** El servidor ofrece una IP disponible de su _pool_.
    
3. **Request (Solicitud):** El cliente solicita formalmente usar esa IP.
    
4. **Acknowledgment (Reconocimiento):** El servidor confirma y asigna la IP por un tiempo determinado (_Lease time_).
    

###  Protocolos Asociados

- **Puertos:** `67` (Servidor) y `68` (Cliente).
    
- **Transporte:** Basado en ******[[UDP]]**.
    
- **Parámetros entregados:** Dirección IP, Máscara de subred, Gateway, Servidores DNS.
    

###  Caso de Estudio: Redes Wi-Fi de Aeropuertos

En entornos de alta rotación, el DHCP es crítico. Utiliza tiempos de concesión (_lease times_) muy cortos (ej. 30 minutos). Esto permite que, cuando un pasajero se va, su IP sea liberada casi de inmediato para un nuevo usuario, maximizando el uso de un rango limitado de direcciones.

---
#Nodos #Redes #Protocolos #Infraestructura