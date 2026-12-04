# GSMPROARG Servicio Técnico — Paquete de Subida a Hosting Web

Este paquete contiene los archivos listos para subir directamente a la carpeta pública de tu hosting web (`public_html` o `www`), **sin clientes precargados** y con acceso al panel mediante el botón **Técnico**.

## Archivos incluidos

1. `index.html` — Estructura de la web pública de consulta y el panel de gestión.
2. `assets/styles.css` — Estilos responsivos (modo claro y oscuro) y reglas de impresión A4 por duplicado.
3. `assets/app.js` — Lógica de órdenes, base de clientes con autocompletado, firma digital/manual, WhatsApp, usuarios/contraseñas e impresión A4.

## Acceso inicial del Administrador

- **Usuario:** `admin`
- **Contraseña:** `admin123`

> Recomendación: una vez que subas la web a tu hosting, iniciá sesión como `admin`, entrá a **Panel taller → Usuarios y claves** para crear las cuentas de tus técnicos y cambiá tu contraseña en cuanto lo creas conveniente.

## Cómo subirlo a tu hosting

1. Subí `index.html` a la raíz de tu dominio (`public_html/index.html`).
2. Creá la carpeta `assets` dentro de `public_html` y subí `styles.css` y `app.js` dentro de `public_html/assets/`.
3. Abrí tu dominio en el navegador: arrancará limpio (0 clientes y 0 órdenes) y listo para operar.
