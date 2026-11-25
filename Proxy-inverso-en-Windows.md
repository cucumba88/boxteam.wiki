Esta guía explica cómo montar el **proxy inverso con HTTPS en un PC con Windows**, para entrar en BoxTeam desde fuera de casa con una dirección como `https://boxteam.example.com` y el candado de Let's Encrypt.

Da igual dónde esté BoxTeam:

- **En el mismo PC con Windows** (la app de escritorio con la interfaz web activada).
- **En otro equipo de tu red**, por ejemplo un NAS con Docker.

El proxy recibe las visitas de Internet, pone el HTTPS y se las pasa a BoxTeam. Si prefieres montarlo en el propio NAS, mira [[Acceso desde fuera con HTTPS]].

## Cómo queda montado

```
Internet ──► Router (80 y 443) ──► PC con Windows (proxy) ──► BoxTeam (puerto 47860)
             https://boxteam.example.com   pone el HTTPS          en ese PC o en el NAS
```

## Lo que necesitas antes de empezar

1. **BoxTeam funcionando** y accesible desde el navegador del PC con Windows:
   - Si está en el mismo PC: en BoxTeam ve a **Ajustes → Conexión → Interfaz web (LAN)**, activa **Activar interfaz web**, pulsa **Guardar + Iniciar ahora** y comprueba que `http://localhost:47860` abre.
   - Si está en un NAS: comprueba que `http://IP-DEL-NAS:47860` abre desde el PC.
