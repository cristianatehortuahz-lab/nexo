# Nexo

Convierte tu iPhone en la cámara profesional de tu PC, por cable USB-C. Sin navegador, sin marcas de agua.

## Qué es

Nexo son dos aplicaciones que trabajan juntas:

- **Nexo Desktop (Windows):** recibe el video del iPhone, lo corrige (exposición, color, nitidez y encuadre) y lo entrega como cámara a TikTok, OBS, YouTube, Zoom o Discord.
- **Nexo Cam (iOS):** captura con cualquier lente del iPhone, con control de ISO, obturador y foco, y envía el video por el cable.

## Cómo funciona

El video viaja por el cable USB-C con el túnel usbmux de Apple, el mismo que usan iTunes y las apps profesionales: sin compartir internet, sin certificados y sin escribir direcciones IP. Una prueba automática recorre todas las combinaciones de lente y formato contra un iPhone real.

## Tecnologías

Electron · Node.js · Swift / SwiftUI · H.264 · usbmux · GitHub Actions

## Estado

En desarrollo. La captura, el envío por cable, la corrección de imagen y la salida a OBS ya funcionan; falta el instalador y la guía de uso.

El código es privado. Proyecto propio, sin afiliación con Apple.
