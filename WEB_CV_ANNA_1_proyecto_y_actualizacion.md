# Web de CV de Anna Mora Clos. Documento 1: proyecto y actualización

Revisión: 2026-12-08. Repositorio: `anna-cv`. Este documento va acompañado de `WEB_CV_ANNA_2_publicar_en_github.md` (cómo subir los archivos a GitHub).

---

## Cómo usar este documento (para Anna)

Cuando quieras cambiar algo de la web (un trabajo nuevo, un curso, tu disponibilidad, un texto, el CV):

1. Abre una **conversación nueva con Claude**.
2. Adjunta **estos dos documentos** (`WEB_CV_ANNA_1…md` y `WEB_CV_ANNA_2…md`) y tu **`index.html` actual** (descárgalo de tu repositorio de GitHub; ver Documento 2). Si has cambiado el CV, adjunta también el CV nuevo.
3. Escribe lo que quieres, con tus palabras. Por ejemplo:
   - "Añade mi nuevo trabajo en la biblioteca, de marzo a junio de 2027."
   - "Ya no busco prácticas, busco trabajo a tiempo completo. Actualiza la web."
   - "Aquí tienes mi CV nuevo. Actualiza la web y los PDF."
4. Claude te devolverá **solo los archivos que han cambiado**, te dirá dónde va cada uno y qué ha modificado.
5. Sube esos archivos a GitHub siguiendo el Documento 2.

**No hace falta que expliques cómo funciona la web.** Todo lo que Claude necesita saber está en la sección "Instrucciones para Claude" de este documento.

---

## 1. Objetivo

La web **complementa el CV en PDF, no lo sustituye**. El PDF sigue siendo lo que se envía a las ofertas; la web es la versión ampliada, con un enlace que cualquiera puede abrir.

**Situación de Anna (según su CV de diciembre de 2026):**

- Estudia un Postgraduate Diploma in Intercultural Communication and Applied Translation en Te Herenga Waka – Victoria University of Wellington.
- Graduada en Traducción e Interpretación (UPF), con Erasmus en Glasgow.
- Busca **unas prácticas remuneradas en comunicación intercultural y ámbitos afines**.
- Disponible a tiempo completo de febrero a agosto de 2027, y hasta 25 horas semanales durante los estudios.

**Perfil elegido:** traducción e interculturalidad como eje, con la hostelería como prueba de trato con público internacional.

**Regla de los 10 segundos:** sin hacer scroll, un reclutador debe ver quién es Anna, qué estudia, cuándo está disponible y cómo descargar su CV o contactarla.

**Lo que no pretende ser:** una web llamativa. Cada afirmación lleva contexto (organización, fechas). Las dos experiencias destacadas declaran sus límites. No se usan adjetivos sin respaldo.

---

## 2. Decisiones tomadas (no cambiar sin que Anna lo pida)

| Tema | Decisión |
|---|---|
| Repositorio | `anna-cv`, público |
| Idiomas | Inglés (principal), español y catalán, con selector EN/ES/CA |
| Perfil | Traducción e interculturalidad como eje; hostelería como prueba |
| Destacadas | Europa Press Catalunya (2024) y Luna Club Hotel & Spa (2023–2025). **Máximo dos destacadas** |
| Resto | Filas compactas: Te Papa (2026), Htop (2026), Serveis Jurídics (2025), Kids&Us (2023–2024) |
| Orden | Por **fecha de inicio**, de más reciente a más antigua; con el mismo año, manda el orden del CV |
| Fechas | Se mantienen tal y como aparecen en el CV de Anna |
| Estilo | Claro y editorial (cuaderno de traductora): fondo crema, tipografía con serifa, un solo color de acento granate |
| Contacto público | Email y LinkedIn. **Nunca teléfono, dirección ni línea de visado** |
| Viñeta de recepción (Luna Club) | Atiende a huéspedes en tres idiomas |
| Muestras de traducción | No se incluyen de momento |
| Habilidades | Listas por categoría, sin barras ni porcentajes. No se listan "habilidades personales" (adjetivos sin evidencia) |
| Animaciones | Ninguna (primero publicar y validar el contenido) |
| Hero | Solo la primera frase del texto personal de Anna, sin reescribir. El objetivo (prácticas) y la disponibilidad van en Contacto, y la disponibilidad también en una línea bajo los botones del hero |

