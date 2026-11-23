# Actualizaciones

## Cómo funciona

Desde la **v0.21.0**, la app de escritorio se actualiza sola:

- Busca versiones nuevas **al arrancar y cada 6 horas**.
- Si hay una, verás un aviso «**BoxTeam X.Y.Z disponible**». Pulsa **Instalar y reiniciar**: se descarga, se instala y la app se reinicia sola. Si prefieres esperar, pulsa **Más tarde**.
- También puedes buscarlas a mano en **Ajustes → Sistema → Actualizaciones → Buscar actualizaciones**.
- Las actualizaciones van **firmadas** y se comprueban antes de instalarse: BoxTeam solo instala paquetes publicados por el proyecto.

Si algo falla al instalar, tu versión actual sigue funcionando. Vuelve a intentarlo más tarde.

## La primera vez hay que actualizar a mano

Las versiones anteriores a la v0.21.0 no saben actualizarse solas. Si tienes una de ellas:

1. Descarga la última versión desde [Releases](https://github.com/cucumba88/boxteam/releases/latest) (o desde el enlace del anuncio en Telegram).
2. Instálala encima de la que tienes, como la primera vez ([[Instalación]]). **No pierdes la biblioteca ni los ajustes.**
3. Listo: desde ese momento las siguientes llegan solas.

## ¿Qué instalaciones se actualizan solas?

| Instalación | Automática |
| --- | --- |
| Windows con instalador (`-setup.exe`) | ✅ |
| macOS (`.dmg`) | ✅ |
| Linux AppImage | ✅ |
| Windows portable (`.zip`) | ❌ Descarga el zip nuevo y copia tu carpeta `boxteam-data`. |
| Linux `.deb` / `.rpm` | ❌ Instala el paquete nuevo encima. |
| Docker | ❌ Actualiza la imagen ([[Docker y NAS]]). |

En las instalaciones que no se actualizan solas, la sección de Ajustes te lo indica.

## Copias de seguridad automáticas

Cada vez que BoxTeam arranca con una versión distinta, guarda una copia de la base de datos (`library-<versión vieja>-to-<versión nueva>-<fecha>.sqlite3`) en la carpeta `backups` de los datos de la app. Si una versión nueva te diera problemas con la biblioteca, puedes volver a esa copia desde **Ajustes → Sistema → Backups y restauración → Importar backup**.
