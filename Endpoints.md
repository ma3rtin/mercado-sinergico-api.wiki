# 📚 Documentación de Endpoints

## Índice
- [Usuarios](#-usuarios)
- [Productos](#-productos)
- [Paquetes Base](#-paquetes-base)
- [Paquetes Publicados](#-paquetes-publicados)
- [Pedidos](#-pedidos)
- [Zonas](#-zonas)
- [Localidades](#-localidades)
- [Plantillas](#-plantillas)
- [Marcas](#-marcas)
- [Categorías](#-categorías)
- [Pagos](#-pagos)

---

# 👤 Usuarios

Base URL: `/api/usuarios`

## Endpoints

### 1. Registrar usuario
Crea una nueva cuenta de usuario.

**Endpoint:** `POST /api/usuarios/registrar`
**Autenticación:** No requerida

**Body:**
```json
{
  "email": "usuario@example.com",
  "nombre": "Juan Pérez",
  "contraseña": "Password123!",
  "telefono": "1122334455",
  "fecha_nac": "1995-05-15"
}
```

**Respuestas:**

✅ **201 Created**
```json
{
  "id": 1,
  "email": "usuario@example.com",
  "nombre": "Juan Pérez",
  "telefono": "1122334455",
  "fecha_nac": "1995-05-15T00:00:00.000Z",
  "imagen_url": "https://url-to-avatar...",
  "rolId": 2,
  "createdAt": "2024-01-01T10:00:00.000Z",
  "updatedAt": "2024-01-01T10:00:00.000Z"
}
```

❌ **400 Bad Request**
```json
{
  "message": "El email ya se encuentra registrado"
}
```

### 2. Iniciar sesión
Inicia sesión con email y contraseña.

**Endpoint:** `POST /api/usuarios/login`
**Autenticación:** No requerida

**Body:**
```json
{
  "email": "usuario@example.com",
  "contraseña": "Password123!"
}
```

**Respuestas:**

✅ **200 OK**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

❌ **401 Unauthorized**
```json
{
  "message": "Credenciales incorrectas"
}
```

### 3. Login con Firebase
Inicia sesión usando un token de Firebase.

**Endpoint:** `POST /api/usuarios/login-firebase`
**Autenticación:** Firebase Token (Bearer Token en Authorization header)

**Respuestas:**

✅ **200 OK**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": 1,
    "email": "usuario@example.com",
    "nombre": "Juan Pérez",
    "rol": {
      "nombre": "Usuario"
    }
  }
}
```

### 4. Obtener perfil
Obtiene los datos del usuario autenticado.

**Endpoint:** `GET /api/usuarios/me`
**Autenticación:** Requerida (JWT)

**Respuestas:**

✅ **200 OK**
```json
{
  "id": 1,
  "email": "usuario@example.com",
  "nombre": "Juan Pérez",
  "rol": {
    "nombre": "Usuario"
  },
  "localidad": null,
  "direccion": null
}
```

### 5. Actualizar perfil
Actualiza datos del usuario y opcionalmente su imagen.

**Endpoint:** `PATCH /api/usuarios/me`
**Autenticación:** Requerida (JWT)
**Content-Type:** `multipart/form-data`

**Body (FormData):**
- `nombre`: "Juan Carlos" (opcional)
- `telefono`: "1122334455" (opcional)
- `fecha_nac`: "1995-05-15" (opcional)
- `imagen`: [Archivo] (opcional)

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Perfil actualizado correctamente",
  "usuario": {
    "id": 1,
    "email": "usuario@example.com",
    "nombre": "Juan Carlos",
    // ... otros campos actualizados
  }
}
```

### 6. Registrar dirección
Registra una dirección para el usuario actual.

**Endpoint:** `POST /api/usuarios/direccion`
**Autenticación:** Requerida (JWT)
**Content-Type:** `multipart/form-data`

**Body (FormData):**
- `localidad_id`: 1
- `codigo_postal`: 1414
- `calle`: "Av. Santa Fe"
- `numero`: 1234
- `piso`: 4 (opcional)
- `departamento`: "A" (opcional)
- `imagen`: [Archivo] (opcional)

**Respuestas:**

✅ **201 Created**
```json
{
  "id": 1,
  "usuarioId": 1,
  "localidadId": 1,
  "calle": "Av. Santa Fe",
  "numero": 1234,
  "codigo_postal": 1414
  // ...
}
```

---

# 📦 Productos

Base URL: `/api/productos`

## Endpoints

### 1. Listar productos
Obtiene lista paginada de productos.

**Endpoint:** `GET /api/productos`
**Query Params:** `name` (filtro parcial), `skip`, `take`.

**Respuestas:**

✅ **200 OK**
```json
[
  {
    "id_producto": 1,
    "nombre": "iPhone 15",
    "precio": 1200,
    "imagen_url": "https://...",
    "categoria": { "nombre": "Celulares" },
    "marca": { "nombre": "Apple" },
    "imagenes": [{ "url": "https://..." }]
  }
]
```

### 2. Obtener producto por ID
**Endpoint:** `GET /api/productos/:id`

**Respuestas:**

✅ **200 OK**
```json
{
  "producto": {
    "id_producto": 1,
    "nombre": "iPhone 15",
    "descripcion": "...",
    "precio": 1200,
    "stock": 50,
    "plantilla": {
       "caracteristicas": [
         {
           "nombre": "Color",
           "opciones": [{ "nombre": "Rojo" }, { "nombre": "Azul" }]
         }
       ]
    },
    "variantes": [
      {
        "id": 10,
        "sku": "IPH15-RED",
        "stockFisico": 10,
        "precioExtra": 0,
        "opciones": [...]
      }
    ]
  },
  "cantPaquetes": 2
}
```

### 3. Crear producto
**Endpoint:** `POST /api/productos`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body (FormData):**
- `nombre`: "iPhone 16"
- `descripcion`: "Ultimo modelo"
- `precio`: 1500
- `marca_id`: 1
- `categoria_id`: 2
- `plantillaId`: 1 (opcional)
- `stock`: 100 (solo si no tiene variantes/plantilla)
- `icono`: [Archivo] (Requerido)
- `imagenes`: [Archivos] (Opcional, múltiples)
- `opcionesDisponibles`: `{"1": [1, 2], "2": [3, 4]}` (JSON string opcional, IDs carac: IDs opciones)

**Respuestas:**

✅ **201 Created**
```json
{
  "id_producto": 5,
  "nombre": "iPhone 16",
  "precio": 1500,
  "imagen_url": "https://...",
  "categoria": { "id": 2 },
  "marca": { "id": 1 }
}
```

### 4. Actualizar producto
**Endpoint:** `PUT /api/productos/:id`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body:** Mismo que Crear Producto (campos opcionales).

**Respuestas:**

✅ **200 OK**
```json
{
  "id_producto": 5,
  "nombre": "iPhone 16 Pro",
  // ... campos actualizados
}
```

### 5. Eliminar producto
**Endpoint:** `DELETE /api/productos/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Product deleted successfully",
  "deleted": { "id_producto": 5, "nombre": "iPhone 16 Pro" }
}
```

### 6. Duplicar producto
**Endpoint:** `POST /api/productos/:id/duplicate`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Product duplicated successfully"
}
```

### 7. Generar Variantes
**Endpoint:** `POST /api/productos/:id/generar-variantes`
**Autenticación:** Requerida (Admin)

**Body:**
```json
{
  "opcionesDisponibles": {
    "1": [1, 2], // ID caracteristica: [IDs opciones]
    "2": [3, 4]
  }
}
```

**Respuestas:**

✅ **201 Created**
(Sin cuerpo de respuesta explícita, ver estado)

---

# 📦 Paquetes Base

Base URL: `/api/paquetes-base`
Gestión de plantillas de paquetes (admin).

## Endpoints

### 1. Listar paquetes base
**Endpoint:** `GET /api/paquetes-base`

**Respuestas:**
✅ **200 OK**
```json
[
  {
    "id_paquete_base": 1,
    "nombre": "Pack Verano",
    "productos": [
      { "producto": { "nombre": "Gaseosa" } }
    ]
  }
]
```

### 2. Crear paquete base
**Endpoint:** `POST /api/paquetes-base`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body:**
- `nombre`: "Pack Invierno"
- `descripcion`: "Ideal para el frio"
- `categoria_id`: 1
- `marcaId`: 2
- `productos`: [1, 2, 3] (IDs de productos)
- `imagen`: [Archivo]

**Respuestas:**
✅ **201 Created**
```json
{
  "id_paquete_base": 2,
  "nombre": "Pack Invierno",
  "imagen_url": "https://..."
}
```

### 3. Agregar productos a paquete
**Endpoint:** `POST /api/paquetes-base/agregar-productos`
**Autenticación:** Requerida (Admin)

**Body:**
```json
{
  "paqueteBaseId": 1,
  "productosId": [4, 5]
}
```

**Respuestas:**
✅ **200 OK** (Retorna el paquete actualizado)

---

# 📢 Paquetes Publicados

Base URL: `/api/paquetes-publicados`

## Endpoints

### 1. Listar paquetes publicados
**Endpoint:** `GET /api/paquetes-publicados`

**Respuestas:**
✅ **200 OK**
```json
[
  {
    "id_paquete_publicado": 1,
    "precio": 5000,
    "descuento": 10,
    "estado": { "nombre": "Activo" },
    "paqueteBase": { "nombre": "Pack Verano" }
  }
]
```

### 2. Obtener por ID
**Endpoint:** `GET /api/paquetes-publicados/:id`

**Respuestas:**
✅ **200 OK**
```json
{
  "id_paquete_publicado": 1,
  "paqueteBase": {
    "productos": [
      {
        "producto": {
           "nombre": "Producto 1",
           "variantes": [...]
        }
      }
    ]
  }
}
```
---

# 🛒 Pedidos

Base URL: `/api/pedidos`
Requiere Autenticación.

## Endpoints

### 1. Listar mis pedidos
**Endpoint:** `GET /api/pedidos`

**Respuestas:**
✅ **200 OK**
```json
[
  {
    "id_pedido": 100,
    "monto_total": 4500,
    "estado": { "nombre": "Confirmado" },
    "paquetePublicado": { "paqueteBase": { "nombre": "Pack Verano" } },
    "detalles": [
       { "cantidad": 2, "producto": { "nombre": "Coca Cola" } }
    ]
  }
]
```

### 2. Crear pedido (Sumarse a paquete)
**Endpoint:** `POST /api/pedidos/:paqueteId`

**Body:**
```json
{
  "productoId": 10,
  "varianteId": 5, // Opcional si no tiene variantes
  "cantidad": 2
}
```

**Respuestas:**
✅ **201 Created**
```json
{
  "pedidoId": 100
}
```

### 3. Actualizar cantidad
**Endpoint:** `PATCH /api/pedidos/:pedidoId/detalle/:detalleId/cantidad`

**Body:**
```json
{ "cantidad": 5 }
```

**Respuestas:**
✅ **200 OK**
```json
{ "ok": true }
```

### 4. Iniciar Checkout (Pago)
**Endpoint:** `POST /api/pedidos/:pedidoId/checkout`

**Respuestas:**
✅ **200 OK**
```json
{
  "checkoutUrl": "https://www.mercadopago.com.ar/checkout/..."
}
```

---

# 🗺️ Zonas

Base URL: `/api/zonas`

## Endpoints

### 1. Listar zonas
**Endpoint:** `GET /api/zonas`

**Respuestas:**
✅ **200 OK**
```json
[
  {
    "id": 1,
    "nombre": "Zona Norte",
    "localidades": [
      { "id_localidad": 1, "nombre": "Tigre" }
    ]
  }
]
```

---

# 📋 Plantillas

Base URL: `/api/plantillas`

## Endpoints
**Nota:** Modificaciones requieren Admin.

### 1. Crear plantilla
**Endpoint:** `POST /api/plantillas`

**Body:**
```json
{
  "nombre": "Ropa",
  "caracteristicas": [
    {
      "nombre": "Talle",
      "opciones": [{ "nombre": "S" }, { "nombre": "M" }, { "nombre": "L" }]
    },
    {
      "nombre": "Color",
      "opciones": [{ "nombre": "Rojo" }, { "nombre": "Azul" }]
    }
  ]
}
```

**Respuestas:**
✅ **201 Created**
```json
{
  "id": 1,
  "nombre": "Ropa",
  "caracteristicas": [...]
}
```

---

# 💳 Pagos (MercadoPago)

Base URL: `/api/pagos`

### 1. Webhook
**Endpoint:** `POST /api/pagos/webhook`

Se usa para recibir actualizaciones automáticas de MercadoPago sobre el estado del pago.