2. **Un dominio** que apunte a la IP pública de tu casa. Si no tienes, crea uno gratis en **[DuckDNS](https://www.duckdns.org)** (por ejemplo `miboxteam.duckdns.org`) e instala su actualizador para Windows si tu IP cambia.
3. **Que el PC tenga siempre la misma IP local.** En el router busca **Reserva DHCP** o **IP estática** y asígnasela. La IP actual la ves en **Configuración → Red e Internet → Propiedades** (la «Dirección IPv4», algo como `192.168.1.20`).
4. **Que el PC no se suspenda.** En **Configuración → Sistema → Inicio/apagado y batería** (o **Energía**) pon **Suspender: Nunca** cuando esté enchufado. Si el PC se apaga, BoxTeam deja de verse desde fuera.

Apunta la **dirección de BoxTeam** que usarás en el proxy:

| BoxTeam está… | Con Nginx Proxy Manager (Docker) | Con Caddy |
| --- | --- | --- |
| en el mismo PC | `host.docker.internal`, puerto `47860` | `localhost:47860` |
| en un NAS | `IP-DEL-NAS`, puerto `47860` | `IP-DEL-NAS:47860` |

## Paso 1: abrir los puertos

1. En el router, reenvía los puertos **80** y **443** a la IP local del PC con Windows. El 80 hace falta para que Let's Encrypt compruebe que el dominio es tuyo.
2. Abre **Terminal (administrador)** (clic derecho en el botón Inicio → **Terminal (administrador)**) y permite esos puertos en el firewall de Windows:

   ```powershell
   New-NetFirewallRule -DisplayName "Proxy HTTP/HTTPS" -Direction Inbound -Protocol TCP -LocalPort 80,443 -Action Allow
   ```

**No abras** el puerto `47860` en el router.

## Paso 2: elegir el proxy

| | Nginx Proxy Manager | Caddy |
| --- | --- | --- |
| **Cómo se configura** | Desde una web, con botones | Con un archivo de texto de 3 líneas |
| **Qué instalas** | Docker Desktop + un contenedor | Un solo programa |
| **Recomendado si…** | No quieres tocar archivos ni comandos | Quieres algo ligero |

> 🖥️ **¿Usas Windows Server?** Ahí no funciona Docker Desktop: salta a **[Windows Server](#windows-server)**.

### Opción A: Nginx Proxy Manager (la más visual)

**1. Instala Docker Desktop**

1. Descarga **[Docker Desktop para Windows](https://www.docker.com/products/docker-desktop/)** e instálalo con las opciones por defecto (usa WSL 2). Reinicia si te lo pide.
2. Ábrelo y, en **Settings → General**, marca **Start Docker Desktop when you sign in to your computer**, para que arranque solo con Windows.

**2. Crea el contenedor**

1. Crea la carpeta `C:\npm`.
2. Abre el **Bloc de notas**, pega esto y guárdalo en `C:\npm` con el nombre `docker-compose.yml` (en **Tipo** elige **Todos los archivos (\*.\*)**, para que no lo guarde como `.txt`):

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
         - ./data:/data
         - ./letsencrypt:/etc/letsencrypt
   ```

3. Abre **Terminal** y escribe:

   ```powershell
   cd C:\npm
   docker compose up -d
   ```

4. Abre `http://localhost:81` en el navegador y crea tu usuario de administrador. El puerto 81 es solo para ti: no lo abras en el router.

**3. Crea el Proxy Host**

Ve a **Hosts → Proxy Hosts → Add Proxy Host**.

En la pestaña **Details**:

| Campo | Qué poner |
| --- | --- |
| **Domain Names** | `boxteam.example.com` |
| **Scheme** | `http` |
| **Forward Hostname / IP** | `host.docker.internal` si BoxTeam está en este PC, o la IP del NAS |
| **Forward Port** | `47860` |
| **Block Common Exploits** | Activado |
| **Websockets Support** | ✅ **Activado** (imprescindible) |

En la pestaña **SSL**:

| Campo | Qué poner |
| --- | --- |
| **SSL Certificate** | *Request a new SSL Certificate* |
| **Force SSL** | Activado |
| **HTTP/2 Support** | Activado |
| **Email Address for Let's Encrypt** | Tu email |
| **I Agree to the Let's Encrypt Terms of Service** | Marcado |

Pulsa **Save**. Nginx Proxy Manager pide el certificado y lo renueva solo.

> 💡 **¿Por qué el WebSocket?** BoxTeam mantiene una conexión abierta en `/api/ws` para que la biblioteca y las descargas se actualicen al momento. Sin él, la web carga pero no se mueve hasta que recargas.

Sigue con el **[Paso 3](#paso-3-decirle-a-boxteam-su-dirección-pública)**.

### Opción B: Caddy (la más ligera)

Caddy es un único programa que pide y renueva el certificado él solo y pasa el WebSocket sin configurar nada.

**1. Descarga Caddy**

1. Crea la carpeta `C:\caddy`.
2. Entra en **[caddyserver.com/download](https://caddyserver.com/download)**, elige **Windows amd64** y pulsa **Download**.
3. Guarda el archivo en `C:\caddy` y renómbralo a `caddy.exe`.

**2. Crea el archivo de configuración**

1. Abre el **Bloc de notas** y escribe, con tu dominio y la dirección de BoxTeam de la tabla de arriba:

   ```
   boxteam.example.com {
       reverse_proxy localhost:47860
   }
   ```

   Si BoxTeam está en un NAS, cambia `localhost:47860` por `192.168.1.10:47860` (la IP de tu NAS).

2. **Archivo → Guardar como**, en `C:\caddy`, con nombre `Caddyfile` y en **Tipo** elige **Todos los archivos (\*.\*)**.

**3. Pruébalo**

En **Terminal (administrador)**:

```powershell
C:\caddy\caddy.exe run --config C:\caddy\Caddyfile
```

Espera a que pida el certificado y abre `https://boxteam.example.com` desde el móvil **con datos móviles**. Si carga, vuelve a la terminal y pulsa **Ctrl + C**.

**4. Déjalo como servicio** para que arranque solo con Windows:

```powershell
sc.exe create caddy start= auto binPath= "C:\caddy\caddy.exe run --config C:\caddy\Caddyfile"
sc.exe start caddy
```

Si algún día cambias el `Caddyfile`, aplica el cambio con `sc.exe stop caddy` y `sc.exe start caddy`.

## Windows Server

En **Windows Server no se puede usar Docker Desktop**, y el Docker que trae Server solo ejecuta contenedores de Windows, así que Nginx Proxy Manager no sirve ahí. Tienes dos opciones sin Docker:

- **Caddy:** es la más sencilla. Sigue la **[Opción B](#opción-b-caddy-la-más-ligera)** tal cual: funciona igual en Windows Server. Si el servidor tiene IIS instalado, IIS ya ocupa los puertos 80 y 443; páralo antes (`iisreset /stop` y, para que no vuelva a arrancar, `Set-Service W3SVC -StartupType Disabled`) o usa la opción de IIS.
- **IIS con win-acme:** el proxy que ya trae Windows Server. Tiene más pasos, pero es lo habitual si el servidor ya usa IIS para otras webs.

### IIS con win-acme

**1. Instala IIS con WebSocket**

En **PowerShell (administrador)**:

```powershell
Install-WindowsFeature Web-Server, Web-WebSockets -IncludeManagementTools
```

Si IIS ya estaba instalado, este comando solo añade lo que falte. El módulo **WebSocket Protocol** es imprescindible para que BoxTeam se actualice en tiempo real.

**2. Instala los dos complementos de proxy**

Descarga e instala, en este orden, desde la web oficial de IIS:

1. **[URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)**.
2. **[Application Request Routing (ARR)](https://www.iis.net/downloads/microsoft/application-request-routing)**.

**3. Activa el proxy**

1. Abre el **Administrador de IIS** (*IIS Manager*).
2. Haz clic en el **nombre del servidor** (arriba del todo, en la columna de la izquierda).
3. Doble clic en **Application Request Routing Cache**.
4. A la derecha, pulsa **Server Proxy Settings**, marca **Enable proxy** y pulsa **Apply**.

**4. Crea el sitio de BoxTeam**

1. Crea la carpeta vacía `C:\inetpub\boxteam`.
2. En el Administrador de IIS, clic derecho en **Sites → Add Website**:

   | Campo | Qué poner |
   | --- | --- |
   | **Site name** | `boxteam` |
   | **Physical path** | `C:\inetpub\boxteam` |
   | **Binding** | `http`, puerto `80` |
   | **Host name** | `boxteam.example.com` |

3. Abre el **Bloc de notas**, pega esto y guárdalo como `C:\inetpub\boxteam\web.config` (en **Tipo**, **Todos los archivos (\*.\*)**). Cambia `localhost:47860` por `IP-DEL-NAS:47860` si BoxTeam está en un NAS:

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <configuration>
     <system.webServer>
       <rewrite>
         <rules>
           <rule name="Redirigir a HTTPS" stopProcessing="true">
             <match url="(.*)" />
             <conditions>
               <add input="{HTTPS}" pattern="off" />
               <add input="{REQUEST_URI}" pattern="^/\.well-known/" negate="true" />
             </conditions>
             <action type="Redirect" url="https://{HTTP_HOST}/{R:1}" redirectType="Permanent" />
           </rule>
           <rule name="BoxTeam" stopProcessing="true">
             <match url="(.*)" />
             <conditions>
               <add input="{REQUEST_URI}" pattern="^/\.well-known/" negate="true" />
             </conditions>
             <action type="Rewrite" url="http://localhost:47860/{R:1}" />
           </rule>
         </rules>
       </rewrite>
     </system.webServer>
   </configuration>
   ```

   La excepción de `/.well-known/` deja pasar la comprobación de Let's Encrypt, para que el certificado se pueda pedir y renovar.

**5. Pide el certificado con win-acme**

1. Descarga **[win-acme](https://www.win-acme.com)** (el `.zip` para x64) y descomprímelo en `C:\win-acme`.
2. Abre `C:\win-acme\wacs.exe` como administrador (clic derecho → **Ejecutar como administrador**).
3. Elige **N: Create certificate (default settings)**, selecciona el sitio **boxteam** y acepta las condiciones de Let's Encrypt cuando te lo pida. Te pedirá también un email para los avisos.
4. win-acme pide el certificado, añade el enlace **https** en el puerto 443 al sitio y crea una **tarea programada** que lo renueva sola.

Comprueba que `https://boxteam.example.com` abre desde el móvil con datos móviles y sigue con el **[Paso 3](#paso-3-decirle-a-boxteam-su-dirección-pública)**.

## Paso 3: decirle a BoxTeam su dirección pública

1. En BoxTeam ve a **Ajustes → Conexión → Interfaz web** y escribe tu dirección en **URL de la app**, por ejemplo `https://boxteam.example.com` (sin barra al final).
2. Guarda y reinicia BoxTeam para que aplique el cambio:
   - **App de escritorio:** ciérrala del todo y vuelve a abrirla.
   - **Docker en un NAS:** reinicia el contenedor. También puedes usar la variable `BOXTEAM_WEBGUI_ALLOWED_ORIGINS` (ver [[Acceso desde fuera con HTTPS]]).

Así los enlaces de invitación llevarán tu dirección pública ([[Modo web y usuarios]]).

## Paso 4: comprobar que funciona

1. Abre `https://boxteam.example.com` desde el móvil **con datos móviles** (no con el WiFi de casa). Debe salir el candado y la pantalla de inicio de sesión.
2. Entra y lanza una descarga: la barra de progreso tiene que moverse sola. Si no se mueve hasta que recargas, falta activar **Websockets Support**.

## ¿No puedes abrir puertos?

Algunas operadoras usan **CG-NAT** y no dejan abrir puertos aunque lo configures en el router. Hay dos alternativas que funcionan desde el mismo PC con Windows sin abrir nada:

- **Tailscale:** instálalo en el PC y en el móvil con la misma cuenta ([tailscale.com](https://tailscale.com)) y entra a `http://IP-TAILSCALE-DEL-PC:47860` (la IP empieza por `100.`) como si estuvieras en casa. Es la opción más fácil si solo entráis tú y unas pocas personas, pero cada una tiene que instalar Tailscale. Si BoxTeam está en un NAS, instala Tailscale en el NAS en vez de en el PC.
- **Cloudflare Tunnel:** te da una dirección `https://` pública sin abrir puertos. Necesitas un dominio en Cloudflare. En **[Cloudflare](https://dash.cloudflare.com) → Zero Trust → Networks → Tunnels → Create a tunnel**, elige **Cloudflared** y **Windows**, instala el programa que te ofrece y ejecuta en **Terminal (administrador)** el comando `cloudflared.exe service install …` que te muestra. Después, en **Public Hostname**, pon tu subdominio con **Type** `HTTP` y en **URL** la dirección de BoxTeam (`localhost:47860` o `IP-DEL-NAS:47860`). Luego haz el [Paso 3](#paso-3-decirle-a-boxteam-su-dirección-pública).

## Problemas frecuentes

| Qué pasa | Solución |
| --- | --- |
| No se puede pedir el certificado | El dominio aún no apunta a tu IP pública, o el puerto 80 no llega al PC: revisa el reenvío del router y la regla del firewall. |
| *502 Bad Gateway* | El proxy no llega a BoxTeam. Comprueba la dirección de la tabla del principio y que BoxTeam está abierto (o el contenedor en marcha). |
| Funciona en casa pero no desde fuera | Pruébalo con datos móviles. Si sigue sin ir, revisa el reenvío de puertos o si tu operadora usa CG-NAT. |
| La web carga pero no se actualiza hasta recargar | Activa **Websockets Support** en Nginx Proxy Manager. |
| `docker compose up` dice que el puerto 80 o 443 está ocupado | Otro programa del PC (IIS, otro servidor web) lo está usando. Ciérralo o desactívalo. |
| IIS: la web carga pero no se actualiza hasta recargar | Falta el módulo **WebSocket Protocol** (paso 1 de IIS). |
| IIS: error *502.3* o la petición no llega a BoxTeam | Revisa que **Enable proxy** está activado en ARR (paso 3 de IIS). |
| Todo deja de funcionar al rato | El PC se ha suspendido o reiniciado. Revisa la energía y que Docker Desktop o el servicio de Caddy arrancan con Windows. |

Más ayuda en [[Solución de problemas]].
