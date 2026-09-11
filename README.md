# 🧵 El Telar de los Cuentos

Cuentos interactivos para el aula. La clase decide qué pasa en cada página y la inteligencia artificial teje la historia, que se puede escuchar, leer en voz alta y descargar como libro en PDF.

Pensado para Educación Infantil y Primaria (de 3 a 12 años), y para usarse proyectado en clase o en grupos pequeños.

## Qué hace

- **Configuración en tres pasos**: quién lee, para qué edad es el cuento y de qué trata. Incluye ideas de partida y valores listos para elegir.
- **Tres formas de leer**:
  - la voz del navegador lee el cuento y marca cada palabra;
  - la persona que lee usa el micrófono y las palabras se iluminan mientras las lee;
  - lectura libre, sin seguimiento.
- **Palabra mágica** en cada página, con una definición adaptada a la edad.
- **Decisiones en grupo**: votación de clase, sorteo al azar, teclas 1, 2 y 3, y opción de terminar el cuento en cualquier momento.
- **Ilustraciones**: escenas con emojis al instante y, si la clave lo permite, ilustraciones generadas por IA.
- **Cierre pedagógico**: moraleja, tres preguntas para conversar en clase y el «tapiz» con las decisiones tomadas.
- **Libro en PDF** con portada, una hoja por página y hoja final.
- **Accesibilidad**: tamaño de letra ajustable, sonidos que se pueden desactivar, uso con teclado y respeto a la preferencia de reducir animaciones.

## Cómo usarla

### 1. Consigue tu clave gratuita de Gemini

La app escribe los cuentos con Gemini, la IA de Google, usando la clave de cada persona.

1. Entra en [Google AI Studio](https://aistudio.google.com/app/apikey) con tu cuenta de Google.
2. Pulsa **Create API key** y copia la clave.
3. Abre la app, pulsa **Añadir mi clave** y pégala.

### 2. Abre la app

- **En línea**: desde la dirección de GitHub Pages de este repositorio (ver más abajo).
- **Sin publicar**: descarga `index.html` y ábrelo con Google Chrome.
- **En Gemini Canvas**: pega el contenido de `index.html` en un Canvas de Gemini. Allí no hace falta clave.

Recomendamos **Google Chrome**, sobre todo para el modo con micrófono.

## Privacidad de la clave

- El archivo de la app **no contiene ninguna clave**: se puede compartir y publicar sin riesgo.
- La clave se guarda **solo en el navegador** de quien la añade, y solo se envía a Google para generar los cuentos.
- En ordenadores compartidos, desmarca **«Recordarla en este navegador»** o usa **«Borrar mi clave»** al terminar.
- Los textos de los cuentos se envían a Google para generarlos. Evita escribir datos personales del alumnado en la idea o en los personajes.

## Límites a tener en cuenta

- El nivel gratuito de Gemini tiene un límite de peticiones por minuto y por día. Si se alcanza, la app avisa y basta con esperar un poco.
- Es posible que los modelos de imagen no estén incluidos en el nivel gratuito. En ese caso el cuento funciona igual, con las escenas de emojis.
- La IA puede equivocarse. Conviene que una persona adulta revise el cuento antes de usarlo con el alumnado.

## Publicarla con GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo, `telar-de-los-cuentos`).
2. Pulsa **Add file → Upload files** y sube `index.html` y `README.md`.
3. Ve a **Settings → Pages**.
4. En **Branch**, elige `main` y la carpeta `/ (root)`, y pulsa **Save**.
5. En un par de minutos la app estará en `https://TU-USUARIO.github.io/telar-de-los-cuentos/`.

## Autoría

Idea y diseño pedagógico: Ernesto ([eboixader.es](https://eboixader.es)).
