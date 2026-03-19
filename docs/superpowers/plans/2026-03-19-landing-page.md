# Landing Page "Hola Mundo" Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Crear un archivo `index.html` con una landing page minimalista que muestre "Hola mundo", destinada a usuarios no técnicos en un tutorial de Claude Code.

**Architecture:** Un único archivo HTML autocontenido con estilos CSS incrustados en el `<head>`. Sin dependencias externas, sin archivos adicionales.

**Tech Stack:** HTML5, CSS3 (flexbox, variables custom no usadas — código simple y legible)

---

### Task 1: Crear index.html

**Files:**
- Create: `index.html`

- [ ] **Step 1: Crear el archivo con la estructura base**

Crear `/mnt/c/Users/pedro/Documents/mi-landing/index.html` con el siguiente contenido:

```html
<!DOCTYPE html>
<html lang="es">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mi primera página</title>
    <style>
      /* Reseteo básico */
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }

      /* Fondo y fuente del cuerpo */
      body {
        min-height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        background-color: #f5f5f5;
        font-family: system-ui, sans-serif;
      }

      /* Contenedor central */
      main {
        text-align: center;
      }

      /* Título principal */
      h1 {
        font-size: 3rem;
        color: #2563eb;
        margin-bottom: 0.5rem;
      }

      /* Subtítulo */
      p {
        font-size: 1.1rem;
        color: #1a1a1a;
      }
    </style>
  </head>
  <body>
    <!-- Contenedor principal -->
    <main>
      <!-- Título principal -->
      <h1>Hola mundo</h1>
      <p>Mi primera página web</p>
    </main>
  </body>
</html>
```

- [ ] **Step 2: Verificar el archivo abriendo en el browser**

Abrir `index.html` en el browser y confirmar:
- Fondo gris claro (`#f5f5f5`)
- "Hola mundo" centrado en azul (`#2563eb`)
- "Mi primera página web" en gris debajo
- Layout centrado vertical y horizontalmente

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add hola mundo landing page"
```
