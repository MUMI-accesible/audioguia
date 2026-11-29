# Guía accesible del MuMi

## Subir a GitHub Pages
1. Creá el repositorio.
2. Subí **index.html**, **estilos.css**, **app.js** y la carpeta **img/** a la raíz del repositorio.
3. Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)`.

Todas las rutas son relativas, así que funciona en cualquier subcarpeta sin tocar nada.

## Usar Open Runde
1. Poné los archivos `.woff2` en una carpeta `tipos/`.
2. En `estilos.css`, descomentá los tres bloques `@font-face` del principio.

## Cambiar textos
- El español vive en `index.html`.
- Inglés y portugués están en el objeto `DIC` dentro de `app.js`, indexados por la misma clave `data-t`.
- Si cambiás un texto en español, cambiá también su par en `DIC`.

## Cambiar fotos
Cada foto tiene tres tamaños: `-600`, `-1000` y `-1600`. El `srcset` elige el que corresponde.
