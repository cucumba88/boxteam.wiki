BoxTeam usa dos servicios externos para saber qué es cada archivo del FTP:

| Servicio | Para qué sirve | ¿Obligatorio? | Precio |
| --- | --- | --- | --- |
| **TMDB** (The Movie Database) | Carátulas, sinopsis, géneros, reparto, plataformas y nota de TMDB. | **Sí** | Gratis |
| **OMDb** (Open Movie Database) | La **nota de IMDb** de cada título. | No, es opcional | Gratis (1.000 consultas al día) |

Las dos claves son **personales**: cada uno saca la suya. Tardas unos 10 minutos en total.

> 💡 Haz el registro de TMDB desde un **ordenador**. Su formulario de solicitud de API no funciona bien en el móvil.

## Clave de TMDB (obligatoria)

### 1. Crea tu cuenta

1. Entra en [themoviedb.org/signup](https://www.themoviedb.org/signup).
2. Regístrate con Google, con Apple o rellenando **usuario, contraseña y correo**.
3. Si te has registrado con correo, abre el email de TMDB y pulsa el enlace para **verificar la cuenta**. Sin este paso no te dejarán pedir la clave.

![Registro en TMDB](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/claves-tmdb-registro.jpg)
*La página de registro de TMDB.*

### 2. Solicita la clave de API

1. Con la sesión iniciada, ve directamente a [themoviedb.org/settings/api](https://www.themoviedb.org/settings/api) (o pulsa tu avatar → **Ajustes** → **API** en el menú de la izquierda).
2. Pulsa **Crear** (o *Create*) y elige el tipo **Developer**.
3. Lee y **acepta las condiciones de uso**.
4. Rellena el formulario. No te preocupes, se aprueba al momento. Cada uno crea **su propia** «app» en TMDB y recibe su propia clave; que muchos la llamen BoxTeam no pasa nada.

| Campo | Qué poner |
| --- | --- |
| **Tipo de uso** (*Type of Use*) | **Personal**. |
| **Nombre de la aplicación** (*Application Name*) | `BoxTeam` (o el nombre que quieras: es solo una etiqueta). |
| **URL de la aplicación** (*Application URL*) | `https://github.com/cucumba88/boxteam` |
| **Resumen** (*Application Summary*) | Algo corto, por ejemplo: «Uso personal para ver carátulas y sinopsis de mi biblioteca de películas y series». |
| **Datos personales** | Nombre, correo, teléfono y dirección. Son para TMDB; BoxTeam no los ve. |

5. Pulsa **Enviar** (*Submit*).

### 3. Copia la clave correcta

Al terminar, la misma página [Ajustes → API](https://www.themoviedb.org/settings/api) te enseña **dos** valores. BoxTeam necesita solo uno:

| En TMDB se llama | Aspecto | ¿La uso en BoxTeam? |
| --- | --- | --- |
| **Clave de la API** (*API Key*) | 32 letras y números, por ejemplo `0123456789abcdef0123456789abcdef` | ✅ **Sí, esta** |
| **Token de acceso de lectura a la API** (*API Read Access Token*) | Muy larga, empieza por `eyJ…` | ❌ No |

> ⚠️ Si pegas el token largo que empieza por `eyJ…`, la validación fallará. Copia la **clave corta de 32 caracteres**.

## Clave de OMDb (opcional, para la nota de IMDb)

### 1. Pide la clave

1. Entra en [omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx).
2. En **Account Type** marca **FREE! (1,000 daily limit)**.
3. Rellena **Email**, **First Name** (nombre), **Last Name** (apellido) y **Use** (para qué la quieres; basta con «Personal media library app»).
4. Pulsa **Submit**.

![Formulario de OMDb](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/claves-omdb-formulario.jpg)
*Elige la cuenta gratuita y rellena el correo, el nombre y el uso.*

### 2. Actívala desde el correo

OMDb te manda un email con la clave (8 letras y números, por ejemplo `a1b2c3d4`) y un **enlace de activación**.

> ⚠️ **Pulsa el enlace de activación.** Hasta que no lo hagas, la clave no funciona y BoxTeam dirá «Fallo» al probarla.

¿No te llega el correo? Mira en **spam**. Con Hotmail, Outlook, Live y Yahoo suele tardar más; si en una hora no ha llegado, pídela otra vez con otro correo (Gmail va bien).

El plan gratis da **1.000 consultas al día**. Si tu biblioteca es muy grande, la primera vez las notas de IMDb pueden tardar algún día en completarse.

## Dónde se pegan las claves en BoxTeam

### En el asistente inicial (solo TMDB)

- **App de escritorio:** en el **Paso 2: Metadatos**, pega la clave de TMDB y pulsa **Validar key**. Mira [[Primeros pasos]].
- **Interfaz web / Docker:** en el paso **API de TMDB**, pega la clave y pulsa **Guardar y empezar**. Mira [[Docker y NAS]].

La clave de OMDb no se pide en el asistente: se añade después en Ajustes.

### En Ajustes (TMDB y OMDb)

1. Abre **Ajustes → Biblioteca → Metadatos e idioma**.
2. Pega la clave en **TMDB API Key (v3)** y/o en **Clave OMDb (puntuación IMDb)**.
3. Pulsa **Probar** al lado de cada una. Tiene que salir **✓ Funciona**.
4. Pulsa **Guardar** en la barra de «cambios sin guardar».

![Ajustes → Biblioteca](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-21-ajustes-biblioteca.jpg)
*«Metadatos e idioma» está dentro de Ajustes → Biblioteca.*

En la misma sección eliges qué nota manda (TMDB, IMDb o TheTVDB) en las tarjetas.

Cuando añadas la clave de OMDb, BoxTeam irá trayendo las notas de IMDb poco a poco. Si no quieres esperar, ve a **Ajustes → Biblioteca → Mantenimiento** y pulsa **Completar metadatos que faltan**.

## Si algo falla

| Problema | Solución |
| --- | --- |
| TMDB dice **✗ Fallo** | Comprueba que has copiado la **clave de 32 caracteres** y no el token `eyJ…`. Quita espacios al principio o al final. |
| OMDb dice **✗ Fallo** | Casi siempre es que falta **pulsar el enlace de activación** del correo. |
| No me llega el correo de OMDb | Mira en spam y espera hasta una hora. Si no llega, pídela con otro correo. |
| Dejan de salir notas de IMDb a mitad de día | Has llegado al límite de 1.000 consultas diarias. Se reanuda solo al día siguiente. |
| TMDB no me deja pedir la clave | Verifica tu correo (paso 1) y hazlo desde un ordenador, no desde el móvil. |

¿Sigue sin ir? Mira [[Solución de problemas]] o pregunta en el grupo de Telegram.
