# Pseudoclases de enlaces — 02/12/2026

[Ejemplo completo](index.html)

El selector `nav a` conserva los estilos generales. Las pseudoclases cambian el estilo según el estado: `:link` no visitado, `:visited` visitado, `:hover` puntero encima, `:active` mientras se activa, `:focus-visible` foco visible mediante teclado. Orden tradicional LVHA. `:active` no indica selección persistente. Los navegadores limitan estilos de `:visited` por privacidad.

```css
nav a { text-decoration: none; margin: 15px; padding: 10px; border-radius: 5px; transition: 0.3s; }
nav a:link { color: white; }
nav a:visited { color: lightgray; }
nav a:hover { color: yellow; background-color: #16365c; }
nav a:active { color: white; background-color: red; }
nav a:focus-visible { outline: 2px solid yellow; }
```

Práctica: cambiar colores, padding a 12px, radio a 10px y transición a 0.5s; añadir `button:hover`.
