La primera vez que abres la app de escritorio aparece el **asistente inicial**. Necesitas dos cosas:

- Los **datos de acceso al FTP** (host, puerto, usuario y contraseña).
- Una **clave de API de TMDB** (gratis), para traer carátulas, sinopsis y notas. Si aún no la tienes, mira [[Claves de TMDB y OMDb]].

Todo lo que pongas aquí se puede cambiar después en [[Ajustes]]. Si usas Docker, el asistente es un poco distinto: mira [[Docker y NAS]].

## Pantalla de bienvenida

- **Empezar configuración nueva:** el camino normal.
- **Restaurar copia de biblioteca:** si ya usabas BoxTeam en otro ordenador, elige el backup que exportaste desde **Ajustes → Sistema → Backups y restauración**. Así no tienes que volver a indexar todo.

## Paso 1: Servidor FTP

| Campo | Qué poner |
| --- | --- |
| **Host** | La dirección del servidor, sin `ftp://`. |
| **Puerto** | Normalmente `21`. |
| **Usuario / Contraseña** | Los tuyos del FTP. |
| **Ruta raíz** | La carpeta donde empiezan las películas y series. **Si no sabes cuál es, deja `/`.** BoxTeam recorre todas las subcarpetas y las clasifica solo. |
| **Usar FTPS (TLS explícito)** | Actívalo si tu servidor lo admite: así usuario, contraseña y archivos viajan cifrados. |
| **Aceptar certificados autofirmados** | Solo si el servidor usa un certificado propio y te fías de él. |

Pulsa **Probar conexión**. Hasta que la prueba sale bien no puedes seguir. Si cambias algún dato, vuelve a probar.

![Datos del servidor FTP](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-02-asistente-ftp.jpg)
*Los mismos campos en la versión web del asistente. Fíjate en la ruta raíz «/».*

¿Tienes más de un FTP? Puedes añadir varias cuentas aquí mismo o más tarde ([[Cuentas FTP]]).

Errores habituales:

- *«El servidor ha rechazado la conexión»* o *«no responde»*: revisa host y puerto.
- *«Usuario o contraseña incorrectos»*: revisa las credenciales (ojo con espacios al copiar).
- *«Fallo al negociar FTPS»*: desactiva FTPS o activa «Aceptar certificados autofirmados».

## Paso 2: Metadatos (TMDB)

1. Consigue tu clave gratis de TMDB. Tienes el paso a paso en [[Claves de TMDB y OMDb]].
2. Pega la **API Key (v3)**, la de 32 caracteres (no el token largo que empieza por `eyJ…`).
3. Pulsa **Validar key** y elige el **idioma de la biblioteca** (español o inglés).

## Paso 3: Descargas

Elige la **carpeta de tu ordenador** donde se guardarán las descargas y cuántas a la vez (de 1 a 5). Puedes dejarla sin elegir y ponerla luego.

## Paso 4: Almacenamiento

Dónde guardar la **base de datos** de la biblioteca (no tus películas). Lo normal es dejar la **ubicación predeterminada**. Cámbiala solo si la quieres en otro disco o sincronizada.

## Paso 5: Confirmar

Revisa el resumen y pulsa **Guardar y abrir biblioteca**. BoxTeam empieza a:

1. **Indexar** el FTP (verás «Indexando archivos · X/Y»).
2. **Buscar los metadatos** en TMDB («Obteniendo metadatos»).

La primera vez puede tardar un rato si el FTP es grande; puedes ir usando la app mientras tanto. Después, BoxTeam busca novedades **solo al arrancar y cada 15 minutos**, y solo procesa lo nuevo.

## Después del asistente

- Si alguna carpeta del FTP sale en la categoría equivocada, ajústala en **Ajustes → Conexión → Cuentas FTP → Editar → Carpetas** (Películas, Series, Documentales, Mixto o Ignorar).
- Si quieres avisos en Telegram, sigue [[Avisos de Telegram]].
- Echa un vistazo a [[Biblioteca y búsqueda]].
