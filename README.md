# GlowQueen · Spa & Beauty

**[Ver GlowQueen en GitHub Pages](https://cristinator19.github.io/css-01-header-spa-beauty/)**

He maquetado la cabecera y la sección de presentación de GlowQueen con HTML y CSS a partir de un diseño de Figma. Tomé como referencia la versión de escritorio de **1920 × 1080 px**.

![Cabecera de GlowQueen con el menú, la imagen de la modelo, las estadísticas y dos testimonios](docs/glowqueen.webp)

## Cómo ver el proyecto

Descarga o clona el repositorio y abre [index.html](index.html) en el navegador. Las imágenes y las fuentes están en el proyecto, así que puedes verlo sin conexión.

Para probar los estados de los enlaces y botones, pasa el ratón por encima o recorre la página con la tecla **Tab**.

## Cómo resolví la maquetación

- **Cabecera.** Al estrechar la ventana, el menú se metía en la zona verde. Usé la misma variable CSS, `--corte`, para dividir el fondo y definir la primera columna de Grid. Dentro de cada zona alineé los elementos con Flexbox.
- **Fotografía.** Aproveché la transparencia de la imagen WebP para colocar la flor detrás de la modelo. La parte transparente de la foto se extiende sobre el contenido, así que usé `pointer-events: none` para que se puedan pulsar los botones.
- **Testimonios.** Agrupé cada cita y su autora con `figure`, `blockquote` y `figcaption`. Para conseguir el efecto de cristal combiné un fondo blanco semitransparente con `backdrop-filter`.

## Alcance

Es una maqueta estática de una sola página. Añadí algunas media queries para ajustar los espacios y recolocar los testimonios en ventanas estrechas. La referencia principal sigue siendo el diseño de escritorio.

Los enlaces con `#` son provisionales. La búsqueda, la bolsa, el acceso, las reservas y la reproducción de vídeo se presentan únicamente como elementos visuales.

## Recursos

El logotipo, los iconos SVG y la fotografía proceden del material del ejercicio. La tipografía Poppins se carga localmente en tres pesos y se distribuye con su [licencia SIL Open Font License](assets/fonts/OFL.txt).
