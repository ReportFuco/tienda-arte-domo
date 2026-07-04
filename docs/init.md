# Art Domo — Tienda Virtual

> Documento base del proyecto. Define la visión, el modelo de negocio, el alcance
> y la arquitectura técnica. Es la fuente de verdad de "qué construimos y por qué".
> Para la identidad visual, ver [`design/DESIGN.md`](./design/DESIGN.md).

---

## 1. Resumen

**Art Domo** es la tienda virtual de **Art Domo Diseño**, una PYME chilena de
artesanía en lana y fieltro liderada por **Mónica Guaiquiante**. La marca combina
oficio hecho a mano con una fuerte identidad ancestral andina/mapuche (ver el logo
del cóndor con círculos concéntricos).

La tienda cumple tres funciones:

1. **Vender al detalle** productos elaborados (hechos a mano) y productos
   importados/comprados.
2. **Dar salida al stock** de piezas ya fabricadas, para aumentar el flujo de
   ventas y **reducir la carga de trabajo manual de Mónica**.
3. **A futuro**, ofrecer un **portal de cursos** de tejido, fieltro y afines.

---

## 2. Propósito y objetivos de negocio

| # | Objetivo | Por qué importa | Cómo lo mide la tienda |
|---|----------|-----------------|------------------------|
| O1 | **Aumentar el flujo de ventas** de productos ya elaborados | Reduce el stock acumulado y libera capital | Nº de pedidos / mes, rotación de stock |
| O2 | **Bajar la dependencia del trabajo manual** | Evitar sobrecargar a Mónica; escalar sin fabricar más | % de ventas de productos importados vs. hechos a mano |
| O3 | **Profesionalizar la venta al detalle** | Pasar de venta informal (redes/WhatsApp) a canal propio | Conversión, ticket promedio |
| O4 | **Construir marca** en torno a la identidad ancestral | Diferenciación y valor percibido | Recurrencia, seguidores → clientes |
| O5 *(Fase 2)* | **Diversificar ingresos con cursos** | Monetizar el conocimiento, no solo el producto | Inscripciones, ingresos por cursos |

**Principio guía:** cada decisión de producto debería mover al menos uno de estos
objetivos. La estrella comercial son las piezas de mayor margen y menor esfuerzo
de fabricación (productos importados y stock existente), mientras que las piezas
insignia hechas a mano sostienen la marca.

---

## 3. Público objetivo

- **Cliente final (B2C):** personas que buscan regalos y decoración artesanal con
  identidad, de gama media. Sensibles a lo "hecho a mano" y a lo local/ancestral.
- **Nicho estrella:** amantes de las mascotas que quieren un **retrato de su animal
  en fieltro** (producto de alto valor emocional y diferenciación).
- **Aficionados a las manualidades:** compradores de **sets de lana**, insumos y,
  a futuro, alumnos de los **cursos**.

---

## 4. Líneas de producto (catálogo)

El catálogo se organiza en **categorías** con dos grandes orígenes que conviene
distinguir en el modelo de datos (afecta stock, márgenes y logística):

### 4.1 Hecho a mano (fabricación propia — Mónica)
- **Retratos de animales en fieltro** (producto insignia, por encargo o stock).
- Figuras y creaciones en fieltro y derivados.
- Tejidos y creaciones en lana.

### 4.2 Comprado / importado (reventa — foco de crecimiento)
- Sets de lana e insumos.
- Cuadros y decoración.
- Fundas para dispositivos electrónicos.
- Otros derivados y accesorios.

> **Distinción clave:** un producto "hecho a mano" puede requerir tiempo de
> producción y ser por encargo (stock limitado), mientras que un producto
> "importado" es reponible. El sistema debe modelar esta diferencia
> (origen, plazo de entrega, reponibilidad, márgenes).

---

## 5. Modelo de negocio y diferenciación

- **Diferenciación:** identidad ancestral andina/mapuche auténtica + producto
  hecho a mano + nicho emocional (retratos de mascotas).
- **Estrategia de stock:** priorizar en portada y campañas los productos que
  cumplen O1 y O2 (stock existente + importados de buen margen).
- **Canales actuales que la tienda debe integrar/reemplazar:** Instagram y
  Facebook (`@arte_domo`) y **WhatsApp** (+56 9 7378 6752) como canal de
  contacto/postventa.

