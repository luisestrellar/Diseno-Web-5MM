# Introducción a CSS

HTML estructura el contenido. CSS (Cascading Style Sheets, hojas de estilo en cascada) define su presentación. Tim Berners-Lee describió HTML en 1991; Håkon Wium Lie propuso CSS en 1994; CSS1 fue recomendación del W3C en diciembre de 1996.

```css
h1 {
    color: red;
}
```

`h1` es el selector, `color` la propiedad y `red` el valor. La propiedad y el valor forman una declaración. Las llaves delimitan el bloque. Si dos reglas equivalentes compiten, la posterior prevalece.

Tres formas de incorporar CSS: en línea (`style`), interno (`<style>` en `head`) y externo (`<link rel="stylesheet" href="estilos.css">`). `outline` es una propiedad, no una cuarta forma.

Actividad: distinguir selector, propiedad y valor; aplicar colores a encabezados y párrafos.
