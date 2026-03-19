# Landing Page "Hola Mundo" — Spec

## Contexto

Landing page de prueba para un tutorial destinado a usuarios no técnicos que aprenden a usar Claude Code por primera vez. El objetivo del tutorial es enseñar a: crear un directorio, crear un archivo dentro, y hacer un primer commit. Esta página es el artefacto concreto que el alumno crea y siente como suyo.

## Objetivo

Generar un archivo `index.html` de un solo archivo, visualmente limpio y moderno, que el alumno pueda abrir en el browser y sentirse orgulloso del resultado, sin necesidad de entender CSS en profundidad.

## Decisiones de diseño

- **Un solo archivo**: todo el HTML y CSS en `index.html`. Sin archivos externos (no CSS separado, no Google Fonts, no JS).
- **Tipografía del sistema**: `system-ui, sans-serif` — sin dependencias externas, se ve bien en Windows, Mac y Linux.
- **Layout**: flexbox para centrar vertical y horizontalmente en la pantalla completa (`min-height: 100vh`).
- **Paleta**: fondo gris muy claro (`#f5f5f5`), texto oscuro (`#1a1a1a`), acento en el título en azul apagado (`#2563eb`).
- **Contenido**:
  - `<h1>`: "Hola mundo"
  - `<p>`: "Mi primera página web"
- **Comentarios en el código**: mínimos y en español, solo donde ayuden a entender la estructura (ej: `<!-- Título principal -->`).

## Estructura del archivo

```
index.html
└── <head>
    ├── <meta charset="UTF-8">
    ├── <meta name="viewport" ...>
    ├── <title>Mi primera página</title>
    └── <style> ... </style>
└── <body>
    └── <main>
        ├── <h1>Hola mundo</h1>
        └── <p>Mi primera página web</p>
```

## Fuera de alcance

- Navegación, links, imágenes, formularios
- Archivos CSS o JS separados
- Frameworks o librerías
- Responsividad avanzada (el diseño centrado ya funciona bien en móvil)
