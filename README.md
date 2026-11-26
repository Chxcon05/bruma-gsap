# BRUMA · Landing con GSAP

Landing page de una marca ficticia de café (BRUMA Tostadores) hecha para practicar animaciones con [GSAP 3.13](https://gsap.com/). Todo el movimiento está hecho con GSAP: el CSS no tiene `transition` ni `@keyframes`.

## Cómo verla

Abre `index.html` en el navegador. Necesita internet porque GSAP y las fuentes se cargan desde un CDN.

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

El botón **Ver anotaciones GSAP** (abajo a la derecha) marca en la página qué API mueve cada parte.

## Fotos

Las fotos de `img/` son de [Unsplash](https://unsplash.com) y se usan bajo la [Licencia de Unsplash](https://unsplash.com/license).

La marca, los productores y los clientes son ficticios.