---

## 6. Alcance del producto (MVP y fases)

### Fase 1 — Tienda (MVP) ✅ foco actual
Lo mínimo para vender de forma profesional:

- **Catálogo** con categorías, búsqueda y filtros (origen, categoría, precio).
- **Ficha de producto** con galería, variantes (color/tamaño), y distinción
  hecho a mano / importado.
- **Carrito** y **checkout**.
- **Pagos** (pasarela chilena — ver §8.4).
- **Despacho / retiro** (cotización básica y retiro en taller).
- **Panel de administración a medida** (`/admin`) simple y amigable, pensado para
  que **Mónica gestione productos, stock y pedidos sin ser experta en tecnología**
  (ver principios de UX del admin en §9.4 y en `DESIGN.md`).
- **Contenido de marca:** portada, "sobre nosotras", contacto/WhatsApp.

### Fase 2 — Cursos 🔜 documentado, no implementado aún
- Catálogo de cursos, inscripción y pago.
- Módulos, lecciones y material (video/PDF).
- Progreso del alumno.

### Fuera de alcance (por ahora)
- App móvil nativa (la web será responsive / mobile-first).
- Marketplace multivendedor.
- Facturación electrónica automática con SII (se evalúa en §8.5).

---

## 7. Requisitos no funcionales

- **Mobile-first y responsive:** la mayoría del tráfico vendrá de Instagram/móvil.
- **Rendimiento:** portada y fichas rápidas (imágenes optimizadas WebP/AVIF,
  lazy-load, Core Web Vitals sanos).
- **Accesibilidad:** contraste AA (4.5:1), navegación por teclado, `alt` en
  productos (ver reglas en `DESIGN.md`).
- **SEO:** URLs limpias, metadatos, Open Graph para compartir en redes.
- **Localización:** español de Chile (`es-CL`), moneda **CLP** (sin decimales),
  zona horaria `America/Santiago`.
- **Seguridad:** manejo seguro de datos de clientes y pagos (nunca almacenar
  datos sensibles de tarjeta; delegar en la pasarela).

---

## 8. Stack tecnológico

### 8.1 Backend — **FastAPI (async, type-first)**
Elegido por su naturaleza **asíncrona**, su modelo de **eventos** limpio y su
tipado moderno. Como el admin será **a medida** (§9.4), no se aprovecharía el
admin de Django, por lo que la mayor ventaja de Django no aplica a este proyecto.

- **FastAPI** como framework de la API (async).
- **Pydantic v2** para esquemas/validación → **simetría con Zod** en el frontend
  (mismo estilo de validación por esquemas en ambos lados).
- **SQLModel** (o SQLAlchemy 2.0 async) como ORM + **asyncpg**.
- **Alembic** para migraciones.
- **PostgreSQL** como base de datos.
- **Autenticación JWT** con roles (cliente / administradora), p. ej. con
  `fastapi-users` o implementación propia (`python-jose` + `passlib`/`argon2`).
- **Eventos y tareas en background:** empezar con `BackgroundTasks` de FastAPI y
  escalar a un broker (**Redis**) + worker (**ARQ** o Celery/Dramatiq) para
  eventos de dominio (pedido pagado → correo/WhatsApp, stock bajo → alerta).

### 8.2 Frontend — **Next.js (App Router) + React + TypeScript**
- **Next.js** con App Router (SSR/SSG para SEO y velocidad).
- **TypeScript** en todo el frontend.
- **Zod** para validación y tipado de datos en runtime (formularios y respuestas
  de API).
- **Tienda desacoplada:** el frontend consume la API de FastAPI (headless commerce).
- **Admin a medida integrado:** el panel de administración vive en el mismo
  frontend, bajo el área `/admin`, protegido por rol y reutilizando el design
  system (ver §9.4).

### 8.3 Infraestructura (propuesta inicial)
- **Backend:** contenedor Docker desplegable (Railway / Fly.io / VPS).
- **Frontend:** Vercel (encaja natural con Next.js).
- **Base de datos:** PostgreSQL administrado.
- **Redis:** cola de eventos/tareas en background (cuando se active el worker).
- **Medios (imágenes de productos):** almacenamiento de objetos (S3 compatible)
  o Cloudinary para optimización automática.

