# Plataforma Web · Sergio Ricardo Molina · Fotografía Profesional
**Mendoza, Argentina**  
*Portafolio Artístico, Coberturas Escolares, Galerías Discretas/Privadas y Panel de Gestión*

---

## 🌟 Visión del Proyecto y Filosofía de Diseño

Este ecosistema web fue desarrollado a medida para el fotógrafo profesional **Sergio Ricardo Molina**, fusionando un portafolio de autor sobrio y de alta gama con un sistema comercial y administrativo autónomo para coberturas escolares, sesiones particulares y eventos.

### Principios y Detalles Esenciales
* **Estética "Atelier Darkroom":** Fondo negro profundo (`#111111` / `#131313`), acentos en azul fotográfico analógico (`#005580` / `#38bdf8`), tipografía editorial limpia (*Manrope* y *Raleway*) y jerarquía clara.
* **Cero Imágenes Ficticias / Sin Placebos:** Cada galería consume exclusivamente fotografías reales del autor alojadas en **Google Drive**.
* **Bloque Oficial de Canales Directos (3 Columnas):**
  * 💬 **WhatsApp:** `+54 9 261 317-5222` (Borde verde `#4ade80`)
  * 📦 **Catálogo:** Enlace directo de productos (Borde amarillo `#facc15`)
  * 📷 **Instagram:** `@sergioricardo.molina` (Borde naranja `#fb923c`)
  * Pie de autor: `© Sergio Ricardo Molina · Fotografía Profesional · Mendoza, Argentina`
* **Protección Activa de Derechos de Autor (`galeria.html` y `discretas.html`):**
  * Bloqueo de clic derecho (`contextmenu`), arrastre de imágenes (`dragstart`) y pulsación larga en móviles (`-webkit-touch-callout: none`).
  * **Escudo Anti-Captura:** cortina negra (`#blackoutShieldOverlay`) ante `PrintScreen`, atajos de teclado (`Ctrl/Cmd + P/S/U`, `Ctrl/Cmd + Shift + I/S/C`, `F12`), impresión (`@media print`) y cambio de pestaña/app (`visibilitychange`).
  * Resolución de vista previa limitada (`=w480` en grilla y `=w800` en visor) y marcas de agua en galerías públicas (`galeria.html`).
* **Autonomía Operativa 100% Sin Código:** El fotógrafo administra, edita y elimina álbumes (Públicos, Privados o Discretos con múltiples claves), actualiza tarifas, audita métricas reales y controla pedidos de WhatsApp desde su propio panel.

---

## 🏗️ Arquitectura de Repositorios

El proyecto se divide en dos repositorios en GitHub bajo **`sergiomolina-fotografia`**:

```text
                       ┌──────────────────────────────────────────────────────┐
                       │   PORTAFOLIO WEB (sergiomolina-fotografia/Portafolio)│
                       │     https://sergiomolina-fotografia.netlify.app      │
                       └──────────────────────────┬───────────────────────────┘
                                                  │
        ┌─────────────────────────────────────────┼─────────────────────────────────────────┐
        ▼                                         ▼                                         ▼
[ Portafolio Artístico ]               [ Eventos Públicos y Discretos ]          [ Galerías Privadas ]
├── index.html (Home + Acceso Clave)   ├── eventos.html (Públicas + Discretas)   └── privadas.html
├── sobre-mi.html                      ├── galeria.html (Marca agua + Venta)         • Sin marca de agua
├── ensayos.html (Drive)               ├── discretas.html (Clave + Descarga/Imp.)  • Descarga HD / ZIP
├── postales.html (Drive)              └── pedido.html (Remito WhatsApp)           • Encargo Impresas
├── miscelaneas.html (Drive)           └── netlify/edge-functions/og-galeria.js
└── sesiones.html (Drive)                  (Portada dinámica og:image por álbum)
                                                  │
                                                  ▼
                       ┌──────────────────────────────────────────────────────┐
                       │    PANEL ADMIN (sergiomolina-fotografia/panel)       │
                       │        https://panel-eight-lilac.vercel.app          │
                       │        + App Android Capacitor (rama android-capacitor)
                       └──────────────────────────┬───────────────────────────┘
                                                  │
        ┌───────────────────┬─────────────────────┼─────────────────────┬───────────────────┐
        ▼                   ▼                     ▼                     ▼                   ▼
[ panel.html ]      [ cargas.html ]       [ precios.html ]      [ metricas.html ]   [ pedidos.html ]
• Públicas          • Crear y editar      • Tarifas en vivo     • Paginación total  • Control pedidos
• Privadas          • 3 categorías        • Tabla configuracion • Ranking álbumes     por WhatsApp
• Discretas         • Múltiples claves      (id = 1)            • Ranking corazones • Importador texto
```

---

## 📂 Mapa Detallado de Páginas y Módulos

### 1. Repositorio Principal (`sergiomolina-fotografia/Portafolio`)