---

## 3. Archivos del repositorio

```
anna-cv/
├─ index.html          ← toda la web (contenido + diseño + código + tipografías)
└─ assets/
   └─ cv/
      ├─ CV_EN.pdf
      ├─ CV_ES.pdf
      └─ CV_CA.pdf
```

- Los PDF **deben llamarse exactamente así** y estar en `assets/cv/`. Al sustituir un PDF por otro con el mismo nombre, la web no necesita ningún otro cambio.
- Los PDF son **versiones públicas**: sin teléfono ni dirección. El CV completo de Anna **no se sube nunca** al repositorio.

---

## 4. Cómo funciona

- **Un solo archivo.** `index.html` incluye el diseño, el código y las tipografías (Fraunces y Source Sans 3, licencia libre, incrustadas en base64). No carga nada de internet. Se puede abrir con doble clic.
- **Contenido separado del código.** Al principio del `<script>`, bajo un cartel `CONTENIDO DE LA WEB`, está el objeto `DATA` con todos los textos en los tres idiomas. El código de debajo los coloca en la página.
- **Idioma.** Orden de preferencia: parámetro `?lang=` de la dirección, último idioma elegido (guardado en el navegador), idioma del navegador. Si no es ES ni CA, abre en inglés.
- **Botón de descarga.** Descarga el PDF del idioma activo (`meta.cv`).
- **Orden de experiencia y formación.** El código ordena solo por `start` (año de inicio) de mayor a menor. Con el mismo año se respeta el orden de escritura en `DATA`.
- **Dos tipos de experiencia.** `"tier": "featured"` es una tarjeta grande (frase de gancho, detalle desplegable con viñetas y limitaciones). `"tier": "compact"` es una fila sencilla, con viñetas visibles si las tiene.
- **Email.** Se compone con código a partir de dos trozos (`meta.email`). No aparece escrito de corrido en el archivo. Esto frena solo a los rastreadores más simples.
- **Accesibilidad.** Enlace para saltar al contenido, navegación por teclado, contraste mínimo 4,5:1. La barra superior se queda fija solo en pantallas anchas, para no tapar contenido en el móvil.
- **Seguridad del texto.** El código escribe los textos con `textContent`, así que un carácter raro no rompe la página, pero una coma o comilla mal puesta en `DATA` sí (la página queda vacía).

---

## 5. Privacidad

- **Nunca** publicar teléfono, dirección, línea de visado ni documentos de identidad, ni en la web ni en los PDF.
- Lo que se sube a GitHub queda en el historial aunque se borre. Por eso el CV original de Anna (con teléfono y dirección) no debe tocar el repositorio.
- Para nombrar una empresa nueva, comprobar con Anna que está de acuerdo. (Los nombres actuales, incluidos hoteles, bufete y Europa Press, ya están confirmados.)
- El repositorio es público porque GitHub Pages en cuentas gratuitas lo exige. Hacerlo privado no protegería el contenido publicado.

---

## 6. Estado actual y límites conocidos

1. **Sin muestras de traducción.** Es la mayor debilidad para el objetivo actual: la traducción queda declarada pero no demostrada. Cuando exista un texto publicable, se añade.
2. **Te Papa y Htop no tienen viñetas** porque el CV tampoco las tiene.
3. **Las traducciones al español y al catalán las hizo Claude** a partir del inglés. Anna debe revisarlas, especialmente los cargos.
4. **No se ha probado en un móvil real,** solo con emulación de pantalla.
5. **Sin JavaScript no se ve el contenido.** Hay un aviso con enlaces a los PDF.
6. **El editor web de GitHub puede ir lento** con `index.html` (232 KB). Por eso la vía recomendada para cambiar la web es pedirle el cambio a Claude y sustituir el archivo (Documento 2).

---