### 8.4 Pagos (Chile) — a definir en implementación
Opciones habituales para PYME chilena, en orden de prioridad sugerido:
1. **Webpay Plus (Transbank)** — estándar de facto, tarjetas de crédito/débito.
2. **Mercado Pago** — rápido de integrar, cuotas y billetera.
3. **Flow / Khipu** — agregadores con transferencia y múltiples medios.

> Se integrará **una** pasarela para el MVP (recomendado: Webpay o Mercado Pago),
> aislada en su propio módulo (`payments`) para poder cambiarla sin tocar el resto.

### 8.5 Logística y documentos (consideraciones)
- **Despacho:** integración futura con Chilexpress / Starken / Correos de Chile;
  en el MVP basta cotización simple + retiro en taller.
- **Boleta electrónica (SII):** evaluar en Fase 1.5 (manual o vía servicio como
  emisor electrónico). No bloquea el MVP.

---

## 9. Arquitectura modular

Principio transversal: **alta cohesión, bajo acoplamiento**. Cada dominio y cada
dependencia externa vive en su propio módulo, con una interfaz clara. Nada de
"todo mezclado".

### 9.1 Estructura de repositorio (monorepo)

```
tienda-arte-domo/
├── docs/                     # Documentación (este init.md + design/)
│   ├── init.md
│   └── design/DESIGN.md
├── backend/                  # Django + DRF
└── frontend/                 # Next.js + React + TS
```

### 9.2 Backend — módulos de FastAPI por dominio

Cada dominio de negocio es un **módulo** independiente y autocontenido. Dentro de
cada módulo se repite el mismo patrón por capas (router → service → repository →
models/schemas), lo que mantiene el código predecible y testeable:

```
backend/
├── app/
│   ├── main.py             # arranque de la app, montaje de routers
│   ├── core/               # config, seguridad (JWT), settings, dependencias comunes
│   ├── db/                 # sesión async, base declarativa, unit of work
│   ├── events/             # eventos de dominio + handlers (OrderPaid, StockLow, OrderShipped...)
│   ├── workers/            # tareas en background (ARQ/Celery) para los handlers pesados
│   └── modules/            # un módulo por dominio
│       ├── accounts/       # usuarios, auth (JWT), roles cliente/admin, perfiles
│       ├── catalog/        # productos, categorías, variantes, materiales, origen (hecho a mano/importado)
│       ├── inventory/      # stock, umbrales, reposición (soporta O1/O2 + evento StockLow)
│       ├── orders/         # carrito, pedidos, estados, historial
│       ├── payments/       # adaptador de pasarela (Webpay/Mercado Pago) — aislado y reemplazable
│       ├── shipping/       # despacho, retiro en taller, cotización
│       ├── admin/          # endpoints de administración (o reuso de módulos con permiso admin)
│       ├── cms/            # contenido de marca: portada, banners, "sobre nosotras"
│       └── courses/        # Fase 2 (esqueleto, sin activar en MVP)
├── alembic/                # migraciones
└── tests/
```

**Anatomía de un módulo** (ej. `catalog/`):
```
catalog/
├── router.py       # endpoints FastAPI (capa HTTP)
├── schemas.py      # Pydantic v2 (entrada/salida) — equivalen a los Zod del front
├── models.py       # SQLModel / SQLAlchemy (tablas)
├── service.py      # lógica de negocio (orquesta, emite eventos)
└── repository.py   # acceso a datos (queries), aislado del resto
```

**Reglas:**
- El **router** no habla con la base de datos directamente: pasa por `service` →
  `repository`. Las reglas de negocio viven en `service`, no en el endpoint.
- Las integraciones externas (pasarela de pago, despacho, storage) se encapsulan
  en un **adaptador**; el resto del código depende de la **interfaz**, no del
  proveedor. Cambiar de Webpay a Mercado Pago solo toca `payments/`.
- **Eventos de dominio:** acciones importantes emiten eventos (p. ej. `OrderPaid`)
  que los handlers procesan de forma async (descontar stock, enviar correo/WhatsApp,
  alertar stock bajo). Esto desacopla el flujo principal de los efectos secundarios.

### 9.3 Frontend — modular por *feature* y por dependencia

