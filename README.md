# XF CODE Store

Tienda de scripts y recursos para FiveM. Incluye catálogo, carrito, login con
Discord, área de cliente con licencias, panel de administración y pago con
PayPal.

Sitio: https://xfcode.xyz

## Páginas

| Ruta | Descripción |
| --- | --- |
| `/` | Inicio y catálogo de productos |
| `/Tienda` | Catálogo alternativo |
| `/Producto?id=...` | Detalle del producto |
| `/Carrito` | Carrito y checkout con PayPal |
| `/Login` | Inicio de sesión con Discord |
| `/AreaCliente` | Compras, descargas y licencias |
| `/Admin` | Panel de administración (solo staff) |

## Ejecutar en local

Requiere Node.js 18 o superior.

```bash
npm install
copy .env.example .env
npm start
```

El servidor queda en `http://localhost:3000`.

El archivo `.env` solo es necesario para el checkout de PayPal del backend
local (`/api/paypal/*`). La tienda estática usa el SDK de PayPal directamente
desde el navegador.

## Publicar en GitHub Pages

1. Subir estos archivos a la rama `main` del repositorio `jhonexe/xfcode`.
2. En GitHub: **Settings → Pages**.
3. En **Source** elegir **Deploy from a branch**.
4. Rama `main`, carpeta `/ (root)` y guardar.
5. El archivo `CNAME` ya contiene `xfcode.xyz`.

### DNS en Cloudflare

En el panel de Cloudflare del dominio `xfcode.xyz`:

| Tipo | Nombre | Valor | Proxy |
| --- | --- | --- | --- |
| CNAME | `@` | `jhonexe.github.io` | DNS only (gris) |
| CNAME | `www` | `xfcode.xyz` | DNS only (gris) |

Si el proxy de Cloudflare queda activado (naranja), GitHub Pages puede
mostrar errores de certificado o redirecciones. Lo más simple es dejarlo en
**DNS only** hasta que GitHub emita el certificado y luego activar el proxy.

En GitHub, después de configurar el DNS, activar **Enforce HTTPS**.

## Servicios que usa la tienda

- **Firebase Firestore** (`xfcode-e3805`): productos, usuarios, compras y
  licencias. La configuración web está incluida en cada página.
- **Discord OAuth**: login de clientes y staff. El `client_id` está en el
  código y la URL de redirección debe estar registrada en el Discord
  Developer Portal.
- **PayPal**: el `client_id` público está en `Carrito.html`.

## Pendientes recomendados (seguridad)

Estos puntos vienen de la versión original y conviene resolverlos antes de
vender de forma masiva:

1. **Reglas de Firestore**: el panel escribe directamente desde el navegador.
   Las reglas deben impedir escrituras de clientes normales y validar que solo
   el staff pueda modificar productos, usuarios y licencias.
2. **Pago en el navegador**: hoy el carrito captura el pago con el SDK de
   PayPal en el cliente. Para producción se recomienda crear y capturar la
   orden en un backend y verificar el monto contra el precio real del producto.
3. **Administradores en el código**: los IDs y nombres de staff están en los
   HTML. Funciona, pero es mejor moverlos a Firestore o a un backend.
4. **Backend**: GitHub Pages es solo estático. Si se activa la verificación de
   pagos o licencias en servidor, habría que desplegar la API en un servicio
   aparte (Vercel, Render, Cloudflare Workers, etc.).

## Archivos

- `server.js`: servidor local opcional.
- `api/create-checkout-session.js`: endpoint de ejemplo para Stripe, no se usa
  en GitHub Pages.
- `files/`: logos e imágenes.
