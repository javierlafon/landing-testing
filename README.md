# 🏥 DGGEI — Sitio Institucional

Sitio web de la **Dirección General de Gestión Estratégica de la Información (DGGEI)**, del Ministerio de Salud Pública de La Rioja, Argentina.

## 🎯 ¿De qué se trata?

Landing institucional que presenta el área y sus servicios. Sirve para:

- 📊 Difundir la gestión de datos y el análisis estadístico sanitario.
- 📄 Centralizar documentación de **Hechos Vitales**.
- 🧭 Explicar el sistema **SGR** y sus módulos.
- 👥 Mostrar misión, visión, historia y equipo directivo.
- ✉️ Recibir consultas a través del formulario de contacto.

## 🗂️ Páginas

| Página | Contenido |
|---|---|
| `index.html` | 🏠 Inicio y servicios |
| `nosotros.html` | 👥 Misión, visión, historia, equipo y valores |
| `hechos-vitales.html` | 📑 Documentos y recursos |
| `sgr.html` | 🧩 Información y módulos del SGR |
| `contacto.html` | 📬 Formulario e información de contacto |

## 🛠️ Tecnologías usadas

- 🧱 **HTML5** semántico y accesible
- 🎨 **CSS3** puro (variables, flexbox, grid, diseño responsive)
- ⚡ **JavaScript vanilla** (menú móvil, formulario, año dinámico)
- 🔤 **Google Fonts** (Inter)
- 📨 **Google Apps Script** como backend del formulario (vía `fetch`)
- 🔍 **SEO y redes**: meta tags, Open Graph, Twitter Cards y JSON-LD
- 🌐 **Git** para control de versiones

Sin frameworks, sin dependencias y sin paso de compilación. 🚀

## 💡 ¿Por qué un sitio estático?

Se decidió hacer el sitio **estático** (solo HTML, CSS y JavaScript) para que sea simple de publicar y de mantener:

- 🪶 No requiere servidor propio, base de datos ni instalación de dependencias.
- 🔄 No hay que actualizar librerías, frameworks ni parches de seguridad constantemente.
- 🧰 No necesita mantenimiento continuo: si no se cambia el contenido, el sitio sigue funcionando tal cual.
- 🚀 Se puede alojar en cualquier hosting de archivos estáticos (o incluso abrirse directo en el navegador).

La única pieza externa es el formulario de contacto, que usa **Google Apps Script** para recibir los mensajes. ✉️

## 📁 Estructura

```text
├── index.html            # 🏠 Inicio
├── nosotros.html         # 👥 Institucional
├── hechos-vitales.html   # 📑 Documentos
├── sgr.html              # 🧩 Sistema SGR
├── contacto.html         # 📬 Contacto
├── styles.css            # 🎨 Estilos globales
├── script.js             # ⚡ Interacciones
└── assets/               # 🖼️ Imágenes, logos e íconos
```

## ▶️ Cómo verlo

Abrí `index.html` en el navegador, o levantá un servidor local:

```bash
npx serve .
```

## ⚙️ Detalles técnicos

- El formulario de `contacto.html` envía los datos a una URL de **Google Apps Script** definida en `script.js` (`CONTACT_ENDPOINT`).
- La etiqueta `canonical` y `og:url` usan `https://TU-DOMINIO/` como marcador: hay que reemplazarlo por el dominio real.
