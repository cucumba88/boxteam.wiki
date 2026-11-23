# Instalación

Todas las versiones están en la página de **[Releases](https://github.com/cucumba88/boxteam/releases/latest)**. Cada versión nueva también se anuncia en el grupo de Telegram con los enlaces directos.

| Sistema | Archivo | ¿Se actualiza solo? |
| --- | --- | --- |
| Windows (recomendado) | `BoxTeam_X.Y.Z_x64-setup.exe` | ✅ Sí |
| Windows portable | `boxteam-windows-portable-X.Y.Z.zip` | ❌ No, se reemplaza a mano |
| macOS (Apple Silicon: M1, M2, M3…) | `BoxTeam_X.Y.Z_aarch64.dmg` | ✅ Sí |
| Linux (recomendado) | `BoxTeam_X.Y.Z_amd64.AppImage` | ✅ Sí |
| Linux Debian/Ubuntu | `BoxTeam_X.Y.Z_amd64.deb` | ❌ No, se reemplaza a mano |
| Linux Fedora/openSUSE | `BoxTeam-X.Y.Z-1.x86_64.rpm` | ❌ No, se reemplaza a mano |
| NAS / servidor | Imagen Docker | ❌ No, se actualiza la imagen ([[Docker y NAS]]) |

> **Importante:** las actualizaciones automáticas llegaron en la **v0.21.0**. Si tienes una versión anterior, instala la v0.21.0 (o la más nueva) a mano **una vez**. A partir de ahí la app se actualiza sola. Más detalles en [[Actualizaciones]].

## Windows

1. Descarga el `…_x64-setup.exe`.
2. Ábrelo. Como el instalador no está firmado con un certificado de pago, Windows puede mostrar **«Windows protegió su PC»** (SmartScreen). Pulsa **Más información → Ejecutar de todas formas**.
3. Sigue el instalador y abre BoxTeam desde el menú Inicio.

**Versión portable:** descomprime el `.zip` en una carpeta donde tengas permiso de escritura (por ejemplo en un USB o en `Documentos`) y abre `BoxTeam.exe`. La biblioteca y los ajustes se guardan en la carpeta `boxteam-data` que hay al lado, así que puedes llevártela a otro ordenador. No se actualiza sola: para cambiar de versión, descarga el zip nuevo y copia dentro tu carpeta `boxteam-data`.

## macOS

La versión de macOS es para Mac con chip **Apple Silicon** (M1 o posterior).

1. Descarga el `…_aarch64.dmg`, ábrelo y arrastra **BoxTeam** a **Aplicaciones**.
2. La app **no está firmada por Apple**, así que la primera vez Gatekeeper no te dejará abrirla. Tienes dos formas de solucionarlo:

**Opción A, desde Ajustes del Sistema**
1. Intenta abrir BoxTeam una vez (saldrá un aviso; ciérralo).
2. Ve a **Ajustes del Sistema → Privacidad y seguridad**.
3. Abajo verás «Se ha bloqueado el uso de "BoxTeam"». Pulsa **Abrir igualmente** y confirma con tu contraseña.

**Opción B, desde el Terminal** (útil si el aviso dice que la app **«está dañada»** y que hay que moverla a la papelera)

```bash
xattr -cr /Applications/BoxTeam.app
```

Después ábrela con normalidad. Solo hace falta hacerlo la primera vez; las actualizaciones automáticas no vuelven a bloquearla.

## Linux

**AppImage (recomendado, se actualiza solo)**

```bash
chmod +x BoxTeam_*_amd64.AppImage
./BoxTeam_*_amd64.AppImage
```

Si no arranca y se queja de FUSE, instala `libfuse2` (en Ubuntu 22.04+: `sudo apt install libfuse2`, en 24.04: `sudo apt install libfuse2t64`).

**.deb (Debian, Ubuntu, Mint…)**

```bash
sudo apt install ./BoxTeam_*_amd64.deb
```

**.rpm (Fedora, openSUSE…)**

```bash
sudo dnf install ./BoxTeam-*.x86_64.rpm
```

## Programas opcionales

- **ffmpeg (ffprobe):** solo hace falta para la pestaña [[Subidas]]. BoxTeam lo usa para leer la resolución, el HDR, los audios y los subtítulos del archivo antes de subirlo. Sin él puedes subir igual, pero con menos información.

## Dónde guarda BoxTeam tus datos

BoxTeam guarda la biblioteca (la base de datos `library.db`) y sus copias en la carpeta de datos de la aplicación. **No guarda tus películas ahí**: las descargas van a la carpeta que elijas.

| Sistema | Carpeta por defecto |
| --- | --- |
| Windows | `%APPDATA%\boxteam` |
| macOS | `~/Library/Application Support/boxteam` |
| Linux | `~/.local/share/boxteam` |
| Windows portable | `boxteam-data` junto al `.exe` |
| Docker | `/config/share/boxteam` |

Puedes cambiarla en el asistente inicial o en **Ajustes → Sistema → Almacenamiento**.

Siguiente paso: [[Primeros pasos]].
