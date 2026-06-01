# 📄 Documentación — Gravity Store

> **Versión:** 1.0.0
> **Última actualización:** Mayo 2026
> **Stack:** HTML · CSS Vanilla · JavaScript (ES Modules) · Vite 6
> **Tipo de proyecto:** Proyecto universitario — Tienda en línea de componentes de PC

---

## Tabla de Contenidos

1. [Descripción General](#1-descripción-general)
2. [Arquitectura del Proyecto](#2-arquitectura-del-proyecto)
3. [Estructura de Archivos](#3-estructura-de-archivos)
4. [Instalación y Ejecución](#4-instalación-y-ejecución)
5. [Sistema de Enrutamiento (SPA Router)](#5-sistema-de-enrutamiento-spa-router)
6. [Gestión de Estado (Store)](#6-gestión-de-estado-store)
7. [Componentes](#7-componentes)
   - 7.1 [Navbar](#71-navbar)
   - 7.2 [CartDrawer](#72-cartdrawer)
   - 7.3 [Footer](#73-footer)
   - 7.4 [Chatbot](#74-chatbot)
   - 7.5 [VisitBanner](#75-visitbanner)
8. [Páginas](#8-páginas)
   - 8.1 [Home](#81-home)
   - 8.2 [Products](#82-products)
   - 8.3 [ProductDetail](#83-productdetail)
   - 8.4 [Checkout](#84-checkout)
   - 8.5 [Páginas Estáticas](#85-páginas-estáticas)
9. [Base de Datos de Productos](#9-base-de-datos-de-productos)
10. [Utilidades (Helpers)](#10-utilidades-helpers)
11. [Sistema de Iconos](#11-sistema-de-iconos)
12. [Sistema de Diseño (CSS)](#12-sistema-de-diseño-css)
    - 12.1 [Design Tokens / Variables](#121-design-tokens--variables)
    - 12.2 [Temas (Dark / Light)](#122-temas-dark--light)
    - 12.3 [Hojas de Estilo](#123-hojas-de-estilo)
13. [Imágenes y Assets](#13-imágenes-y-assets)
14. [Configuración de Vite](#14-configuración-de-vite)
15. [SEO y Metadatos](#15-seo-y-metadatos)
16. [Guía de Contribución](#16-guía-de-contribución)
17. [Roadmap y Mejoras Futuras](#17-roadmap-y-mejoras-futuras)

---

## 1. Descripción General

**Gravity Store** es una tienda en línea tipo Single Page Application (SPA) especializada en la venta de componentes y periféricos de PC gaming y profesional en México. El proyecto está orientado al mercado mexicano, con precios en MXN y soporte para idioma español.

### Características principales

| Característica | Descripción |
|---|---|
| **SPA con hash routing** | Navegación sin recarga de página |
| **Carrito de compras** | Persistente en `localStorage` |
| **Tema Dark/Light** | Cambio dinámico |
| **Catálogo de 28 productos** | En 14 categorías con imágenes reales |
| **Sistema de búsqueda** | Filtrado en tiempo real |
| **Chatbot integrado** | Asistente virtual con respuestas predefinidas |
| **Contador de visitas** | Banner de simulación de tráfico |
| **Checkout completo** | Formulario de envío, métodos de pago, confirmación |
| **Diseño responsive** | Adaptado a móvil, tablet y escritorio |
| **Sin frameworks JS** | 100% Vanilla JavaScript con ES Modules |

---

## 2. Arquitectura del Proyecto

El proyecto sigue una arquitectura **SPA basada en componentes** sin dependencias de frameworks JavaScript. Toda la lógica se organiza en módulos ES nativos.

```
┌──────────────────────────────────────────────────────┐
│                    index.html                         │
│    (Shell: header, banners, cart, main, footer, etc.) │
└────────────────┬─────────────────────────────────────┘
                 │
                 ▼
        ┌────────────────┐
        │    main.js     │   ← Punto de entrada
        │  (Bootstrap)   │
        └───┬──────┬─────┘
            │      │
     ┌──────▼──┐ ┌─▼────────────┐
     │  CSS    │ │  JavaScript  │
     │ Imports │ │   Modules    │
     └─────────┘ └──────┬───────┘
                        │
        ┌───────────────┼───────────────┐
        ▼               ▼               ▼
   ┌─────────┐   ┌───────────┐   ┌───────────┐
   │  Utils  │   │Components │   │   Pages   │
   │         │   │           │   │           │
   │ store   │   │ Navbar    │   │ Home      │
   │ router  │   │ CartDrawer│   │ Products  │
   │ helpers │   │ Footer    │   │ Detail    │
   │ icons   │   │ Chatbot   │   │ Checkout  │
   │         │   │ Banner    │   │ Static    │
   └────┬────┘   └───────────┘   └───────────┘
        │
        ▼
   ┌─────────┐
   │  Data   │
   │products │
   └─────────┘
```

---

## 3. Estructura de Archivos

```
Gravity-Store/
├── index.html                    # HTML shell principal (22 líneas)
├── package.json                  # Configuración npm (Vite 6)
├── vite.config.js                # Configuración de Vite
│
├── public/
│   └── images/                   # 28 imágenes de productos (.png/.webp)
│       ├── AMD Ryzen 9 7950X.png
│       ├── NVIDIA RTX 4080 Super.png
│       ├── Samsung 990 Pro 2TB NVMe.webp
│       └── ... (28 archivos en total)
│
├── src/
│   ├── main.js                   # Bootstrap: imports, rutas, shell
│   │
│   ├── css/
│   │   ├── variables.css         # Design tokens, fuentes, temas
│   │   ├── base.css              # Reset, tipografía, utilidades base
│   │   ├── components.css        # Estilos de componentes reutilizables
│   │   └── pages.css             # Estilos específicos de páginas
│   │
│   └── js/
│       ├── components/
│       │   ├── Navbar.js         # Barra de navegación + búsqueda
│       │   ├── CartDrawer.js     # Cajón lateral del carrito
│       │   ├── Footer.js         # Pie de página
│       │   ├── Chatbot.js        # Asistente virtual (rule-based)
│       │   └── VisitBanner.js    # Banner de visitas en vivo
│       │
│       ├── pages/
│       │   ├── Home.js           # Página principal (hero, featured, cats)
│       │   ├── Products.js       # Catálogo + filtros + categorías
│       │   ├── ProductDetail.js  # Detalle de producto + reviews
│       │   ├── Checkout.js       # Proceso de pago + confirmación
│       │   └── StaticPages.js    # About, Misión, Visión, FAQ, Contacto...
│       │
│       ├── data/
│       │   └── products.js       # Base de datos: categorías + productos
│       │
│       └── utils/
│           ├── store.js          # Estado global (carrito + tema)
│           ├── router.js         # SPA hash router con parámetros
│           ├── helpers.js        # formatPrice, renderStars, toast, etc.
│           └── icons.js          # Biblioteca de íconos SVG (Lucide-style)
│
└── design-system/
    └── gravity-store/
        ├── MASTER.md             # Especificación del sistema de diseño
        └── pages/                # Documentación por página
```

---

## 4. Instalación y Ejecución

### Requisitos previos

- **Node.js** v18 o superior
- **npm** v9 o superior

### Comandos disponibles

| Comando | Descripción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo en `http://localhost:3000` (abre automáticamente el navegador) |

### Dependencias

El proyecto tiene una sola dependencia de desarrollo:

```json
{
  "devDependencies": {
    "vite": "^6.0.0"
  }
}
```

> **Nota:** No se utilizan frameworks, librerías de UI, ni dependencias de producción. Todo el código es Vanilla JavaScript.

---

## 5. Sistema de Enrutamiento (SPA Router)

**Archivo:** `src/js/utils/router.js`

El proyecto implementa un **hash-based SPA router** personalizado que maneja toda la navegación del lado del cliente sin recargar la página.

### API del Router

| Función | Descripción |
|---|---|
| `route(path, handler)` | Registra una ruta con su función renderizadora |
| `navigate(path)` | Navega a una ruta (cambia `window.location.hash`) |
| `getParams()` | Obtiene los segmentos de la URL actual como array |
| `startRouter()` | Inicia el listener de `hashchange` y resuelve la ruta inicial |

### Rutas registradas

| Ruta | Handler | Descripción |
|---|---|---|
| `/` | `renderHome` | Página principal |
| `/products` | `renderProducts` | Catálogo con filtros |
| `/categories` | `renderCategories` | Grid de categorías |
| `/category/:id` | `renderCategoryPage` | Productos por categoría |
| `/product/:id` | `renderProductDetail` | Detalle de producto |
| `/checkout` | `renderCheckout` | Proceso de pago |
| `/about` | `renderAbout` | Sobre nosotros |
| `/mission` | `renderMission` | Misión |
| `/vision` | `renderVision` | Visión |
| `/faq` | `renderFAQ` | Preguntas frecuentes |
| `/contact` | `renderContact` | Formulario de contacto |
| `/privacy` | `renderPrivacy` | Aviso de privacidad |
| `/terms` | `renderTerms` | Términos y condiciones |

### Características del Router

- **Rutas exactas:** Coincidencia directa (ej: `/products`)
- **Rutas con parámetros:** Pattern matching con prefijo `:` (ej: `/product/:id`)
- **Cleanup automático:** Si un handler retorna una función, se ejecuta al abandonar la ruta
- **Fallback 404:** Redirige a la ruta raíz `/` si no hay coincidencia
- **Scroll reset:** Automáticamente hace scroll al inicio al navegar

### Ejemplo de flujo

```
URL: #/product/3
  ↓ hashchange event
  ↓ resolve()
  ↓ Coincide con patrón /product/:id
  ↓ Extrae params = { id: "3" }
  ↓ Ejecuta renderProductDetail({ id: "3" })
  ↓ Scroll al inicio
```

---

## 6. Gestión de Estado (Store)

**Archivo:** `src/js/utils/store.js`

El store implementa un patrón **reactivo tipo pub/sub** con persistencia en `localStorage`.

### Estructura del estado

```javascript
{
  cart: [                     // Array de items en el carrito
    { id, name, price, image, qty, stock }
  ],
  theme: 'dark' | 'light'    // Tema visual activo
}
```

### API del Store

#### Carrito

| Método | Parámetros | Descripción |
|---|---|---|
| `addToCart(product, qty)` | Objeto producto, cantidad (default: 1) | Agrega producto o incrementa cantidad (máx: stock) |
| `removeFromCart(id)` | ID numérico | Elimina un producto del carrito |
| `updateQty(id, qty)` | ID, nueva cantidad | Actualiza cantidad (mín: 1, máx: stock) |
| `clearCart()` | — | Vacía el carrito completamente |
| `getCartTotal()` | — | Retorna el total en MXN |
| `getCartCount()` | — | Retorna la cantidad total de items |

#### Tema

| Método | Descripción |
|---|---|
| `toggleTheme()` | Alterna entre dark y light, persiste y notifica |
| `applyTheme()` | Aplica el tema guardado al atributo `data-theme` del HTML |

#### Reactividad

| Método | Descripción |
|---|---|
| `subscribe(fn)` | Registra un listener que se ejecuta cuando cambia el estado. Retorna una función para des-suscribirse. |

### Persistencia

- **Carrito:** `localStorage.gravity_cart` (JSON serializado)
- **Tema:** `localStorage.gravity_theme` (string)

### Diagrama de flujo de reactividad

```
store.addToCart(producto)
    ↓
Actualiza store.cart[]
    ↓
store._persist()
    ↓
localStorage.setItem('gravity_cart', JSON.stringify(cart))
    ↓
store._notify()
    ↓
Ejecuta todos los listeners suscritos
    ↓
CartDrawer.update() ← re-renderiza el carrito
Navbar.updateCount() ← actualiza el badge del carrito
```

---

## 7. Componentes

Los componentes son funciones que renderizan HTML directamente en elementos del DOM definidos en `index.html`. Se renderizan una sola vez al inicio (shell) y se actualizan vía suscripción al store.

### 7.1 Navbar

**Archivo:** `src/js/components/Navbar.js`
**Elemento DOM:** `<header id="main-nav">`
**Exporta:** `renderNav()`

#### Funcionalidades

| Característica | Implementación |
|---|---|
| **Logo** | Enlace a Home con marca "GRAVITY." |
| **Links de navegación** | Inicio, Productos, Categorías, Nosotros, FAQ, Contacto |
| **Barra de búsqueda** | Input con debounce (400ms) que navega a `/products?q=...` |
| **Toggle de tema** | Ícono sol/luna que alterna dark/light |
| **Botón de carrito** | Ícono con badge de conteo reactivo |
| **Menú móvil** | Toggle hamburguesa para navegación responsive |
| **Link activo** | Clase `nav__link--active` según hash actual |

#### Dependencias

- `icons.js` — Íconos SVG
- `store.js` — Estado del carrito y tema
- `router.js` — Función `navigate()`
- `helpers.js` — Función `debounce()`

---

### 7.2 CartDrawer

**Archivo:** `src/js/components/CartDrawer.js`
**Elementos DOM:** `<div id="cart-overlay">` + `<div id="cart-drawer">`
**Exporta:** `renderCartDrawer()`

#### Funcionalidades

- **Vista vacía:** Mensaje "Tu carrito está vacío" + botón "Explorar Productos"
- **Lista de items:** Imagen, nombre, precio, controles de cantidad (+/-), botón eliminar
- **Footer:** Total, botón "Proceder al Pago", botón "Vaciar Carrito"
- **Overlay:** Cierre al hacer clic fuera del drawer
- **Reactivo:** Se re-renderiza automáticamente al cambiar el store

#### Flujo del carrito

```
[Abrir] → Click en ícono carrito → Toggle clases CSS --open
[Item +] → store.updateQty(id, qty+1) → re-render
[Item -] → qty > 1 ? updateQty : removeFromCart → re-render
[Eliminar] → store.removeFromCart(id) → re-render
[Checkout] → closeCart() + navigate('/checkout')
[Vaciar] → store.clearCart() → re-render
```

---

### 7.3 Footer

**Archivo:** `src/js/components/Footer.js`
**Elemento DOM:** `<footer id="main-footer">`
**Exporta:** `renderFooter()`

#### Secciones

| Columna | Contenido |
|---|---|
| **Marca** | Logo GRAVITY. + descripción + redes sociales (Facebook, Instagram, YouTube, X) |
| **Navegación** | Inicio, Productos, Categorías, Sobre Nosotros, FAQ |
| **Soporte** | Contacto, Preguntas Frecuentes, Misión y Visión |
| **Legal** | Aviso de Privacidad, Términos y Condiciones |
| **Bottom** | Copyright dinámico con año actual |

---

### 7.4 Chatbot

**Archivo:** `src/js/components/Chatbot.js`
**Elemento DOM:** `<div id="chatbot-container">`
**Exporta:** `renderChatbot()`

#### Funcionamiento

El chatbot usa un sistema **rule-based** con coincidencia de patrones (pattern matching) para responder preguntas frecuentes.

#### Temas disponibles

| Tema | Patrones (ejemplos) | Ejemplo de respuesta |
|---|---|---|
| Saludo | hola, hey, buenas, hi, hello | "¡Hola! 👋 Soy el asistente virtual de Gravity..." |
| Productos | producto, catálogo, qué venden | "Tenemos procesadores, tarjetas gráficas..." |
| Envío | envío, entrega, cuánto tarda | "Envíos a toda la República Mexicana. 3-5 días hábiles..." |
| Pago | pago, tarjeta, paypal, efectivo | "Aceptamos pagos en efectivo (OXXO) y PayPal..." |
| Devolución | devolución, garantía, reembolso | "30 días para devoluciones..." |
| Contacto | contacto, teléfono, correo, email | "contacto@gravity.mx, +52 (33) 1234-5678..." |
| Precio | precio, descuento, oferta | "Precios en MXN. Descuentos frecuentes..." |
| Horario | horario, abierto, disponible | "Lunes a Viernes 9:00 AM - 6:00 PM" |

#### Normalización

Los mensajes del usuario se normalizan antes de comparar:

1. Conversión a minúsculas
2. Remoción de acentos (NFD + regex diacríticos)

#### Respuesta por defecto

Si ningún patrón coincide, muestra un mensaje genérico listando los temas disponibles.

---

### 7.5 VisitBanner

**Archivo:** `src/js/components/VisitBanner.js`
**Elemento DOM:** `<div id="visit-banner">`
**Exporta:** `renderVisitBanner()`

#### Funcionalidades

- **Contador persistente:** Almacenado en `localStorage.gravity_visit_count` con base ~450
- **Simulación en vivo:** Incremento automático de +1 o +2 cada 12-35 segundos
- **Indicador LIVE:** Punto pulsante con texto "LIVE"
- **Animación bump:** Al cambiar el número, se aplica una animación CSS breve

---

## 8. Páginas

Las páginas son funciones que renderizan contenido dinámico dentro de `<main id="app">`. Cada función reemplaza el `innerHTML` del contenedor principal.

### 8.1 Home

**Archivo:** `src/js/pages/Home.js`
**Ruta:** `/`
**Exporta:** `renderHome()`, `productCard()`, `bindProductCards()`

#### Secciones

1. **Hero Section**
   
   - Tagline: "Tienda #1 en Componentes PC"
   - Título: "Tu Setup Perfecto Empieza Aquí"
   - Subtítulo con info de envío gratis
   - CTAs: "Explorar Productos" + "Ver Categorías"
   - Stats: 28+ productos, 14 categorías, 4.7★, 24/7 soporte
2. **Features Bar** — Envío Gratis, Garantía Total, Pago Seguro, Calidad Premium
3. **Productos Destacados** — Grid de hasta 8 productos con badge (filtro: `p.badge`)
4. **Categorías** — Grid de 14 categorías con conteo de productos
5. **Recién Llegados** — Grid de hasta 4 productos nuevos (filtro: `p.isNew`)

#### Función `productCard(product)`

Genera el HTML de una tarjeta de producto reutilizable con:

- Imagen con lazy loading + efecto de carga
- Badge (si existe)
- Categoría, nombre, precio, precio anterior tachado, descuento %
- Estrellas de valoración + cantidad de reviews
- Botón "Agregar" al carrito

#### Función `bindProductCards(container)`

Asigna event listeners a todas las tarjetas dentro del contenedor:

- **Click en "Agregar":** `store.addToCart()` + toast de confirmación
- **Click en tarjeta:** Navega a `/product/:id`

---

### 8.2 Products

**Archivo:** `src/js/pages/Products.js`
**Rutas:** `/products`, `/categories`, `/category/:id`
**Exporta:** `renderProducts()`, `renderCategories()`, `renderCategoryPage()`

#### Catálogo de Productos (`/products`)

##### Filtros disponibles

| Filtro | Tipo | Descripción |
|---|---|---|
| **Búsqueda** | `` texto | Filtra por nombre, descripción o nombre de categoría |
| **Categoría** | `` | Filtra por una de las 14 categorías |
| **Ordenamiento** | `` | Más popular, precio ↑↓, nombre A-Z, mejor valorados, más recientes |

##### Algoritmos de ordenamiento

| Opción | Criterio |
|---|---|
| `popular` (default) | `reviews` descendente |
| `price-asc` | `price` ascendente |
| `price-desc` | `price` descendente |
| `name` | `name` con `localeCompare` |
| `rating` | `rating` descendente |
| `newest` | `isNew` (boolean) descendente |

##### Búsqueda por URL

Soporta parámetro de query string en el hash: `#/products?q=nvidia`. Cuando se navega desde la barra de búsqueda del navbar, el valor se pre-rellena en el input de filtro.

#### Categorías (`/categories`)

Grid de 14 tarjetas de categoría, cada una con:

- Ícono de grid
- Nombre de categoría
- Conteo de productos

Click en una categoría navega a `/category/:id`.

#### Categoría Individual (`/category/:id`)

- Breadcrumb: Categorías > [Nombre]
- Título + conteo de productos
- Grid de productos filtrados por categoría

---

### 8.3 ProductDetail

**Archivo:** `src/js/pages/ProductDetail.js`
**Ruta:** `/product/:id`
**Exporta:** `renderProductDetail()`

#### Layout

```
┌─────────────────────────────────────────────┐
│ Breadcrumb: Inicio > Categoría > Producto   │
├──────────────────┬──────────────────────────┤
│                  │ Badge + Nombre           │
│    Imagen del    │ Rating + Reviews         │
│    Producto      │ Precio + Descuento       │
│                  │ Descripción              │
│                  │ Stock                    │
│                  │ Selector de cantidad     │
│                  │ [Agregar] [Comprar Ahora]│
│                  │ Especificaciones (tabla) │
│                  │ Características (tags)   │
├──────────────────┴──────────────────────────┤
│ Reseñas de Clientes (4 reviews de muestra)  │
├─────────────────────────────────────────────┤
│ Productos Relacionados (misma categoría)    │
└─────────────────────────────────────────────┘
```

#### Funcionalidades

- **Indicador de stock:** Verde si >10 unidades, amarillo si ≤10
- **Control de cantidad:** Mín 1, Máx stock del producto
- **"Agregar al Carrito":** Agrega con la cantidad seleccionada + toast
- **"Comprar Ahora":** Agrega al carrito y navega directamente a checkout
- **Especificaciones:** Tabla clave-valor dinámica desde `product.specs`
- **Características:** Tags con ícono check desde `product.features`
- **Reseñas:** 4 reviews de muestra (estáticas) con nombre, fecha, rating, texto
- **Productos Relacionados:** Hasta 4 productos de la misma categoría

---

### 8.4 Checkout

**Archivo:** `src/js/pages/Checkout.js`
**Ruta:** `/checkout`
**Exporta:** `renderCheckout()`

#### Guard de navegación

Si el carrito está vacío, redirige automáticamente a `/products`.

#### Layout

```
┌──────────────────────┬─────────────────────┐
│ Información de Envío │ Resumen del Pedido  │
│ ──────────────────── │ ─────────────────── │
│ Nombre / Apellido *  │ Producto × Qty      │
│ Email *              │ ...                 │
│ Teléfono             │ Subtotal            │
│ Dirección            │ Envío               │
│ Ciudad / Estado      │ ═══════════════════ │
│ Código Postal        │ TOTAL               │
│ ──────────────────── │                     │
│ Método de Pago       │                     │
│ ○ Efectivo (OXXO)    │                     │
│ ○ PayPal             │                     │
│ ──────────────────── │                     │
│ [Confirmar Pedido]   │                     │
└──────────────────────┴─────────────────────┘
```

#### Lógica de envío

```javascript
const shipping = subtotal >= 2000 ? 0 : 199;  // Envío gratis en compras +$2,000 MXN
```

#### Validación

- Campos marcados con `required` (Nombre, Apellido, Email)
- Si no están llenos, borde rojo + toast de error
- Si la validación pasa: `store.clearCart()` → pantalla de confirmación

#### Confirmación de Pedido

- Ícono de check animado
- Número de orden generado: `GRV-` + 8 caracteres alfanuméricos aleatorios
- Mensaje de confirmación por correo
- Botón "Seguir Comprando" → navega a Home

---

### 8.5 Páginas Estáticas

**Archivo:** `src/js/pages/StaticPages.js`
**Exporta:** 7 funciones de renderizado

| Función | Ruta | Contenido |
|---|---|---|
| `renderAbout()` | `/about` | Historia + Misión y Visión + Valores (6 cards) + ¿Por qué elegirnos? |
| `renderMission()` | `/mission` | Texto de misión |
| `renderVision()` | `/vision` | Texto de visión |
| `renderFAQ()` | `/faq` | 8 preguntas frecuentes con acordeón (toggle open/close) |
| `renderContact()` | `/contact` | Información de contacto + formulario |
| `renderPrivacy()` | `/privacy` | Aviso de privacidad (6 secciones legales) |
| `renderTerms()` | `/terms` | Términos y condiciones (8 secciones legales) |

#### FAQ — Temas cubiertos

1. Envíos a toda la República Mexicana
2. Política de devoluciones (30 días)
3. Garantía oficial del fabricante
4. Métodos de pago (efectivo + PayPal)
5. Precios con IVA incluido
6. Asesoría para armar PC
7. Envío gratis en compras +$2,000 MXN
8. Cancelación de pedidos

#### Contacto — Información

| Canal | Detalle |
|---|---|
| Email | contacto@gravity.mx |
| Teléfono | +52 (33) 1234-5678 |
| Ubicación | Guadalajara, Jalisco, México |
| Horario | Lunes - Viernes: 9:00 AM - 6:00 PM |

---

## 9. Base de Datos de Productos

**Archivo:** `src/js/data/products.js`

### Categorías (14)

| ID | Nombre | Productos |
|---|---|---|
| `processors` | Procesadores | 2 |
| `gpus` | Tarjetas Gráficas | 3 |
| `motherboards` | Placas Madre | 2 |
| `ram` | Memoria RAM | 2 |
| `storage` | Almacenamiento | 2 |
| `psu` | Fuentes de Poder | 1 |
| `cases` | Gabinetes | 2 |
| `cooling` | Enfriamiento | 3 |
| `monitors` | Monitores | 2 |
| `keyboards` | Teclados | 2 |
| `mice` | Mouse | 3 |
| `headsets` | Audífonos | 2 |
| `chairs` | Sillas Gaming | 1 |
| `accessories` | Accesorios | 1 |

### Estructura de un producto

```javascript
{
  id: Number,              // Identificador único (1-28)
  name: String,            // Nombre del producto
  category: String,        // ID de categoría
  price: Number,           // Precio actual en MXN
  oldPrice: Number,        // Precio anterior (para descuento)
  stock: Number,           // Unidades disponibles
  rating: Number,          // Calificación (1.0 - 5.0)
  reviews: Number,         // Cantidad de reseñas
  badge: String,           // Etiqueta especial (ej: "Más Vendido", "Premium")
  image: String,           // URL de imagen fallback (Unsplash)
  description: String,     // Descripción detallada en español
  specs: Object,           // Especificaciones técnicas {clave: valor}
  features: String[],      // Lista de características destacadas
  isNew: Boolean           // ¿Es un producto nuevo?
}
```

### Mapa de imágenes (`productImages`)

Objeto que mapea `id → ruta local` para las 28 imágenes en `public/images/`:

```javascript
{
  1: '/images/AMD Ryzen 9 7950X.png',
  2: '/images/Intel Core i7-14700K.png',
  // ... 28 entradas
}
```

### Resumen de catálogo

| ID | Producto | Precio | Descuento | Rating | Badge |
|---|---|---|---|---|---|
| 1 | AMD Ryzen 9 7950X | $12,499 | -17% | 4.9 | Más Vendido |
| 2 | Intel Core i7-14700K | $8,999 | -14% | 4.7 | Popular |
| 3 | NVIDIA RTX 4080 Super | $22,999 | -12% | 4.8 | Premium |
| 4 | AMD Radeon RX 7900 XTX | $19,499 | -11% | 4.6 | — |
| 5 | ASUS ROG Maximus Z790 Hero | $11,999 | -11% | 4.8 | Premium |
| 6 | MSI MAG B650 Tomahawk WiFi | $5,499 | -13% | 4.5 | — |
| 7 | Corsair Vengeance DDR5 32GB | $2,899 | -17% | 4.7 | Más Vendido |
| 8 | G.Skill Trident Z5 RGB 64GB | $5,799 | -11% | 4.8 | — |
| 9 | Samsung 990 Pro 2TB NVMe | $3,999 | -17% | 4.9 | Más Vendido |
| 10 | WD Black SN850X 1TB | $1,999 | -20% | 4.6 | — |
| 11 | Corsair RM1000x 1000W | $3,499 | -13% | 4.8 | Recomendado |
| 12 | NZXT H7 Flow RGB | $2,799 | -13% | 4.5 | — |
| 13 | Lian Li O11 Dynamic EVO | $3,599 | -10% | 4.9 | Premium |
| 14 | NZXT Kraken X73 RGB 360mm | $4,299 | -14% | 4.7 | — |
| 15 | Noctua NH-D15 Chromax | $2,299 | -12% | 4.9 | Legendario |
| 16 | LG 27GR95QE OLED 27" 240Hz | $15,999 | -16% | 4.9 | Premium |
| 17 | Samsung Odyssey G9 49" DQHD | $24,999 | -17% | 4.7 | Ultra-Wide |
| 18 | Wooting 80HE | $4,799 | -9% | 4.8 | Innovador |
| 19 | Logitech G Pro X Superlight 2 | $2,799 | -13% | 4.8 | Pro Choice |
| 20 | Razer DeathAdder V3 Pro | $2,499 | -17% | 4.6 | — |
| 21 | SteelSeries Arctis Nova Pro | $6,999 | -13% | 4.7 | Audiófilo |
| 22 | HyperX Cloud III Wireless | $2,499 | -14% | 4.5 | Best Value |
| 23 | Secretlab Titan Evo 2024 | $9,999 | -13% | 4.8 | Premium |
| 24 | Elgato Stream Deck MK.2 | $3,299 | -13% | 4.6 | Streamer |
| 25 | Corsair iCUE H150i Elite LCD | $5,499 | -13% | 4.7 | Nuevo |
| 26 | Corsair K100 RGB Mechanical | $4,299 | -14% | 4.7 | Premium |
| 27 | ASUS ROG Strix RTX 4070 Ti Super | $17,999 | -10% | 4.8 | Nuevo |
| 28 | Razer Basilisk V3 Pro | $3,299 | -13% | 4.7 | Ergonómico |

---

## 10. Utilidades (Helpers)

**Archivo:** `src/js/utils/helpers.js`

### Funciones exportadas

#### `formatPrice(n) → String`

Formatea un número como precio en pesos mexicanos.

```javascript
formatPrice(12499)  // → "$12,499"
formatPrice(2899)   // → "$2,899"
```

- Formato: `es-MX`, moneda `MXN`, sin decimales
- Usa `Intl.NumberFormat`

#### `renderStars(rating) → String`

Genera HTML de 5 estrellas SVG basadas en un rating numérico.

```javascript
renderStars(4.5)  // → ★★★★½
renderStars(3.0)  // → ★★★☆☆
```

- Estrellas llenas: `class="star filled"`
- Media estrella: `class="star half"` (gradiente lineal)
- Estrellas vacías: `class="star empty"`

#### `$el(tag, attrs, ...children) → HTMLElement`

Factory function para crear elementos DOM de forma programática.

```javascript
const btn = $el('button', {
  className: 'btn btn--primary',
  onClick: () => console.log('clicked')
}, 'Click me');
```

**Atributos especiales:**

- `className` → `el.className`
- `innerHTML` → `el.innerHTML`
- `on*` → `addEventListener` (ej: `onClick` → `click`)
- Otros → `setAttribute`

#### `toast(message, type) → void`

Muestra una notificación temporal tipo "toast".

```javascript
toast('Producto agregado al carrito');         // type: 'success' (default)
toast('Error al procesar', 'error');           // type: 'error'
```

**Ciclo de vida:**

1. Crea `<div class="toast toast--{type}">`
2. Agrega al `#toast-container`
3. `requestAnimationFrame` → agrega clase `toast--visible` (animación de entrada)
4. Después de 2.5s → remueve `toast--visible` (animación de salida)
5. Después de 300ms más → `el.remove()` (limpieza del DOM)

#### `debounce(fn, ms) → Function`

Retorna una versión "debounced" de la función que solo se ejecuta después de `ms` milisegundos sin ser llamada de nuevo.

```javascript
const search = debounce((q) => filterProducts(q), 400);
input.addEventListener('input', (e) => search(e.target.value));
```

---

## 11. Sistema de Iconos

**Archivo:** `src/js/utils/icons.js`

Exporta un objeto `icons` con **35 íconos SVG inline** estilo Lucide. Cada ícono es un string SVG listo para insertar en `innerHTML`.

### Catálogo de íconos

| Nombre | Uso principal | Tamaño |
|---|---|---|
| `search` | Barra de búsqueda | 20×20 |
| `cart` | Carrito de compras | 20×20 |
| `sun` | Tema light | 20×20 |
| `moon` | Tema dark | 20×20 |
| `menu` | Menú móvil | 24×24 |
| `x` | Cerrar | 20×20 |
| `plus` | Incrementar cantidad | 16×16 |
| `minus` | Decrementar cantidad | 16×16 |
| `trash` | Eliminar item | 16×16 |
| `chevronRight` | Breadcrumb, navegación | 16×16 |
| `chevronDown` | FAQ accordion | 16×16 |
| `arrowLeft` | Navegación atrás | 20×20 |
| `star` | Rating de producto | 16×16 |
| `filter` | Filtros de productos | 18×18 |
| `grid` | Vista de categorías | 18×18 |
| `heart` | Valor "Pasión" | 18×18 |
| `send` | Enviar mensaje (chatbot) | 18×18 |
| `bot` | Ícono del chatbot | 20×20 |
| `check` | Confirmación | 20×20 |
| `package` | Paquete/producto | 20×20 |
| `facebook` | Red social | 20×20 |
| `instagram` | Red social | 20×20 |
| `youtube` | Red social | 20×20 |
| `twitter` | Red social (X) | 20×20 |
| `mail` | Email de contacto | 20×20 |
| `phone` | Teléfono | 20×20 |
| `mapPin` | Ubicación | 20×20 |
| `shield` | Garantía/seguridad | 20×20 |
| `truck` | Envío | 20×20 |
| `creditCard` | Pago | 20×20 |
| `tag` | Etiqueta/precio | 18×18 |
| `zap` | CTA/energía | 20×20 |
| `award` | Calidad/premio | 20×20 |
| `sparkles` | Destacado/nuevo | 20×20 |

---

## 12. Sistema de Diseño (CSS)

### 12.1 Design Tokens / Variables

**Archivo:** `src/css/variables.css`

#### Tipografía

| Variable | Valor | Uso |
|---|---|---|
| `--font-heading` | `'Russo One', sans-serif` | Títulos, logo, headings |
| `--font-body` | `'Chakra Petch', sans-serif` | Texto general, botones, labels |

Fuentes cargadas desde Google Fonts (pesos: 300, 400, 500, 600, 700 para Chakra Petch).

#### Espaciado y Layout

| Variable | Valor |
|---|---|
| `--max-w` | `1280px` |
| `--nav-h` | `72px` |

#### Bordes (Border Radius)

| Variable | Valor |
|---|---|
| `--radius-sm` | `6px` |
| `--radius-md` | `10px` |
| `--radius-lg` | `16px` |
| `--radius-xl` | `24px` |

#### Sombras

| Variable | Valor |
|---|---|
| `--shadow-sm` | `0 1px 2px rgba(0,0,0,0.06)` |
| `--shadow-md` | `0 4px 12px rgba(0,0,0,0.08)` |
| `--shadow-lg` | `0 12px 24px rgba(0,0,0,0.12)` |
| `--shadow-xl` | `0 20px 40px rgba(0,0,0,0.18)` |

#### Animaciones

| Variable | Valor |
|---|---|
| `--ease-out` | `cubic-bezier(0.23, 1, 0.32, 1)` |
| `--ease-in-out` | `cubic-bezier(0.77, 0, 0.175, 1)` |

---

### 12.2 Temas (Dark / Light)

El sistema de temas usa el atributo `data-theme` en `<html>` y CSS custom properties.

#### Tema Dark (`[data-theme="dark"]`)

| Variable | Valor | Uso |
|---|---|---|
| `--bg-primary` | `#0a0a0b` | Fondo principal |
| `--bg-secondary` | `#111113` | Fondo secundario |
| `--bg-card` | `#18181b` | Fondo de tarjetas |
| `--bg-card-hover` | `#1f1f23` | Tarjeta en hover |
| `--bg-elevated` | `#222226` | Elementos elevados |
| `--text-primary` | `#f4f4f5` | Texto principal |
| `--text-secondary` | `#a1a1aa` | Texto secundario |
| `--text-muted` | `#71717a` | Texto atenuado |
| `--color-cta` | `#eab308` | Color de acción (amarillo/oro) |
| `--color-cta-hover` | `#facc15` | CTA en hover |
| `--color-cta-text` | `#0a0a0b` | Texto sobre CTA |
| `--color-success` | `#22c55e` | Éxito (verde) |
| `--color-danger` | `#ef4444` | Error (rojo) |
| `--color-info` | `#3b82f6` | Información (azul) |
| `--glass-bg` | `rgba(24,24,27,0.75)` | Fondo glassmorphism |
| `--overlay` | `rgba(0,0,0,0.6)` | Overlay del drawer |

#### Tema Light (`[data-theme="light"]`)

| Variable | Valor | Cambio principal |
|---|---|---|
| `--bg-primary` | `#fafafa` | Fondo claro |
| `--bg-card` | `#ffffff` | Tarjetas blancas |
| `--text-primary` | `#09090b` | Texto oscuro |
| `--color-cta` | `#ca8a04` | Amarillo más oscuro |
| `--color-cta-text` | `#ffffff` | Texto blanco sobre CTA |

---

### 12.3 Hojas de Estilo

| Archivo | Tamaño | Contenido |
|---|---|---|
| `variables.css` | 2.0 KB | Tokens de diseño, fuentes, temas dark/light |
| `base.css` | 6.5 KB | Reset CSS, tipografía global, utilidades base, scrollbar, animaciones stagger |
| `components.css` | 6.5 KB | Navbar, botones, cards, badges, toast, chatbot, cart drawer, visit banner |
| `pages.css` | 18.8 KB | Hero, product grid, product detail, checkout, FAQ, contacto, about, legal |

**Total CSS:** ~33.8 KB (sin minificar)

---

## 13. Imágenes y Assets

### Directorio: `public/images/`

28 imágenes de productos con nombre descriptivo:

| Formato | Cantidad | Rango de tamaño |
|---|---|---|
| `.png` | 19 archivos | 64 KB – 413 KB |
| `.webp` | 9 archivos | 24 KB – 1,006 KB |

### Estrategia de carga

1. **Imágenes locales** (`productImages`): Mapa id → ruta en `/images/`
2. **Fallback remoto** (`product.image`): URLs de Unsplash como respaldo
3. **Lazy loading:** Atributo `loading="lazy"` en todas las imágenes
4. **Efecto de carga:** Clase `.loaded` añadida via `onload` para transición de opacidad

---

## 14. Configuración de Vite

**Archivo:** `vite.config.js`

```javascript
import { defineConfig } from 'vite';

export default defineConfig({
  root: '.',              // Raíz del proyecto
  publicDir: 'public',    // Assets estáticos (copiados al build)
  build: {
    outDir: 'dist',       // Directorio de salida para producción
  },
  server: {
    port: 3000,           // Puerto del dev server
    open: true,           // Abre el navegador automáticamente
  },
});
```

---

## 15. SEO y Metadatos

### Meta tags en `index.html`

```html
<html lang="es" data-theme="dark">
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<meta name="description" content="Gravity Store – Tu destino para componentes y
  periféricos de PC gaming y profesional en México. Procesadores, tarjetas gráficas,
  RAM, monitores y más."/>
<meta name="keywords" content="PC gaming, componentes, hardware, tienda online,
  México, procesadores, GPU, RAM, monitores"/>
<title>Gravity – PC Gaming & Hardware Store</title>
```

### Favicon

Emoji ⚡ como favicon SVG inline (data URI).

### Accesibilidad

- `aria-label` en botones interactivos (tema, carrito, menú, chatbot)
- `alt` text en todas las imágenes de productos
- Atributos `autocomplete="off"` en campos de búsqueda

---

## 16. Guía de Contribución

### Convenciones de código

1. **Módulos ES:** Todo archivo exporta funciones con `export`/`import`
2. **Naming:**
   - Archivos de componentes: PascalCase (`CartDrawer.js`)
   - Archivos de utilidades: camelCase (`helpers.js`)
   - Variables CSS: kebab-case con prefijo (`--bg-primary`)
3. **CSS BEM:** Clases con notación BEM: `.block__element--modifier`
4. **Comentarios:** Headers con formato `// ─── Gravity Store – Descripción ───`

### Agregar un nuevo producto

1. Agregar la imagen a `public/images/` (PNG o WebP)
2. Agregar la entrada en `productImages` con el siguiente ID disponible
3. Agregar el objeto producto en el array `products` con toda la estructura requerida

### Agregar una nueva categoría

1. Agregar entrada en `categories[]` con `id`, `name`, `icon`
2. Usar el nuevo `id` como `category` en los productos correspondientes

### Agregar una nueva página

1. Crear función renderizadora o agregarla a `StaticPages.js`
2. Exportar desde el archivo correspondiente
3. Importar en `src/main.js`
4. Registrar la ruta con `route('/nueva-ruta', renderNuevaPagina)`
5. Agregar link en el Navbar y/o Footer si es necesario

### Agregar un nuevo componente

1. Crear archivo en `src/js/components/`
2. Asegurar que el elemento DOM exista en `index.html`
3. Importar y ejecutar en `src/main.js`
4. Agregar estilos en `src/css/components.css`

---

## 17. Roadmap y Mejoras Futuras

### Funcionalidades potenciales

- [ ] **Autenticación de usuarios** — Login, registro, historial de pedidos
- [ ] **Wishlist / Lista de deseos** — Guardar productos favoritos
- [ ] **Integración con pasarela de pago real** — Stripe, MercadoPago, PayPal API
- [ ] **Backend / API REST** — Node.js + Express o similar para persistencia real
- [ ] **Base de datos** — MongoDB o PostgreSQL para productos y pedidos
- [ ] **Notificaciones push** — Alertas de stock, ofertas especiales
- [ ] **Reviews reales** — Sistema de reseñas con autenticación
- [ ] **Comparador de productos** — Side-by-side specs comparison
- [ ] **Progressive Web App (PWA)** — Service worker, instalable, offline
- [ ] **Analytics** — Integración con Google Analytics o Plausible
- [ ] **Testing** — Unit tests con Vitest, E2E tests con Playwright
- [ ] **i18n** — Soporte multiidioma (español/inglés)
- [ ] **Lazy loading de módulos** — Dynamic imports para optimización
- [ ] **Filtros avanzados** — Rango de precio, marca, rating mínimo

---

> **Proyecto desarrollado para la materia Negocios Electrónicos l.**
> © 2026 Gravity Store. Todos los derechos reservados.
