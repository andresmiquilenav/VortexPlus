# VORTEX + · Compra semanal (Patio Constructor)

Sitio estático de un solo archivo (`index.html`). No necesita build ni dependencias.

## Subir a Vercel como proyecto nuevo
1. Sube esta carpeta a un repositorio de GitHub.
2. En vercel.com: Add New > Project > importa el repositorio.
3. Framework Preset: **Other**. Deja vacíos Build Command y Output Directory.
4. Deploy.

Con la CLI: `npm i -g vercel`, luego dentro de la carpeta `vercel --prod`.

## Integrar en el proyecto Vortex existente
- Next.js, Vite o React (CRA): copia `index.html` a `public/compra-semanal/index.html`. Quedará en `/compra-semanal`.
- Sitio estático: copia la carpeta y enlázala desde el menú.

## Datos
Los valores, proveedores y stocks de seguridad se guardan en el navegador (localStorage), por dispositivo y dominio. Al cambiar de dominio parte con los valores iniciales.
