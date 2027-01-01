# Gymkana «Carta de los Reyes Magos» para Lucía

Regalo de Navidad/Reyes de Rodrigo para su pareja, Lucía. Es una web para móvil a la que se llega escaneando un código QR: una carta de los Reyes Magos dividida en partes. Cada parte da una pista para encontrar un regalo escondido en casa de la familia de Lucía, o hace una pregunta, y para avanzar hay que escribir una palabra secreta. La familia está presente durante el juego y la carta también se dirige a ella.

**Estado (2026-12-28):** publicadas las 9 partes definitivas, aprobadas por Rodrigo, con todos los regalos y escondites decididos y las animaciones (pergamino que se enrolla, lacre que se rompe, estrellas fugaces). El QR funciona.

## Sobre Lucía (para el tono y las ideas)
- Le encanta leer (ya tiene e-reader y sello de libros).
- Juega en PC, pero los regalos temáticos de Valorant NO le interesan: no usar Valorant.
- Le gusta Sabaton (por eso el vinilo).
- Aniversario con Rodrigo: 20 de agosto.
- La celebración es en familia, en casa de su familia.

## Lista final de regalos (2026-12-28)
Todos están ya en la carta: discos de Rosalía (LUX) y Sabaton, book nook, teclado mecánico, ratón, alfombrilla, zapatillas de deporte, mini Bratz con clip charm, «Orgullo y prejuicio», Catan y albornoz. Agrupados en 5 paquetes. Rodrigo quitó la pregunta de Suecia (no encaja con los discos agrupados).

## Partes actuales y respuestas
| Parte | Firma | Título | Respuesta | Dónde / regalo |
|---|---|---|---|---|
| I | Melchor | Un rincón entre libros | RINCON | 🎁 Book nook + «Orgullo y prejuicio», en la estantería del salón |
| II | Baltasar | Oro, incienso y… | MIRRA | Pregunta sobre los Reyes Magos |
| III | Gaspar | Provisiones para la aventura | TECLA | 🎁 Pack de teclado, ratón y alfombrilla XXL, en la cochera, encima del armario que hay al lado del frigorífico (es una despensa con estanterías y un frigorífico extra; allí come y bebe el gato. No mencionar coches: no se guardan ahí) |
| IV | Melchor | El paje real | ESTRELLA | Rodrigo es el paje real: la dice cuando la familia cante un villancico entero |
| V | Baltasar | Para la carrera y para después | META | 🎁 Zapatillas + albornoz, en el baño, dentro de la ducha |
| VI | Gaspar | El secreto del roscón | HABA | Pregunta sobre el roscón |
| VII | Melchor | Una isla y mucho estilo | OVEJA | 🎁 Catan + mini Bratz, en el dormitorio contiguo al de Lucía |
| VIII | Baltasar | La lista de los traviesos | CARBON | Pregunta sobre los Reyes |
| IX | Los tres Reyes | La banda sonora | HISTORIA | 🎁 Pack de dos discos, Sabaton y LUX (Rosalía), en el trastero (la habitación que antes hacía de desván; ahora solo tiene un armario). Falta saber el punto exacto |

En los regalos, la palabra secreta va escrita en una etiqueta pegada al paquete (Rodrigo las pega): RINCÓN, TECLA, META, OVEJA, HISTORIA.

La carta se lee en el salón: las pistas extra deben guiar desde ahí. Rodrigo prefiere ver ejemplos y elegir antes de publicar cambios de texto. Evitar tonos tristes (p. ej. habitaciones que llevan años vacías) y no dar por hecho que Lucía duerme habitualmente en esa casa.

**Orden en las partes con regalo:** primero abre el regalo y después escribe la palabra para seguir leyendo. Todas usan la misma `tarea` («Primero, abre el regalo. Después, escribe la palabra que lleva pegada…»). El texto de `regalo` se muestra después de acertar, así que no debe pedir que lo abra.

## Reglas al añadir o mover partes (decididas con Rodrigo)
- **La última parte es el pack de discos (Sabaton y LUX)** («Último regalo, de parte de los tres»). Si se añade algo después, cambiar ese texto.
- **Alternar regalo y pregunta.** Si se añade un regalo, se añade también una pregunta, o se reordena para que no queden dos regalos seguidos.
- **Firmas:** repartir entre Melchor, Gaspar y Baltasar sin repetir el mismo rey en dos partes seguidas. El texto de `regalo` nombra al rey que firma («Gaspar te ha dejado…»): si cambia la firma, cambiarlo también. La parte de la mirra la firma siempre Baltasar (fue quien la llevó, según la tradición: Melchor el oro y Gaspar el incienso). La última parte la firman los tres.
- **No repetir respuestas.** Ya usadas: RINCON, MIRRA, TECLA, ESTRELLA, META, HABA, OVEJA, CARBON, HISTORIA.
- Si una pista dice «la última parte» o «el último regalo», revisarla al reordenar.
- Antes de escribir una parte con regalo, preguntar a Rodrigo **qué es y dónde lo esconde**; proponer la palabra secreta.
- Al cambiar el orden o el número de partes, subir la clave de `localStorage` (ahora `gymkana-reyes-v5` → `v6`, en `const KEY` de `index.html`) y actualizar esta tabla.

## Ideas guardadas para futuras partes
- Pregunta del aniversario (20 de agosto): estuvo como última parte y Rodrigo la quitó porque sobraba con los regalos actuales. Respuestas que aceptaba: "20 de agosto", "20 agosto", "agosto 20", "veinte de agosto", "veinte agosto", "2008", "208", "20 08", "20 8", "0820", "820", "08 20", "8 20".

