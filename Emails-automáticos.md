# 📧 Arquitectura y Flujo de Emails

Este documento detalla cómo funciona el sistema de envío de correos electrónicos en la aplicación Mercado Sinérgico, su arquitectura técnica basada en eventos, y el flujo paso a paso desde que un paquete se completa hasta que la compra se confirma.

---

## 🏗️ Implementación Técnica (Resend + Nodemailer)

El servicio de correos ([EmailService](file:///home/martin/Dev/mercado-sinergico-api/src/services/email.service.ts#16-61) en [src/services/email.service.ts](file:///home/martin/Dev/mercado-sinergico-api/src/services/email.service.ts)) utiliza **Nodemailer** configurado para trabajar tanto con **Resend** (entorno de producción preferido) como adaptadores tradicionales (ej. Gmail). 

La configuración del `transporter` detecta automáticamente qué servicio usar basándose en las variables de entorno (`MAILER_SERVICE`, `MAILER_EMAIL`, `MAILER_SECRET_KEY`).

### Plantillas (Handlebars)
En lugar de enviar HTML plano y rígido desde el código, el servicio usa **Handlebars** ([.hbs](file:///home/martin/Dev/mercado-sinergico-api/src/templates/emails/admin-paquete-completado.hbs)). Las plantillas están almacenadas centralmente en `src/templates/emails/` y el servicio inyecta variables dinámicas (como el nombre del paquete o links) usando el objeto `context` al momento de enviar.

---

## ⚡ El Flujo Híbrido: Eventos y Disparos Manuales

El envío de emails relacionados a la completitud de un paquete está dividido en dos grandes etapas: **El disparo automático (Notificación de Meta)** y **El disparo manual (Confirmación Logística)**.

### Paso 1: Disparo Automático (Event-Driven) 🤖
La aplicación evita acoplar el envío de correos a la lógica de pagos o carritos. En su lugar, utiliza un Bus de Eventos (`despachadorEventosApp`).

1. **El Gatillo:** Cuando un usuario realiza una acción que llena el 100% de la capacidad de un paquete (por ejemplo, en `pedidoPago.service.ts` al confirmar un pago), el sistema emite el evento `PAQUETE_COMPLETADO`.
2. **El Oyente:** El archivo `src/events/oyentes/oyentePaquete.ts` escucha este evento en segundo plano para no demorar la respuesta HTTP del usuario que gatilló la acción.
3. **Mails de Aviso:** El oyente realiza dos acciones de comunicación:
   - Recopila todos los usuarios con estado "Aprobado/Pagado" en ese paquete y les envía la plantilla `'comprador-paquete-completado.hbs'`. *(Mensaje: "¡Lo logramos! El paquete llegó a su meta").*
   - Recopila a todos los usuarios con rol de `Administrador` y les envía `'admin-paquete-completado.hbs'`. *(Mensaje: "🚨 Acción Requerida: Un paquete se completó, contactá al fabricante").*

> [!NOTE]
> Este paso es vital porque le avisa a los compradores que la compra grupal fue un éxito sin confirmar falsamente fechas de envío (ya que el fabricante aún no procesó logística).

### Paso 2: Disparo Manual (Admin Dashboard) 👤
Una vez que el Administrador recibió el correo de alerta, procede fuera del sistema a realizar la compra mayorista con el fabricante o importador.

1. **La Acción:** Una vez que la logística está coordinada y los productos están en camino a la zona de distribución, el Administrador ingresa al Dashboard.
2. **El Endpoint:** El Admin hace clic en un botón de "Confirmar Compra/Notificar Usuarios". Esto hace una petición `POST` al endpoint `/api/paquetes-publicados/:id/confirmar`.
3. **El Cierre:** El `paquetePublicado.service.ts` atiende este endpoint, cambia el estado del paquete en la base de datos a `Cerrado`, vuelve a buscar a todos los compradores válidos y emite el último correo usando la plantilla `'comprador-compra-confirmada.hbs'`. *(Mensaje: "✅ Compra Confirmada. Tu pedido ya está en camino/listo para retirar").*

---

## 💡 Resumen de Diseño

El separar este flujo resuelve problemas clave de e-commerce y compras grupales:
- **Desacoplamiento Técinco:** El usuario que hace el último pago no sufre tiempos de carga extra esperando que el servidor mande 40 emails. Todo lo manejan los eventos (Listeners).
- **Expectativas Claras:** Se notifica el éxito del grupo inmediatamente, pero se reserva la confirmación de entrega para cuando el humano interviene y se asegura de que no hubo problemas técnicos con el stock del fabricante.
- **Escalabilidad:** Implementar Resend asegura que los correos masivos no caigan en bandejas de spam ni tengan cuellos de botella por límites del SMTP.
