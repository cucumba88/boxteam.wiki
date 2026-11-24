> **En resumen**
> - **TMDB** es **obligatoria**: trae carátulas, sinopsis, géneros y plataformas.
> - **OMDb** es **opcional**: añade la nota de **IMDb**.
> - Las dos son **gratis** y **personales**: cada uno saca la suya. Tardas unos 10 minutos.

**En esta página**

1. [Clave de TMDB](#clave-de-tmdb-obligatoria)
2. [Clave de OMDb](#clave-de-omdb-opcional)
3. [Pegar las claves en BoxTeam](#pegar-las-claves-en-boxteam)
4. [Si algo falla](#si-algo-falla)

---

## Clave de TMDB (obligatoria)

> 💻 Hazlo desde un **ordenador**. El formulario de TMDB no funciona bien en el móvil.

### Paso 1 · Crea tu cuenta

1. Entra en **[themoviedb.org/signup](https://www.themoviedb.org/signup)**.
2. Regístrate con **Google**, con **Apple** o con **usuario, contraseña y correo**.
3. Si usaste el correo, abre el email de TMDB y pulsa **verificar la cuenta**.

![Registro en TMDB](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/claves-tmdb-registro.jpg)

### Paso 2 · Pide la clave

1. Con la sesión iniciada, abre **[themoviedb.org/settings/api](https://www.themoviedb.org/settings/api)**.
   *También llegas desde tu avatar → **Ajustes** → **API**.*
2. Pulsa **Crear** (*Create*) y elige **Developer**.
3. Acepta las **condiciones de uso**.
4. Rellena el formulario **con tus propias palabras**:

   - **Tipo de uso** (*Type of Use*): `Personal`
   - **Nombre de la aplicación** (*Application Name*): el que quieras, por ejemplo `Mi biblioteca` o `Pelis de casa`.
   - **URL de la aplicación** (*Application URL*): si no tienes web, pon `http://localhost`.
   - **Resumen** (*Application Summary*): una frase tuya sobre para qué la usas, por ejemplo que quieres ver carátulas y sinopsis de tus películas y series en casa.
   - **Tus datos** (nombre, correo, teléfono, dirección): los tuyos de verdad. Son para TMDB; BoxTeam no los ve.

5. Pulsa **Enviar** (*Submit*). Normalmente se aprueba al momento.

> ℹ️ No copies el texto de otra persona. Cada uno pide **su propia** clave para **su propio** uso personal, así que el formulario debe describir tu caso. Y nunca compartas tu clave con nadie.

### Paso 3 · Copia la clave buena

En la misma página verás **dos** valores. Copia solo el primero:

- ✅ **Clave de la API** (*API Key*): 32 letras y números, como `0123456789abcdef0123456789abcdef`. **Esta es la que necesitas.**
- ❌ **Token de acceso de lectura** (*API Read Access Token*): muy largo, empieza por `eyJ…`. **Este no sirve** en BoxTeam.

---

## Clave de OMDb (opcional)

### Paso 1 · Pide la clave

1. Entra en **[omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx)**.
2. En **Account Type** marca **FREE! (1,000 daily limit)**.
3. Rellena:
   - **Email**: tu correo (mejor Gmail; con Hotmail, Outlook y Yahoo tarda más).
   - **First Name / Last Name**: tu nombre y apellido.
   - **Use**: una frase tuya, por ejemplo que es para tu biblioteca personal.
4. Pulsa **Submit**.

![Formulario de OMDb](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/claves-omdb-formulario.jpg)

### Paso 2 · Actívala desde el correo

Te llega un email con la clave (8 caracteres, como `a1b2c3d4`) y un enlace.

> ⚠️ **Pulsa el enlace de activación del correo.** Sin ese clic la clave no funciona.

El plan gratis da **1.000 consultas al día**. Con una biblioteca muy grande, la primera vez las notas de IMDb pueden tardar algún día en completarse.

---

## Pegar las claves en BoxTeam

### Durante el asistente inicial (solo TMDB)

- **Escritorio:** paso **Metadatos** → pega la clave → **Validar key**. Más en [[Primeros pasos]].
- **Web / Docker:** paso **API de TMDB** → pega la clave → **Guardar y empezar**. Más en [[Docker y NAS]].

### Después, en Ajustes (TMDB y OMDb)

1. Ve a **Ajustes → Biblioteca → Metadatos e idioma**.
2. Pega cada clave en su campo:
   - **TMDB API Key (v3)**
   - **Clave OMDb (puntuación IMDb)**
3. Pulsa **Probar** junto a cada una. Debe salir **✓ Funciona**.
4. Pulsa **Guardar**.

![Ajustes → Biblioteca](https://raw.githubusercontent.com/wiki/cucumba88/boxteam/images/web-21-ajustes-biblioteca.jpg)

> 💡 Las notas de IMDb van apareciendo solas. Para no esperar: **Ajustes → Biblioteca → Mantenimiento → Completar metadatos que faltan**.

---

## Si algo falla

#### TMDB dice «✗ Fallo»
Has copiado el token largo `eyJ…` en vez de la clave de 32 caracteres, o se ha colado un espacio al principio o al final.

#### OMDb dice «✗ Fallo»
Falta pulsar el enlace de activación del correo.

#### No me llega el correo de OMDb
Mira en spam y espera hasta una hora. Si no llega, pídela otra vez con otro correo.

#### Las notas de IMDb dejan de salir a mitad de día
Has llegado al límite de 1.000 consultas. Se reanuda solo al día siguiente.

#### TMDB no me deja pedir la clave
Verifica tu correo (Paso 1) y hazlo desde un ordenador.

¿Sigue sin ir? Mira [[Solución de problemas]] o pregunta en el grupo de Telegram.
