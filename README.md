# Pedidos Granja Integral · Aplicación para celular

Sistema de pedidos de vegetales de la Granja Integral para Servicios de Alimentos.
Se publica gratis con **GitHub Pages** y se instala en el celular como una aplicación.
Los datos se guardan en la **hoja de Google** a través de **Apps Script**.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa (Pedidos, Historial, KPI y Resumen mensual) |
| `manifest.webmanifest` | Nombre, colores e ícono de la app al instalarla |
| `sw.js` | Hace que la app abra rápido en el celular |
| `logo.png`, `icon-*.png`, `apple-touch-icon.png` | Logo e íconos |

## Paso 1 · Preparar Apps Script (la hoja de Google)

1. En Apps Script, reemplace `Código.gs` por el **Code.gs** nuevo y guarde.
2. En `Code.gs`, cambie la clave `CLAVE_APP = 'granja-2026'` por una propia (por ejemplo `granja-tresvalles-8421`).
3. **Implementar → Administrar implementaciones → lápiz**:
   - *Versión:* **Nueva versión**
   - *Ejecutar como:* **Yo**
   - *Quién tiene acceso:* **Cualquier usuario** (es necesario para que la app del celular pueda conectarse)
4. Copie la dirección de la aplicación web (termina en `/exec`).

## Paso 2 · Configurar la app

Abra `index.html`, busque estas dos líneas (cerca del inicio del código) y complételas:

```js
const API_URL="PEGUE_AQUI_LA_URL_DE_APPS_SCRIPT";   // ← la dirección /exec del Paso 1
const CLAVE="granja-2026";                           // ← la misma CLAVE_APP de Code.gs
```

## Paso 3 · Subir a GitHub y publicar

1. En github.com: **New repository** → nombre `granja-integral` → **Public** → **Create repository**.
2. **Add file → Upload files** → arrastre **todos** los archivos de esta carpeta → **Commit changes**.
3. **Settings → Pages** → *Source:* **Deploy from a branch** → *Branch:* **main** / **(root)** → **Save**.
4. En 1–2 minutos aparece la dirección de la app, por ejemplo:
   `https://SU-USUARIO.github.io/granja-integral/`

## Paso 4 · Instalar en el celular

- **Android (Chrome):** abra la dirección → menú ⋮ → **Instalar aplicación** o **Agregar a pantalla principal**.
- **iPhone (Safari):** abra la dirección → botón **Compartir** → **Agregar a pantalla de inicio**.

## Para actualizar más adelante

- Cambios en la app: suba el `index.html` nuevo a GitHub (**Add file → Upload files**). El celular toma la versión nueva la próxima vez que abra la app con internet.
- Cambios en Code.gs: **Implementar → Administrar implementaciones → lápiz → Nueva versión**. La dirección `/exec` no cambia.

## Importante

- La app necesita internet para leer y guardar pedidos.
- La dirección `/exec` y la clave permiten entrar a los datos: compártalas solo con el equipo.
