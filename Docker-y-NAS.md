Si tienes un NAS (Synology, Unraid, QNAP…) o un servidor en casa, puedes tener BoxTeam funcionando siempre y entrar desde el navegador de cualquier dispositivo. En Docker no hay ventana: todo se hace desde la **interfaz web**.

La imagen oficial es `ghcr.io/cucumba88/boxteam` y está hecha para procesadores **x86_64 / amd64** (Intel o AMD; la mayoría de NAS Synology «+» lo son).

## Inicio rápido

```bash
docker run -d --name boxteam --restart unless-stopped \
  -p 47860:47860 \
  -v /ruta/en/tu/nas/boxteam-config:/config \
  -v /ruta/en/tu/nas/descargas:/downloads \
  ghcr.io/cucumba88/boxteam:latest
```

Después abre `http://IP-DE-TU-NAS:47860`.

| Ruta en el contenedor | Para qué sirve |
| --- | --- |
| `/config` | Base de datos, ajustes y copias de seguridad. **Haz copia de esta carpeta.** |
| `/downloads` | Donde se guardan las descargas. |

## Primer arranque en la web

1. **Crea la cuenta de administrador:** la primera vez que entras te pide un email y una contraseña (mínimo 8 caracteres). Esa cuenta es la que manda.
2. **Inicia sesión** con ella.
3. **Asistente web** en dos pasos: datos del **servidor FTP** (pulsa «Probar conexión» antes de seguir) y la **API de TMDB**. Las descargas van a `/downloads` por defecto.
4. Pulsa **Guardar y empezar** y BoxTeam empezará a indexar el FTP.

![Crear la cuenta de administrador](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-01-crear-admin.jpg)

![Asistente web: servidor FTP](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-02-asistente-ftp.jpg)
*Paso 1: datos del FTP. «Conexión correcta» desbloquea «Siguiente».*

![Asistente web: API de TMDB](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-03-asistente-tmdb.jpg)
*Paso 2: la clave de TMDB (la de 32 caracteres; mira [[Claves de TMDB y OMDb]]).*

Para invitar a más gente, mira [[Modo web y usuarios]].

## Variables de entorno

Casi todo se configura desde la web, en [[Ajustes]]. Solo estas variables se leen al arrancar:

| Variable | Por defecto | Para qué |
| --- | --- | --- |
| `BOXTEAM_WEBGUI_PORT` | `47860` | Puerto interno. |
| `BOXTEAM_WEBGUI_HOST` | `0.0.0.0` | IP de escucha interna. |
| `BOXTEAM_WEBGUI_EXPOSED_PORT` | `47860` | Puerto externo, si lo cambias o usas un proxy. |
| `BOXTEAM_WEBGUI_ALLOWED_ORIGINS` | (vacío) | Dirección pública desde la que entras, por ejemplo `https://boxteam.example.com`. **Ponla si abres BoxTeam a Internet.** |
| `BOXTEAM_TRUSTED_PROXIES` | `127.0.0.1,::1` | IPs exactas de tu proxy inverso, para que BoxTeam vea la IP real de quien entra ([[Acceso desde fuera con HTTPS]]). |

## Acceso desde fuera de casa (proxy inverso)

Para entrar desde fuera con HTTPS, pon BoxTeam detrás de un proxy inverso como **Nginx Proxy Manager** (el más sencillo si no quieres tocar archivos), Caddy, SWAG, Traefik o el de Synology. No abras el puerto 47860 en el router.

Tienes la guía paso a paso en **[[Acceso desde fuera con HTTPS]]**. Lo imprescindible:

- Activa el **WebSocket** en el proxy: BoxTeam lo usa (`/api/ws`) para actualizar la biblioteca en tiempo real.
- Pon tu dirección pública en **Ajustes → Conexión → Interfaz web → URL de la app** o en `BOXTEAM_WEBGUI_ALLOWED_ORIGINS`, y reinicia el contenedor.

## Guías por plataforma

- **Synology:** guía paso a paso en el repositorio, [`docker/SYNOLOGY.md`](https://github.com/cucumba88/boxteam/blob/main/docker/SYNOLOGY.md), con el archivo de Container Manager [`docker-compose.synology.yml`](https://github.com/cucumba88/boxteam/blob/main/docker/docker-compose.synology.yml).
- **Unraid:** plantilla [`docker/unraid-template.xml`](https://github.com/cucumba88/boxteam/blob/main/docker/unraid-template.xml).
- **Docker en general:** [`docker/README.md`](https://github.com/cucumba88/boxteam/blob/main/docker/README.md).

## Actualizar el contenedor

Docker no se actualiza solo desde la app. Descarga la imagen nueva y vuelve a crear el contenedor con los mismos volúmenes:

```bash
docker pull ghcr.io/cucumba88/boxteam:latest
docker stop boxteam && docker rm boxteam
# vuelve a lanzar el mismo «docker run» de arriba
```

En Synology o Unraid basta con usar su botón de actualizar la imagen. Cada vez que cambia la versión, BoxTeam guarda una copia automática de la base de datos en `/config/share/boxteam/backups/` antes de tocar nada.
