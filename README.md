# Corporación SOLDERMAR — Sitio Web Corporativo B2B

Landing page corporativa de agroexportación para **Corporación SOLDERMAR**, especializada en el suministro y exportación de palta Hass y Fuerte desde los valles de **Pomabamba** en Áncash y **Sánchez Carrión y Virú** en La Libertad hacia Europa y Asia.

---

## Stack Tecnológico

- **HTML5 Semántico** sin dependencias de empaquetado (despliegue directo como sitio estático).
- **Tailwind CSS** vía CDN con tokens corporativos (`#0B1710` verde bosque, `#F5F4EE` marfil cálido, `#F5A623` ámbar oro).
- **Tipografía:** `Oswald` para titulares monumentales y `Inter` para lectura B2B.
- **Animación y Scroll:** **GSAP 3.12.7 + ScrollTrigger** y **Lenis 1.1.20** (scroll suave e inercial, animaciones exclusivas por GPU con `opacity` y `transform`).
- **Activos optimizados:** Imágenes en `.webp` y clip portuario en `.webm` con carga diferida `loading="lazy"` fuera del primer pantallazo.
- **Idiomas:** Cambio instantáneo **ES / EN** en tiempo real.

---

## Estructura del Proyecto

```text
Pagina_Corporacion_Soldemar/
├── index.html               # Página completa, estilos, traducciones ES/EN y lógica GSAP/Lenis/Formspree
├── README.md                # Documentación técnica y guía de despliegue
└── assets/
    ├── logo.webp            # Logo oficial de Corporación SOLDERMAR con fondo transparente
    ├── hero-avocado.webp    # Fotografía de estudio optimizada para el Hero
    └── port-loop.webm       # Video corto en bucle de terminal marítima para Logística Global
```

---

## Cómo Editar Contenidos y Configuración

Todo el sitio vive en `index.html` para facilitar el mantenimiento sin pasos de compilación:

1. **Datos de contacto y endpoints (`SITE_CONFIG`)**:
   - Ubica la constante `SITE_CONFIG` al inicio del `<script>` final en `index.html`.
   - Desde ahí se centralizan `email`, `whatsappNumber`, `whatsappDisplay`, `facebookUrl` y `formspreeEndpoint`.
   - Para migrar a correo con dominio propio (por ejemplo `export@corporacionsoldemar.com`), basta actualizar `SITE_CONFIG.email`.
2. **Perfil futuro de LinkedIn**:
   - En la sección `#contacto` existe un bloque HTML comentado marcado como `LINKEDIN CORPORATIVO PREPARADO PARA ACTIVACIÓN FUTURA`. Cuando la empresa cree su página de LinkedIn, descomenta ese bloque y actualiza el `href`.
3. **Textos bilingües (`TRANSLATIONS`)**:
   - Inmediatamente debajo de `SITE_CONFIG` se encuentra el objeto `TRANSLATIONS` con las claves `es` y `en` para todas las secciones, tarjetas, rutas y estados del formulario.
   - Regla editorial del proyecto: evitar paréntesis en cualquier texto visible; usar comas, guiones largos `—` o puntos medios `·`.

---

## Ejecución en Local

No requiere instalación ni paso de compilación (`build`). Inicia cualquier servidor estático local en la raíz del proyecto:

```powershell
# Opción 1: Node.js
npx --yes serve .

# Opción 2: Python 3
python -m http.server 8080
```

Luego abre `http://localhost:8080` (o el puerto indicado en consola) en tu navegador.

---

## Activar el Formulario con Formspree

1. Crea una cuenta gratuita en [Formspree](https://formspree.io/) y registra un nuevo formulario apuntando a `corporacionsoldemar@gmail.com`.
2. Copia el ID generado por Formspree (por ejemplo `xyzabcde`).
3. En `index.html`, reemplaza `REEMPLAZAR_CON_ID` en dos lugares:
   - El atributo `action` de `<form id="contact-form" action="https://formspree.io/f/REEMPLAZAR_CON_ID" ...>`
   - La propiedad `formspreeEndpoint` dentro de `SITE_CONFIG`.
4. El formulario envía por `fetch` sin recargar la página, muestra el estado de carga (`Enviando...` / `Sending...`) y despliega la confirmación o el mensaje de error con acceso alternativo a WhatsApp.

---

## Despliegue en GitHub y Cloudflare Pages (Gratis)

### 1. Subir los cambios a GitHub (`WIZAMUDIOAB/soldemar-web`)

```powershell
git add -A
git commit -m "chore: actualizacion de contenido y despliegue"
git push -u origin main
```

### 2. Conectar con Cloudflare Pages

1. Inicia sesión en [Cloudflare Dashboard](https://dash.cloudflare.com/) y ve a **Workers & Pages → Create → Pages → Connect to Git**.
2. Selecciona el repositorio **`WIZAMUDIOAB/soldemar-web`** y la rama **`main`**.
3. Configura los parámetros de compilación como sitio estático:
   - **Framework preset:** `None`
   - **Build command:** *(dejar vacío)*
   - **Build output directory:** `.` (o `/` según la interfaz)
4. Haz clic en **Save and Deploy**. Cada `git push` a `main` actualizará el sitio automáticamente.

### 3. Conectar Dominio Propio (Cuando esté disponible)

1. En tu proyecto de Cloudflare Pages, entra a **Custom domains → Set up a custom domain**.
2. Ingresa tu dominio (por ejemplo `corporacionsoldemar.com` y `www.corporacionsoldemar.com`) y sigue el asistente DNS de Cloudflare para emitir el certificado SSL automático.
3. Actualiza las etiquetas `og:image` en `index.html` con la URL absoluta de tu dominio final (por ejemplo `https://corporacionsoldemar.com/assets/hero-avocado.webp`).
