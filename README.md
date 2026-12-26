# Canal de actualizaciones - Baloncesto Accesible

Este repositorio publica las actualizaciones de la aplicacion Baloncesto Accesible (Windows y Android), para que las apps ya instaladas se actualicen solas, sin que nadie tenga que bajar instaladores a mano.

## Archivos de la raiz

- `version-windows.json`: version vigente para Windows. La app lee `version`, compara con la suya, baja `url` y comprueba `sha256` antes de instalar.
- `version.json`: version vigente para Android. Claves `versionCode`, `versionName`, `apk_url`, `sha` y `notas`.
- `version.txt`: numero de version, en texto.

## Como se publica una version

1. Compilar el instalador de Windows y/o el APK.
2. Crear un release con la etiqueta `vX.Y.Z` y subir ahi el instalador y el APK.
3. Actualizar `version-windows.json` y `version.json` con la version nueva y la huella SHA-256 del archivo subido.

El repositorio es publico y de solo lectura para quien lo visita: nadie mas puede cambiar estos archivos.
