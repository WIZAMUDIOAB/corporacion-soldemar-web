# Corporación SOLDEMAR — Sitio Web Corporativo B2B

**Sitio en producción:** [https://corporacionsoldemar.pages.dev](https://corporacionsoldemar.pages.dev)

Landing page corporativa de agroexportación para **Corporación SOLDEMAR**, especializada en el suministro y exportación de palta Hass y Fuerte desde los valles de **Pomabamba** en Áncash y **Sánchez Carrión y Virú** en La Libertad hacia Europa y Asia.

---

## Stack Tecnológico

- **HTML5 Semántico** sin dependencias de empaquetado — despliegue directo como sitio estático.
- **Tailwind CSS** vía CDN con tokens corporativos · `#0B1710` verde bosque, `#F5F4EE` marfil cálido, `#F5A623` ámbar oro.
- **Tipografía:** `Oswald` para titulares monumentales y `Inter` para lectura B2B.
- **Animación y Scroll:** **GSAP 3.12.7 + ScrollTrigger** y **Lenis 1.1.20** — scroll suave e inercial, animaciones exclusivas por GPU con `opacity` y `transform`.
- **Activos optimizados:** Imágenes en `.webp` y clip portuario en `.webm` con carga diferida `loading="lazy"` fuera del primer pantallazo.
- **Idiomas:** Cambio instantáneo **ES / EN** en tiempo real.

---

## Estructura del Proyecto

```text
Pagina_Corporacion_Soldemar/
├── .gitignore               # Excluye la carpeta limpia de despliegue dist/
├── index.html               # Página completa, estilos, SEO/OG, traducciones ES/EN y lógica GSAP/Lenis/Formspree
├── README.md                # Documentación técnica y guía de despliegue — no se publica en dist/
└── assets/
    ├── logo.webp            # Logo oficial y favicon de Corporación SOLDEMAR con fondo transparente
    ├── hero-avocado.webp    # Fotografía de estudio optimizada para el Hero y Open Graph
    └── port-loop.webm       # Video corto en bucle de terminal marítima para Logística Global
```

---

## Cómo Editar Contenidos y Configuración

Todo el sitio vive en `index.html` para facilitar el mantenimiento sin pasos de compilación:

1. **Datos de contacto y endpoints — `SITE_CONFIG`**:
   - Ubica la constante `SITE_CONFIG` al inicio del `<script>` final en `index.html`.
   - Desde ahí se centralizan `email` · `corporacionsoldemar@gmail.com`, `whatsappNumber`, `whatsappDisplay` · `+51 993 513 420`, `facebookUrl` y `formspreeEndpoint` · `https://formspree.io/f/xaeognlr`.
   - Para migrar a correo con dominio propio, por ejemplo `export@corporacionsoldemar.com`, basta actualizar `SITE_CONFIG.email`.
2. **Perfil futuro de LinkedIn**:
   - En la sección `#contacto` existe un bloque HTML comentado marcado como `LINKEDIN CORPORATIVO PREPARADO PARA ACTIVACIÓN FUTURA`. Cuando la empresa cree su página de LinkedIn, descomenta ese bloque y actualiza el `href`.
3. **Textos bilingües — `TRANSLATIONS`**:
   - Inmediatamente debajo de `SITE_CONFIG` se encuentra el objeto `TRANSLATIONS` con las claves `es` y `en` para todas las secciones, tarjetas, rutas y estados del formulario.
   - Regla editorial del proyecto: cero paréntesis en cualquier texto visible; usar comas, guiones largos `—` o puntos medios `·`.

---

## Ejecución en Local

No requiere instalación ni paso de compilación. Inicia cualquier servidor estático local en la raíz del proyecto:

```powershell
# Opción 1: Node.js
npx --yes serve .

# Opción 2: Python 3
python -m http.server 8080
```

Luego abre `http://localhost:8080` en tu navegador.

---

## Formulario de Contacto Activo con Formspree

El formulario `#contact-form` está activo en producción apuntando a `https://formspree.io/f/xaeognlr` tanto en el atributo `action` como en `SITE_CONFIG.formspreeEndpoint`, con envío asíncrono vía `fetch` usando método `POST` y cabecera `Accept: application/json`, mostrando mensajes de estado bilingües sin recargar la página.

Campos incluidos en el formulario:
- `nombre` — texto obligatorio
- `empresa` — texto obligatorio
- `email` — tipo `email` obligatorio · placeholder ES `nombre@empresa.com`, EN `name@company.com`
- `pais` — texto obligatorio
- `volumen` — texto opcional
- `mensaje` — área de texto obligatoria
- `_subject` — campo oculto con asunto `"Nueva cotización web — Corporación SOLDEMAR"`
- `_gotcha` — campo trampa anti-spam oculto visualmente con `display:none`

---

## Respaldo en GitHub y Despliegue en Cloudflare Pages con Wrangler

### 1. Subir los cambios a GitHub — `WIZAMUDIOAB/corporacion-soldemar-web`

```powershell
git add -A
git commit -m "Update Cloudflare Pages domain to corporacionsoldemar"
git push -u origin main
```

### 2. Preparar la carpeta limpia `dist/`

Para publicar únicamente archivos estáticos públicos — sin `.git`, `README.md` ni documentos `.md` — prepara una carpeta `dist/` temporal ignorada por Git en `.gitignore` con solo `index.html` y `assets/`:

```powershell
Remove-Item -Recurse -Force dist -ErrorAction SilentlyContinue
New-Item -ItemType Directory -Path dist | Out-Null
Copy-Item index.html dist/
Copy-Item -Recurse assets dist/assets
```

### 3. Autenticar y desplegar con Wrangler en Cloudflare Pages

Configura primero el Account ID de Cloudflare y despliega directamente sobre la rama `main`:

```powershell
$env:CLOUDFLARE_ACCOUNT_ID="<TU_CLOUDFLARE_ACCOUNT_ID>"

# Verificar sesión activa
npx wrangler whoami

# Crear el proyecto la primera vez con rama de producción main
npx wrangler pages project create corporacionsoldemar --production-branch=main

# Desplegar producción desde dist/
npx wrangler pages deploy dist --project-name=corporacionsoldemar --branch=main
```

URL pública esperada en producción: `https://corporacionsoldemar.pages.dev`.

### 4. Conectar Dominio Propio — Cuando esté disponible

1. En tu proyecto `corporacionsoldemar` de Cloudflare Pages, entra a **Custom domains → Set up a custom domain**.
2. Ingresa tu dominio, por ejemplo `corporacionsoldemar.com` y `www.corporacionsoldemar.com`, y sigue el asistente DNS de Cloudflare para emitir el certificado SSL automático.
3. Actualiza `og:url`, `og:image` y `twitter:image` en `<head>` de `index.html` con tu dominio final.
