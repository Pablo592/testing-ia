# Monolito modular en TypeScript, con SPA y API separadas sobre PostgreSQL

Es un proyecto de aprendizaje, así que lo difícil de revertir (los datos y su historial de dinero) va sobre tecnología probada, y lo que se quiere aprender va en la capa de aplicación. El sistema es un solo monolito modular en TypeScript sobre Node.js LTS. Tiene dos partes en un monorepo con pnpm: una SPA React + Vite que es la PWA (`apps/web`) y una API REST en Fastify (`apps/api`). Comparten los esquemas Zod del contrato (`packages/contracts`). Los datos van en PostgreSQL, con acceso por Drizzle y migraciones de drizzle-kit.

## Considered Options

- **Full-stack con renderizado en servidor** (SvelteKit, Next.js): menos piezas y un solo despliegue de aplicación. Se descartó porque mezcla las reglas del negocio con el renderizado, y se quería una frontera HTTP explícita con un backend que sea el núcleo del sistema.
- **tRPC** en lugar de REST + Zod: menos ceremonia, pero esconde el diseño HTTP.
- **Microservicios**: una empresa, una cocina y pocos Usuarios no lo justifican. Los mapas futuros entran como módulos del mismo proceso.
- **SQLite o MongoDB**: el dominio es relacional y transaccional (Saldo, historiales, precios congelados).
- **Prisma**: esconde el SQL detrás de su propio lenguaje de esquema.

## Consequences

- Cada módulo del backend (Clientes, Catálogo, Pedidos, Entregas, Cobros, y después Recetas/Inventario y Finanzas) tiene un núcleo de dominio sin Fastify ni Drizzle. Un módulo solo usa la API pública de otro, nunca sus tablas.
- Los importes van en columnas enteras (pesos enteros), la Fecha de entrega como `date` y los instantes como `timestamptz`. "Hoy" se calcula en `America/Argentina/Buenos_Aires`.
- Los tests del backend corren contra un PostgreSQL real en contenedor (Podman rootless), sin mocks de la base.
