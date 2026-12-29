# Atrio

Aquí se publican las versiones de **HELIX**, un lanzador de juegos tipo consola para Windows 10 y 11, pensado para usarse entero con mando.

## Instalar

1. Descarga el zip que hay en la carpeta [versiones](https://github.com/rmndjsdz/AtrioLauncher/tree/main/versiones).
2. Descomprímelo en una carpeta tuya, por ejemplo en Documentos. No uses Archivos de programa: HELIX no podría actualizarse.
3. Abre `helix.exe`.

A partir de ahí, HELIX avisa cuando hay una versión nueva, la instala si aceptas y se reinicia. El aviso se apaga en Ajustes, Ayuda.

## En el teléfono (Android)

Con **HELIX para Android** ves tu biblioteca, instalas y abres juegos en el PC y sigues las descargas. Hace falta HELIX 1.82.0 o posterior en el PC, y Android 8 o posterior.

1. Descarga el APK de la carpeta [android](https://github.com/rmndjsdz/AtrioLauncher/tree/main/android) y ábrelo en el teléfono. Android pedirá permiso para instalarlo.
2. En el PC, abre **Ajustes, Teléfono**, enciende el acceso y elige **Emparejar un teléfono**.
3. En el teléfono, escanea el código y acepta en la pantalla del PC. Los dos tienen que estar en la misma red.

Para **jugar en el teléfono** (HELIX 1.83.0 o posterior y la aplicación 1.1.0):

1. En el PC, en **Ajustes, Teléfono**, elige **Preparar este PC**. Instala [Sunshine](https://github.com/LizardByte/Sunshine), que envía la imagen, y el controlador de mando [ViGEmBus](https://github.com/nefarius/ViGEmBus).
2. En el teléfono, abre un juego y elige **Jugar aquí**. La primera vez te guía para instalar y emparejar [Moonlight](https://moonlight-stream.org).

**Avisos con la aplicación cerrada** (HELIX 1.84.0 y la aplicación 1.2.0): en el teléfono, en la página del PC, elige **Encender los avisos**. Te dice cuándo un juego está listo o si su descarga falla.

Para **entrar desde fuera de casa** (las mismas versiones):

1. En el PC, en **Ajustes, Teléfono, Fuera de casa**, elige **Preparar la entrada desde fuera**. Instala [Tailscale](https://tailscale.com), que pide una cuenta, y enseña un código para entrar.
2. En el teléfono, instala Tailscale, entra con la misma cuenta y déjalo conectado. HELIX lo usa cuando no estás en casa.

Huella SHA-256 del certificado del APK:

```
a4ec262fdbea9f4e5886c293514718f37d802f76967ac48398f3d75a8ae16057
```

## Firma

Cada versión lleva dentro una ficha firmada (Ed25519) con la huella de todos sus archivos. HELIX comprueba la firma antes de instalar y descarta lo que no la lleve. Clave pública:

```
38e5b1c61a78183dbe9444fdf93e92fa08f785a61bdcba94f33246209b703eb7
```

Este repositorio contiene solo las versiones, no el código fuente.
