# Art Domo — Guía de Diseño (Design System)

> Fuente de verdad de la identidad visual y las reglas de UX de la tienda **Art Domo**.
> Complementa a [`../init.md`](../init.md). Los tokens definidos aquí son los que
> el frontend debe consumir (`frontend/src/styles/`); nada de colores o tamaños
> "mágicos" sueltos en los componentes.

---

## 1. Esencia de la marca

**Art Domo Diseño** es artesanía en lana y fieltro hecha a mano en Chile, con una
identidad **ancestral andina/mapuche** (el logo es un cóndor/ave estilizada con
círculos concéntricos). El diseño debe transmitir:

| Atributo | Se ve/siente como… | Se evita… |
|----------|--------------------|-----------|
| **Hecho a mano** | Texturas de lana/fieltro, imperfección cálida | Frío, corporativo, plástico |
| **Ancestral / con raíces** | Iconografía andina, tonos de tierra y tintes naturales | Étnico caricaturesco o de cliché |
| **Cálido y cercano** | Colores tibios, tipografía con carácter | Neón, alto brillo, tecnológico agresivo |
| **Cuidado / con oficio** | Espacio en blanco, jerarquía clara, fotografía real | Recargado, desordenado |

**Palabras clave del estilo:** *artesanal · ancestral · cálido · natural · orgánico · honesto.*

### 1.1 Dirección visual: shop-first (referencia Nike.cl)

A partir de la v1 del mock, la tienda pivota a un layout **shop-first**: mucho
más blanco, mucho menos texto, el producto como protagonista. La referencia es
la limpieza de **nike.cl** (fondo blanco, un solo color de acento, tipografía
grande y con peso, grilla de producto dominante, casi sin párrafos) —
**no** su identidad deportiva, sino su disciplina de layout.

Esto no reemplaza la identidad andina/artesanal de §1: la **reenfoca**. El
cóndor y los tintes naturales pasan de ser "todo el fondo" a ser el **acento**
que distingue a Art Domo en un layout blanco y disciplinado.

- **Fondo:** blanco/casi blanco, no el crema de lana cruda como base de página.
- **Un solo acento de marca visible por pantalla:** `brand/tierra` (§3.2). Los
  tintes andinos (`cochinilla`, `añil`, `paja`, `musgo`) quedan como **motivo
  cultural puntual** en el ícono/isotipo, no como color funcional de UI.
- **Menos copy, más imagen/producto:** eyebrow corto + titular corto + un CTA.
  Nada de párrafos largos en el home; el storytelling de marca se mueve a una
  página "Nosotras" aparte.
- **Tipografía con más peso y tamaño** (`Exaggerated Minimalism`): titulares
  grandes, alto contraste, mucho aire alrededor.

### 1.2 Firma de marca: taller editorial

La experiencia mezcla la claridad de una tienda con la intimidad de entrar al
taller. La regla es **producto primero, oficio siempre visible**: una fotografía
editorial real y táctil abre la página; una franja breve de compromisos explica
por qué la pieza importa antes de mostrar el catálogo.

- **Hero:** es la única franja café cuero y deja ver la sección siguiente en
  desktop. Titular de máximo dos líneas, foto circular del taller y un único
  CTA. Un trazo de rama en `tierra-claro` funciona como detalle de oficio, sin
  competir con la foto.
- **Franja de confianza:** inmediatamente bajo el hero: tres pruebas cortas
  con icono lineal — *Hecho a mano*, *Materiales nobles*, *Envíos a todo Chile*.
  Es información de servicio, no una segunda zona de venta.
- **Redes sociales:** Instagram y Facebook viven como iconos pequeños en el
  extremo derecho del header, separados visualmente de las utilidades. Son
  enlaces externos con `aria-label`; en móvil pasan al menú o footer para no
  saturar la barra.
