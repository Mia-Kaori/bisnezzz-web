# AC2.2 · Ofertas de la semana: boceto y comprobación
 
Página: `catalogo-adaptable.html` · Estilos: `scss/main.scss` compilado a `css/main.css` · Bootstrap 5.3.9 en local (`bootstrap-5.3.9-dist/css/bootstrap.min.css`).
 
## 1. Boceto estrecho (antes de programar)
 
```
┌─────────────────────────────┐
│ Logo (ir al inicio)         │
│ Catálogo · OFERTAS · Carrito│  ← navegación; Ofertas marcada
│ Iniciar sesión              │
├─────────────────────────────┤
│ H1 Ofertas de la semana     │
│ Texto breve: 10 € de        │
│ descuento                   │
│ ┌─────────────────────────┐ │
│ │ Imagen                  │ │
│ │ H2 Nombre               │ │
│ │ Descripción breve       │ │
│ │ Antes: 35,00 €          │ │
│ │ Ahora: 25,00 € (grande) │ │
│ │ Disponible              │ │
│ └─────────────────────────┘ │
│ … 3 fichas más, apiladas …  │
│ [Ver catálogo completo]     │
│ [Volver al inicio]          │
├─────────────────────────────┤
│ Pie: © 2026 · prototipo     │
└─────────────────────────────┘
```
 
**Al ensanchar:** 2 columnas cuando caben dos fichas con su texto legible (`row-cols-md-2`, desde 768 px: 2 + 2) y las 4 en una fila en pantallas amplias (`row-cols-xl-4`, desde 1200 px).
 
## 2. Decisiones
 
- **Dato relevante:** precio de antes y de ahora (10 € menos) y disponibilidad. «Antes» y «Ahora» se escriben con texto para que se entiendan aunque no se vea el tachado. «Disponible» es texto.
- **Una sola acción:** «Ver catálogo completo» lleva a `catalogo.html`. No hay botones de compra; el pie indica que es un prototipo.
- **Navegación:** la página está enlazada desde el menú de todas las páginas de la web (Ofertas). Se puede volver con el logo, el menú y el botón «Volver al inicio».
 
## 3. Tabla de comprobación
 
| Aspecto | Elemento revisado | Método utilizado | Resultado | Corrección realizada o problema pendiente |
|---|---|---|---|---|
| Ancho 320 px | Toda la página | Modo adaptable de DevTools | Una columna. El menú pasa a dos líneas. Sin desplazamiento horizontal, recortes ni solapamientos. | — |
| Ancho 375 px | Toda la página | Modo adaptable de DevTools | Una columna, todo legible. | — |
| Ancho 768 px | Rejilla de fichas | Modo adaptable de DevTools | Dos columnas (2 + 2). Todas las fichas de una fila miden lo mismo. | — |
| Ancho intermedio (1024 px) | Rejilla de fichas | Modo adaptable de DevTools | Dos columnas (2 + 2). | — |
| Ancho 1280 px | Toda la página | Modo adaptable de DevTools | Las 4 fichas en una fila. El contenido queda centrado con el ancho máximo del `container`. | — |
| Ampliación al 200 % | Toda la página | Zoom del navegador al 200 % sobre una ventana de 1280 px | Pasa a una sola columna. Todo el contenido y los controles siguen disponibles, sin desplazamiento horizontal. | — |
| Teclado | Enlaces y botones | Recorrido con Tab, Mayús + Tab y Enter | Se llega a todos los enlaces y botones y se activan con Enter. Orden: logo → Catálogo → Ofertas → Carrito → Iniciar sesión → Ver catálogo completo → Volver al inicio. Es el mismo orden en que se ven. | — |
| Foco visible | Enlaces y botones | Recorrido con Tab | Contorno de 3 px con separación de 3 px en el color del texto (`:focus-visible`). En los botones sustituye a la sombra azul de Bootstrap, que no se veía. | — |
| Imágenes | Las 4 fotos y el logo | Revisión de los `alt` | Cada foto describe la prenda, el diseño y que es la vista delantera. El logo describe su función: «Bisnezzz, ir al inicio». | — |
| Encabezados | Toda la página | Revisión del código | Un único `h1` y un `h2` por prenda, sin saltos de nivel. Regiones con `header`, `nav`, `main`, `article` y `footer`. | — |
| Enlaces | Botones finales y menú | Revisión del código | Cada texto describe su destino. No hay enlaces repetidos con el mismo texto. | Se puso un solo «Ver catálogo completo» en vez de uno por ficha. |
| Uso del color | Precios y disponibilidad | Revisión visual | El precio nuevo se indica con «Ahora:» y la disponibilidad con la palabra «Disponible», no solo con color. | — |
| Contraste: texto | Texto general | Selector de color de DevTools | #474329 sobre #F5F5F5: **9,16:1** · sobre #FFFFFF: **9,99:1** | — |
| Contraste: precio | Precio de oferta | Selector de color de DevTools | #A8285F sobre #FFFFFF: **6,70:1** | — |
| Contraste: disponible | «Disponible» | Selector de color de DevTools | #1D6B3A sobre #FFFFFF: **6,53:1** | — |
| Contraste: botones y pie | Botón principal, su `:hover` y pie | Selector de color de DevTools | #F5F5F5 sobre #474329: **9,16:1** · blanco sobre #A8285F (`:hover`): **6,70:1** | El rosa #FC75B4 solo se usa en la línea decorativa sobre el pie, nunca para texto. |
| Validación | `catalogo-adaptable.html` y `css/main.css` | Validador del W3C | Sin errores. | **Corregido:** en el `viewport`, `initial-scale=1` estaba fuera del atributo `content`. |
| Fotos de distinto tamaño | Ficha de la sudadera | Revisión visual a 768 y 1280 px | Las 4 fotos ocupan lo mismo y las fichas de una fila acaban a la misma altura. | **Corregido:** la foto de la sudadera era vertical (960 × 1200 px) y las demás cuadradas, así que su ficha quedaba más alta. Se preparó una versión cuadrada (`img/sudadera-delante-cuadrada.png`, 1200 × 1200 px) añadiendo margen transparente a los lados, sin recortar la prenda. No se usó una altura fija en CSS porque recortaría o deformaría la foto. |
 
## 4. Prueba con un compañero
 
| Participante | Dispositivo | Tarea | Resultado | Comentarios |
|---|---|---|---|---|
| Nataly | Su móvil | Desde la página de ofertas, encontrar cómo ver el catálogo completo. | Lo consiguió sin ayuda y rápido, a la primera. | No señaló ninguna dificultad. No fue necesario cambiar nada. |
 
## Evidencias
 
| Captura | Qué muestra |
|---|---|
| [ac22-320](capturas/ac22-320.png) | Página a 320 px: una columna y menú en dos líneas. |
| [ac22-375](capturas/ac22-375.png) | Página a 375 px: una columna. |
| [ac22-768](capturas/ac22-768.png) | Página a 768 px: dos columnas (2 + 2). |
| [ac22-1024](capturas/ac22-1024.png) | Ancho intermedio, 1024 px: dos columnas. |
| [ac22-1280](capturas/ac22-1280.png) | Página a 1280 px: las 4 fichas en una fila. |
| [ac22-zoom200](capturas/ac22-zoom200.png) | Zoom al 200 %: una columna, sin desplazamiento horizontal. |
| [ac22-foco-menu](capturas/ac22-foco-menu.png) | Foco visible en el menú. |
| [ac22-foco-boton](capturas/ac22-foco-boton.png) | Foco visible en «Ver catálogo completo». |
 
 