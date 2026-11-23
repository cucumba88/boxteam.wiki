# Solución de problemas

## Instalación

| Problema | Solución |
| --- | --- |
| Windows: «Windows protegió su PC» | Pulsa **Más información → Ejecutar de todas formas**. El instalador no lleva firma de pago, pero es el oficial. |
| macOS: «no se puede abrir porque es de un desarrollador no identificado» | **Ajustes del Sistema → Privacidad y seguridad → Abrir igualmente**. |
| macOS: «BoxTeam está dañada y no puede abrirse» | En el Terminal: `xattr -cr /Applications/BoxTeam.app` y vuelve a abrirla. |
| Linux: la AppImage no arranca | `chmod +x` al archivo e instala `libfuse2` (o `libfuse2t64` en Ubuntu 24.04). |
| Windows portable: no guarda nada | Descomprímelo en una carpeta con permiso de escritura (no en `Archivos de programa`). |

## Conexión al FTP

| Mensaje | Qué hacer |
| --- | --- |
| *El servidor ha rechazado la conexión* | Host o puerto mal, o el FTP está apagado. |
| *El servidor no responde* | Revisa host, puerto y tu red (cortafuegos, VPN). |
| *No se encuentra ese host* | Revisa que esté bien escrito, sin `ftp://` delante. |
| *Usuario o contraseña incorrectos* | Revisa las credenciales, sin espacios al principio o al final. |
| *Fallo al negociar FTPS* | Desactiva FTPS o activa **Aceptar certificados autofirmados**. |
| *El FTP no devolvió ningún archivo de vídeo* | La **ruta raíz** apunta a una carpeta vacía. Prueba con `/`, o usa **Explorar raíz** en Ajustes. |

Para ver exactamente qué puede hacer tu usuario, usa **Ajustes → Conexión → Servidor FTP → Permisos del usuario FTP → Volver a comprobar**.

## Biblioteca

| Problema | Solución |
| --- | --- |
| No aparece algo que ya está en el FTP | Pulsa **Actualizar** en la biblioteca y espera a que acabe. Revisa que su carpeta no esté en **Ignorar** en Tipos de carpeta. |
| Una carpeta sale en la categoría equivocada | **Ajustes → Biblioteca → Tipos de carpeta**. |
| Un título está mal emparejado | **Corregir coincidencia** en su ficha. |
| Faltan carátulas o notas | **Ajustes → Biblioteca → Mantenimiento → Completar metadatos que faltan**. Comprueba también que la clave de TMDB funciona (botón **Probar**). |
| Muchos datos raros o en otro idioma | **Ajustes → Sistema → Zona de peligro → Borrar metadatos y volver a buscarlos** (no toca tus correcciones manuales). |
| Todo está mal desde una versión vieja | **Reiniciar biblioteca** en la Zona de peligro: vuelve a indexar el FTP desde cero conservando tus ajustes. |

## Descargas

| Problema | Solución |
| --- | --- |
| Se queda en «Esperando en cola…» | Hay otras descargas ocupando los huecos. Sube el máximo de simultáneas o espera. |
| Error al descargar | Pulsa **Reintentar**: continúa desde donde se quedó si el servidor lo permite. |
| «Sin datos del servidor…» | El FTP ha dejado de enviar datos. Suele recuperarse solo; si no, cancela y reintenta. |
| No sé dónde están los archivos | **Ajustes → Conexión → Descargas**. En la app, **Abrir carpeta** en la descarga terminada. |

## Actualizaciones

| Problema | Solución |
| --- | --- |
| No me sale ningún aviso de actualización | Si tu versión es anterior a la 0.21.0, actualiza a mano una vez. Si usas el zip portable, `.deb`, `.rpm` o Docker, se actualiza a mano ([[Actualizaciones]]). |
| *No se pudo comprobar si hay versiones nuevas* | Revisa tu conexión a Internet y vuelve a intentarlo desde Ajustes. |
| *No se pudo instalar la actualización* | Tu versión sigue funcionando. Reintenta más tarde o descarga el instalador desde [Releases](https://github.com/cucumba88/boxteam/releases/latest). |

## Interfaz web y Docker

| Problema | Solución |
| --- | --- |
| No carga `http://IP:47860` | Comprueba que el contenedor está en marcha (`docker ps`) y que el puerto 47860 está publicado. |
| La biblioteca no se actualiza en tiempo real detrás de un proxy | Activa WebSocket en el proxy ([[Docker y NAS]]). |
| Errores al entrar desde tu dominio | Pon tu dirección pública en **URL de la app** o en `BOXTEAM_WEBGUI_ALLOWED_ORIGINS`. |
| *No tienes permiso para cambiar los ajustes* | Tu cuenta es de rol **Usuario**. Pide a un administrador que te cambie el rol. |
| No llega el código OTP | Revisa la configuración SMTP en Ajustes → Conexión → Interfaz web, y la carpeta de spam. |

## Telegram

Ver la tabla al final de [[Avisos de Telegram]].

## ¿Nada de esto funciona?

Pregunta en el grupo de Telegram o abre un *issue* en [GitHub](https://github.com/cucumba88/boxteam/issues) contando tu sistema, tu versión de BoxTeam (Ajustes → Sistema → Actualizaciones) y el **detalle técnico** del error, si lo hay. **No compartas** contraseñas, tokens ni la dirección de tu FTP.