- **Motivo ornamental:** un detalle de líneas orgánicas o del cóndor puede
  acompañar fotografía y hero a baja opacidad; nunca reemplaza la navegación,
  ni invade tarjetas de producto.

---

## 2. El logo

**Descripción:** ave estilizada (cóndor andino) vista de frente, con **círculos
concéntricos** en el pecho y la cabeza, sobre lettering hecho a mano "Art Domo" y
la palabra "Diseño" en cursiva. Monocromo negro sobre fondo claro.

**Significado a preservar:** los círculos concéntricos y la simetría del ave son el
"alma" de la marca; su motivo puede reutilizarse como recurso gráfico (ver §7).

### Reglas de uso
- **Versiones:** negativo (negro sobre claro) y positivo invertido (claro sobre
  negro/tierra). Preparar una versión **solo-ícono** (el ave) para favicon,
  avatar y espacios pequeños.
- **Área de resguardo:** dejar alrededor del logo un margen mínimo igual a la altura
  de la letra "A" de "Art".
- **Tamaño mínimo:** el logo completo no baja de ~120 px de ancho; bajo eso, usar el
  ícono solo.
- **Fondos:** usar sobre Crema/Vellón o sobre color de marca sólido con contraste
  suficiente. Evitar fondos con textura fuerte o baja legibilidad.
- **Prohibido:** deformar proporciones, rotar, aplicar sombras/degradados, recolorear
  con colores fuera de la paleta, o poner el ícono sobre fondos de bajo contraste.
- **No** recrear ni "mejorar" el lettering: es un activo hecho a mano; usarlo como
  imagen, no como fuente.

---

## 3. Color

**Tercera iteración (post-mock v2):** el acento funcional pasa de un naranjo
saturado a un **café/terracota terroso**, con **musgo** como segundo acento
estrictamente decorativo. Motivo: el naranjo leía "genérico shop", no
"artesanía andina hecha a mano"; el café/terracota conecta con la tierra, los
tintes naturales y la lana cruda sin caer en los tonos turbios que motivaron
el abandono de la paleta multi-hue de la v1. El blanco se mantiene como fondo
dominante — eso no cambia.

La paleta funcional de la UI es **blanco / negro / tierra**, con **musgo**
reservado a usos decorativos puntuales (marcos de fotografía, motivos
gráficos) — nunca en botones, precios ni badges, para no romper la regla de
un único acento funcional por pantalla (`color-not-only`).

Todos los pares texto/fondo cumplen **WCAG AA (4.5:1)** para texto normal; los
usos decorativos se marcan como tales.

### 3.1 Neutrales (base — blanco y negro)

| Token | Hex | Uso |
|-------|-----|-----|
| `neutral/negro` | `#111110` | Texto principal, titulares (negro neutro, no marrón) |
| `neutral/gris-oscuro` | `#4A4A47` | Texto secundario |
| `neutral/gris` | `#87857F` | **Decorativo/iconografía grande only** — sobre blanco da ~3.7:1, **no** cumple AA para texto (ver `neutral/gris-texto`) |
| `neutral/gris-texto` | `#6B6B66` | Texto atenuado, placeholders — reemplaza a `neutral/gris` en cualquier uso textual (~5.35:1 sobre blanco) |
| `neutral/borde` | `#E6E6E1` | Bordes, separadores, líneas de grilla |
| `neutral/blanco` | `#FFFFFF` | **Fondo principal** de página |
| `neutral/superficie` | `#F6F6F3` | Superficies alternas sutiles (cards, franjas) — neutro, no tostado |
| `neutral/superficie-fuerte` | `#ECECE7` | Hover de superficies (íconos, botones), un paso más marcado que `superficie` |

### 3.2 Color de marca (tierra — único acento funcional)