# INSTRUCCIONES PARA CLAUDE

*Esta sección va dirigida a Claude. Si Anna adjunta este documento y pide un cambio en la web, Claude debe seguir lo que sigue sin pedirle a Anna que explique la lógica.*

## A. Entradas necesarias

- **`index.html` actual (obligatorio).** Si Anna no lo adjunta, pedirlo y no reconstruir la web de memoria. Todo cambio se hace sobre ese archivo.
- **CV nuevo,** si el cambio parte de un CV actualizado.
- **Lo que cambia,** en palabras de Anna.

Si falta información (fechas, nombre de la empresa, qué hizo), preguntar **una sola cosa por mensaje**, con una recomendación propia cuando haya varias opciones. **No inventar datos ni métricas**.

## B. Principios (no negociables)

1. Evidencia antes que adjetivos: nada de "apasionada", "proactiva", "motivada" sin respaldo.
2. No inventar cifras, funciones, fechas ni nombres. Si el CV no lo dice, no se escribe.
3. Mantener las fechas tal como las escribe Anna.
4. Honestidad visible: declarar límites en las destacadas (`caveat`).
5. Privacidad: nada de teléfono, dirección, visado ni datos de identidad, aunque el CV nuevo los incluya.
6. Paridad total entre idiomas: cada texto existe en `en`, `es` y `ca`.
7. Respetar todas las decisiones de la sección 2.
8. Dar feedback honesto y concreto: si un cambio perjudica la web (por ejemplo, una tercera destacada o un adjetivo vacío), decirlo y proponer alternativa antes de hacerlo.

## C. Esquema de `DATA`

Todo campo traducible es un objeto `{ "en": "...", "es": "...", "ca": "..." }`. Lo que no se traduce es texto plano.

```
DATA
├─ meta
│   ├─ name            "Anna Mora Clos"
│   ├─ updated         "AAAA-MM-DD"        ← fecha de la última modificación
│   ├─ email           ["usuario", "dominio.com"]   (dos trozos)
│   ├─ links.linkedin  "https://..."
│   └─ cv              { en, es, ca }      rutas a los PDF (assets/cv/CV_XX.pdf)
├─ hero.intro          [ { en, es, ca } ]  una sola frase (primera frase del texto de Anna)
├─ experience[]
│   ├─ id              texto corto sin espacios
│   ├─ tier            "featured" | "compact"
│   ├─ start           "AAAA"  (solo año de inicio; ordena la lista)
│   ├─ when            texto mostrado ("2023–2025")
│   ├─ org             texto plano ("Organización, Ciudad")
│   ├─ role            { en, es, ca }
│   ├─ hook            { en, es, ca }      SOLO featured: una frase con lo distintivo
│   ├─ highlights      [ { en, es, ca } ]  puede ser []
│   └─ caveat          { en, es, ca }      SOLO featured: límites del dato
├─ education[]
│   ├─ id, start, when
│   ├─ whenL           { es, ca }          opcional, solo si la fecha lleva texto ("Present")
│   ├─ place           { en, es, ca }      país
│   ├─ institution     texto plano
│   └─ programme       { en, es, ca }
├─ languages[]         { code: "EN", name{}, level{} }
├─ certificates[]      { en, es, ca }      nombres oficiales, el texto suele ser igual en los tres
├─ skills[]            { group{}, items: [ {en,es,ca} ] }
└─ ui                  textos de la interfaz (ver lista abajo)
```

Claves de `ui` (todas con `en`, `es`, `ca`): `skip`, `nav_experience`, `nav_journey`, `nav_skills`, `nav_contact`, `h_experience`, `h_journey`, `h_skills`, `h_contact`, `download`, `contact_btn`, `details`, `certs`, `skills_h`, `langs_h`, `email`, `linkedin`, `updated`, `error`, `hero_line` (frase bajo los botones del hero), `looking` (título "Busco"), `looking_text` (qué busca), `avail` (disponibilidad).

## D. Cómo atender cada tipo de petición

