# Descargas

## Cómo descargar

Desde cualquier ficha pulsa **Descargar** (o, en series, **Descargar temporada**, **Descargar episodios visibles**…). Verás el aviso «Descarga añadida» con un acceso a la pestaña **Descargas**.

## La pestaña Descargas

- **En curso:** lo que se está descargando y lo que espera turno, con progreso, velocidad y tiempo restante.
- **Historial reciente:** completadas, canceladas o con error.

Acciones: **Cancelar**, **Reintentar**, **Eliminar**, **Abrir carpeta** (solo en la app de escritorio) y **Limpiar historial**.

La cola **se guarda**: si cierras la app o se corta la conexión, al volver la descarga **continúa donde se quedó** siempre que el servidor lo permita.

## Dónde se guardan

En la carpeta que elegiste en el asistente, que puedes cambiar en **Ajustes → Conexión → Descargas**. BoxTeam la ordena sola, por ejemplo:

```
Movies/A/Avatar (2009)/archivo.mkv
TV Shows/Nombre de la serie/Season 01/archivo.mkv
```

En **Ajustes → Biblioteca → Enrutamiento de carpetas** puedes:

- Elegir la carpeta de destino para cada tipo (películas, series, documentales).
- Activar o quitar las **subcarpetas alfabéticas** (A, B, C…).
- Crear **reglas por género**, por ejemplo mandar todo lo de *Animación* a otra carpeta. Gana la primera regla que coincida.

## Descargas simultáneas

Por defecto se descargan 2 archivos a la vez. Puedes subirlo hasta 5 en **Ajustes → Conexión → Descargas → Máximo de descargas simultáneas**. Más no siempre es más rápido: depende del FTP y de tu conexión.

## En el modo web

Si usas BoxTeam desde el navegador ([[Modo web y usuarios]]), las descargas las hace **el servidor** donde corre BoxTeam (en Docker, a la carpeta montada en `/downloads`), no el dispositivo desde el que navegas.