| Token | Hex | Uso |
|-------|-----|-----|
| `brand/tierra` | `#9A3412` | **Único acento funcional**: fondo de CTA primario, precios destacados, indicadores activos, texto de marca sobre blanco (ya cumple AA por sí solo, ~7.3:1) |
| `brand/tierra-oscuro` | `#7C2D12` | Hover del botón primario |
| `brand/tierra-claro` | `#E2946B` | Variante para modo oscuro (más luminosa sobre fondo negro, ~8:1) |

> Regla shop-first: **un solo color vivo funcional por pantalla.** El tierra es
> el único que puede llenar un fondo (botón, CTA); todo lo demás es blanco,
> negro o grises. Si se necesita distinguir "hecho a mano" vs. "traído para ti",
> se hace con **texto/ícono**, no con un segundo color (`color-not-only`).

### 3.2b Acento decorativo (musgo — solo ornamental)

| Token | Hex | Uso |
|-------|-----|-----|
| `accent/musgo` | `#5C6B47` | **Decorativo únicamente**: marcos de fotografía de identidad (anillo secundario junto a `tierra`), motivos gráficos puntuales |
| `accent/musgo-claro` | `#8FA37A` | Variante para modo oscuro |

> El musgo aporta la nota "natural" (lana, plantas del taller) sin competir con
> el tierra como color funcional. No se usa en botones, precios, badges de
> estado ni chips — solo en composiciones fotográficas/gráficas (ver §7).

### 3.3 Colores semánticos (estado)

Deliberadamente en otras familias de matiz para no confundirse con el tierra
de marca:

| Token | Hex | Uso |
|-------|-----|-----|
| `state/success` | `#15803D` | Confirmaciones (pago ok, pedido enviado) |
| `state/warning` | `#A16207` | Avisos, **stock bajo** en el admin (ámbar, no tierra de marca) |
| `state/error` | `#B91C1C` | Errores, acciones destructivas |
| `state/info` | `#1D4ED8` | Información neutra |

> Regla de accesibilidad: el color **nunca** es el único indicador. Estados y
> categorías siempre acompañan de ícono y/o texto (`color-not-only`).

### 3.4 Modo oscuro

**No invertir** colores; usar negro/blanco reales, no tonos apagados:
- Fondo: `#0B0B0A` (negro neutro) · Superficie: `#181816` · Superficie fuerte: `#221F1B`.
- Texto: `#F5F4F1` · Texto atenuado: `#A6A49D` · Borde: `#2B2A27`.
- Primario: `brand/tierra-claro` (`#E2946B`), más luminoso para mantener
  contraste sobre negro.
- Verificar contraste de forma independiente del modo claro — el bug de la v1
  fue justo no revisar cómo se veían los tintes tierra sobre fondo oscuro.

### 3.5 Tokens semánticos (cómo se consumen)

Los componentes usan **roles**, no hex directos:

```
--color-bg            → neutral/blanco
--color-surface       → neutral/superficie
--color-text          → neutral/negro
--color-text-muted    → neutral/gris-texto
--color-primary       → brand/tierra
--color-primary-hover → brand/tierra-oscuro
--color-on-primary    → neutral/blanco   (texto sobre botón tierra)
--color-border        → neutral/borde
--color-accent-deco   → accent/musgo    (solo composiciones fotográficas/gráficas)
```

---

## 4. Tipografía

Emparejamiento cálido y con carácter, pero legible. Tres roles bien delimitados:

| Rol | Fuente | Uso |
|-----|--------|-----|
| **Display / Títulos** | **Fraunces** (serif suave, variable, con carácter artesanal) | H1–H3, nombres de producto destacados, titulares |
| **Cuerpo / UI** | **Inter** (o *Instrument Sans*) — humanista, muy legible | Párrafos, botones, formularios, tablas del admin |
| **Acento manuscrito** | **Caveat** (evoca la cursiva "Diseño" y la firma de Mónica) | *Solo* frases decorativas breves (lemas, sellos "hecho a mano"). **Nunca** en texto funcional, botones ni datos |