| Archivo | Rol y Funcionamiento |
| :--- | :--- |
| **`index.html`** | **Portada y Menú Principal.** Cuadrícula con 6 módulos (*Sobre mí*, *Ensayos*, *Postales*, *Misceláneas*, *Sesiones* y *Eventos*), modal de **Acceso Clientes 🔒** (soporta múltiples claves separadas por coma y redirige a `privadas.html` o `discretas.html` según categoría) y acceso a la **Consola Propietario** en Vercel. |
| **`sobre-mi.html`** | Página biográfica con enlace directo a WhatsApp y registro de visitas/clics en Supabase (`visitas`). |
| **`ensayos.html`** | Galería documental conectada a Google Drive con subcarpetas, visor *swipe*, likes (`likes_fotos`) y registro de visitas. |
| **`postales.html`** | Galería de paisajes mendocinos y alta montaña conectada a Google Drive con visor *swipe*, likes y registro de visitas. |
| **`miscelaneas.html`** | Galería de texturas, fauna y raíces conectada a Google Drive con registro de visitas. |
| **`sesiones.html`** | Galería de retratos de estudio, recitales y sesiones de 15 años conectada a Google Drive con likes y registro de visitas. |
| **`eventos.html`** | **Directorio Escolar Oficial.** Lista en tiempo real las galerías **Públicas** (`es_privada = false` sin clave) y **Discretas** (`es_privada = false` con clave, badge *Con Clave*), manteniendo ocultas las **Privadas** (`es_privada = true`). |
| **`galeria.html`** | **Galería Pública de Muestras Escolares.** Fotos con marca de agua diagonal, escudo anti-captura, bloqueo táctil en móviles, vista previa limitada, selección dual (**Impresa 15×21** y **Digital HD**) sincronizada con `configuracion` y envío por WhatsApp. |
| **`discretas.html`** | **Galería Discreta con Clave.** Indexada en `eventos.html` pero accesible solo mediante PIN/clave (soporta múltiples claves separadas por coma). Sin marcas de agua, con escudo anti-captura, selector de **Descarga HD / ZIP** (`JSZip`) y selector de **Copia Impresa 15×21** sincronizado con el Panel para encargar por WhatsApp. |
| **`privadas.html`** | **Álbum Privado de Clientes.** Oculto del directorio, acceso exclusivo con clave (soporta múltiples claves separadas por coma). Sin marcas de agua, descarga individual HD, descarga masiva en ZIP y opción de **Encargar Impresas** por WhatsApp con tarifas del Panel. |
| **`pedido.html`** | **Comprobante y Remito de Pedido.** Lee las tarifas vigentes desde Supabase (`configuracion`), detalla las tomas elegidas y envía el pedido estructurado por WhatsApp registrando la métrica. |
| **`netlify.toml` + `netlify/edge-functions/og-galeria.js`** | **Portadas Dinámicas Open Graph.** Edge Function de Netlify que intercepta `/galeria.html?id=...`, consulta la portada del álbum en Supabase e inyecta `<meta property="og:image">` y `<meta property="og:title">` para que WhatsApp, Facebook y Telegram muestren la portada real del álbum compartido. |

---

### 2. Repositorio Administrativo (`sergiomolina-fotografia/panel`)

| Archivo | Rol y Funcionamiento |
| :--- | :--- |
| **`index.html`** | **Login Guardián.** Autenticación por Google OAuth (`molinaoksergio@gmail.com`) y clave de servidor vía `/api/verify-key` (`BACKUP_KEY` en Vercel). |
| **`panel.html`** | **Gestor de Galerías.** Filtros por *Todas*, *Públicas*, *Privadas* y *Discretas*, botón **Editar**, **Link** (copia enlace directo) y **Eliminar**. |
| **`cargas.html`** | **Alta y Edición de Álbumes.** Permite crear y editar álbumes existentes, elegir categoría (*Pública*, *Privada*, *Discreta*) y cargar listas de múltiples claves separadas por coma (50+ claves). |
| **`precios.html`** | **Tarifas Oficiales.** Actualiza `tarifa_impresa` y `tarifa_digital` en Supabase (`configuracion`, `id = 1`) mediante `update`/`PATCH`. |
| **`metricas.html`** | **Analítica en Vivo.** Paginación completa de `visitas`, desglose por página, ranking de álbumes/colecciones y ranking de corazones (`likes_fotos`). |
| **`pedidos.html`** | **Control de Pedidos WhatsApp.** Gestión móvil y desktop con importador automático desde mensajes de WhatsApp, control de señas/pagos y leads desde Supabase. |

---

## 🗄️ Esquema de Base de Datos (Supabase / PostgreSQL)

**Proyecto:** `zbixojacwvanucxlrdcd.supabase.co`

* **`galeria` (y vista `galerias`):** `id`, `titulo`, `drive_url`, `portada_url`, `es_privada`, `password` (admite una clave o múltiples claves separadas por coma), `created_at`.
* **`configuracion` (`id = 1`):** `tarifa_impresa`, `tarifa_digital`, `whatsapp`, `updated_at`.
* **`visitas`:** `id`, `tipo`, `pagina`, `album_id`, `album_titulo`, `detalle`, `dispositivo`, `origen`, `created_at`. *(Excluye dispositivos propios marcados con `?sergio=1` / `ignorar_visita`).*
* **`likes_fotos` / `dispositivos_ignorados`:** conteo de favoritos por foto y tokens de dispositivos excluidos.

---

## 🛠️ Tecnologías Utilizadas
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+), Tailwind CSS.
* **Tipografía e Iconos:** Google Fonts (*Manrope*, *Raleway*) y *Material Symbols Outlined*.
* **Media & Descargas:** Google Drive API v3 y `JSZip`.
* **Backend / Datos:** Supabase (`@supabase/supabase-js` v2), Netlify Edge Functions (Open Graph dinámico), Vercel (Panel + API).
* **App Móvil:** Capacitor Android (rama `android-capacitor` en `panel`).

---

© 2026 **Sergio Ricardo Molina** · Fotografía Profesional · Mendoza, Argentina. Todos los derechos reservados.
