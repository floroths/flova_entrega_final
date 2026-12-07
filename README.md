# FLOVA Studio

Sitio web de un estudio creativo especializado en diseño gráfico, identidad visual, diseño web y comunicación digital.

Proyecto final del curso de Desarrollo Web de Coderhouse.

## Sitio web publicado

[Vercel - FLOVA Studio](https://flova-studio-gamma.vercel.app/index.html)

## Tecnologías utilizadas

- HTML5
- CSS3
- Sass (SCSS)
- Bootstrap 5.3
- AOS
- Git y GitHub
- Vercel

## Estructura del proyecto

- `assets/`: imágenes y recursos gráficos.
- `pages/`: páginas internas del sitio web.
- `scss/utilities/`: variables y mixins.
- `scss/base/`: estilos generales y tipografías.
- `scss/layout/`: estructura y distribución del sitio.
- `scss/components/`: componentes reutilizables.
- `scss/main.scss`: archivo principal de Sass.
- `styles/`: archivos CSS compilados.

## Compilación de Sass

Para compilar los estilos SCSS a CSS, ejecutar desde la carpeta principal del proyecto:

```bash
sass scss/main.scss styles/styles.css
```

Para activar la compilación automática durante el desarrollo:

```bash
sass --watch scss/main.scss:styles/styles.css
```

## Autora

Florencia Roth - FLOVA Studio.