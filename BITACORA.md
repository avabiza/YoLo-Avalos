# Bitácora — Proyecto YoLo

## Dia uno
- Revisé las consignas del TP N°9 y las adapte a un trabajo individual.
- Armé el tablero en Trello (`TP10 · Avalos`) con las listas Pendiente, En curso y Hecho, cargando las tarjetas de las 6 etapas del TP final.
- Personalicé los textos en `index.html` y puse otros estilos y botones en `styles.css`.
- Estructuré el `README.md` y creé esta bitácora para registrar el avance inicial.

## Dia dos
- Qué hice: Diseñé el esquema de red del proyecto YoLo en Canva (con App web, Servidor en puerto 3000, Broker MQTT Mosquitto en puerto 1883, Robot YoLo v1 con ESP32-CAM, red Wi-Fi y video MJPEG), guardé la imagen en `img/esquema-red.png`, la enlacé en el `README.md` y subí los cambios.
- Qué problemas tuve: Al consultar `img/esquema-red.png` en GitHub apareció un 404 al principio hasta que el repositorio reflejó el archivo actualizado.
- Mantuve `img/esquema-red.png` dentro de la carpeta `img`, comprobe que la imagen cargue bien en el repositorio y continue avanzando con las siguientes etapas del TP10.

## Dia tres
- Qué hice: Programé la función `enviarComando` en `app.js` usando `async/await`, `fetch` enviando el comando en formato JSON y leyendo la respuesta, manteniendo la actualización de estado y el historial de los últimos 5 comandos.
- Qué problemas tuve: Al probar los botones en el navegador sin tener un servidor backend corriendo, la petición falló al intentar conectarse al puerto 3000.
- Qué decidí: Agregar un bloque `catch` que capture el error sin romper la interfaz, muestre el estado indicando `(sin servidor activo)` y registre el comando en el historial para poder probar el panel mientras se integra el servidor.

## Día cuatro
- Qué hice: Creé la carpeta `frontend/` y moví `index.html` y `styles.css` para ordenar los archivos del panel, verifiqué la configuración de red local (`192.168.1.33`, gateway `192.168.1.1`), dejé listo el entorno con `fnm` y Node.js `v26.14.0`, y actualicé documentación y tablero.
- Qué problemas tuve: Al hacer `git pull --rebase origin main` antes del push apareció un conflicto en `BITACORA.md` al reaplicar el commit de reorganización de carpetas.
- Qué decidí: Resolver el conflicto en `BITACORA.md`, completar el `rebase` y subir los cambios actualizados al repositorio.