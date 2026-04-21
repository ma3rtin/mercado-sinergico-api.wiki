# Hardening de Seguridad

Estos cambios fueron realizados en las branches `fix/claude-security` de frontend y backend. Se necesita testear que todo funcione correctamente previo al merge.

## Backend

### 1. Tokens JWT con expiración (`auth/jwt.ts`)
Los tokens nunca vencían. Un token robado daba acceso permanente.
→ `expiresIn: '7d'`

---

### 2. Endpoints admin sin autenticación (`routes/modules/`)
Cualquiera podía crear, editar o eliminar productos, paquetes y publicaciones sin estar logueado.
→ `authMiddleware + rolMiddleware(['Admin'])` en todos los endpoints de escritura de `producto`, `paqueteBase` y `paquetePublicado` (POST, PUT, DELETE y todas las acciones de gestión).

---

### 3. Rate limiting en login (`routes/modules/usuario.route.ts`)
Sin límite de intentos: brute force trivial contra `/login`.
→ `express-rate-limit`: 10 requests / 15 min en `/login`, `/registrar` y `/login-firebase`.

---

### 4. Headers de seguridad HTTP (`server/server.ts`)
Sin cabeceras de protección: sin `X-Frame-Options`, sin `X-Content-Type-Options`, etc.
→ `helmet()` agregado al inicio del stack de middlewares.

---

### 5. CORS solo HTTPS en producción (`server/server.ts`)
El allowlist incluía `http://mercadosinergico.com.ar` — en producción se aceptaban requests sin cifrar.
→ Eliminadas las dos entradas `http://` del dominio de producción. Localhost sigue igual.

---

### 6. Error handler filtraba stack traces (`middlewares/errorHandler.middleware.ts`)
Las respuestas 500 incluían `details: err.message` — exponía mensajes internos de Prisma/DB al cliente.
→ Eliminado el campo `details`. El error interno sigue logueándose en servidor.

---

### 7. Webhook de Mercado Pago roto + sin verificación de firma (`payments/mercadopago/`)
**Doble problema:**
- El body llegaba como `Buffer` (por `express.raw`) y nunca se parseaba → el webhook era silenciosamente un no-op: ningún pago se confirmaba por esta vía.
- Sin verificación de firma: cualquiera podía forjar un POST y "confirmar" pagos inexistentes.

→ Se parsea el Buffer a JSON correctamente.
→ Verificación HMAC-SHA256 con `timingSafeEqual` (resistente a timing attacks). Se activa configurando `MP_WEBHOOK_SECRET` en `.env` con el secret del dashboard de Mercado Pago (Webhooks → tu URL).

---

### 8. `process.env` directo en lugar del objeto `envs` (`payments/mercadopago/mercadopago.service.ts`)
El token de Mercado Pago se leía con `process.env.MERCADOPAGO_ACCESS_TOKEN!` saltándose la validación centralizada de `envs`.
→ Reemplazado por `envs.MERCADOPAGO_ACCESS_TOKEN`.

---

## Frontend

### 9. Tokens en `console.log` (`pages/login/login.ts`)
Tres llamadas logueaban el JWT y el objeto usuario completo. Visible en DevTools y en cualquier sistema de recolección de logs del browser.
→ Eliminados los tres `console.log`.

---

### 10. Redirect a Mercado Pago sin validar URL (`pages/mis-pedidos/mis-pedidos.ts`)
`window.location.href = response.checkoutUrl.checkoutUrl` redirigía a cualquier URL que devolviera el backend. Si el backend fuera comprometido o hubiera un MITM, se podría redirigir a un sitio de phishing.
→ Whitelist de dominios permitidos antes del redirect: `mercadopago.com`, `mercadopago.com.ar`, `mercadolibre.com`.

---

### 11. `localStorage` → `sessionStorage` para dato de pago (`pages/mis-pedidos/mis-pedidos.ts`)
`pedido_en_pago` se guardaba en `localStorage` (persiste entre sesiones, accesible desde JS).
→ Cambiado a `sessionStorage` (se limpia al cerrar el tab).

---

### 12. Decode de JWT sin validación de estructura (`services/auth/auth.service.ts`)
`atob(token.split('.')[1])` fallaba sin mensaje útil si el token estaba malformado. No se verificaba que tuviera 3 partes ni que el campo `rol` existiera.
→ Se valida que el token tenga exactamente 3 partes y que `payload.rol` sea un string antes de retornarlo.

---

## Pendiente de configurar

| Variable | Dónde obtenerla | Efecto |
|----------|-----------------|--------|
| `MP_WEBHOOK_SECRET` | Dashboard MP → Webhooks → tu URL | Activa verificación de firma en el webhook. Sin ella, el webhook funciona pero no verifica autenticidad. |
