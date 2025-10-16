# Nuxt Minimal Starter

Look at the [Nuxt documentation](https://nuxt.com/docs/getting-started/introduction) to learn more.

## Setup

Make sure to install dependencies:

```bash
# npm
npm install

# pnpm
pnpm install

# yarn
yarn install

# bun
bun install
```

## Development Server

Start the development server on `http://localhost:3000`:

```bash
# npm
npm run dev

# pnpm
pnpm dev

# yarn
yarn dev

# bun
bun run dev
```

## Production

Build the application for production:

```bash
# npm
npm run build

# pnpm
pnpm build

# yarn
yarn build

# bun
bun run build
```

Locally preview production build:

```bash
# npm
npm run preview

# pnpm
pnpm preview

# yarn
yarn preview

# bun
bun run preview
```



---
# Investigación detallada

## Librerías UI

### Vuetify
- Basada en Material Design.
- Ventajas: amplia colección de componentes, buena accesibilidad, bien mantenida.
- Desventajas: tamaño relativamente grande, curva de aprendizaje.

### BootstrapVue
- Integra Bootstrap con componentes Vue.
- Ventajas: rápida adopción si ya conoces Bootstrap, diseño consistente.
- Desventajas: apariencia genérica, puede requerir más personalización.

### Buefy
- Implementación de Bulma para Vue.
- Ventajas: ligero, fácil de usar, CSS modular.
- Desventajas: menos componentes complejos, comunidad más pequeña.

## Server Side Rendering (SSR) vs Client Side Rendering (CSR)

- SSR: el servidor genera HTML listo para el navegador. Mejora SEO y tiempo hasta primer render.
  Ventajas: mejor SEO, carga inicial más rápida, útil en contenido público.
  Desventajas: mayor carga en servidor, mayor complejidad para manejar estado y caché.

- CSR: el navegador ejecuta JavaScript para renderizar la app tras descargar los assets.
  Ventajas: experiencia de usuario muy interactiva y rica, despliegue sencillo (solo hosting estático).
  Desventajas: peor para SEO sin prerendering, tiempo inicial puede ser mayor.

