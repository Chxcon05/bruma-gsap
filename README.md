# BRUMA · Landing con GSAP y anime.js

Landing page de una marca ficticia de café (BRUMA Tostadores) hecha para practicar animaciones con [GSAP 3.13](https://gsap.com/) y [anime.js 5](https://animejs.com/). Todo el movimiento lo hacen esas dos librerías: el CSS no tiene `transition` ni `@keyframes`.

## Cómo verla

Abre `index.html` en el navegador. Necesita internet porque GSAP y las fuentes se cargan desde un CDN.

anime.js se carga desde `node_modules` (corre `npm install` una vez). Si esa carpeta no existe, la página lo trae del CDN de jsDelivr.

## Qué usa de GSAP

| Plugin / API | Dónde |
|---|---|
| `gsap.timeline()`, `CustomEase` | Entrada del hero |
| `SplitText` | Títulos por líneas, texto que aparece palabra por palabra, enlaces del menú |
| `TextPlugin` | Palabra que se escribe sola en el hero |
| `ScrambleTextPlugin` | Número de lote, alturas, nombres de café |
| `ScrollTrigger` (scrub, batch) | Foto de la niebla, galería del proceso, mapa |
| `DrawSVGPlugin` | Curvas del mapa topográfico, check del formulario |
| `Draggable` + `InertiaPlugin` | Slider de perfil de tueste |
| `Flip` | Selectores de molienda y tamaño |
| `MotionPathPlugin` | Bolsa que vuela al carrito |
| `quickTo` | Parallax del mosaico, foto que sigue al mouse, inclinación 3D |
| `ScrollToPlugin` | Navegación a secciones |

## Qué usa de anime.js

anime.js solo anima elementos nuevos o envoltorios, para que ninguna propiedad tenga dos librerías escribiéndola a la vez.

| API | Dónde |
|---|---|
| `onScroll` con `sync` | Barra de progreso de lectura bajo el menú |
| `createAnimatable` | Botones del hero que se acercan al cursor (magnéticos) |
| `createDraggable` + `spring` | Granos de café que se agarran y se lanzan en el escenario de la tienda |
| keyframes + `utils.random` | Explosión de granos al agregar al pedido y al llegar al carrito |
| `stagger` con `grid` | Retícula de granos en la banda de suscripción: onda al pasar el mouse y al hacer clic |
| `splitText` + `onScroll` + `createAnimatable` | "BRUMA" gigante del footer: las letras suben al entrar y se ensanchan y engrosan cerca del cursor (ejes variables de Archivo) |

El botón **Ver anotaciones** (abajo a la derecha) marca en la página qué API mueve cada parte: cobre para GSAP, magenta para anime.js.

Con "reducir movimiento" activado en el sistema, los efectos decorativos se desactivan.

## Fotos

Las fotos de `img/` son de [Unsplash](https://unsplash.com) y se usan bajo la [Licencia de Unsplash](https://unsplash.com/license).

La marca, los productores y los clientes son ficticios.
