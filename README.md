# La Carrera al 20 · Springfield 3D

Juego para dos jugadores ambientado en Springfield. Cada turno suma **1 o 2** y gana quien llegue **exacto a 20**. Incluye una escena 3D con Three.js, selección de personajes y modo pantalla completa.

## Cómo jugar

1. Abre `index.html` en un navegador moderno.
2. Cada jugador elige un personaje distinto.
3. Pulsa **Arrancar la carrera**.
4. En tu turno, usa **Avanza 1** o **Avanza 2** (o las teclas `1` y `2`).
5. Gana quien llegue exacto a 20. Si te pasas, pierdes ese turno.

## Controles

- `1` / `2`: avanzar 1 o 2.
- `F`: activar o salir de pantalla completa.
- `Esc`: salir de pantalla completa.

## Tecnología

- HTML, CSS y JavaScript en un solo archivo (`index.html`).
- Three.js r0.160.0 por CDN.
- Imágenes de los personajes incrustadas como data URIs: el HTML funciona solo.
- Tailwind CSS por CDN y tipografía Akbar.

## Estructura

```
index.html     Juego completo (autocontenido)
homer.webp     Avatar de Homero
bart.png       Avatar de Bart
marge.jpg      Avatar de Marge
lisa.png       Avatar de Lisa
maggie.jpg     Avatar de Maggie
abuelo.png     Avatar del Abuelo
moe.png        Avatar de Moe
```

## Publicación

El archivo `index.html` es autocontenido: se puede subir a cualquier hosting estático (GitHub Pages, Netlify, Vercel) sin build.

---

Proyecto de fans sin fines comerciales. Los personajes pertenecen a sus respectivos titulares.
