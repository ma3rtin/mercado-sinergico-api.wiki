# 📖 Wiki de Mercado Sinérgico API — Inicio (Local)

Bienvenido a la documentación técnica del backend de **Mercado Sinérgico** (NestJS, Prisma ORM, MariaDB/MySQL). Este espacio centraliza el conocimiento del proyecto, sus flujos de negocio, especificaciones de la API, lineamientos de base de datos, seguridad y automatización con IA.

---

## 🔍 Índice de Contenidos

### 1. [Documentación de Procesos y Estados](Documentacion.md)
Describe la lógica central de negocio del Mercado Sinérgico, enfocándose en el ciclo de vida de las compras grupales y los productos.
* **Estados de Paquetes Publicados:** Ciclo de vida del paquete (*Activo, Completo, Confirmado, Entregado, Cancelado*) y los disparadores automáticos/manuales.
* **Estados de Pedidos:** Ciclo de vida del pedido de un usuario (*Pendiente, Pagado, Reembolsado, En preparación, En camino, Recibido*).
* **Flujos Visuales:** Diagramas de secuencia y transición de estados para el flujo de pago con Mercado Pago y el flujo de reembolso.

### 2. [Endpoints de la API](Endpoints.md)
Documentación técnica de referencia para el consumo de la API. Detalla la URL base, métodos HTTP, requerimientos de autenticación, body y respuestas para:
* **Usuarios:** Registro, login, Firebase login, perfil y direcciones.
* **Productos:** Listado, filtros, creación, detalle y variantes para productos Sinérgicos y Energéticos.
* **Paquetes (Base y Publicados):** Plantillas y publicaciones de compras grupales.
* **Pedidos y Pagos:** Creación de órdenes y procesamiento de webhooks de Mercado Pago.

### 3. [Arquitectura y Flujo de Emails](Emails-automaticos.md)
Detalle del sistema de notificaciones por correo electrónico de la aplicación.
* **Transporter:** Configuración de `Nodemailer` adaptado a `Resend` o SMTP tradicional.
* **Handlebars (.hbs):** Plantillas dinámicas de emails almacenadas en `src/templates/emails/`.
* **Eventos asíncronos:** Desacoplamiento del flujo principal mediante un Bus de Eventos (`despachadorEventosApp`) que emite la señal `PAQUETE_COMPLETADO` para procesar los envíos en segundo plano.

### 4. [Migraciones y Cambios en el Schema](Migraciones-Cambios-en-el-Schema.md)
Guía paso a paso para realizar modificaciones estructurales en la base de datos usando Prisma ORM.
* **Flujo Local:** Modificar `prisma/schema.prisma` y generar las migraciones con `npx prisma migrate dev`.
* **Despliegue Seguro:** Ejecución automática de `npx prisma migrate deploy` en Northflank.
* **Buenas Prácticas:** Manejo de renombres de columnas con `RENAME COLUMN`, campos `NOT NULL` con datos existentes y resolución de conflictos.

### 5. [Hardening de Seguridad](Seguridad.md)
Registro de las mejoras de seguridad implementadas en el backend y el frontend.
* **Autenticación y Autorización:** Expiración de tokens JWT y protección con roles (`Admin`).
* **Defensa de la API:** `helmet` para headers HTTP, Rate Limiting en login/registro, y sanitización de errores.
* **Pasarelas de Pago:** Verificación criptográfica HMAC-SHA256 para firmas de webhooks de Mercado Pago.

### 6. [Guía de Agentes de IA (Skills & Contexto)](Agentes-Skills-contexto-mas.md)
Explica la organización de las reglas locales de desarrollo en la carpeta `.agents/`.
* **Estructura:** Uso del archivo global `AGENTS.md` y habilidades personalizadas en `.agents/skills/<habilidad>/SKILL.md`.

---

## 🛠️ Cómo actualizar esta documentación
Para mantener la wiki sincronizada, podés realizar tus cambios directamente en estos archivos locales y luego subirlos al repositorio de la wiki en GitHub, o viceversa.
