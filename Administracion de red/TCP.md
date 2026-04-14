# Protocolos de Transporte: TCP vs UDP

##  TCP (Transmission Control Protocol)

> [!abstract] Propósito
> 
> Es un protocolo **orientado a la conexión**. Su objetivo principal es garantizar que todos los datos lleguen a su destino en el orden correcto y sin errores. Es el "mensajero certificado" de internet.

###  Funcionamiento

TCP utiliza un proceso de tres vías (**Three-Way Handshake**) para establecer una conexión antes de enviar datos:

1. **SYN:** El cliente pide sincronizar.
    
2. **SYN-ACK:** El servidor responde que está listo.
    
3. **ACK:** El cliente confirma y comienza la transmisión.
    

Durante la transmisión, si un paquete se pierde, TCP lo reenvía automáticamente. También controla el flujo para no saturar al receptor.

### 🛠️ Protocolos Asociados

- **HTTP/HTTPS:** Navegación web (donde no pueden faltar letras o imágenes).
    
- **SSH:** Acceso remoto seguro.
    
- **FTP:** Transferencia de archivos.
    
- **SMTP:** Envío de correos electrónicos.
    

###  Caso de Estudio: Transacciones Bancarias

Imagina que transfieres dinero. Si el paquete que dice "restar $100" llega pero el de "a la cuenta X" se pierde, el sistema fallaría. TCP asegura que la comunicación sea íntegra; si algo falla, la sesión se detiene o se reintenta hasta que todo esté completo.