# BRUMA · Landing con GSAP y anime.js

Landing page de una marca ficticia de café (BRUMA Tostadores) hecha para practicar animaciones con [GSAP 3.13](https://gsap.com/) y [anime.js 5](https://animejs.com/). Todo el movimiento lo hacen esas dos librerías: el CSS no tiene `transition` ni `@keyframes`.

## Cómo verla

Abre `index.html` en el navegador. Necesita internet porque GSAP, Leaflet, las fuentes y las teselas del mapa se cargan desde fuera.

anime.js se carga desde `node_modules` (corre `npm install` una vez). Si esa carpeta no existe, la página lo trae del CDN de jsDelivr.

## Qué usa de GSAP

| Plugin / API | Dónde |
|---|---|
| `gsap.timeline()`, `CustomEase` | Entrada del hero |
| `SplitText` | Títulos por líneas, texto que aparece palabra por palabra, enlaces del menú |
| `ScrambleTextPlugin` | Alturas, nombres de café |
| `ScrollTrigger` (scrub, batch) | Foto de la niebla, galería del proceso, acercamiento del mapa |
| `DrawSVGPlugin` | Check del formulario |
| `Draggable` + `InertiaPlugin` | Slider de perfil de tueste |
| `Flip` | Selectores de molienda y tamaño |
| `MotionPathPlugin` | Bolsa que vuela al carrito |
| `quickTo` | Foto que sigue al mouse, inclinación 3D |
| `ScrollToPlugin` | Navegación a secciones |

## Qué usa de anime.js

anime.js solo anima elementos nuevos o envoltorios, para que ninguna propiedad tenga dos librerías escribiéndola a la vez.

| API | Dónde |
|---|---|
| `createAnimatable` | Botones del hero que se acercan al cursor (magnéticos) |
| `createDraggable` + `spring` | Granos de café que se agarran y se lanzan en el escenario de la tienda |
| keyframes + `utils.random` | Explosión de granos al agregar al pedido y al llegar al carrito |
| `animate` con `loop` + `refresh()` | Granos que caen sin parar por todo el footer (suscripción, enlaces y "BRUMA"), con profundidad (los cercanos caen más rápido) |
| `splitText` + `onScroll` + `createAnimatable` | "BRUMA" gigante del footer: las letras suben al entrar y se ensanchan y engrosan cerca del cursor (ejes variables de Archivo) |

El botón **Ver anotaciones** (abajo a la derecha) marca en la página qué API mueve cada parte: cobre para GSAP, magenta para anime.js.

Con "reducir movimiento" activado en el sistema, los efectos decorativos se desactivan.

## Mapa topográfico

Es un mapa real e interactivo hecho con [Leaflet 1.9](https://leafletjs.com/) y teselas de [OpenTopoMap](https://opentopomap.org/) (datos de OpenStreetMap y SRTM, licencia CC-BY-SA). Tiene relieve sombreado, curvas de nivel, ríos, caminos y pueblos.

El pin está en **10.0983° N, 84.2120° O**, en la ladera sur del volcán Poás, Alajuela, Costa Rica (ubicación de Doka Estate según OpenStreetMap). La finca "El Cedral" sigue siendo ficticia.

Cuando el mapa entra en pantalla, `ScrollTrigger` dispara un `flyTo` de Leaflet del zoom 11 al 14 y después cae el pin. La rueda del mouse no hace zoom, para no atrapar el scroll de la página. En pantallas táctiles el mapa no se arrastra con un dedo; se usan los botones + y −.

## Fotos

Las fotos de `img/` son de [Unsplash](https://unsplash.com) y se usan bajo la [Licencia de Unsplash](https://unsplash.com/license).

Fotos agregadas al bento del hero:

| Archivo | Foto en Unsplash |
|---|---|
| `cereza-poas.jpg` | [i3VlZ7NVGVI](https://unsplash.com/photos/i3VlZ7NVGVI), de Ricardo Arce (Poás, Alajuela) |
| `tostador-mano.jpg` | [R3TrW4teHOc](https://unsplash.com/photos/R3TrW4teHOc) |
| `verde-tostado.jpg` | [K3oOCdn9qcQ](https://unsplash.com/photos/K3oOCdn9qcQ) |

La marca, los productores y los clientes son ficticios.