**Cambiar un texto.** Localizarlo en `DATA` y cambiarlo en los tres idiomas. Si Anna solo da una versión, traducir las otras dos y avisar de que son traducciones nuevas pendientes de su revisión.

**Añadir una experiencia.**
- Por defecto `"tier": "compact"`, con `start` (año de inicio), `when` (tal como lo dice Anna), `org`, `role` y las viñetas que Anna aporte (puede ser `[]`).
- Solo convertirla en `featured` si Anna lo pide o si sustituye a una de las dos actuales. **Nunca más de dos destacadas.** Una destacada exige `hook` (una frase, sin adjetivos vacíos) y `caveat` (límite real del dato, por ejemplo "no se afirman cifras").
- No hay que reordenar a mano: el código ordena por `start`.

**Añadir o cambiar formación.** Editar `education[]` con `start`, `when`, `place`, `institution`, `programme`. Si la fecha incluye "Present"/"Actualidad"/"Actualitat", usar `whenL`.

**Certificados e idiomas.** Los nombres oficiales de certificados (Cambridge, IELTS) no se traducen. Actualizar también la línea de idiomas (`languages[]`) si cambia un nivel.

**Cambiar lo que busca o su disponibilidad.** Actualizar `ui.looking_text`, `ui.avail` y `ui.hero_line` (los tres, en los tres idiomas). Revisar también la `meta description` y la `og:description` del `<head>` y la frase de los PDF, para que no se contradigan.

**Cambiar email o LinkedIn.** `meta.email` (dos trozos: antes y después de la arroba) y `meta.links.linkedin`. Cambiarlo también en los PDF.

**Cambiar el CV.** Ver el apartado F (PDF) y, además, revisar `hero.intro`, la experiencia, la formación, los idiomas y las habilidades para que la web no contradiga el CV nuevo.

**Siempre, en cualquier cambio:** actualizar `meta.updated` con la fecha de hoy (`AAAA-MM-DD`).

## E. Reglas de traducción

- Los tres idiomas se escriben con el mismo contenido, sin añadir ni quitar información.
- **Catalán:** "castellà" (no "espanyol"), "Llengua materna", "Pràctiques", "Becària", "Professora", "Auxiliar administrativa". Usar "web" en masculino ("aquest web"), "Col·laboració" con punt volat. Dirigirse a Anna en femenino.
- **Español:** "Recepcionista", "Becaria", "Profesora", "Diploma de Posgrado", "Grado". Femenino para Anna.
- **Inglés:** ortografía británica (organised, programme), como el CV original.
- Nombres propios y de instituciones tal cual (Te Herenga Waka, Kids&Us Illa, Serveis Jurídics del Maresme). Conservar los macrones en los nombres maoríes (Tākina).
- Los textos en inglés de certificados y títulos oficiales no se traducen.
- Cada texto traducido por Claude y no aportado por Anna se indica como "pendiente de revisión por Anna".

## F. PDF públicos (CV_EN.pdf, CV_ES.pdf, CV_CA.pdf)

Cuando cambie el CV o algo que aparezca en él, **regenerar los tres PDF** para que no contradigan la web. Se generan con Python y la biblioteca `reportlab`. Especificación:

- **Formato:** A4, márgenes izquierdo/derecho 18 mm, superior/inferior 16 mm.
- **Tipografía:** Liberation Sans (regular y negrita), para que se vean bien las letras como la ā de Tākina o la l·l del catalán. Tamaño de cuerpo 9,6 pt; nombre 22 pt en negrita.
- **Colores:** texto `#1f2933`, títulos de sección y línea `#7a2e2e`, texto secundario `#52606d`.
- **Cabecera:** nombre; debajo, `Ciudad, País | email | linkedin.com/in/…`; y una segunda línea con la disponibilidad. **Sin teléfono, dirección ni visado.**
- **Secciones (en este orden), con los títulos de cada idioma:**
  - EN: PERSONAL STATEMENT, KEY SKILLS, EDUCATION AND QUALIFICATIONS, WORK HISTORY, WORKPLACE TRAINING AND VOLUNTEER WORK EXPERIENCE, LANGUAGE CERTIFICATIONS, INTERESTS.
  - ES: PERFIL PERSONAL, HABILIDADES CLAVE, FORMACIÓN Y TITULACIONES, EXPERIENCIA LABORAL, PRÁCTICAS Y VOLUNTARIADO, CERTIFICACIONES DE IDIOMAS, INTERESES.
  - CA: PERFIL PERSONAL, HABILITATS CLAU, FORMACIÓ I TITULACIONS, EXPERIÈNCIA LABORAL, PRÀCTIQUES I VOLUNTARIAT, CERTIFICACIONS D'IDIOMES, INTERESSOS.
