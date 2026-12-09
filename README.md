# Daniel Colado Torán · CV & Portfolio

Currículum profesional y portfolio de investigación social,
análisis de datos y comportamiento electoral.

## Versiones

- [CV web](https://danicolado95.github.io/cv/)
- [CV en PDF](https://danicolado95.github.io/cv/index.pdf)
- [Atlas Electoral](https://danicolado95.github.io/observatorio-electoral/)

## Tecnologías

- Quarto: generación del CV web.
- Typst: maquetación del CV en PDF.
- CSS: identidad visual.
- GitHub Pages: publicación.

## Estructura

- `index.qmd`: contenido del CV web.
- `cv.typ`: código fuente del PDF profesional.
- `styles.css`: estilos e identidad visual.
- `_quarto.yml`: configuración de Quarto.
- `assets/`: recursos gráficos.
- `docs/`: versiones publicadas.

## Compilación

```bash
quarto render index.qmd --to html
quarto typst compile cv.typ docs/index.pdf
```

## Autor

Daniel Colado Torán
