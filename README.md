# the-office-front

Tienda online y panel de administración de **The Office BA** ([theofficeba.ar](https://theofficeba.ar)), una tienda de indumentaria y sneakers.

El catálogo es público. No hay pago online: el carrito se envía como una **consulta por WhatsApp**, y desde el panel el admin la convierte en pedido.

La API vive en otro repositorio, [`the-office-back`](https://github.com/ceballosAgustin/the-office-back) (Spring Boot).

## Stack

- [Astro 7](https://astro.build): sitio 100 % estático, sin adapter.
- React 19, montado como islas (`client:load`).
- Tailwind CSS 4. Los tokens de diseño están en `src/styles/global.css`.
- nanostores para el carrito, que se guarda en `localStorage`.
- Hosting: Cloudflare (static assets).

## Requisitos

- Node.js 22.12 o superior (ver `.nvmrc`).
- La API corriendo, local o la de producción.

## Puesta en marcha

```sh
npm install
cp .env.example .env    # PUBLIC_API_URL=http://localhost:8080/api
npm run dev             # http://localhost:4321
```

| Comando           | Qué hace                                         |
| :---------------- | :----------------------------------------------- |
| `npm run dev`     | Servidor de desarrollo en `localhost:4321`       |
| `npm run build`   | Genera el sitio en `dist/`                       |
| `npm run preview` | Sirve el build localmente                        |

### Variables de entorno

| Variable | Descripción |
| :------- | :---------- |
| `PUBLIC_API_URL` | URL base de la API. Local: `http://localhost:8080/api`. Producción: `https://api.theofficeba.ar/api` |

**El build consulta la API** para generar una página por producto, además del sitemap. En producción, el build **falla a propósito** en tres casos:

- la API no responde;
- falta `PUBLIC_API_URL`;
- `PUBLIC_API_URL` no es la URL HTTPS de producción.

En local solo muestra un aviso y sigue.

## Estructura

```text
public/
  _redirects          Reescrituras de rutas dinámicas (productos nuevos, detalle de pedidos/consultas)
  _headers            Headers de seguridad (CSP en modo Report-Only)
src/
  pages/              Páginas Astro; cada una monta una vista React
  layouts/            Layout de la tienda y del admin
  components/react/   Vistas y componentes de la tienda
    admin/            Panel de administración
      ui/             Kit de UI del admin (botones, campos, toasts, menús…)
      product/        Piezas del formulario de producto
  services/api.ts     Única capa de acceso a la API
  services/adminAuth.ts  Sesión del admin (JWT en sessionStorage)
  store/cartStore.ts  Carrito
  styles/global.css   Tokens de diseño (colores, radios, sombras, tipografía)
```

### Productos creados después de un deploy

Las páginas de producto (`/products/{id}`) y de edición (`/admin/products/{id}/edit`) se generan en el build. Un producto creado después no tiene página propia: `public/_redirects` reescribe esa URL a una página `fallback`, que lee el id desde la dirección y carga los datos desde la API.

## Panel de administración

Disponible en `/admin`. Permite:

- gestionar productos (fotos, talles y stock por talle, "Recién ingresados");
- gestionar categorías, marcas y el menú de navegación;
- atender las consultas y convertirlas en pedidos.

El primer usuario administrador se crea desde la API (ver el README del back).

## Compatibilidad

Probar los cambios también en **Safari** (macOS e iOS). El panel se usa en Safari, y ya hubo diferencias de comportamiento entre Safari y Chrome.

## Deploy

Cada push a `main` se publica en Cloudflare. Configurar `PUBLIC_API_URL=https://api.theofficeba.ar/api` como variable del build.
