# Web de CV de Anna Mora Clos. Documento 2: publicar y actualizar en GitHub

Revisión: 2026-12-08. Para quien **no tiene experiencia con código**. Va acompañado de `WEB_CV_ANNA_1_proyecto_y_actualizacion.md` (qué es la web y cómo se la pides a Claude).

**No hace falta instalar nada.** Todo se hace desde el navegador con una cuenta gratuita de GitHub. Hay una vía opcional con programas al final (parte E).

> Los nombres de los botones de GitHub que aparecen aquí están escritos de memoria y GitHub cambia su aspecto de vez en cuando. Si algún botón no está donde dice la guía, busca uno con un nombre parecido o pídele ayuda a Claude (ver "Instrucciones para Claude" al final).

---

## Qué necesitas

- Un ordenador con Chrome, Edge o Firefox.
- Un email para crear la cuenta de GitHub.
- Los archivos de la web: `index.html` y los tres PDF (`CV_EN.pdf`, `CV_ES.pdf`, `CV_CA.pdf`).

## A. Primera vez: publicar la web

### Paso 1. Crear la cuenta de GitHub (si no la tienes)

1. Abre **github.com** y pulsa **Sign up**.
2. Escribe tu email, una contraseña y un **nombre de usuario**. Ese nombre aparecerá en la dirección de la web, así que elige uno sobrio (por ejemplo `annamoraclos`).
3. Verifica tu email con el código que te envían.
4. Guarda el usuario y la contraseña en un lugar seguro. **No se los des a nadie.**

> Si Javier ya creó el repositorio `anna-cv` en su cuenta, la web se publicará bajo su usuario (`su-usuario.github.io/anna-cv`). Él puede añadirte como colaboradora (Settings → Collaborators) o transferirte el repositorio (Settings → Danger zone → Transfer ownership). El resto de la guía sirve igual.

### Paso 2. Crear el repositorio

Un repositorio es la carpeta de internet donde vive la web.

1. Con la sesión iniciada, pulsa el **+** de arriba a la derecha y elige **New repository**.
2. En **Repository name** escribe exactamente: `anna-cv`
3. Marca **Public**. (Si no es público, la web no se publica con una cuenta gratuita.)
4. Marca **Add a README file**.
5. Pulsa el botón verde **Create repository**.

### Paso 3. Subir los archivos

1. Dentro del repositorio, pulsa **Add file** → **Upload files**.
2. **Arrastra** a la ventana el archivo `index.html` y la carpeta `assets` (con la carpeta `cv` y los tres PDF dentro). Arrastrar carpetas funciona en Chrome y Edge.
3. Espera a que aparezcan todos los archivos en la lista.
4. Abajo, en **Commit changes**, escribe un mensaje como `Primera versión`.
5. Pulsa el botón verde **Commit changes**.

**Si la carpeta `assets` no se sube:** pulsa **Add file** → **Create new file**, escribe en el nombre `assets/cv/leeme.txt` (las barras crean las carpetas), escribe cualquier cosa dentro y pulsa **Commit changes**. Después entra en `assets/cv`, pulsa **Add file** → **Upload files** y arrastra los tres PDF.

### Paso 4. Comprobar que está bien colocado

En la página principal del repositorio tienes que ver:

- `index.html` **en la raíz** (no dentro de ninguna carpeta);
- la carpeta `assets` y, dentro, `cv` con `CV_EN.pdf`, `CV_ES.pdf` y `CV_CA.pdf`.

### Paso 5. Activar GitHub Pages

Es el interruptor que convierte el repositorio en una web.

1. En el repositorio, pulsa **Settings** (pestaña con un engranaje).
2. En el menú de la izquierda, pulsa **Pages**.
3. En **Build and deployment**, en **Source**, elige **Deploy from a branch**.
4. En **Branch**, elige **main** y, al lado, **/ (root)**. Pulsa **Save**.
5. Espera de 1 a 3 minutos y recarga. Arriba aparecerá la dirección de tu web:
   `https://TU-USUARIO.github.io/anna-cv/`

### Paso 6. Comprobar la web publicada

1. Abre esa dirección.
2. Cambia entre **EN / ES / CA** y comprueba que cambia todo el texto.
3. Pulsa **Download CV** en los tres idiomas: debe bajar el PDF correcto.
4. Ábrela **en tu móvil**. Es la prueba que más importa.
5. Pulsa el email y comprueba que abre tu correo con la dirección correcta.

---

