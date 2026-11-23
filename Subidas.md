# Subidas

La pestaña **Subidas** sirve para subir archivos al FTP con el nombre bien puesto y anunciarlos en Telegram.

## ¿Por qué no veo la pestaña?

Solo aparece si se cumplen las dos cosas:

1. Usas la **app de escritorio** (en el modo web no existe).
2. Tu **usuario FTP puede escribir**. Compruébalo en **Ajustes → Conexión → Servidor FTP → Permisos del usuario FTP**: BoxTeam prueba a listar, descargar, subir, crear carpetas y borrar (crea y borra una carpeta temporal) y te dice qué puedes hacer. Si «Subir archivos» sale en rojo, pide permiso de escritura a quien administra el FTP.

## Subir paso a paso

1. Pulsa **Subir archivos** y elige archivos o una carpeta entera (por ejemplo, una temporada).
2. **Analizar:** BoxTeam lee la resolución, el HDR, el audio y los subtítulos de cada archivo. Para esto necesita **ffmpeg** instalado (ffprobe); sin él, la información será más básica.
3. **Configurar:**
   - **Destino en el FTP:** elige la carpeta (puedes crear una nueva, por ejemplo para una temporada).
   - **Renombrar archivo:** el constructor de nombres propone un nombre con el formato del grupo; mira la **vista previa del nombre** antes de seguir.
4. **Añadir a la cola.** Verás el progreso en **En curso** y, al terminar, pasa al **Historial**.

Si una subida falla, puedes **Reintentar**, **Cancelar** o **Eliminar** (borra el archivo a medias del FTP si tienes permiso de borrado).

## Anuncio en Telegram

Si está configurado el canal de anuncios ([[Avisos de Telegram]]), cada subida terminada se publica con el póster, la calidad, el audio y los subtítulos. Si subes una temporada entera, los episodios se anuncian **juntos en un solo mensaje** cuando termina el último.
