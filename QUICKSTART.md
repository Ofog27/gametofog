# 🚀 Guía Rápida: Publicar en GitHub Pages

## Pasos (5 minutos)

### 1. Subir a GitHub

#### Opción A: Por la web (sin Git instalado)

1. Ve a https://github.com/new
2. Nombre del repo: `gamet-sccz` (o el que prefieras)
3. **Marca "Public"** ← importante para Pages gratis
4. Click **"Create repository"**
5. En la página siguiente, click **"uploading an existing file"**
6. Arrastra estos 3 archivos desde `/Users/prometeo/Downloads/Normativa/`:
   - `index.html` ← el compositor
   - `README.md` ← descripción del proyecto
   - `.gitignore` ← archivos a ignorar
7. Scroll abajo → **"Commit changes"**

#### Opción B: Por línea de comando (si tienes Git)

```bash
cd /Users/prometeo/Downloads/Normativa
git init
git add index.html README.md .gitignore
git commit -m "Initial commit - Compositor GAMET SCCZ"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/gamet-sccz.git
git push -u origin main
```

(Reemplaza `TU-USUARIO` con tu username de GitHub)

---

### 2. Habilitar GitHub Pages

1. En tu repo, click **Settings** (arriba a la derecha)
2. En el menú lateral izquierdo, scroll a **Pages**
3. En "Source":
   - Branch: selecciona `main`
   - Folder: selecciona `/ (root)`
4. Click **"Save"**
5. Espera 1-2 minutos (GitHub construye el sitio)
6. Refresca la página de Settings → Pages

Verás un mensaje verde:

> ✅ Your site is live at https://TU-USUARIO.github.io/gamet-sccz/

---

### 3. Probar

1. Abre la URL en tu navegador
2. Debería cargar el compositor GAMET
3. Prueba generar un GAMET para verificar que funciona

---

## Actualizar después

Cuando edites el `index.html` (nuevas features, correcciones):

### Por la web:
1. Ve al repo en GitHub
2. Click en `index.html`
3. Click el ícono del lápiz (esquina superior derecha del archivo)
4. Pega el contenido actualizado
5. Scroll abajo → **"Commit changes"**
6. Espera 30 segundos y refresca tu sitio

### Por línea de comando:
```bash
cd /Users/prometeo/Downloads/Normativa
git add index.html
git commit -m "Update: descripción del cambio"
git push
```

GitHub Pages redeploya automáticamente.

---

## Compartir con tu equipo

Una vez publicado, comparte la URL:

```
https://TU-USUARIO.github.io/gamet-sccz/
```

Todos pueden acceder sin cuenta de GitHub (es público).

---

## Solución de problemas

**❌ "404 - Page not found"**
- Verifica que habilitaste Pages en Settings
- Confirma que el archivo se llama `index.html` (no `gamet-standalone.html`)
- Espera 2-3 minutos más (el deploy puede tardar)

**❌ "Failed to load resource: net::ERR_BLOCKED_BY_CLIENT"**
- Desactiva bloqueadores de ads/scripts (uBlock, AdGuard)
- O añade `github.io` a la lista blanca

**❌ "Windy API error 401/403"**
- Verifica que la API key en `index.html` (línea 183) sea correcta
- Comprueba que la key esté activa en tu dashboard de Windy

**❌ "CORS policy error"**
- Windy debe permitir requests desde `github.io`
- Revisa la configuración de allowed origins en Windy (si existe)

---

## Siguiente paso opcional: Dominio custom

Si quieres algo como `gamet.tudominio.cl` en vez de `github.io`:

1. En tu registrador de dominio (ej. NIC Chile), añade un registro CNAME:
   ```
   gamet.tudominio.cl  →  TU-USUARIO.github.io
   ```

2. En GitHub, ve a Settings → Pages → Custom domain
3. Escribe `gamet.tudominio.cl`
4. Click "Save"
5. Marca "Enforce HTTPS"

Espera 10-15 minutos a que propague el DNS.

---

¡Listo! Ahora tienes el compositor GAMET accesible desde cualquier navegador.
