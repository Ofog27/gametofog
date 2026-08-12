# 🌐 Despliegue del Compositor GAMET

Este documento explica cómo publicar el compositor GAMET en hosting gratuito para acceder desde cualquier dispositivo.

## ⚠️ Advertencia de Seguridad

**La API key de Windy está visible en el código fuente del HTML.** Cualquiera que visite el sitio y revise el código puede verla. Si esto es un problema:

1. **Rotar la key periódicamente** en Windy (si tienen esa opción)
2. **Configurar límites de uso** en el dashboard de Windy (rate limits, allowed domains si está disponible)
3. **Considerar un proxy backend** en el futuro (más complejo)

Para esta versión inicial, la simplicidad del hosting estático vale la pena vs. la complejidad de un backend.

---

## Opción A: GitHub Pages (Recomendado)

### Requisitos
- Cuenta de GitHub (gratis)
- El archivo `index.html` (ya está listo)

### Pasos

1. **Crear repositorio**
   - Ve a https://github.com/new
   - Nombre: `gamet-sccz` (o el que prefieras)
   - Marca como **Public** (obligatorio para GitHub Pages gratis)
   - Desmarca "Add a README file"
   - Click "Create repository"

2. **Subir el archivo**
   - En la página del repo nuevo, click "uploading an existing file"
   - Arrastra `index.html` desde tu carpeta `/Users/prometeo/Downloads/Normativa/`
   - Click "Commit changes"

3. **Habilitar GitHub Pages**
   - En el repo, ve a **Settings** → **Pages** (menú lateral izquierdo)
   - En "Source", selecciona `main` branch y `/ (root)` folder
   - Click "Save"
   - Espera 1-2 minutos

4. **Acceder**
   - La URL será: `https://[tu-usuario].github.io/gamet-sccz/`
   - GitHub te la muestra en la sección Pages
   - Comparte esa URL con tu equipo

### Actualizar después

Cuando hagas cambios al HTML:
1. Ve al repo en GitHub
2. Click en `index.html`
3. Click en el ícono del lápiz (editar)
4. Pega el nuevo contenido
5. Scroll abajo → "Commit changes"
6. Espera 30 segundos y recarga la página

---

## Opción B: Netlify (Alternativa)

### Requisitos
- Cuenta de Netlify (gratis, puedes usar tu email de Apple)
- El archivo `index.html`

### Pasos

1. **Crear cuenta**
   - Ve a https://netlify.com
   - Click "Sign up" → puedes usar GitHub, GitLab, o email

2. **Deploy manual**
   - Una vez logueado, verás "Add new site" → "Deploy manually"
   - Arrastra la carpeta `/Users/prometeo/Downloads/Normativa/` completa (o solo `index.html`)
   - Netlify la sube y publica automáticamente

3. **Acceder**
   - Te da una URL aleatoria tipo `https://curious-dolphin-a1b2c3.netlify.app`
   - Puedes cambiar el subdominio en Site settings → Domain management

### Actualizar después

1. Ve a tu sitio en Netlify dashboard
2. Click "Deploys" → "Drag and drop" en la zona de uploads
3. Arrastra el `index.html` actualizado
4. Se republica automáticamente

---

## Opción C: Cloudflare Pages

### Requisitos
- Cuenta de Cloudflare (gratis)
- Repositorio GitHub (puedes crear uno primero con la Opción A)

### Pasos

1. **Crear cuenta**
   - Ve a https://pages.cloudflare.com
   - Sign up (gratis)

2. **Conectar GitHub**
   - En Cloudflare Pages dashboard, "Create a project"
   - "Connect to Git" → autoriza GitHub
   - Selecciona el repo `gamet-sccz`

3. **Configurar build**
   - Framework preset: None
   - Build command: (dejar vacío)
   - Build output directory: `/`
   - Click "Save and Deploy"

4. **Acceder**
   - URL tipo `https://gamet-sccz.pages.dev`
   - Puedes configurar un dominio custom gratis

### Actualizar después

Cada vez que hagas `git push` al repo de GitHub, Cloudflare redeploya automáticamente.

---

## Verificación

Después de desplegar, verifica:

1. ✅ La página carga sin errores 404
2. ✅ Los 4 slots de validez (00/06, 06/12, 12/18, 18/00) son clickeables
3. ✅ El botón "Generar GAMET requerido" funciona
4. ✅ Se muestra el mensaje GAMET en el preview (derecha)
5. ✅ Los enlaces a GRAMET, SIGWX, Ventusky, foremap abren en nueva pestaña

Si algo falla:
- Revisa la consola del navegador (F12 → Console)
- Verifica que la API key de Windy sea correcta y esté activa
- Comprueba que Windy API permita requests desde tu dominio (CORS)

---

## Alternativa: Solo archivo local

Si prefieres NO publicar en internet y mantenerlo local:

1. Renombra `gamet-standalone.html` de vuelta si lo cambiaste
2. Guárdalo en una carpeta sincronizada (iCloud Drive, Dropbox, Google Drive)
3. Abre el HTML directo desde el navegador en cualquier dispositivo con acceso a esa carpeta
4. Funciona igual, sin hosting público

---

## Soporte

Si tienes problemas con el deploy o ves errores después de publicar, revisa:

1. **Error de CORS**: "Access-Control-Allow-Origin"
   - La API de Windy debe permitir requests desde tu dominio
   - Verifica la configuración en el dashboard de Windy

2. **API key inválida**: Error 401 o 403
   - Verifica que la key esté bien copiada en `index.html` (línea ~183)
   - Confirma que la key esté activa en Windy

3. **Datos no cargan**: Timeout o sin resultados
   - Revisa que tu navegador tenga conexión
   - Intenta con otro navegador (Chrome, Firefox, Safari)

---

## Próximos pasos opcionales

Una vez funcionando, podrías:

- **Dominio custom**: Muchos servicios permiten vincular tu propio dominio (ej. `gamet.tudominio.cl`)
- **Autenticación básica**: Netlify y Cloudflare ofrecen password protection en planes pagos ($)
- **Analytics**: Añadir Google Analytics o similar para ver cuántas veces se usa
- **Backend proxy**: Crear un pequeño servidor (Node.js en Vercel/Railway) que oculte la API key

Por ahora, con hosting estático ya tienes la app funcional y accesible desde cualquier lugar.
