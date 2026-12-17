# Avance de la página web de ArchiSense

Vistas provisionales de la página de ArchiSense (parte del holding de sitios web del arquitecto).

- `index.html`: lista de versiones con enlaces.
- `v1` a `v5`: cada versión en su carpeta. La más reciente es la v5.

## Cómo publicarlo con GitHub Pages

1. Entra a github.com, pulsa **New repository**, ponle un nombre (por ejemplo `archisense-web`) y márcalo **Public**.
2. En el repositorio, pulsa **Add file > Upload files** y arrastra TODO el contenido de esta carpeta (incluidas las carpetas `v1` a `v5` y el archivo `.nojekyll`). Pulsa **Commit changes**.
3. Ve a **Settings > Pages**. En *Build and deployment* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y guarda.
4. En uno o dos minutos GitHub muestra el enlace: `https://TU-USUARIO.github.io/archisense-web/`. Ese es el enlace para el ingeniero.

## Cómo agregar una versión nueva

1. Crea una carpeta nueva, por ejemplo `v6-nombre`, con su `index.html`.
2. Agrega una tarjeta en `index.html` (copia una existente).
3. Sube los cambios (**Add file > Upload files** o `git add . && git commit -m "v6" && git push`).

Cada versión anterior queda guardada en su carpeta y con su propio enlace.

## Con git, por consola

```
git init
git add .
git commit -m "Avance ArchiSense v1 a v5"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/archisense-web.git
git push -u origin main
```

## Notas

- En cuentas gratuitas de GitHub, las páginas solo se publican desde repositorios **públicos**. Cualquier persona con el enlace podrá verlas.
- Las páginas llevan la etiqueta `noindex` para que los buscadores no las listen.
- Incluyen datos de contacto y retratos del portafolio de la empresa. Confirma con el arquitecto que se pueden mostrar públicamente.
