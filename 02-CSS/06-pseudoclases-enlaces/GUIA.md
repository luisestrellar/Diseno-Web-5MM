# Pseudoclases y formato de enlaces

Material basado en las clases y ejemplos preparados hasta el 2 de diciembre de 2026.

## Intención pedagógica
Aplicar estilos a los distintos estados de los enlaces.

## Teoría
Conservamos nav a para los estilos generales y agregamos pseudoclases. :link selecciona enlaces no visitados; :visited visitados (con restricciones de privacidad); :hover mientras el puntero está encima; :active mientras se activan; :focus-visible cuando debe indicarse el foco visible, por ejemplo con teclado. El orden LVHA evita conflictos entre reglas de igual especificidad. transition suaviza cambios animables. :active no mantiene el enlace seleccionado después del clic; una clase como .activo puede representar selección persistente, pero su actualización requiere otra técnica.

## Práctica
Compara la versión original y la actualizada. Cambia hover a fondo verde, active a naranja, padding a 12px, radio a 10px y transición a 0.5s. Prueba Tab y añade button:hover.

## Errores frecuentes
Eliminar nav a y perder estilos compartidos; confundir :active con selección permanente; usar :visited para intentar detectar historial mediante JavaScript.

## Comprobación
- ¿Qué significa LVHA?
- ¿Por qué conservamos nav a?
- ¿Qué diferencia existe entre :hover, :active y :focus-visible?

[Clase completa](clase.html) · [Ejemplo mejorado](ejemplo-mejorado.html) · [Ejemplo original](index.html)
