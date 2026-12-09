# Gymkana «Carta de los Reyes Magos» para Lucía

Regalo de Navidad/Reyes de Rodrigo para su pareja, Lucía. Es una web para móvil a la que se llega escaneando un código QR: una carta de los Reyes Magos dividida en partes. Cada parte da una pista para encontrar un sitio o un regalo escondido en casa de la familia de Lucía, y para avanzar hay que escribir una palabra secreta. La familia está presente durante el juego y la carta también se dirige a ella.

## Sobre Lucía (para el tono y las ideas)
- Le encanta leer (ya tiene e-reader y sello de libros).
- Juega en PC, pero los regalos temáticos de Valorant NO le interesan: no usar Valorant.
- La celebración es en familia, en casa de su familia.

## Estructura del proyecto
- `index.html`: toda la web en un solo archivo (HTML + CSS + JS, sin dependencias salvo Google Fonts).
- Todo el contenido editable está en el objeto `CONFIG`, al principio del `<script>`:
  - `para`: nombre de la destinataria («Lucía»).
  - `intro`: texto de la portada (`{para}` se sustituye por el nombre).
  - `capitulos`: array de partes. Campos: `rey` (firma), `titulo`, `pista`, `tarea`, `respuestas` (array; la comparación ignora mayúsculas, tildes y signos), `ayudas` (pistas extra que se revelan una a una) y `regalo` (opcional: mensaje al encontrar un regalo).
  - `final`: título, texto y firma del final.
- El progreso se guarda en `localStorage` con la clave `gymkana-reyes-v3` (si se cambia la estructura, cambiar la clave para que no se mezcle con progreso antiguo).
- Botón «Empezar de nuevo» con diálogo propio (no usar alert/confirm).

## Partes actuales y respuestas
| Parte | Firma | Título | Respuesta | Dónde / regalo |
|---|---|---|---|---|
| I | Melchor | Un rincón entre libros | RINCON | 🎁 Book nook, en la estantería del salón |
| II | Baltasar | Oro, incienso y… | MIRRA | Pregunta sobre los Reyes Magos |
| III | Gaspar | Para escribir y apuntar | TECLA | 🎁 Teclado y ratón, en la habitación vacía |
| IV | Melchor | El paje real | ESTRELLA | Rodrigo es el paje real: la dice cuando la familia cante un villancico entero |
| V | Gaspar | Un desierto para tu ratón | MAPA | 🎁 Alfombrilla XXL, en la cochera |
| VI | Baltasar | Canciones del norte | SUECIA | Pregunta sobre el país de Sabaton |
| VII | Los tres Reyes | La banda sonora | HISTORIA | 🎁 Vinilo de Sabaton, en la habitación que hace de desván |
| VIII | Los tres Reyes | Prueba de memoria | 20 DE AGOSTO | Pregunta personal: fecha del aniversario (acepta «20 de agosto», «20/08», «20-8»…). Debe ser siempre la última parte |

Las partes alternan regalo y pregunta.

Escondites disponibles en la casa: habitación vacía, cochera, patio (según el tiempo; no poner ahí el vinilo), armario de la habitación (riesgo de que lo encuentre antes) y la habitación que hace de desván.

## Publicación
- Repo público https://github.com/Goxyro/carta-reyes con GitHub Pages (rama `main`, raíz).
- URL fija del QR: https://goxyro.github.io/carta-reyes/ (no renombrar el repo o el QR impreso dejará de funcionar).
- Tras cada cambio: `git commit` + `git push`; Pages se actualiza en ~1 minuto.
- QR para imprimir: `qr-carta.png` / `qr-carta.svg` (ignorados en git; se regeneran con `qrencode`).

## Pendiente
- [x] Cambiar la pregunta del Quijote (parte II): ahora es la fecha del aniversario.
- [ ] Revisar o personalizar el texto final.
- [x] Quitar la línea «Versión de prueba. Respuestas: …» de la portada (está en la función `render()`, en `$("note").textContent`).
- [x] Publicar la web con un enlace público y generar el código QR para imprimir.
- [ ] Probarla en el móvil de principio a fin antes del día.

## Estilo
- Tono: carta real, solemne pero divertida; habla a Lucía y a la familia.
- Diseño: azul noche, púrpura real y oro; tipografías Literata (títulos y texto de la carta) y Figtree (interfaz). Móvil primero, una sola columna.
- Textos en español de España.
