# The Backrooms VR

**Demo en línea:** [https://paualba.github.io/BackroomsVR/](https://paualba.github.io/BackroomsVR/) (no requiere instalación)

Panorama 360° navegable en realidad virtual de un mapa inspirado en los Backrooms, modelado en Blender con Geometry Nodes.

## Stack

- Blender (modelado y render del panorama equirectangular)
- A-Frame 1.5.0 (visor 360° con modo VR)

## Ejecutar en local

```bash
npx serve .
```

Abre `index.html` en el navegador. Con unas gafas VR compatibles, usa el botón de modo VR.

## Archivos

- `index.html`: escena A-Frame e interfaz.
- `br.png`: panorama renderizado.
- `Backroom.png`: imagen de referencia del mapa.
