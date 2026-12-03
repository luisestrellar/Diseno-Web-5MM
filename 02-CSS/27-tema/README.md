# Transiciones y animaciones

Estado: material preparado, pendiente de impartir.

transition interpola cambios; @keyframes define etapas de una animación.

```css
button {background:navy;color:white;padding:15px;transition:background-color .3s;} button:hover {background:green;} @keyframes pulso {from {opacity:.5;} to {opacity:1;}} p {animation:pulso 1s 2 alternate;} @media(prefers-reduced-motion:reduce){p{animation:none;}}
```

Actividad: Cambia la duración de la transición.

[Ejemplo](index.html) · [Lección](clase.html)
