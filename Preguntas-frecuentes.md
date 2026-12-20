### ¿BoxTeam es gratis?
Sí. Solo necesitas acceso a un FTP y una clave de TMDB, que también es gratis ([[cómo conseguirla|Claves de TMDB y OMDb]]).

### ¿BoxTeam reproduce las películas?
No. Es un explorador y gestor de descargas: te enseña lo que hay en el FTP y lo descarga a tu ordenador (o al NAS). Para verlo usa tu reproductor de siempre, Plex, Emby, etc.

### ¿Puede BoxTeam borrar o cambiar archivos del FTP?
Para ver y descargar, BoxTeam **solo lee**. Solo escribe en el FTP cuando tú subes algo en la pestaña [[Subidas]] (y, si falla, puede borrar ese archivo a medias). Ninguna opción de la «Zona de peligro» toca el FTP.

### ¿Qué pongo en «Ruta raíz»?
Si no lo sabes, deja **`/`**. BoxTeam recorre todas las carpetas y clasifica lo que encuentra. Luego puedes ignorar carpetas en **Ajustes → Conexión → Cuentas FTP → Editar → Carpetas**.

### ¿Cada cuánto aparece lo nuevo?
BoxTeam mira el FTP al arrancar y **cada 15 minutos**. Si no quieres esperar, pulsa **Actualizar** en la biblioteca.

### ¿Tengo que reinstalar con cada versión?
No, desde la **v0.21.0** se actualiza sola (instalador de Windows, macOS y AppImage). Si vienes de una versión anterior, instala la nueva a mano una vez. Ver [[Actualizaciones]].

### ¿Pierdo la biblioteca si actualizo o reinstalo?
No. La biblioteca vive en la carpeta de datos de la app, no en la de instalación, y BoxTeam guarda una copia automática cada vez que cambia de versión.

### ¿Cómo paso BoxTeam a otro ordenador?
En el viejo: **Ajustes → Sistema → Backups y restauración → Exportar backup**. En el nuevo, en el asistente inicial elige **Restaurar copia de biblioteca** (o **Importar backup** en Ajustes).

### ¿Por qué no veo la pestaña Subidas?
Solo sale en la app de escritorio y si tu usuario FTP tiene permiso de escritura. Ver [[Subidas]].

### ¿Hay versión para Mac con Intel?
Por ahora solo se publica para Apple Silicon (M1 y posteriores). En un Mac Intel puedes usar la [[interfaz web|Docker y NAS]] desde el navegador.

### ¿Funciona en el móvil?
Sí, a través de la interfaz web ([[Modo web y usuarios]]). Puedes añadirla a la pantalla de inicio como si fuera una app.

### ¿Dónde está el chat ID de mi grupo de Telegram?
No hace falta buscarlo: pulsa **Detectar** en los ajustes de Telegram. Si lo pones a mano, en canales y supergrupos empieza por `-100`. Ver [[Avisos de Telegram]].

### BoxTeam ha emparejado mal una película
Abre la ficha y pulsa **Corregir coincidencia**. Tu corrección no se pierde al actualizar.

### Más problemas
Mira [[Solución de problemas]].