Preguntas sobre los Reyes Magos que se propusieron y aún no se han usado:
- ¿Qué rey quería encontrar al Niño antes que los Reyes? → HERODES
- ¿Cómo se llama el desfile de la tarde del 5 de enero? → CABALGATA
- ¿Cuál de los Reyes es el más anciano, el de barba blanca? → MELCHOR (con gracia si la firma Gaspar)
- ¿En qué animales viajan los Reyes? → CAMELLOS

Escondites ya usados: estantería del salón, cochera, baño (ducha), dormitorio contiguo al de Lucía y trastero. Libres: patio (según el tiempo; nada delicado), armario del dormitorio de Lucía (riesgo de que lo encuentre antes). También se pueden repetir habitaciones u otros sitios que proponga Rodrigo.

## Estructura del proyecto
- `index.html`: toda la web en un solo archivo (HTML + CSS + JS, sin dependencias salvo Google Fonts).
- Todo el contenido editable está en el objeto `CONFIG`, al principio del `<script>`:
  - `para`: nombre de la destinataria («Lucía»).
  - `intro`: texto de la portada (`{para}` se sustituye por el nombre). Menciona al paje real.
  - `capitulos`: array de partes. Campos: `rey` (firma), `titulo`, `pista` (`\n` = salto de párrafo), `tarea`, `respuestas` (array), `ayudas` (pistas extra que se revelan una a una; se usan dos) y `regalo` (opcional: mensaje al abrir un regalo).
  - `final`: título, texto y firma del final.
- Comparación de respuestas (`norm`): ignora mayúsculas, tildes y espacios repetidos, y **borra los signos sin dejar espacio** («20/08» → «2008»). Si una respuesta es una fecha o tiene signos, listar variantes («2008», «208», «0820»…).
- Modo debug: escribir DEBUG en la parte I. Cada respuesta sale ya rellenada (basta pulsar «Abrir») y la cabecera muestra «· DEBUG». Se apaga con «Empezar de nuevo».
- Botón «Empezar de nuevo» con diálogo propio (no usar alert/confirm).

## Flujo de trabajo
1. Editar `CONFIG` en `index.html` (y esta documentación si cambian las partes).
2. Comprobar que el `CONFIG` es JS válido y ver el orden:
   `node -e "$(sed -n '/^const CONFIG = {/,/^};/p' index.html); for (const c of CONFIG.capitulos) console.log(c.rey, '|', c.titulo, '|', c.respuestas[0], c.regalo ? '🎁' : '')"`
3. `git commit` (en español) + `git push`. GitHub Pages se actualiza en ~1 minuto; comprobar con `curl -s "https://goxyro.github.io/carta-reyes/?$RANDOM" | grep …`.

## Publicación
- Repo público https://github.com/Goxyro/carta-reyes con GitHub Pages (rama `main`, raíz). Rodrigo aceptó que sea público y que las respuestas se vean en el código; no quiere cifrado ni hosting privado.
- URL fija del QR: https://goxyro.github.io/carta-reyes/ (no renombrar el repo o el QR impreso dejará de funcionar).
- QR para imprimir: `qr-carta.png` / `qr-carta.svg` (ignorados en git). Regenerar: `qrencode -s 32 -m 4 -l M -t SVG -o qr-carta.svg "https://goxyro.github.io/carta-reyes/"`. PNG a 10 × 10 cm (1184 px, 300 ppp), para WhatsApp: `qrencode -s 32 -m 4 -l M -d 300 -t PNG32 -o qr-carta.png "https://goxyro.github.io/carta-reyes/"`.

## Pendiente
- [ ] Revisar o personalizar el texto final (`CONFIG.final`; ahora revela que hubo «un ayudante muy especial»).
- [ ] Probarla en el móvil de principio a fin antes del día.

## Estilo
- Tono: carta real, solemne pero divertida; habla a Lucía y a la familia.
- Textos en español de España.
- Diseño aprobado por Rodrigo el 2026-12-09 («A+B, pergamino bajo la estrella»):
  - Fondo: cielo nocturno con estrellas (#0b1233 / #1b2758) y la estrella de Belén en oro viejo encima de la hoja.
  - La hoja: pergamino envejecido (#e8d8b4) con bordes rotos e irregulares y puntas quemadas (la inferior derecha es la más quemada). Se hace con capas `.sheet` > `.burn` + `.paper` y los filtros SVG `#torn` y `#torn-b` (feTurbulence + feDisplacementMap); el contenido va en `#book`, encima, sin deformar.
  - Colores: tinta sepia #3a2716, lacre #8a1c1c (números, capitular, botón, sellos), acebo #2e4a2b (pistas extra), oro viejo #c8a35a / #e9d29a (cabecera, progreso en rombos).
  - Tipografías: IM Fell English (carta y títulos), EB Garamond (interfaz), Pinyon Script (solo firmas).
  - Cada parte lleva la firma manuscrita con un sello de lacre (`wax("wax")`); las pantallas de regalo y final, un lacre grande (`sealSVG`).
  - Móvil primero, una sola columna. Móvil principal: **iPhone 17 (Safari, 402 × 874 pt)**, pero debe verse bien en cualquier pantalla (probado a 320, 402, 820 y 1280 px de ancho).
  - Ajustes para iPhone: `viewport-fit=cover` y márgenes `env(safe-area-inset-*)` (Dynamic Island y barra de inicio), `100dvh`, `theme-color`, sin fondo `fixed`, input de 20 px (iOS hace zoom si es < 16 px) sin autocorrección.
  - Tamaños de letra y márgenes fluidos con `clamp()`. Sin guiones al partir palabras (`hyphens:manual`).
- Las maquetas que se compararon (A pergamino, B noche, C postal vintage y A+B) están en `maquetas/` (ignorada en git, no se publica).
