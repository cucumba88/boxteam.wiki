BoxTeam puede juntar **varias cuentas FTP en una sola biblioteca**. Disponible desde la **v0.25.0**.

![Biblioteca con el filtro Cuenta](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/cuentas-filtro.jpg)
*Con más de una cuenta aparece el filtro «Cuenta»: todas o solo una.*

- Si un título está en dos cuentas, sale **una sola vez**, y en la ficha ves de qué cuenta viene cada versión.
- Cada descarga va al servidor de su archivo. Al subir, eliges la cuenta.
- **Con una sola cuenta no cambia nada**: el filtro no aparece.

## Añadir una cuenta

En **Ajustes → Conexión → Cuentas FTP**, pulsa **Añadir cuenta**. También puedes poner varias en el asistente inicial.

![Cuentas FTP en Ajustes](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/cuentas-ajustes.jpg)

![Varias cuentas en el asistente](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/cuentas-asistente.jpg)
*El asistente inicial, con varias cuentas.*

En el modo web, solo los **administradores** pueden cambiar las cuentas.

## La ficha de cada cuenta

Pulsa el lápiz para editarla. Va por bloques que se abren y se cierran, y cada uno resume lo que tiene:

![Editar cuenta](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/cuentas-editar.jpg)

| Bloque | Qué hay dentro |
| --- | --- |
| **Nombre y color** | Para distinguirla en la biblioteca. |
| **Conexión** | Host, puerto, usuario, contraseña, ruta raíz (si dudas, `/`) y FTPS. |
| **Carpetas** | Qué hay en cada carpeta: Películas, Series, Documentales, Mixto o Ignorar. |
| **Subidas** | Si se puede subir a esta cuenta, si es la de por defecto y si avisa en Telegram. |
| **Peticiones** | La dirección del servidor de peticiones de ese FTP, si tiene. Ver [[Peticiones]]. |
| **Permisos** | Comprueba si tu usuario puede listar, descargar, subir, crear carpetas y borrar. |

Si cambias la conexión y el servidor no responde o la contraseña está mal, BoxTeam avisa y no guarda.

## Quitar una cuenta

Pulsa la papelera. Sus títulos salen de la biblioteca, pero **los archivos del FTP no se tocan**. La cuenta principal no se puede quitar.
