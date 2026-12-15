# Propuesta de audio ambiental · Niveles 7, 8 y 9

Sitio estático (HTML) de la propuesta AUD-MTY-N9-001 de QTEK COMPUTACIÓN para publicarse en GitHub Pages.

## Contenido

- `index.html` – la página completa (estilos y script incluidos)
- `logo.png` – logo de QTEK
- `planos/` – planos de cada área y plantas de los niveles 7, 8 y 9
- `img/` – fotos pequeñas de los equipos
- `lg/` – fotos grandes de los equipos (fichas)
- `robots.txt` y la etiqueta `noindex` en `index.html` – piden a los buscadores no indexar el sitio
- `.nojekyll` – GitHub Pages sirve los archivos tal cual, sin Jekyll

## Publicar con Claude Code

Pídele a Claude Code, desde esta carpeta:

> Crea un repositorio en mi GitHub con un nombre difícil de adivinar (privado si mi plan lo permite), sube todos los archivos de esta carpeta a la rama `main` y activa GitHub Pages desde `main` en la raíz. Dame el enlace final.

O manualmente:

```bash
git init -b main
git add .
git commit -m "Propuesta de audio ambiental"
gh repo create propuesta-audio-XXXX --private --source=. --push
gh api -X POST repos/{usuario}/propuesta-audio-XXXX/pages -f "source[branch]=main" -f "source[path]=/"
```

El enlace queda como `https://{usuario}.github.io/propuesta-audio-XXXX/`.

## Privacidad

GitHub Pages no tiene acceso restringido por enlace: quien tenga la dirección puede abrir la página. Un repositorio privado (GitHub Pro o una organización) oculta el código y los archivos, pero la página publicada sigue abierta para quien tenga el enlace. Los buscadores no la indexarán.
