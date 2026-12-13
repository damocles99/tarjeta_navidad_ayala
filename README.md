# Tarjeta de Navidad — Familia Ayala

Tarjeta navideña plegable en 3D: al tocarla, la portada gira sobre el lomo y aparece el interior con la invitación a la fiesta.

Hecha con [Astro](https://astro.build) y [Tailwind CSS](https://tailwindcss.com), sin dependencias de CDN. Los grabados y el fondo se optimizan automáticamente con `astro:assets`.

## Comandos

| Comando           | Acción                                        |
| :---------------- | :-------------------------------------------- |
| `pnpm install`    | Instala las dependencias                      |
| `pnpm dev`        | Servidor de desarrollo en `localhost:4321`    |
| `pnpm build`      | Genera el sitio de producción en `./dist/`    |
| `pnpm preview`    | Previsualiza el build antes de desplegar      |

## Estructura

```text
/
├── public/                 # favicons
├── src/
│   ├── assets/images/      # grabados y fondo de la tarjeta
│   ├── layouts/
│   │   └── Layout.astro    # <head>, fuentes y estilos globales
│   ├── pages/
│   │   └── index.astro     # la tarjeta plegable
│   └── styles/
│       └── global.css      # tokens de diseño de Tailwind (@theme)
└── .github/workflows/
    └── astro.yml           # despliegue a GitHub Pages
```

## Personalización

- **Textos y fecha:** en `src/pages/index.astro`.
- **Colores, tipografías y tamaños:** en `src/styles/global.css` (bloque `@theme`).
- **Grabados:** reemplaza los archivos de `src/assets/images/` manteniendo los nombres, o actualiza las importaciones al inicio de `src/pages/index.astro`.

## Despliegue

Cada push a `main` ejecuta `.github/workflows/astro.yml` y publica el sitio en GitHub Pages.