> Todas son Google Fonts (cargar con `font-display: swap`, solo los pesos usados).
> Fraunces aporta la calidez "hecha a mano" del logo sin sacrificar legibilidad;
> Inter garantiza accesibilidad en cuerpo y en el admin.

### Escala tipográfica (base 16px, line-height cuerpo 1.5–1.6)

| Token | Tamaño | Uso |
|-------|--------|-----|
| `text-xs` | 12px | Metadatos, notas legales |
| `text-sm` | 14px | Texto secundario, etiquetas |
| `text-base` | 16px | **Cuerpo** (mínimo en móvil, evita zoom en iOS) |
| `text-lg` | 18px | Texto destacado, subtítulos |
| `text-xl` | 24px | H3 |
| `text-2xl` | 32px | H2 |
| `text-3xl` | 40px | H1 |
| `text-hero` | 48–56px | Titular de portada (fluido con `clamp`) |

**Reglas:** jerarquía por peso (títulos 600–700, cuerpo 400, etiquetas 500);
medida de línea 60–75 caracteres en desktop, 35–60 en móvil; **precios con cifras
tabulares** para que no "bailen" en listas y carrito.

---

## 5. Layout, espaciado y forma

- **Sistema de espaciado 4/8px:** `4 · 8 · 12 · 16 · 24 · 32 · 48 · 64`.
- **Mobile-first.** Breakpoints: `375 / 768 / 1024 / 1440`. Sin scroll horizontal.
- **Ancho de contenido:** máx. ~1200–1280px centrado en desktop.
- **Radios (bordes suaves, artesanales pero no infantiles):**
  `radius-sm 6px · radius-md 10px · radius-lg 16px · radius-full` (pills/avatars).
- **Sombras:** suaves y **tintadas en cálido** (basadas en `carbon`, baja opacidad),
  elevación baja y consistente. Nada de sombras duras o negras puras.
  - `shadow-sm`: `0 1px 2px rgba(32,28,25,.06)`
  - `shadow-md`: `0 4px 12px rgba(32,28,25,.08)`
  - `shadow-lg`: `0 12px 28px rgba(32,28,25,.10)`

---

## 6. Componentes (principios)

- **Botones:**
  - *Primario* → fondo `tierra`, texto `blanco`, hover `tierra-oscuro`.
  - *Secundario* → contorno `negro` sobre fondo blanco (negro sobre blanco, sin
    un segundo color de marca).
  - *Terciario/texto* → sin fondo, subrayado en hover.
  - Un solo **CTA primario por pantalla**; el resto, subordinado.
  - Altura mínima táctil **44px**; feedback de "pressed" y estado de carga en
    acciones asíncronas.
- **Cards de producto (shop-first):** la **imagen manda** — ocupa la mayor parte
  de la card, `aspect-ratio` reservado (evita saltos de layout), fondo **neutro**
  (`superficie`), sin llenar la card de color. Debajo, **solo** nombre + precio
  (sin descripciones largas); el origen (`Hecho a mano` / `Traído para ti`) se
  indica con **texto/ícono pequeño**, no con un punto de color. Sin sombra por
  defecto; solo al hacer hover (`shadow-md` + elevación sutil).
- **Chips de filtro:** píldora con borde `borde`, texto `gris-oscuro`; el chip
  activo invierte a fondo `negro` + texto `blanco` (no tierra — el tierra se
  reserva para la acción de compra, no para el estado de filtro).
- **Formularios:** label visible siempre (no solo placeholder), validación en
  `blur` con Zod, error **debajo** del campo con ícono + texto, teclado semántico
  en móvil (`email`, `tel`, `number`), estados disabled claros.
- **Iconografía:** set único de líneas (p. ej. **Lucide**), grosor de trazo
  consistente (1.5–2px). **Nunca emojis como íconos.**

---

## 7. Recurso gráfico y fotografía

- **Motivo del logo:** los **círculos concéntricos** y grecas/líneas simples
  inspiradas en el ave pueden usarse como **separadores, bordes o texturas de
  fondo sutiles** (baja opacidad, decorativos). No competir con el contenido.