## B. Actualizar la web (vía recomendada, con Claude)

Es la forma más segura: no tocas ningún código.

1. **Descarga tu `index.html` actual:** en el repositorio, pulsa sobre `index.html` y luego sobre el icono de **descargar** (flecha hacia abajo, arriba a la derecha del contenido del archivo).
2. Abre una conversación nueva con Claude, adjunta los dos documentos `WEB_CV_ANNA_…md`, el `index.html` que acabas de descargar y, si procede, tu CV nuevo. Cuéntale con tus palabras lo que quieres cambiar.
3. Claude te devolverá los archivos modificados. Descárgalos.
4. **Sube el `index.html` nuevo, que sustituye al anterior:**
   1. Entra en tu repositorio y pulsa **Add file** → **Upload files**.
   2. Arrastra el `index.html` nuevo. Como se llama igual, **reemplaza** al anterior.
   3. Pulsa **Commit changes**.
5. **Si Claude también te devuelve PDF:** entra en la carpeta `assets/cv`, pulsa **Add file** → **Upload files**, arrastra los PDF (con los mismos nombres) y pulsa **Commit changes**.
6. Espera 1 o 2 minutos y recarga la web con **Ctrl+F5** (en Mac, **Cmd+Shift+R**).
7. Haz las comprobaciones del Paso 6.

**Antes de subir nada, comprueba que ningún archivo es tu CV original con teléfono y dirección.** Solo deben subirse `index.html` y los tres PDF públicos.

---

## C. Hacer un cambio pequeño tú misma

Para cambiar una palabra o una fecha sin pedirle nada a Claude. Todo lo que se puede cambiar está en `index.html`, en el bloque `DATA`.

**Antes de empezar, haz una copia de seguridad:** descarga el `index.html` actual (ver el punto 1 de la parte B).

1. En el repositorio, pulsa `index.html` y después el icono del **lápiz** (**Edit this file**).
2. Pulsa **Ctrl+F** (Mac: **Cmd+F**) y busca el texto que quieres cambiar.
3. Cambia **solo el texto que está dentro de las comillas**. No borres las comillas `"`, las comas `,` ni las llaves `{ }`.
4. Cada texto aparece **tres veces** (inglés, español y catalán). Cámbialo en las tres:
   ```
   "role": { "en": "Event Assistant (Catering)", "es": "Asistente de eventos (catering)", "ca": "Assistent d'esdeveniments (càtering)" }
   ```
5. Pulsa el botón verde **Commit changes...**, escribe un mensaje breve y pulsa **Commit changes**.
6. Espera 1 o 2 minutos y recarga con **Ctrl+F5**.
7. Cambia también la fecha `"updated"` (formato `AAAA-MM-DD`).

**Qué no tocar:** todo lo que está **debajo** del bloque `DATA` (código y diseño) y lo que va entre `<` y `>`.

> El editor de GitHub puede ir lento con este archivo (pesa 232 KB porque lleva las tipografías dentro). Si te cuesta, usa la vía de la parte B.

---

## D. Si algo sale mal

| Qué pasa | Qué hacer |
|---|---|
| La web se queda en blanco o dice que no se pudo cargar el contenido, tras un cambio | Casi siempre es una coma, una comilla o una llave borrada. Sube de nuevo tu copia de seguridad de `index.html` (parte B, punto 4) o pídele a Claude que lo revise. |
| Cambié algo y no se ve | Espera 2 minutos y pulsa **Ctrl+F5**. Si sigue igual, entra en la pestaña **Actions** del repositorio y comprueba si hay un error en rojo. |
| La dirección da "404" | Comprueba que el repositorio es **Public**, que `index.html` está en la raíz y que Pages está activado (Settings → Pages, rama `main`, carpeta `/ (root)`). |
| El botón **Download CV** da error | Revisa que los PDF están en `assets/cv/` y que se llaman exactamente `CV_EN.pdf`, `CV_ES.pdf` y `CV_CA.pdf` (las mayúsculas importan). |
| El idioma no cambia | Pulsa **Ctrl+F5**. Si sigue, prueba con la dirección terminada en `?lang=es`. |
| Subí por error un archivo con mi teléfono o dirección | **Avisa a Javier o a Claude de inmediato.** Borrarlo no basta: queda en el historial. Lo más seguro es borrar el repositorio y crear uno nuevo con solo los archivos correctos. |

---

## E. Opcional: trabajar desde tu ordenador con programas

