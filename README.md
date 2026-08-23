# StockJournal — Diario de Trading de Acciones

Diario de trading para acciones (stocks), 100% en el navegador (HTML + JS,
sin build ni dependencias), que sincroniza tus operaciones, riesgo de
cartera, setups y psicología con una hoja de Google Sheets vía Google Apps
Script. Instalable como PWA (funciona como app en móvil y escritorio).

## Estructura del repositorio

```
├── stock-journal.html      ← la app entera (single-file)
├── manifest.json            ← manifest de la PWA
├── icon-192.png
├── icon-512.png
├── icon-512-maskable.png
├── apple-touch-icon.png
└── Code.gs                  ← backend de Google Apps Script (no se sube a GitHub Pages, se pega en Apps Script)
```

## Publicar en GitHub Pages

1. Sube todos los archivos (menos `Code.gs`) a la raíz del repositorio.
2. En el repositorio: **Settings → Pages → Source: Deploy from a branch**,
   selecciona la rama (`main`) y la carpeta raíz (`/`).
3. Espera un par de minutos — tu app quedará en
   `https://TU-USUARIO.github.io/TU-REPO/stock-journal.html`
4. Puedes "Instalar" la web como app desde el navegador (Chrome/Edge:
   icono de instalar en la barra de direcciones; iOS Safari: Compartir →
   Añadir a pantalla de inicio).

## Backend (Google Apps Script)

`Code.gs` **no se sube a GitHub** — va pegado dentro de un Google Sheet
(Extensiones → Apps Script). Instrucciones completas dentro del propio
archivo. Una vez desplegado, copia la URL `/exec` y pégala en el
dashboard: **Google Sheets → URL del Apps Script**.

## Notas

- Todos los datos (operaciones, setups, ajustes...) viven en tu propia
  Google Sheet — este repositorio solo aloja el front-end, no hay ningún
  servidor propio ni base de datos.
- El token `API_SECRET` que configures en `Code.gs` y en el dashboard debe
  coincidir exactamente.
