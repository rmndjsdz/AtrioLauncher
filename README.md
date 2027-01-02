# Atrio

Aquí se publican las versiones de **HELIX**, un lanzador de juegos tipo consola para Windows 10 y 11, pensado para usarse entero con mando.

## Qué hace

### Biblioteca y tiendas
- Reúne los juegos de Steam, Epic, GOG, Xbox / Microsoft Store, emuladores y carpetas de accesos directos, además de tus propias aplicaciones.
- **Steam:** instalar y desinstalar, logros, amigos y mensajes, perfiles del equipo y aceptación de condiciones.
- **Epic sin su lanzador,** mediante [Legendary](https://github.com/legendary-gl/legendary): biblioteca, instalación, tiempo de juego, logros y amigos. No es una vía oficial.
- **GOG sin Galaxy:** cuenta, biblioteca, instalar, desinstalar, requisitos y partidas en la nube.
- **Ubisoft Connect:** tus juegos aparecen aunque no estén instalados; Instalar muestra idioma, carpeta (que puedes cambiar) y progreso en pantallas de HELIX; un botón acepta el contrato de Ubisoft e instala, con opción de leerlo antes, la descarga se sigue en Descargas y el juego figura como «Instalando»; reanudar tras apagar el equipo es nuevo y está en pruebas. Desinstalar se confirma en HELIX, sin ver Ubisoft Connect (nuevo, en pruebas). La biblioteca se lee en tu PC, sin modificar nada.
- Tienda con ficha, lista de deseos, carrito, juegos parecidos, rebajas y precios en otras tiendas.
- Colecciones, también automáticas por reglas; historial de actividad, duración y notas de los juegos.
- Carátulas y datos desde Steam, IGDB y SteamGridDB.
- Espacio que ocupa cada juego y en qué disco.

### Partidas en la nube
- Guarda y recupera tus partidas entre equipos con **Dropbox** o con una carpeta que elijas, también las de emuladores y recompilaciones.

### Emuladores y ports
- Preparación y juego con Dolphin, Eden y RPCS3, con trofeos leídos del emulador.
- **Port Manager:** reconoce los ports y recompilaciones de tus carpetas y muestra sus versiones publicadas.

### Multimedia y web
- Plex, Netflix, Prime Video, Disney+, YouTube, Pluto TV y Spotify.
- Navegador propio con favoritos, historial y descargas.
- Música de fondo en el menú y otra propia para la Tienda.
- Las aplicaciones multimedia siguen sonando en multitarea, cada una con su propio volumen.
- Sonidos de la interfaz según el estilo o los mismos en todos.
- Música del menú, música de la Tienda y sonido de entrada propios para cada estilo.
- En Netflix y Prime Video, continuar donde lo dejaste o empezar desde el principio.
- Episodios de Netflix y Prime Video por temporada, manejados con el mando.
- El navegador integrado sigue reproduciendo vídeos y podcasts al pasar a otra cosa.

### Manejar el PC sin teclado
- Barra lateral dentro y fuera del juego: multitarea, descargas, volumen y salida de sonido, procesos y sistema.
- Resolución, hercios, HDR, wifi, cable y Bluetooth.
- **Programar apagado** de 15 minutos a 5 horas.
- **Nombre visible:** el nombre que quieras en HELIX, sin cambiar nada en Steam.
- En segundo plano, lo que no suena se congela para gastar menos; lo que suena sigue.
- **Monitor del sistema:** registro de consumo (también por aplicación abierta) y temperaturas, con apagado automático a las 2 horas y exportación a CSV.
- Explorador de archivos, programas que se abren con HELIX e instaladores básicos para un Windows recién puesto.
- Puede usarse como inicio de Windows en modo consola, si lo activas.

### Jugando
- Menú sobre el juego, capturas de pantalla, medidor de rendimiento y grabación de la sesión para analizarla.
- Con gráficas NVIDIA: ritmo de fotogramas y Smooth Motion, sin tocar el juego.

### Aspecto
- **Fondo propio en cada estilo** (en pruebas): imagen PNG, JPG o WebP, o video MP4, en Ajustes → Apariencia → Fondo. Cada estilo guarda el suyo.
- **Atmospheric Glass** (en pruebas): cristal esmerilado sobre partículas, en azul, carmesí, verde o negro. Inicio con panel de datos, vista de juego con actividad, información, capturas y detalles, biblioteca con colecciones y centro de control sobre el juego (multitarea, sesión, música y volumen).
- Varios temas, entre ellos Pulso (con colores negro, rojo, verde y azul), Waves (con clima y correo), Helix, OLED, Noir, Cosmos, Duo, Vida, Metro, Vitral y Panal.
- Pulso tiene su propia pantalla «¿Quién juega?», con fondo animado en el color elegido y suspender, reiniciar y apagar.

### Teléfono
- Aplicación Android para ver la biblioteca, instalar, abrir y jugar en el teléfono, también desde fuera de casa (ver más abajo).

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
