# Proyecto de Software I — SPA de catálogo

Esqueleto de una aplicación de una sola página (SPA) con catálogo, inicio de sesión y registro, construido con React, Vite, Tailwind CSS y componentes de Flowbite.

## Stack

- React 18 + React Router 6
- Vite 5
- Tailwind CSS 3 + PostCSS + Autoprefixer
- Flowbite React
- ESLint

## Vistas

| Vista | Archivo | Estado |
| --- | --- | --- |
| Catálogo | `src/Catalogo.jsx` | Esqueleto con un botón de Flowbite |
| Login | `src/Login.jsx` | Placeholder (`<div>Login</div>`) |
| Registro | `src/Singup.jsx` | Placeholder |
| Navegación | `src/Nav.jsx` | Barra de navegación |

> Este repositorio conserva el estado inicial del proyecto: las vistas principales están sin implementar.

## Estructura

```
index.html
src/
  main.jsx        # entrada de React
  Catalogo.jsx
  Login.jsx
  Singup.jsx
  Nav.jsx
  index.css       # directivas de Tailwind
tailwind.config.js
vite.config.js
```

## Requisitos

- Node.js 18 o superior

## Ejecución

```bash
npm install
npm run dev      # http://localhost:5173
npm run build
npm run preview
npm run lint
```

## Notas

- El proyecto es un fork del repositorio base del equipo.
- No hay backend ni consumo de API; el catálogo y las credenciales no están conectados.
