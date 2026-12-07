# AGENTS.md

Guidance for AI coding agents working in this repository.

## Project

Storefront and admin panel for **The Office BA** (theofficeba.ar), a clothing and sneaker store. The UI copy is in Spanish (Argentina). The backend is a separate repo, `the-office-back` (Spring Boot, a sibling folder), which serves `/api/**`. Production API: `https://api.theofficeba.ar/api`, hosted on Railway behind Cloudflare.

Stack: Astro 7 (fully static, no adapter), React 19 islands, Tailwind 4 (configured in CSS, no `tailwind.config`), nanostores. Node >= 22.12 (`.nvmrc`).

## Commands

```sh
npm run build      # astro build -> dist/ (the only check available: no linter or test suite)
npm run preview    # serve dist/
```

When starting the dev server, use background mode: `astro dev --background`. Manage it with `astro dev stop`, `astro dev status`, and `astro dev logs`.

Env: copy `.env.example` to `.env`. `PUBLIC_API_URL=http://localhost:8080/api` for local development, which needs the backend running.

**Build-time constraints** (in `getApiBaseUrl` and `getAllProductsForStatic` in `src/services/api.ts`):

- **The build calls the API.** `getStaticPaths` fetches every active product.
- **Production builds fail on purpose** if the API is unreachable, if `PUBLIC_API_URL` is missing, is not HTTPS, or differs from `EXPECTED_PROD_API_URL`, or if it points to localhost while CI or Cloudflare Pages is detected.
- **Dev and local builds only warn,** and prerender an empty product list.

## Architecture

**Static pages plus client-side data.**

- `.astro` pages are thin shells that mount a single React view with `client:load`.
- Nearly all data is fetched in the browser from the API.
- `products/[id].astro` and `admin/products/[id]/edit.astro` are prerendered for the products that exist at build time.
- **Products created after a deploy have no prerendered page.** `public/_redirects` rewrites those URLs (status 200) to the `fallback` pages:
  - `products/fallback.astro`
  - `admin/products/fallback-edit.astro`
  - `admin/inquiries/fallback.astro`
  - `admin/orders/detail.astro`
- **The fallback pages read the id from `window.location`.** Keep both paths working when you touch these routes.
- `public/_headers` holds the security headers. The CSP there is **Report-Only**. If you add an external origin (images, fonts, API), add it to the CSP as well.

**`src/services/api.ts` is the single API layer** (about 2,600 lines). Every `fetch` lives here:

- **Mappers:** `mapBackendProduct` turns the backend DTOs into front types.
- **Public and admin endpoints:** admin calls attach `Authorization: Bearer` and throw with `status` 401 on an expired session. Views then redirect to `/admin/login?reason=expired`.
- **Catalog URL helpers:** `buildCatalogHref` / `parseCatalogParams`. The catalog state lives in the home page query string.
- **Size logic:** `isSneakersCategory`, `normalizeSneakerSizeValue`, `normalizeClothingSizeLabel` (sizes are uppercase except "Único"-style labels; the backend normalizes too), `sortProductSizes`.

Don't call `fetch` from components; add a function here.

**Admin auth:** `src/services/adminAuth.ts` keeps the JWT session in **sessionStorage**, not localStorage. `AdminShell.jsx` wraps every admin view: it guards the session and renders the sidebar and the `ToastProvider`.

**Storefront state:**

- **Cart:** `src/store/cartStore.ts` (nanostores, persisted to localStorage). There is no checkout. The cart becomes an *inquiry* through `createInquiry`, which returns a WhatsApp URL. Admins later convert inquiries into orders.
- **Catalog navigation on the home page:** `catalogNav.js` does a `pushState` and fires `the-office:catalog-url-change`, which `CatalogSection` listens to.
- **Restoring the catalog position:** `CatalogSection` saves it in sessionStorage so "back" from a product page returns to the same spot.
- **Shared "Recién ingresados" request:** `newInStore.js` is a module-level promise cache, so two islands make a single request.

**"Recién ingresados" (new-in):** products carry `newInPosition` 1–20, which must be unique and is enforced by the backend. The admin chooses a slot in `admin/product/NewInSlotPicker.jsx`.

**Admin UI kit:** `src/components/react/admin/ui/` holds Button, Card, Field (`inputClass`/`selectClass`), Segmented, Switch, Menu, ConfirmPopover, Modal, Toast (`toast.success/error`), Pagination and others. Reuse these. The product form is split across `admin/product/`, and the size and variant rules live in `useProductVariants.js`:

- Saved variants (with an id) are only deactivated, never deleted or renamed.
- Adding an inactive size again reactivates it with its id.

## Design system

The tokens live in the `@theme` block in `src/styles/global.css`. Use the tokens, not raw hex:

- **Colors:** `brand-dark` #1D110D, `brand-light`, `brand-sand` #DCCF9E, `ink-soft`, `ink-muted`, `sunken`, `hairline`.
- **Radii:** `rounded-ctl`/`card`/`tile`.
- **Shadows:** `shadow-hairline`/`card`/`card-hover`/`float`/`sheet`.
- **Type scale:** `text-display`…`text-caption`.
- **Easing and animations:** `ease-ios`, `animate-fade-up`, `animate-sheet-up`.

Style: minimal iOS/Apple look, mobile-first. The marble background (`public/marble-bg.webp`) stays on every page, admin included.

Sand rule: `brand-sand` only goes on `brand-dark`, or as a fill behind `brand-dark` text. Never use it as text on light or marble backgrounds.

## Safari / WebKit

The store admin works in **Safari on macOS**, and many shoppers use iPhone. Test and write for WebKit:

- **Never use a stretched-link overlay** (`after:absolute after:inset-0`) inside a `<tr>`. Safari ignores `position: relative` on table rows, so the overlay covers the whole page. For clickable rows, use `rowLinkProps(href)` from `admin/ui/rowLink.js` on the `<tr>`, and keep a real `<a>` in the row.
- Prefer `dvh` over `vh` on mobile layouts, and check Safari support before using newer CSS.

## Conventions

- Sizes are always shown uppercase. Format them with `formatProductSize` / `normalizeClothingSizeLabel`.
- `docs/` is gitignored and holds local design proposals only.
- The user commits and pushes themselves. Don't commit unless asked.

## Astro docs

<https://docs.astro.build>. These guides are relevant here: [routing](https://docs.astro.build/en/guides/routing/), [framework components](https://docs.astro.build/en/guides/framework-components/), [styling/Tailwind](https://docs.astro.build/en/guides/styling/).
