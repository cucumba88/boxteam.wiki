La pestaña **Peticiones** sirve para pedir películas o temporadas que todavía no están en el FTP y votar lo que piden los demás. Así quien sube contenido sabe qué es lo que más se quiere.

Funciona con un **servidor de peticiones** que monta quien administra tu grupo. BoxTeam solo se conecta a él: si tu grupo no tiene uno, la pestaña no aparece.

## Qué necesitas

1. **La dirección del servidor de peticiones**, por ejemplo `https://peticiones.tudominio.com`. Te la da quien administra tu grupo.
2. **Telegram**, con la cuenta que está en el grupo. No hace falta otra contraseña.

## Conectar BoxTeam

Cada cuenta FTP tiene sus propias peticiones:

1. Ve a **Ajustes → Conexión → Cuentas FTP** y edita la cuenta (el lápiz).
2. Abre el bloque **Peticiones**, pega la dirección y guarda. En el modo web lo hace un administrador.
3. En la misma cuenta, o en la pestaña Peticiones, pulsa **Conectar Telegram**.

![Conectar Telegram](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/peticiones-telegram.jpg)

4. Pulsa **Abrir Telegram** y confirma en el bot. La ventana se cierra sola.
   - ¿Tienes Telegram en otro dispositivo? Envíale al bot, por privado, el mensaje `/vincular` con el código que ves. Dura 10 minutos.

> En el modo web cada usuario de BoxTeam conecta su propia cuenta, así cada uno vota con la suya.

### Si ya tenías usuario y contraseña

**Siguen funcionando.** Si ya estabas conectado, no tienes que hacer nada. Para volver a entrar, pulsa **Ya tengo usuario y contraseña**, debajo de «Conectar Telegram». Si la has perdido, escríbele `/nuevaclave` al bot.

BoxTeam guarda la sesión, **no tu contraseña**. Con **Desconectar** la cierras.

## Usar la pestaña

![Pestaña Peticiones](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/peticiones-pestana.jpg)

- **Abiertas / Mis votos / Todas:** lo que falta por subir, lo que has votado tú, o todo (también lo subido y lo rechazado).
- **Votar:** pulsa el pulgar que hay sobre el póster. Cada persona vota una vez. Si vuelves a pulsarlo, quitas tu voto. Si tu voto era el único, BoxTeam te pregunta antes, porque quitarlo retira la petición.
- **Filtrar:** busca por título o por la persona que lo pidió.

Cada petición enseña su estado:

- **Pendiente:** nadie la ha revisado todavía.
- **Aceptada:** se va a subir.
- **Subida:** ya está en el FTP.
- **Rechazada:** no se va a subir. Debajo del título verás el motivo, si lo hay.

### Pedir un título

![Pedir un título](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/peticiones-pedir.jpg)

1. Pulsa **Pedir**.
2. Elige **Película** o **Serie** y busca el título. También puedes pegar un enlace de TMDB o un id de IMDb (`tt…`). Los resultados que ya están pedidos lo indican, con sus votos y si ya los has votado.
3. En las series, elige la **temporada**. Cada temporada es una petición distinta.
4. Pulsa **Pedir**.

Si alguien ya lo había pedido, no se duplica: el botón pasa a **Votar** y se suma tu voto a su petición.

## Si administras el servidor

Si tu cuenta de peticiones es de administrador, en cada petición verás además estos botones:

- **Aceptar** (✓)
- **Marcar como subida** (⬆)
- **Rechazar** (✕), con un motivo opcional que verá todo el mundo
- **Reabrir** (↺), para devolver a pendiente algo subido o rechazado

## Problemas frecuentes

- **No veo la pestaña Peticiones:** ninguna cuenta FTP tiene la dirección del servidor. Ponla en **Ajustes → Conexión → Cuentas FTP**.
- **«Usuario o contraseña incorrectos»:** revisa mayúsculas y espacios. Si no la recuerdas, pide una nueva con `/nuevaclave`.
- **El bot no me contesta o dice que no estoy en el grupo:** el bot solo da cuentas a miembros del grupo. Habla con quien lo administra.
- **No conecta con el servidor:** comprueba que la dirección empieza por `https://` y que la abres desde el navegador.
