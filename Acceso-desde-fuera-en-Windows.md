Esta página es para quien tiene BoxTeam en un **ordenador con Windows** y quiere entrar desde el móvil o desde fuera de casa. Si lo tienes en un NAS o un servidor con Docker, mira [[Acceso desde fuera con HTTPS]].

## Antes de nada: activa la interfaz web

1. Abre BoxTeam y ve a **Ajustes → Conexión → Interfaz web (LAN)**.
2. Activa **Activar interfaz web** y pulsa **Guardar + Iniciar ahora**.
3. Si Windows pregunta si permites el acceso a la red, pulsa **Permitir**.
4. Comprueba que desde el móvil, **conectado al WiFi de casa**, abre `http://IP-DE-TU-PC:47860`. La IP la ves en **Configuración → Red e Internet → Propiedades** (la «Dirección IPv4», algo como `192.168.1.20`).

Ten en cuenta dos cosas:

- La web **solo funciona mientras BoxTeam está abierto** en el PC.
- Si el PC se suspende, la web deja de responder. En **Configuración → Sistema → Inicio/apagado y batería** (o **Energía**) pon **Suspender: Nunca** cuando esté enchufado.

## ¿Qué opción elijo?

| Opción | Dificultad | ¿Abrir puertos? | ¿Dominio propio? | Para quién |
| --- | --- | --- | --- | --- |
| **[Tailscale](#opción-1-tailscale-la-más-fácil)** | ⭐ Muy fácil | No | No | Tú y unas pocas personas de confianza. |
| **[Cloudflare Tunnel](#opción-2-cloudflare-tunnel)** | ⭐⭐ Fácil | No | Sí, en Cloudflare | Una dirección `https://` para compartir con más gente. |
| **[Caddy](#opción-3-caddy)** | ⭐⭐⭐ Media | Sí (80 y 443) | Sí (vale uno gratis de DuckDNS) | Quien prefiere no depender de servicios externos. |
| **[Nginx Proxy Manager con Docker Desktop](#opción-4-nginx-proxy-manager-con-docker-desktop)** | ⭐⭐⭐ Media | Sí (80 y 443) | Sí | Quien ya usa Docker Desktop. |

**Si dudas, empieza por Tailscale.** No expone nada a Internet y se configura en cinco minutos.

En ningún caso abras el puerto `47860` en el router.

## Opción 1: Tailscale (la más fácil)

Tailscale crea una red privada entre tus dispositivos. El móvil «ve» el PC como si estuviera en casa, estés donde estés, y desde Internet no se ve nada.

1. Crea una cuenta gratis en **[tailscale.com](https://tailscale.com)** (puedes entrar con Google o Microsoft).
2. Descarga **Tailscale para Windows**, instálalo en el PC donde está BoxTeam e inicia sesión con esa cuenta.
3. Instala la app **Tailscale** en el móvil (Android o iPhone) e inicia sesión con la **misma cuenta**. Actívala.
4. En el PC, haz clic en el icono de Tailscale de la barra de tareas: verás la IP de Tailscale del PC (empieza por `100.`).
5. En el móvil, abre `http://100.x.y.z:47860` (la IP del paso anterior). También funciona con el nombre del PC: `http://nombre-de-tu-pc:47860`.

Para que otra persona entre, invítala desde el panel de Tailscale (**Users → Invite**) o comparte solo tu PC con ella (**Machines → Share**). Tendrá que instalar Tailscale en su móvil.

> Si no carga, ve a **Panel de control → Firewall de Windows Defender → Permitir una aplicación a través del Firewall** y comprueba que **BoxTeam** tiene marcadas las casillas **Privada** y **Pública**.

Aquí no hace falta HTTPS: la conexión de Tailscale ya va cifrada de punta a punta.

## Opción 2: Cloudflare Tunnel

Te da una dirección como `https://boxteam.example.com`, con el candado HTTPS incluido y **sin abrir ningún puerto**. El PC se conecta a Cloudflare y Cloudflare le pasa las visitas.

**Necesitas** un dominio gestionado en Cloudflare (la cuenta es gratis; el dominio cuesta unos pocos euros al año y puedes comprarlo allí mismo).

1. Entra en el panel de **[Cloudflare](https://dash.cloudflare.com)** y abre **Zero Trust**. La primera vez te pide un nombre de equipo y elegir el plan **Free**.
2. Ve a **Networks → Tunnels** y pulsa **Create a tunnel**.
3. Elige **Cloudflared**, ponle un nombre (por ejemplo `boxteam`) y guarda.
4. En el sistema operativo elige **Windows**. Descarga el instalador que te ofrece y ejecútalo.
5. Copia el comando que aparece debajo (empieza por `cloudflared.exe service install` seguido de un código largo).
6. Abre **Terminal (administrador)**: clic derecho en el botón Inicio → **Terminal (administrador)**. Pega el comando y pulsa Intro. Esto deja el túnel instalado como servicio, así que arranca solo con Windows.
7. Vuelve al navegador: abajo debe aparecer tu PC como **Connected**. Pulsa **Next**.
8. En **Public Hostname** rellena:

   | Campo | Qué poner |
   | --- | --- |
   | **Subdomain** | `boxteam` |
   | **Domain** | tu dominio |
   | **Type** | `HTTP` |
   | **URL** | `localhost:47860` |

9. Guarda. En un minuto `https://boxteam.example.com` ya abre BoxTeam. El WebSocket funciona sin hacer nada más.

Después sigue con **[Último paso: la URL de la app](#último-paso-la-url-de-la-app)**.

## Opción 3: Caddy

Caddy es un proxy inverso de un solo archivo que pide y renueva el certificado HTTPS él solo.

**Necesitas:**

- Un dominio que apunte a la IP pública de tu casa. Si no tienes, crea uno gratis en **[DuckDNS](https://www.duckdns.org)** (por ejemplo `miboxteam.duckdns.org`) e instala su actualizador para Windows si tu IP cambia.
- Poder abrir los puertos **80** y **443** en el router (mira [Si no puedes abrir puertos](Acceso-desde-fuera-con-HTTPS#si-no-puedes-abrir-puertos)).
- Que el PC tenga siempre la misma IP local. En el router busca **Reserva DHCP** o **IP estática** y asígnasela.

### 1. Descargar Caddy

1. Crea la carpeta `C:\caddy`.
2. Entra en **[caddyserver.com/download](https://caddyserver.com/download)**, elige **Windows amd64** y pulsa **Download**.
3. Guarda el archivo en `C:\caddy` y renómbralo a `caddy.exe`.

### 2. Crear el archivo de configuración

1. Abre el **Bloc de notas** y escribe (con tu dominio):

   ```
   boxteam.example.com {
       reverse_proxy localhost:47860
   }
   ```

2. **Archivo → Guardar como**, en `C:\caddy`, con nombre `Caddyfile` y en **Tipo** elige **Todos los archivos (\*.\*)**, para que no lo guarde como `Caddyfile.txt`.

### 3. Abrir los puertos

1. En el router, reenvía los puertos **80** y **443** a la IP local del PC.
2. Abre **Terminal (administrador)** y permite esos puertos en el firewall de Windows:

   ```powershell
   New-NetFirewallRule -DisplayName "Caddy HTTP/HTTPS" -Direction Inbound -Protocol TCP -LocalPort 80,443 -Action Allow
   ```

### 4. Probar y dejarlo como servicio

1. En la misma terminal de administrador, prueba que funciona:

   ```powershell
   C:\caddy\caddy.exe run --config C:\caddy\Caddyfile
   ```

   Espera a que pida el certificado y abre `https://boxteam.example.com` desde el móvil **con datos móviles**. Si carga, vuelve a la terminal y pulsa **Ctrl + C** para pararlo.

2. Instálalo como servicio para que arranque solo con Windows:

   ```powershell
   sc.exe create caddy start= auto binPath= "C:\caddy\caddy.exe run --config C:\caddy\Caddyfile"
   sc.exe start caddy
   ```

Caddy pasa el WebSocket sin configurar nada. Después sigue con **[Último paso: la URL de la app](#último-paso-la-url-de-la-app)**.

## Opción 4: Nginx Proxy Manager con Docker Desktop

Si ya tienes **Docker Desktop** en Windows, puedes usar Nginx Proxy Manager igual que en un NAS. Sigue la guía [[Acceso desde fuera con HTTPS]] con dos diferencias:

- En el `docker-compose.yml` usa los puertos `80`, `443` y `81` tal cual: en Windows suelen estar libres.
- En el Proxy Host, en **Forward Hostname / IP** pon `host.docker.internal` (así el contenedor llega a BoxTeam, que corre en Windows fuera de Docker) y en **Forward Port** `47860`. Activa **Websockets Support**.

Igual que con Caddy, necesitas un dominio, abrir los puertos 80 y 443 en el router y permitirlos en el firewall de Windows (mira el apartado 3 de Caddy). Docker Desktop tiene que estar abierto y arrancar con Windows (**Settings → General → Start Docker Desktop when you sign in**).

## Último paso: la URL de la app

Con Cloudflare Tunnel, Caddy o Nginx Proxy Manager:

1. En BoxTeam ve a **Ajustes → Conexión → Interfaz web** y escribe tu dirección en **URL de la app**, por ejemplo `https://boxteam.example.com` (sin barra al final).
2. Guarda, **cierra BoxTeam del todo y vuelve a abrirlo** para que aplique el cambio.

Así los enlaces de invitación que generes llevarán tu dirección pública ([[Modo web y usuarios]]).

## Problemas frecuentes

| Qué pasa | Solución |
| --- | --- |
| No carga nada, ni en casa | BoxTeam está cerrado, el PC se ha suspendido o la interfaz web no está activada. |
| Carga en casa pero no desde fuera | Pruébalo con datos móviles. Con Caddy o Nginx Proxy Manager, revisa el reenvío de puertos y el firewall de Windows. Con Tailscale, que la app esté activada en el móvil. |
| La web carga pero no se actualiza hasta recargar | Con Nginx Proxy Manager, activa **Websockets Support**. |
| Caddy no consigue el certificado | El dominio no apunta a tu IP pública todavía, o el puerto 80 no llega al PC. |
| *Bad Gateway* o *502* | El proxy no llega a BoxTeam: ábrelo y comprueba que la interfaz web está iniciada. |

Más ayuda en [[Solución de problemas]].
