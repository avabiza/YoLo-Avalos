# YoLo · Panel de control

## Qué es
Aplicación web para controlar el robot YoLo. En esta etapa simula el envío de comandos desde el panel, actualiza el estado y registra los últimos comandos en el historial, manteniendo los identificadores y atributos requeridos para su funcionamiento.

## Integrantes y roles
- **Brisa Avalos:** gestión del tablero en Trello, configuración y mantenimiento del repositorio `YoLo-Avalos`, diseño de interfaz (`index.html` y `styles.css`) y documentación/bitácora.

## Arquitectura y funcionamiento
El recorrido de las peticiones y mensajes sigue este flujo:

`Frontend (fetch)` $\rightarrow$ `Servidor Node.js (puerto 3000)` $\rightarrow$ `Broker MQTT Mosquitto (puerto 1883)` $\rightarrow$ `ESP32-CAM`

1. **Frontend:** envía solicitudes HTTP mediante `fetch` hacia el servidor en Node.js.
2. **Servidor Node.js (`:3000`):** recibe las peticiones del frontend, procesa la lógica correspondiente y publica/gestiona mensajes hacia el broker MQTT.
3. **Broker Mosquitto (`:1883`):** intermedia los mensajes MQTT dentro de la red local.
4. **ESP32-CAM:** suscripto a los tópicos correspondientes en la misma red Wi-Fi para recibir órdenes y responder según corresponda.

## Esquema de red
![Esquema de red](img/esquema-red.png)
