## UDP (User Datagram Protocol)

> [!abstract] Propósito
> 
> Es un protocolo **no orientado a la conexión**. Su prioridad es la velocidad y la baja latencia, sacrificando la fiabilidad. No verifica si los datos llegaron; simplemente los envía.

###  Funcionamiento

A diferencia de TCP, UDP no establece una conexión previa ("dispara y olvida"). Envía unidades de datos llamadas **datagramas** directamente al destino sin esperar confirmación. Esto elimina la sobrecarga de tiempo que genera el chequeo de errores de TCP.

###  Protocolos Asociados

- **[[DNS]]**Consultas rápidas de nombres.
    
- **[[DHCP]]* Asignación de IPs en la red local.
    
- **VoIP / Streaming:** Llamadas de voz y video en vivo.
    
- **Gaming Online:** Movimientos en tiempo real donde la velocidad es vital.
    

### 📖 Caso de Estudio: Streaming de Video en Vivo

En una videollamada, si un pequeño paquete de datos se pierde, verás un "pixelazo" o un pequeño salto en el audio por un milisegundo. Es preferible perder ese microsegundo de información que detener toda la llamada para esperar a que ese paquete perdido se reenvíe (lo que causaría un retraso o _lag_ insoportable).