Next.js con **arquitectura por features** y el principio **"cada dependencia, su
módulo"**: ninguna librería de terceros se importa directamente en toda la app;
se envuelve en un adaptador tipado dentro de `lib/`, de modo que sea sustituible.

```
frontend/src/
├── app/                    # rutas (App Router)
│   ├── (tienda)/           # /, /tienda, /producto/[slug], /carrito, /checkout, /cuenta
│   └── admin/              # panel a medida para Mónica (protegido por rol)
├── features/               # módulos de dominio (UI + lógica + hooks + tipos)
│   ├── catalog/
│   ├── product/
│   ├── cart/
│   ├── checkout/
│   ├── account/
│   └── admin/              # gestión de productos, stock y pedidos (UX simple)
├── components/             # design system compartido (Button, Card, etc.) según DESIGN.md
├── lib/                    # UNA carpeta por dependencia/infra, envuelta y tipada
│   ├── http/               # cliente HTTP (fetch/axios) hacia la API FastAPI
│   ├── validation/         # esquemas Zod centralizados (una fuente de verdad de tipos)
│   ├── query/              # configuración de data-fetching (p. ej. TanStack Query)
│   ├── auth/               # sesión/JWT en el cliente
│   ├── payments/           # SDK de la pasarela envuelto
│   └── analytics/          # tracking envuelto
├── styles/                 # tokens de diseño (colores, tipografía) desde DESIGN.md
└── config/                 # env, constantes, rutas
```

**Reglas del frontend:**
- **Zod como frontera:** todo dato que entra (respuestas de API, formularios) se
  valida con un esquema Zod en `lib/validation`; los tipos de TypeScript se
  **derivan** de esos esquemas (`z.infer`). Una sola fuente de verdad.
- **Adaptadores, no imports directos:** un `feature` nunca importa `axios` o el
  SDK de pagos directamente; usa `lib/http` o `lib/payments`. Cambiar la librería
  no rompe los features.
- **Design system:** los componentes visuales viven en `components/` y consumen
  los tokens definidos en `DESIGN.md`. Nada de colores/tamaños "mágicos" sueltos.

### 9.4 Panel de administración a medida (para Mónica)

El admin es un **área del frontend** (`/admin`), no un proyecto aparte. Consume la
misma API con un usuario de rol *administradora*. Su prioridad es la **simplicidad**,
porque la usuaria no es experta en tecnología:

- **Lenguaje humano, en español, orientado a tareas:** "Agregar producto",
  "Pedidos nuevos", "Poco stock" — nada de jerga técnica.
- **Pocas pantallas, foco en lo diario:** (1) ver/gestionar **pedidos**,
  (2) agregar/editar **productos** con fotos, (3) ajustar **stock** con avisos de
  stock bajo, (4) contenido de portada.
- **Formularios guiados:** campos claros con ayuda, validación en el momento
  (Zod), autoguardado en formularios largos, y confirmación antes de acciones
  destructivas.
- **Botones grandes, alto contraste, mobile-friendly:** Mónica podría administrar
  desde el celular. Ver reglas de UX y accesibilidad en `DESIGN.md`.
- **Reutiliza el design system** de la tienda (mismos tokens y componentes), con
  una densidad de información algo mayor propia de un panel de gestión.

---

## 10. Roadmap por fases

| Fase | Entregable | Estado |
|------|-----------|--------|
| **0. Fundaciones** | Este doc + `DESIGN.md`, decisiones de stack | ✅ en curso |
| **1. MVP tienda** | Catálogo, ficha, carrito, checkout, 1 pasarela, admin a medida (stock/pedidos) | ⬜ siguiente |
| **1.5. Operación** | Despacho real, boleta/SII, analítica, SEO | ⬜ |
| **2. Cursos** | Catálogo de cursos, inscripción, lecciones, progreso | ⬜ |

---

## 11. Datos de la marca (referencia)

- **Nombre comercial:** Art Domo Diseño
- **Titular:** Mónica Guaiquiante
- **Redes:** Instagram / Facebook → `@arte_domo`
- **WhatsApp / contacto:** +56 9 7378 6752
- **Origen de marca:** Chile — identidad andina/mapuche
- **Logo y guía visual:** ver [`design/DESIGN.md`](./design/DESIGN.md)
