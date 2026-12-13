# web-figma

Portfolio minimalista de estudiante de diseño, maquetado a mano en HTML y CSS a partir de un diseño de Figma. Son tres páginas estáticas, sin dependencias ni paso de build.

## Páginas

| Archivo | Contenido |
|---|---|
| `index.html` | Inicio con presentación y trabajos destacados |
| `project.html` | Ficha de un proyecto |
| `about.html` | Sobre mí |

## Cómo verlo

No necesita instalación. Abre `index.html` en el navegador o sirve la carpeta en local:

```bash
python3 -m http.server 8000
```

Después entra en `http://localhost:8000`.

## Estructura

```
index.html, project.html, about.html
style.css        Estilos compartidos por las tres páginas
assets/          Imágenes, og-image y fuentes
```

## Diseño

- Tipografías: Source Serif Pro para titulares y texto, Source Code Pro para detalles.
- Maquetación responsive con media queries en `style.css`.

## Créditos

Las fotografías de `assets/` proceden de Unsplash y mantienen la licencia de sus autores. El nombre y los textos del portfolio son de ejemplo.
