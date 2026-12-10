La pestaña **Peticiones** sirve para pedir películas o temporadas que todavía no están en el FTP y votar lo que piden los demás. Así quien sube contenido sabe qué es lo que más se quiere.

Funciona con un **servidor de peticiones** que monta quien administra tu grupo. BoxTeam solo se conecta a él: si tu grupo no tiene uno, la pestaña no aparece.

## Qué necesitas

Dos cosas, y las dos te las da quien administra el grupo:

1. **La dirección del servidor de peticiones**, por ejemplo `https://peticiones.tudominio.com`.
2. **Tu usuario y tu contraseña** de peticiones. Cada persona tiene los suyos; no son los del FTP ni los de BoxTeam.

### Cómo conseguir el usuario y la contraseña

Lo normal es que el servidor tenga un **bot de Telegram** asociado al grupo. En ese caso:

1. Abre un chat privado con el bot de peticiones de tu grupo (pregunta en el grupo cuál es si no lo sabes).
2. Escríbele `/peticiones`.
3. Si estás en el grupo, el bot te contesta con la **dirección del servidor**, tu **usuario** y una **contraseña**.

> Guarda la contraseña en un sitio seguro: el bot solo te la enseña una vez.

Si tu grupo no usa bot, pide el usuario y la contraseña directamente a quien administra el servidor.

### Si pierdes la contraseña

Escríbele `/nuevaclave` al bot. Te da una contraseña nueva y la anterior deja de funcionar (también en las sesiones abiertas). Después vuelve a conectar tu cuenta en BoxTeam con la nueva.

Con `/ayuda` el bot te enseña todos sus comandos.

## Conectar BoxTeam

![Ajustes: Peticiones](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/peticiones-ajustes.jpg)

Ve a **Ajustes → Conexión → Peticiones**:

1. **Dirección del servidor:** pega la dirección y pulsa **Probar** para comprobar que responde. Guarda los ajustes.
   - En el modo web la dirección es común a todos los usuarios de esa BoxTeam y solo la puede cambiar un administrador o editor.
2. **Tu cuenta:** escribe tu usuario y tu contraseña y pulsa **Conectar**.

Cuando conectas, BoxTeam guarda una sesión, **no tu contraseña**. Si la sesión caduca o cambias de contraseña, BoxTeam se desconecta solo y te vuelve a pedir el usuario. Con **Desconectar** cierras la sesión.

> En el modo web cada usuario de BoxTeam conecta su propia cuenta de peticiones, así cada uno vota con la suya.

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

- **No veo la pestaña Peticiones:** falta la dirección del servidor en Ajustes.
- **«Usuario o contraseña incorrectos»:** revisa mayúsculas y espacios. Si no la recuerdas, pide una nueva con `/nuevaclave`.
- **El bot no me contesta o dice que no estoy en el grupo:** el bot solo da cuentas a miembros del grupo. Habla con quien lo administra.
- **«Probar» falla:** comprueba que la dirección empieza por `https://` y que la abres desde el navegador.
