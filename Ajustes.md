Los Ajustes están ordenados en cinco bloques en el menú lateral. Arriba tienes un **buscador** («Buscar ajustes…»): escribe, por ejemplo, «FTP», «Telegram» o «tema» y te lleva directo.

Cuando cambias algo verás «X cambios sin guardar». Pulsa **Guardar**, o **Guardar y reindexar** si quieres que BoxTeam vuelva a escanear el FTP enseguida. **Descartar** deshace los cambios.

## General

![Ajustes: bloque General](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-20-ajustes-general.jpg)
*El menú de bloques y el buscador de ajustes.*

- **Apariencia:** tema Sistema, Oscuro o Claro.
- **Preferencias:** pestaña inicial, orden por defecto de cada pestaña y vista por defecto de Películas (Agrupada/Archivos) y Series (Series/Episodios).
- **Escritorio** (solo app): **Minimizar a bandeja**, para que al cerrar la ventana BoxTeam siga en la bandeja del sistema.

## Biblioteca

![Ajustes: bloque Biblioteca](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-21-ajustes-biblioteca.jpg)

- **Metadatos e idioma:** clave de TMDB, claves opcionales de **OMDb** (nota de IMDb, gratis en omdbapi.com) y **TheTVDB** (cómo conseguir las de TMDB y OMDb: [[Claves de TMDB y OMDb]]), orden de preferencia de las puntuaciones e **idioma por defecto** de la biblioteca.
- **Tipos de carpeta:** pulsa **Cargar carpetas raíz FTP** y di qué es cada una: Películas, Series, Documentales, Mixto (auto-detectar) o Ignorar.
- **Enrutamiento de carpetas:** carpetas de destino de las descargas por tipo, subcarpetas A‑Z y reglas por género ([[Descargas]]).
- **Perfiles de calidad:** para la auto-descarga del [[Seguimiento]].
- **Mantenimiento de la biblioteca:** BoxTeam lo hace solo al arrancar y cada 15 minutos, pero puedes forzarlo:
  - **Completar metadatos que faltan.**
  - **Actualizar plataformas de streaming.**
  - **Volver a buscar todas las coincidencias** (respeta las que corregiste a mano; tarda unos 4 minutos por cada 1.000 títulos).

## Conexión

![Ajustes: servidor FTP y permisos](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-22-permisos-ftp.jpg)
*Servidor FTP con el panel de permisos del usuario.*

- **Servidor FTP:** host, puerto, usuario, contraseña, ruta raíz (si dudas, `/`) y FTPS. Botones **Probar conexión** y **Explorar raíz**, y el panel **Permisos del usuario FTP** que te dice si puedes listar, descargar, subir, crear carpetas y borrar.
- **Descargas:** carpeta de descargas y máximo de descargas simultáneas (1–5).
- **Servidores multimedia:** Emby (URL + API key) y Plex (URL + X‑Plex‑Token), para comprobar si un título ya está en tu servidor.
- **Peticiones:** dirección del servidor de peticiones de tu grupo y tu cuenta. Guía en [[Peticiones]].
- **Interfaz web (LAN)** (app de escritorio): activa la web para entrar desde el navegador de tu red local. Más en [[Modo web y usuarios]].

## Avisos

![Ajustes: Avisos](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-23-ajustes-avisos.jpg)

- **Notificaciones:** pestañas **Canal de anuncios** y **Mis avisos**. Guía completa en [[Avisos de Telegram]].

## Sistema

![Ajustes: Sistema y zona de peligro](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-24-ajustes-sistema.jpg)

- **Almacenamiento:** dónde está la base de datos (`library.db`). Si la cambias, BoxTeam la copia y se reinicia.
- **Actualizaciones:** versión actual y botón **Buscar actualizaciones** ([[Actualizaciones]]).
- **Backups y restauración:** **Exportar backup** (biblioteca, metadatos, ajustes y estado de las descargas) e **Importar backup**, útil para pasar BoxTeam a otro ordenador.
- **Zona de peligro** (los archivos del FTP **nunca** se tocan):
  - **Borrar metadatos y volver a buscarlos:** quita carátulas, sinopsis y notas y vuelve a emparejar todo. Conserva tus correcciones manuales.
  - **Reiniciar biblioteca:** borra el índice y las coincidencias y vuelve a indexar el FTP desde cero. Conserva tu configuración y el seguimiento.
  - **Restablecer de fábrica:** borra **todo** y vuelve al asistente inicial. Hay que escribir `BORRAR` para confirmar. Exporta antes un backup si quieres conservar algo.

> En el modo web, los usuarios con rol **Usuario** ven los ajustes en solo lectura (salvo sus avisos personales). Ver [[Modo web y usuarios]].
