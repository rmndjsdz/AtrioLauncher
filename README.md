# Atrio

Aquí se publican las versiones de **HELIX**, un lanzador de juegos tipo consola para Windows 10 y 11, pensado para usarse entero con mando.

## Instalar

1. Descarga `HELIX_x.y.z_portable.zip` de la [última versión](https://github.com/rmndjsdz/AtrioLauncher/releases/latest).
2. Descomprímelo en una carpeta tuya, por ejemplo en Documentos. No uses Archivos de programa: HELIX no podría actualizarse.
3. Abre `helix.exe`.

A partir de ahí, HELIX avisa cuando hay una versión nueva, la instala si aceptas y se reinicia. El aviso se apaga en Ajustes, Ayuda.

## Firma

Cada versión lleva dentro una ficha firmada (Ed25519) con la huella de todos sus archivos. HELIX comprueba la firma antes de instalar y descarta lo que no la lleve. Clave pública:

```
38e5b1c61a78183dbe9444fdf93e92fa08f785a61bdcba94f33246209b703eb7
```

Este repositorio contiene solo las versiones, no el código fuente.
