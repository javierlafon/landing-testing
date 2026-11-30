# Guía principal estricta
* Esto aplica unicamente para la pagina SGR, que tendra su propio html llamado sgr.html
* Aplica unicamente para esa sección, el resto de las secciones no se tocan.
* Trabaja unicamente sobre sgr.html

# Guía de Estilo e Identidad Visual (Tableros CAPS)

Al generar componentes, vistas web, estilos CSS o interfaces para este proyecto, respeta estrictamente el siguiente sistema de diseño institucional:

## 1. Paleta de Colores
* **Fondo Principal:** `#F8FAFC` (blanco grisáceo muy suave) o `#FFFFFF` (blanco puro para tarjetas y barra de navegación).
* **Color Primario (Acento Institucional):** `#1D7F54` / `#15803D` (verde institucional profundo). Se utiliza en palabras clave destacadas dentro de títulos principales, títulos de tarjetas y subtítulos de marca.
* **Color Secundario (Fondo de Etiquetas / Badges):** `#E6F4EA` (verde menta muy claro) con borde sutil `#D1FAE5` y texto en `#1D7F54`.
* **Texto Principal (Títulos y Encabezados):** `#1E293B` (gris pizarra muy oscuro).
* **Texto Secundario (Párrafos y Descripciones):** `#475569` / `#64748B` (gris neutro legible).
* **Bordes y Divisores:** `#E2E8F0` (líneas finas de `1px solid` para delimitar tarjetas y barras).
* **Superficies Oscuras / Overlays:** `#1E293B` con opacidad (`rgba(30, 41, 59, 0.9)`) y texto en `#FFFFFF` / `#CBD5E1` para tarjetas flotantes sobre imágenes.

## 2. Tipografía y Jerarquía de Letras
* **Familia Tipográfica:** Sans-serif geométrica o humanista moderna (`'Inter'`, `'Plus Jakarta Sans'`, `'Roboto'`, `system-ui, sans-serif`).
* **Título Principal (H1):**
  * Tamaño: `2.75rem` a `3.25rem` (`44px` - `52px`).
  * Peso: `700` (Bold) o `800` (ExtraBold).
  * Color: `#1E293B`, resaltando las palabras clave centrales en verde `#1D7F54`.
  * Tracking (espaciado entre letras): `-0.02em` (ligeramente condensado).
* **Subtítulo de Marca / Títulos de Tarjeta (H3):**
  * Tamaño: `1.125rem` (`18px`).
  * Peso: `700` (Bold).
  * Color: `#1D7F54` en tarjetas; `#1E293B` en el encabezado principal.
* **Etiquetas Superiores / Overlines (Badges y Categorías):**
  * Tamaño: `0.75rem` (`12px`).
  * Transformación: `uppercase` (todo en mayúsculas).
  * Peso: `600` (SemiBold) o `700` (Bold).
  * Tracking: `+0.05em` a `+0.08em` (espaciado amplio entre letras).
* **Cuerpo de Texto (Párrafos):**
  * Tamaño: `1rem` a `1.125rem` (`16px` - `18px`).
  * Peso: `400` (Regular).
  * Color: `#475569`.
* **Navegación (Navbar):**
  * Tamaño: `0.875rem` (`14px`).
  * Peso: `500` (Medium).
  * Color: `#334155`.

## 3. Interlineado y Espaciado (Line-height & Layout)
* **Interlineado en Títulos (H1):** Compacto (`line-height: 1.15` a `1.2`) para mantener cohesión visual en títulos de 2 o 3 líneas.
* **Interlineado en Párrafos:** Aireado (`line-height: 1.6`) para facilitar la lectura de textos descriptivos.
* **Tarjetas (Cards):**
  * Fondo `#FFFFFF`, borde `1px solid #E2E8F0`, `border-radius: 12px`.
  * Padding interno: `20px 24px`.
  * Sombra muy sutil: `0 1px 3px rgba(0, 0, 0, 0.04)`.
* **Badges / Píldoras:**
  * `border-radius: 9999px` (completamente redondeado) y `padding: 6px 14px`.
* **Contenedores de Imagen:**
  * `border-radius: 16px` con sombra suave elevada (`0 10px 25px -5px rgba(0, 0, 0, 0.1)`).

## 4. Variables CSS Base (Referencia Rápida)
```css
:root {
  --bg-page: #F8FAFC;
  --bg-surface: #FFFFFF;
  --bg-badge: #E6F4EA;
  --color-primary: #1D7F54;
  --text-heading: #1E293B;
  --text-body: #475569;
  --text-muted: #64748B;
  --border-subtle: #E2E8F0;
  --font-sans: 'Inter', system-ui, -apple-system, sans-serif;
}

## 5. Guía de textos y contenido para `sgr.html`

- **Tono y estilo:** Claro, directo, institucional y profesional. Textos breves orientados a lectura rápida (ideal para tarjetas o secciones compactas). Sin emojis dentro de las tarjetas ni listas extensas.
- **Propósito del sistema:** Brindar a los efectores del primer nivel de atención herramientas digitales para analizar, monitorear y planificar su desempeño sanitario según datos poblacionales, acceso efectivo, calidad asistencial y uso de recursos.
- **Módulos del sistema (estructura: título corto + descripción en 1 a 2 líneas):**
  1. **Georreferenciamiento, Caracterización y Estratificación:** Mapa poblacional, grupos etarios, situación de salud, niveles de riesgo y listados operativos para priorizar una atención continua y personalizada.
  2. **Monitoreo del Acceso Efectivo a Servicios Esenciales:** Medición de cobertura efectiva básica, acceso a servicios esenciales y desempeño del efector para detectar brechas y orientar intervenciones.
  3. **Evaluación de la Calidad en el 1.º Nivel:** Autoevaluación de componentes clave de atención, fortalezas y oportunidades de mejora para impulsar la mejora continua.
  4. **Planificación y Seguimiento de Acciones:** Metas por grupo de riesgo, cruce entre calidad, desempeño y servicios requeridos, y seguimiento prestacional para la planificación estratégica local.
  5. **Planificación de la Inversión y Gestión Financiera:** Proyección de ingresos por Programa SUMAR, planificación según riesgo y desempeño, y uso eficiente de recursos para optimizar decisiones financieras.