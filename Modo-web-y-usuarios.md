Además de la app de escritorio, BoxTeam tiene una **interfaz web**: la misma biblioteca, pero desde el navegador de cualquier ordenador o móvil. Hay dos maneras de tenerla:

1. **Con Docker** en un NAS o servidor: siempre encendida. Ver [[Docker y NAS]].
2. **Desde la app de escritorio:** en **Ajustes → Conexión → Interfaz web (LAN)**, activa **Activar interfaz web** y pulsa **Guardar + Iniciar ahora**. Luego entra desde otro dispositivo de tu red a `http://IP-DE-TU-ORDENADOR:47860`. La web solo funciona mientras la app esté abierta. Para entrar desde fuera de casa, mira [[Acceso desde fuera en Windows]].

## Diferencias con la app de escritorio

- Las **descargas** las hace el equipo donde corre BoxTeam (el NAS o tu ordenador), no el móvil desde el que navegas. Tampoco hay botón «Abrir carpeta».
- No hay pestaña **Subidas** ni configuración del **canal de anuncios** de Telegram: eso es solo de escritorio.
- Desde el móvil puedes **instalar BoxTeam como app** (PWA): en el navegador, «Añadir a pantalla de inicio».

## Cuentas y roles

La primera persona que entra en una instalación nueva crea la **cuenta de administrador**. Después, el administrador gestiona los demás usuarios desde la página de **Usuarios** (en el menú de tu cuenta, o en `/usuarios`).

| Rol | Qué puede hacer |
| --- | --- |
| **Administrador** | Todo: ajustes, usuarios e invitaciones, mantenimiento, comprobación de permisos FTP y zona de peligro. |
| **Editor** | Navegar, descargar y **cambiar los ajustes** (incluida la interfaz web), pero no gestionar usuarios ni usar la zona de peligro. |
| **Usuario** | Navegar, buscar, descargar, su propia lista de seguimiento y sus **avisos personales** de Telegram. Los ajustes los ve en solo lectura. |

## Añadir gente

En **Usuarios** tienes dos opciones:

- **Crear usuario:** pones tú el email, una contraseña (mínimo 8 caracteres) y el rol.
- **Invitar por correo:** eliges el rol (el email es opcional) y BoxTeam genera un **enlace de invitación**. Cópialo y pásaselo (por Telegram, por ejemplo). La persona lo abre, elige su contraseña y ya puede entrar. El enlace caduca, así que no tardes en enviarlo.

Desde la misma lista puedes cambiar el rol, poner una contraseña nueva o eliminar a alguien.

![Página de usuarios](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-30-usuarios-invitar.jpg)
*Página de Usuarios con el formulario de invitación.*

## Seguridad

- **Código por email al iniciar sesión (OTP):** en **Ajustes → Conexión → Interfaz web** activa **Requerir OTP por email al iniciar sesión** y rellena la **Configuración SMTP**. Al entrar, además de la contraseña te pedirá el código que llega al correo.
- **URL de la app:** pon ahí la dirección pública con la que entras (por ejemplo `https://boxteam.midominio.com`). Se usa en los enlaces de los emails y para bloquear peticiones de otras webs.
- Si la abres a Internet, ponla detrás de un **proxy inverso con HTTPS** ([[Acceso desde fuera con HTTPS]]). No expongas el puerto 47860 directamente.
- Las contraseñas y claves guardadas nunca se muestran en la web: aparecen ocultas.
