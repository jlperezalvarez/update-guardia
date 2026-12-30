# update-guardia

Canal de actualizaciones de **Guardia** (vigilante de seguridad para macOS).

- `latest.json`: versión actual, nombre del paquete y su huella SHA-256.
- `Guardia-update-X.Y.Z.tar.gz` y `.sig`: paquete y firma digital Ed25519 (`ssh-keygen -Y`, espacio de nombres `guardia-update`).

Guardia solo instala un paquete si la firma coincide con la clave pública que lleva integrada, si el paquete supera su propia
autoprueba y si es una versión más nueva. Se conservan las 3 últimas versiones.

Este repositorio no está pensado para uso general: contiene el código de una herramienta personal.