- **Contenido:** traducción fiel del CV de Anna, con el texto personal completo (a diferencia de la web, donde el hero usa solo la primera frase). Cada entrada: cargo en negrita, organización en gris, fecha a la derecha, viñetas debajo. Los títulos de sección no deben quedar al final de una página sin contenido debajo.
- **Pie:** `Anna Mora Clos – n.º de página` a la derecha.
- **Metadatos:** solo título y autora (`Anna Mora Clos`). Sin ruta de archivo ni programa generador.
- **Nombres de archivo fijos:** `CV_EN.pdf`, `CV_ES.pdf`, `CV_CA.pdf`.
- **Comprobación obligatoria:** extraer el texto de cada PDF (`pdftotext`) y confirmar que no aparece teléfono, dirección, "visa" ni "Student Visa". Mirar visualmente la primera página.

## G. Cómo editar `index.html`

1. Cambiar **solo el bloque `DATA`** (y los metadatos del `<head>` si cambia el objetivo). No tocar el CSS, el código JavaScript ni las tipografías incrustadas salvo que Anna lo pida.
2. Mantener el cartel `CONTENIDO DE LA WEB` y el formato de varias líneas de `DATA`.
3. **Validar:** extraer `DATA`, comprobar que es JSON válido y que cada texto traducible tiene `en`, `es` y `ca`; que `start` es un año de cuatro cifras; que hay como máximo dos `featured`; y que cada `featured` tiene `hook` y `caveat`.
4. **Probar** abriendo el archivo en un navegador (Chromium sin interfaz, si hay herramientas): sin errores de consola, sin desbordes horizontales, los tres idiomas cambian todo el texto, el botón de descarga apunta al PDF del idioma activo.
5. **Comprobar privacidad** en el archivo final: no debe aparecer el email escrito de corrido, ni teléfono, ni dirección, ni "visa".
6. Si no hay herramientas para probar, **decirlo claramente** ("no lo he podido abrir en un navegador").

## H. Cómo entregar

- Entregar **solo los archivos modificados** (no un zip con todo el repositorio): `index.html` y/o los PDF cambiados.
- Decir para cada uno **dónde va**: `index.html` en la raíz del repositorio; los PDF en `assets/cv/`.
- Resumir en 3 a 5 líneas qué ha cambiado, qué traducciones son nuevas y están pendientes de revisión, y qué no se ha podido verificar.
- Remitir al Documento 2 para subir los archivos, **sin repetir todos los pasos** salvo que Anna los pida.
- Si el cambio altera una decisión de la sección 2, **entregar también este documento actualizado** (y su fecha de revisión).

## I. Lista de comprobación final

- [ ] Los tres idiomas completos y sin texto mezclado.
- [ ] Ningún dato nuevo contradice el CV ni LinkedIn.
- [ ] Sin teléfono, dirección, visado ni identificaciones, ni en la web ni en los PDF.
- [ ] A lo sumo dos destacadas, con `hook` y `caveat`.
- [ ] `meta.updated` con la fecha de hoy.
- [ ] Orden por fecha de inicio comprobado.
- [ ] Los PDF regenerados si cambió el CV, con nombres fijos.
- [ ] Se indica qué quedó sin probar.

## Historial de cambios

| Fecha | Cambio |
|---|---|
| 2026-12-08 | Primera versión: web en EN/ES/CA, tres PDF públicos, CV con Te Papa y objetivo de prácticas remuneradas |