La ruta de las partes A a C es suficiente. Esta alternativa es para quien prefiera trabajar en su ordenador.

**Qué instalar:**

1. **Visual Studio Code** (editor gratuito): `code.visualstudio.com`. No uses Word ni TextEdit en modo texto enriquecido: estropean el archivo.
2. **GitHub Desktop** (gratuito): `desktop.github.com`.

**Configurar (una sola vez):**

1. Abre GitHub Desktop y pulsa **Sign in to GitHub.com**. Se abre el navegador: inicia sesión y autoriza.
2. **File** → **Clone repository**, elige `anna-cv` y una carpeta de tu ordenador. Pulsa **Clone**.

**Hacer un cambio:**

1. Pega el `index.html` nuevo (o los PDF) en la carpeta del repositorio, sustituyendo los antiguos; o ábrelo con VS Code y edítalo.
2. Para probarlo antes de publicar: doble clic en `index.html`. Se abre en el navegador (los botones de descarga funcionan si `assets/cv/` está al lado).
3. En GitHub Desktop verás los cambios a la izquierda. Escribe un resumen abajo a la izquierda y pulsa **Commit to main**.
4. Pulsa **Push origin**. En 1 o 2 minutos la web está actualizada.

---

## Lista de comprobación antes de dar por buena cada actualización

- [ ] Solo he subido `index.html` y los tres PDF públicos.
- [ ] Ningún archivo contiene mi teléfono, mi dirección ni mi visado.
- [ ] Los tres idiomas se ven completos.
- [ ] Los tres botones de descarga funcionan.
- [ ] La he mirado desde el móvil.

---

# INSTRUCCIONES PARA CLAUDE

*Esta sección va dirigida a Claude. Si Anna adjunta este documento y pregunta cómo publicar, subir o arreglar algo en GitHub, Claude debe seguir lo que sigue.*

1. **Anna no es técnica.** Usar lenguaje cotidiano, sin términos como "commit", "push" o "rama" sin explicarlos. Los nombres de botones se escriben tal cual aparecen en GitHub, en inglés, entre negritas.
2. **Un paso cada vez cuando está bloqueada.** Si Anna dice que algo no funciona, preguntar **una sola cosa** (por ejemplo, qué ve en pantalla o qué mensaje de error aparece) y dar una recomendación.
3. **La interfaz de GitHub puede haber cambiado.** Si Anna dice que un botón no está donde indica la guía, y Claude dispone de búsqueda web, comprobar la documentación actual de GitHub antes de contestar. Si no, pedirle que describa lo que ve y adaptar el paso.
4. **Vía por defecto para cualquier cambio de contenido:** que Claude edite `index.html` (y los PDF si procede) siguiendo el Documento 1, y que Anna **sustituya** los archivos subiendo los nuevos con el mismo nombre. Solo recomendar el editor web de GitHub para cambios de una palabra, y avisar de que el archivo es grande.
5. **Cada vez que Claude entregue archivos,** indicar para cada uno dónde va (`index.html` en la raíz del repositorio; los PDF en `assets/cv/`) y recordar la comprobación de privacidad: **solo se suben los archivos que Claude ha entregado**, nunca el CV original.
6. **Nunca pedir contraseñas ni códigos de verificación,** ni aceptarlos si Anna los comparte. Si lo hace, decirle que los cambie.
7. **Si Anna ha subido por error un archivo con datos privados,** explicarle con calma que borrarlo no lo elimina del historial y que la opción segura es crear un repositorio nuevo solo con los archivos correctos, avisar a Javier y volver a activar Pages.
8. **Si la web queda en blanco tras un cambio manual,** pedir a Anna que adjunte el `index.html` roto, localizar la coma, comilla o llave que falta y devolver el archivo corregido (no pedirle que lo arregle ella).
9. **Si el repositorio está en la cuenta de Javier,** explicar que la dirección usa su usuario y que, para que Anna pueda subir archivos, él debe añadirla como colaboradora o transferirle el repositorio.
10. **Honestidad sobre lo no verificado:** Claude no puede ver la pantalla de Anna ni su cuenta de GitHub. Si no ha podido comprobar algo, decirlo.
11. **Mantener estos pasos al día:** si Anna dice que algún paso ya no es como en la guía, entregar este documento corregido con una nueva fecha de revisión.

## Historial de cambios

| Fecha | Cambio |
|---|---|
| 2026-12-08 | Primera versión: publicación con GitHub Pages, actualización con Claude y cambios manuales |