- **Patrones andinos:** usar con mesura y respeto; como acento, no como relleno.
- **Fotografía real del taller (identidad, no catálogo):** las fotos de
  Mónica en su taller/estante (luz cálida, materiales reales, piezas en
  contexto) se usan para **transmitir marca** — hero, franjas editoriales,
  "Nosotras" — enmarcadas con el motivo de círculos concéntricos (anillo
  `tierra` + `musgo`, ver §3.2b). **No se usan como foto de un producto
  específico con precio**: mezclar una foto de ambiente con un precio implica
  que ese es el producto exacto en venta, lo cual es engañoso si no lo es.
- **Fotografía de producto (catálogo):** foto del ítem individual tal como se
  vende, no de ambiente. Luz natural cálida, fondos de materiales reales
  (madera, lino, lana), macros de textura del fieltro. Coherente, no de stock
  genérico. Optimizada (WebP/AVIF) con `alt` descriptivo. Hasta contar con
  fotografía de producto real, las cards usan el motivo abstracto de círculos
  como placeholder — no fotos de identidad.

---

## 8. Tono y voz

- **Idioma:** español de Chile (`es-CL`), cercano y cálido pero cuidado.
- **Voz:** primera persona desde el taller ("hecho a mano por Mónica", "nuestro
  taller"). Orgullo del oficio y de las raíces, sin solemnidad.
- **Microcopy:** claro y humano. Preferir "Agregar al carro" antes que tecnicismos;
  errores que explican **causa + cómo resolver**, no "Entrada inválida".
- **Home shop-first = menos palabras:** en el home, cada sección se limita a un
  eyebrow corto + un titular corto (máx. ~8 palabras) +, cuando corresponda, un
  CTA. El storytelling largo de marca (§7, la voz de Mónica) se reserva para una
  página "Nosotras"/"Nuestro taller" aparte, no para el home.

---

## 9. Accesibilidad (no negociable)

- Contraste **AA (4.5:1)** en texto; **3:1** en elementos gráficos grandes.
- **Foco visible** en todo elemento interactivo (anillo 2–4px, no removerlo).
- Navegación **por teclado** completa; orden de tabulación = orden visual.
- `alt` descriptivo en imágenes de producto; `aria-label` en botones de solo ícono.
- El **color no es el único indicador** (siempre ícono/texto de apoyo).
- Respetar `prefers-reduced-motion`; animaciones 150–300ms, `ease-out` al entrar.
- Cuerpo mínimo **16px** en móvil; soportar escalado de texto del sistema.

---

## 10. Notas específicas del panel de administración (Mónica)

El admin comparte estos tokens, con foco extra en **claridad y baja fricción**
(la usuaria no es experta en tecnología):

- **Mayor tamaño de toque y de texto**, botones grandes y etiquetados con palabras
  (ícono **+** texto, nunca ícono solo).
- **Alto contraste** y jerarquía muy marcada; una acción primaria por pantalla.
- **Confirmación** antes de borrar/acciones destructivas; opción de **deshacer**.
- **Autoguardado** en formularios largos; validación amable en el momento.
- Señalización clara de **stock bajo** (color `warning` + ícono + texto).
- Lenguaje orientado a tareas del día a día; nada de jerga técnica.

---

## 11. Referencia rápida (marca)

- **Nombre:** Art Domo Diseño · **Titular:** Mónica Guaiquiante
- **Redes:** `@arte_domo` (Instagram / Facebook) · **WhatsApp:** +56 9 7378 6752
- **Logo original:** [`../assets/img/logo artdomo.jpeg`](../assets/img/logo%20artdomo.jpeg)

> Pendiente de producir: versión vectorial (SVG) del logo, variante solo-ícono,
> favicon y versiones en negativo. Recomendado antes de arrancar el frontend.
