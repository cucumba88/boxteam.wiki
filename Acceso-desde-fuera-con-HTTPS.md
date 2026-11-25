> 🪟 **¿Quieres montar el proxy en un PC con Windows?** Mira [[Proxy inverso en Windows]]: Nginx Proxy Manager con Docker Desktop o Caddy, paso a paso, tanto si BoxTeam está en ese PC como en un NAS.

Si quieres entrar en BoxTeam desde el móvil o desde fuera de casa, **no abras el puerto 47860 en el router**. Lo correcto es poner delante un **proxy inverso** que se encargue del candado HTTPS (con un certificado gratuito de Let's Encrypt) y le pase las peticiones a BoxTeam.

Esta guía usa **Nginx Proxy Manager**, que se maneja entero desde una web, sin tocar archivos de configuración. Al final tienes ejemplos para Caddy, SWAG, Traefik y Synology si ya usas alguno de ellos.

## Cómo queda montado

```
Internet ──► Router (puertos 80 y 443) ──► Nginx Proxy Manager ──► BoxTeam (puerto 47860)
             https://boxteam.example.com      pone el HTTPS             solo en tu red local
```

## Lo que necesitas antes de empezar

1. **BoxTeam funcionando en Docker** y accesible en tu red local en `http://IP-DE-TU-SERVIDOR:47860` (mira [[Docker y NAS]]).
2. **Un dominio o subdominio** que apunte a la IP pública de tu casa, por ejemplo `boxteam.example.com`.
   - Si tienes dominio propio, crea un registro **A** con tu IP pública.
   - Si no tienes, sirve uno gratuito de DNS dinámico como **DuckDNS** (`algo.duckdns.org`). También es útil si tu IP pública cambia de vez en cuando.
3. **Acceso a la configuración del router** para abrir los puertos 80 y 443.

> ⚠️ Usa un **subdominio propio** para BoxTeam (`boxteam.example.com`), no una subruta (`example.com/boxteam`). BoxTeam espera estar en la raíz del dominio.

## Paso 1: instalar Nginx Proxy Manager

### En Unraid

1. Ve a **Apps** y busca **Nginx Proxy Manager**. Instala la plantilla que prefieras (la de *jlesage* es muy usada en Unraid).
2. Unraid ya usa los puertos 80 y 443 para su propia web, así que la plantilla publica Nginx Proxy Manager en otros puertos. Apúntate cuáles son. Con la plantilla de *jlesage* suelen ser:
   - `8080` → HTTP
   - `4443` → HTTPS
   - `8181` → panel de administración
3. Pulsa **Apply** y espera a que el contenedor arranque.

### En cualquier otro sistema con Docker

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    restart: unless-stopped
    ports:
      - "80:80"     # HTTP
      - "443:443"   # HTTPS
      - "81:81"     # panel de administración
    volumes:
      - ./npm/data:/data
      - ./npm/letsencrypt:/etc/letsencrypt
```

Abre el panel (`http://IP-DE-TU-SERVIDOR:81` o el puerto de administración de tu plantilla) y crea tu usuario. Si te pide unas credenciales por defecto, son las que indica la plantilla; cámbialas nada más entrar.

## Paso 2: abrir los puertos en el router

En el router, crea dos reglas de **reenvío de puertos** (*port forwarding*) hacia la IP de tu servidor:

| Puerto externo (router) | Va a (servidor) |
| --- | --- |
| `80` | puerto HTTP de Nginx Proxy Manager (`8080` en Unraid con *jlesage*, `80` en el resto) |
| `443` | puerto HTTPS de Nginx Proxy Manager (`4443` en Unraid con *jlesage*, `443` en el resto) |

El puerto 80 hace falta para que Let's Encrypt compruebe que el dominio es tuyo y para redirigir `http://` a `https://`.

**No abras** ni el `47860` de BoxTeam ni el panel de administración de Nginx Proxy Manager.

## Paso 3: crear el Proxy Host

En Nginx Proxy Manager ve a **Hosts → Proxy Hosts → Add Proxy Host**.

### Pestaña «Details»

| Campo | Qué poner |
| --- | --- |
| **Domain Names** | `boxteam.example.com` |
| **Scheme** | `http` |
| **Forward Hostname / IP** | La IP local de tu servidor, por ejemplo `192.168.1.10` |
| **Forward Port** | `47860` |
| **Cache Assets** | Desactivado |
| **Block Common Exploits** | Activado |
| **Websockets Support** | ✅ **Activado** (imprescindible, ver abajo) |

> 💡 **¿Por qué el WebSocket?** BoxTeam mantiene una conexión abierta en `/api/ws` para que la biblioteca, las descargas y los avisos se actualicen al momento sin recargar la página. Si no lo activas, la web carga pero se queda «congelada» hasta que refrescas.

### Pestaña «SSL»

| Campo | Qué poner |
| --- | --- |
| **SSL Certificate** | *Request a new SSL Certificate* |
| **Force SSL** | Activado |
| **HTTP/2 Support** | Activado |
| **HSTS Enabled** | Activado (cuando hayas comprobado que todo va bien) |
| **Email Address for Let's Encrypt** | Tu email, para los avisos de caducidad |
| **I Agree to the Let's Encrypt Terms of Service** | Marcado |

Pulsa **Save**. En unos segundos Nginx Proxy Manager pide el certificado y lo **renueva solo** antes de que caduque.

> Si falla al pedir el certificado, casi siempre es porque el dominio aún no apunta a tu IP o porque el puerto 80 no llega a Nginx Proxy Manager. Revisa el paso 2.

La pestaña **Advanced** puedes dejarla vacía: BoxTeam no necesita nada más.

## Paso 4: decirle a BoxTeam cuál es su dirección pública

BoxTeam solo acepta peticiones del navegador que vengan de las direcciones que tú autorices. Tienes dos formas de indicarle la tuya (con una basta):

**Opción A, desde la web (la más sencilla):**

1. Entra en BoxTeam como administrador.
2. Ve a **Ajustes → Conexión → Interfaz web → URL de la app** y escribe `https://boxteam.example.com` (sin barra al final).
3. Guarda y **reinicia el contenedor** de BoxTeam para que aplique el cambio.

**Opción B, con una variable de entorno:**

Añade al contenedor la variable:

```
BOXTEAM_WEBGUI_ALLOWED_ORIGINS=https://boxteam.example.com
```

En Unraid: edita el contenedor de BoxTeam y rellena el campo **Dirección pública (orígenes permitidos)** de la [plantilla](https://github.com/cucumba88/boxteam/blob/main/docker/unraid-template.xml). Si tu contenedor no tiene ese campo, pulsa **Add another Path, Port, Variable, Label or Device**, elige **Variable**, pon `BOXTEAM_WEBGUI_ALLOWED_ORIGINS` como clave y tu dirección como valor. Después pulsa **Apply**.

Si entras por más de una dirección, sepáralas con comas: `https://boxteam.example.com,http://192.168.1.10:47860`.

La **URL de la app** también se usa para los enlaces de invitación que mandas a otros usuarios ([[Modo web y usuarios]]), así que conviene rellenarla aunque uses la variable.

## Paso 5: comprobar que todo funciona

1. Abre `https://boxteam.example.com` desde el móvil **con los datos móviles** (no con el WiFi de casa). Debe salir el candado y la pantalla de inicio de sesión.
2. Entra y lanza una descarga: la barra de progreso tiene que moverse sola. Si no se mueve hasta que recargas, falta activar **Websockets Support** (paso 3).
3. En los registros del contenedor de BoxTeam debe aparecer una línea así:

   ```
   [webgui] CORS locked to: ["https://boxteam.example.com"]
   ```

   Si en su lugar ves `WARNING: no allowed origins configured`, BoxTeam no tiene tu dirección pública: repasa el paso 4.

## Opcional: que BoxTeam vea la IP real de quien entra

Detrás de un proxy, BoxTeam ve todas las conexiones como si vinieran del propio proxy. Eso afecta al **bloqueo por intentos fallidos de contraseña**: BoxTeam bloquea 15 minutos un usuario después de 5 fallos desde la misma IP, y si todas las peticiones parecen venir de la misma IP, los fallos de un desconocido pueden acabar bloqueando también a ese usuario cuando entra de verdad.

Para que BoxTeam use la IP real (que el proxy le envía en la cabecera `X-Forwarded-For`), añade al contenedor de BoxTeam esta variable (en la plantilla de Unraid es el campo **Proxies de confianza**, dentro de *Show more settings*):

```
BOXTEAM_TRUSTED_PROXIES=127.0.0.1,::1,IP-DEL-PROXY
```

- `IP-DEL-PROXY` es la IP con la que Nginx Proxy Manager llega a BoxTeam. Si los dos están en Docker en la misma máquina, suele ser la del contenedor de Nginx Proxy Manager (algo como `172.17.0.5`) o la puerta de enlace de Docker (`172.17.0.1`). En Unraid la ves en la pestaña **Docker**, en la columna de red del contenedor; desde una terminal, con `docker inspect` sobre el contenedor del proxy.
- Tienen que ser **IPs exactas**, separadas por comas. No admite rangos como `172.17.0.0/16`.
- **Solo pon la IP de tu proxy.** BoxTeam se fía de la cabecera únicamente cuando la conexión viene de una IP de esta lista, para que nadie pueda hacerse pasar por otra IP.

## Otros proxies

Si ya usas otro proxy inverso, lo importante es lo mismo en todos: **HTTPS**, **WebSocket activado** para `/api/ws` y tu dirección pública en BoxTeam (paso 4).

### Caddy

Caddy pide y renueva el certificado solo, y pasa el WebSocket sin configurar nada:

```
boxteam.example.com {
    reverse_proxy 192.168.1.10:47860
}
```

### SWAG (LinuxServer.io)

Crea `/config/nginx/proxy-confs/boxteam.subdomain.conf` dentro de la carpeta de SWAG:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name boxteam.*;

    include /config/nginx/ssl.conf;
    client_max_body_size 0;

    location / {
        include /config/nginx/proxy.conf;
        include /config/nginx/resolver.conf;
        set $upstream_app 192.168.1.10;
        set $upstream_port 47860;
        set $upstream_proto http;
        proxy_pass $upstream_proto://$upstream_app:$upstream_port;
    }
}
```

El `proxy.conf` de SWAG ya incluye las cabeceras de WebSocket. Añade `boxteam` a la variable `SUBDOMAINS` del contenedor de SWAG para que el certificado lo cubra, y reinícialo.

### Traefik

Si BoxTeam está en la misma red de Docker que Traefik, basta con estas etiquetas en el contenedor de BoxTeam (cambia `websecure` y `letsencrypt` por los nombres de tu entrypoint y tu *certresolver*):

```yaml
labels:
  - traefik.enable=true
  - traefik.http.routers.boxteam.rule=Host(`boxteam.example.com`)
  - traefik.http.routers.boxteam.entrypoints=websecure
  - traefik.http.routers.boxteam.tls.certresolver=letsencrypt
  - traefik.http.services.boxteam.loadbalancer.server.port=47860
```

Traefik pasa el WebSocket solo.

### nginx a mano

Dentro del bloque `server` con tu certificado:

```nginx
location / {
    proxy_pass http://192.168.1.10:47860;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 1h;
}
```

### Synology

**Panel de control → Portal de inicio de sesión → Avanzado → Proxy inverso → Crear**: origen `HTTPS`, `boxteam.example.com`, puerto `443`; destino `HTTP`, `localhost`, puerto `47860`. En **Encabezado personalizado** pulsa **Crear → WebSocket**. El certificado lo pides en **Panel de control → Seguridad → Certificado → Añadir → Let's Encrypt** y lo asignas a ese proxy en **Configurar**.

## Si no puedes abrir puertos

Algunas operadoras usan **CG-NAT** y no dejan abrir puertos aunque lo configures en el router (lo notas porque la IP que muestra el router no coincide con la que ves en webs como «cuál es mi IP»). En ese caso hay alternativas que no necesitan abrir nada:

- **Tailscale**: una red privada entre tus dispositivos. Entras a `http://IP-TAILSCALE:47860` como si estuvieras en casa, sin publicar nada en Internet.
- **Cloudflare Tunnel**: publica `https://boxteam.example.com` desde tu servidor hacia Cloudflare, con el HTTPS incluido. El WebSocket funciona sin configurar nada. Sigue haciendo falta el paso 4.

## Problemas frecuentes

| Qué pasa | Solución |
| --- | --- |
| La web carga pero no se actualiza hasta recargar | Activa **Websockets Support** en el Proxy Host. |
| Errores al iniciar sesión o la web no carga datos desde tu dominio | Falta tu dirección en **URL de la app** o en `BOXTEAM_WEBGUI_ALLOWED_ORIGINS`, o no reiniciaste el contenedor después de cambiarla. |
| *502 Bad Gateway* | Nginx Proxy Manager no llega a BoxTeam: revisa la IP y el puerto `47860` del Proxy Host y que el contenedor esté en marcha. |
| No se puede pedir el certificado | El dominio no apunta a tu IP pública todavía, o el puerto 80 del router no llega a Nginx Proxy Manager. |
| Funciona en casa pero no desde fuera | Pruébalo con datos móviles. Si sigue sin ir, revisa el reenvío de puertos o si tu operadora usa CG-NAT. |

Más ayuda en [[Solución de problemas]].
