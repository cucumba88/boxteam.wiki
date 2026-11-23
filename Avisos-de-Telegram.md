BoxTeam usa Telegram para dos cosas distintas:

| | **Canal de anuncios** | **Mis avisos** |
| --- | --- | --- |
| Qué hace | Publica cada subida terminada en un canal o grupo, con póster, calidad, audio y subtítulos. | Te avisa solo a ti cuando llega contenido nuevo o terminan tus descargas. |
| Quién lo configura | Quien sube archivos (administrador o editor), desde la **app de escritorio**. | Cada usuario, para sí mismo. |
| Dónde | **Ajustes → Avisos → Notificaciones → Canal de anuncios** | **Ajustes → Avisos → Notificaciones → Mis avisos** |

Se tarda unos 5 minutos y se hace una sola vez. Dentro de la app tienes también la guía: botón **Avisos de Telegram** en la pestaña Subidas.

## Canal de anuncios, paso a paso

### 1. Crea el bot

1. En Telegram, busca **@BotFather** (la cuenta oficial, con la marca azul de verificado).
2. Envíale `/newbot`.
3. Ponle un nombre y un usuario que termine en «bot», por ejemplo `MisSubidasBot`.

### 2. Copia el token

BotFather te contesta con un token parecido a `1234567890:ABCdef…`. Cópialo **entero** y no lo compartas: quien lo tenga puede escribir en nombre de tu bot.

### 3. Añade el bot al canal o grupo **como administrador**

- **Canal:** Administradores → Añadir administrador → busca tu bot → deja activado **Publicar mensajes**.
- **Grupo o supergrupo:** añádelo y hazlo **administrador** también. Así puede publicar y leer los mensajes que necesita para el paso 5.

### 4. Pega el token en BoxTeam

En **Ajustes → Avisos → Notificaciones → Canal de anuncios**, pégalo en **Token del bot de Telegram**. BoxTeam comprueba que el token es válido.

### 5. Detecta el chat

1. Publica cualquier mensaje en el canal o grupo. **En un grupo, menciona al bot** (por ejemplo `@MisSubidasBot hola`).
2. Pulsa **Detectar**. BoxTeam rellena el **Chat ID** solo y te dice el nombre del chat que ha encontrado.

El Chat ID de canales y supergrupos **empieza por `-100`** (por ejemplo `-1001234567890`). Si lo escribes a mano, cópialo completo, con el `-100` delante. Para un canal público también vale `@nombredelcanal`.

Si no lo encuentra, publica otro mensaje y vuelve a pulsar **Detectar**.

### 6. Prueba y guarda

Pulsa **Enviar prueba** o **Enviar ejemplo de subida** (un aviso de ejemplo con el formato real), míralo en Telegram y **guarda los cambios**. A partir de ahí, cada subida terminada se anuncia sola.

### Bueno saberlo

- Si subes una temporada entera, los episodios se anuncian **juntos en un único mensaje** cuando termina el último.
- Para dejar de enviar avisos, **borra el token y guarda**.
- Si «Detectar» dice que el bot tiene un **webhook activo**, ese bot ya lo está usando otro servicio: crea otro bot o escribe el Chat ID a mano.

## Mis avisos (avisos personales)

1. Crea **tu propio bot** con @BotFather, igual que arriba, y copia el token.
2. Ve a **Ajustes → Avisos → Notificaciones → Mis avisos** y pégalo en **Token de tu bot de Telegram**.

![Mis avisos](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-23-ajustes-avisos.jpg)
*La pestaña «Mis avisos».*
3. Abre Telegram, busca tu bot y **envíale cualquier mensaje** para activarlo.
4. Pulsa **Vincular bot**.
5. Elige qué quieres recibir:
   - **Notificar nuevo contenido en la biblioteca**
   - **Notificar cuando terminen mis descargas**

## Si algo falla

| Problema | Solución |
| --- | --- |
| «Detectar» no encuentra nada | Publica un mensaje nuevo (en un grupo, mencionando al bot) y vuelve a pulsar. Comprueba que el bot es administrador. |
| La prueba da error «chat not found» | El Chat ID está mal o le falta el `-100`. Vuelve a usar **Detectar**. |
| Error de permisos al publicar | El bot no es administrador, o en el canal le falta **Publicar mensajes**. |
| El grupo se convirtió en supergrupo | Telegram cambia el Chat ID. Pulsa **Detectar** otra vez y guarda. |
| «Webhook activo» | Ese bot lo usa otro servicio. Crea uno nuevo para BoxTeam. |
