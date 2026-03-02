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
- [Admin](#-admin)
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

### 2. Listar productos filtrados
Obtiene lista de productos filtrados según parámetros específicos.

**Endpoint:** `GET /api/productos/filtrados`
**Query Params:** Diversos filtros.

### 3. Obtener producto por ID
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

### 4. Crear producto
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

### 5. Actualizar producto
**Endpoint:** `PUT /api/productos/:id`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body:** Mismo que Crear Producto (campos opcionales).

### 6. Eliminar producto
**Endpoint:** `DELETE /api/productos/:id`
**Autenticación:** Requerida (Admin)

### 7. Duplicar producto
**Endpoint:** `POST /api/productos/:id/duplicate`
**Autenticación:** Requerida (Admin)

### 8. Obtener variantes de un producto
**Endpoint:** `GET /api/productos/:id/variantes`

**Respuestas:**
✅ **200 OK**
```json
[
  {
    "id": 1,
    "sku": "IPH-16-ROJO-128",
    "stockFisico": 10,
    "precioExtra": null,
    "activo": true,
    "opciones": [
       { "id": 1, "nombre": "Rojo" },
       { "id": 5, "nombre": "128GB" }
    ]
  }
]
```

### 9. Generar Variantes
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
*(Límite de 200 combinaciones a la vez)*

**Respuestas:**
✅ **201 Created**
```json
{
  "message": "4 variantes generadas correctamente"
}
```

### 10. Actualizar stock masivo de variantes
**Endpoint:** `PATCH /api/productos/:id/variantes/stock`
**Autenticación:** Requerida (Admin)

**Body:**
```json
{
  "variantes": [
    { "id": 1, "stockFisico": 10 },
    { "id": 2, "stockFisico": null }
  ]
}
```

**Respuestas:**
✅ **200 OK**
```json
{
  "message": "Stock actualizado correctamente"
}
```

### 11. Actualizar atributos masivamente (Bulk Update)
**Endpoint:** `PATCH /api/productos/:id/variantes/bulk`
**Autenticación:** Requerida (Admin)

**Body:**
```json
{
  "variantes": [
    {
      "id": 1,
      "sku": "NUEVO-SKU",
      "stockFisico": 15,
      "precioExtra": 1500,
      "activo": true
    }
  ]
}
```

**Respuestas:**
✅ **200 OK**
```json
{
   "message": "Se actualizaron exitosamente 1 variantes."
}
```

### 12. Obtener stock global de un producto
**Endpoint:** `GET /api/productos/:id/stock`

**Respuestas:**
✅ **200 OK**
```json
{
  "stockTotal": 150
}
```

### 13. Actualizar una variante individual
**Endpoint:** `PATCH /api/productos/variantes/:id`
**Content-Type:** `multipart/form-data`

**Body:**
- `sku` (opc)
- `stockFisico` (opc)
- `precioExtra` (opc)
- `activo` (opc, 'true'/'false')
- `imagen` [Archivo opcional]

**Respuestas:**
✅ **200 OK**
```json
{
  "id": 1,
  "sku": "NUEVO-SKU",
  "stockFisico": 15,
  "precioExtra": 1500,
  "activo": true,
  "imagenUrl": "https://..."
}
```

### 14. Eliminar una variante
**Endpoint:** `DELETE /api/productos/variantes/:id`

**Respuestas:**
✅ **200 OK**
```json
{
  "message": "Variante eliminada correctamente"
}
```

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

### 2. Obtener paquete base por ID
**Endpoint:** `GET /api/paquetes-base/:id`

**Respuestas:**
✅ **200 OK**
```json
{
  "id_paquete_base": 1,
  "nombre": "Pack Verano",
  "descripcion": "Ideal para la playa",
  "categoria": { "id": 1, "nombre": "Bebidas" },
  "marca": { "id": 2, "nombre": "Coca Cola" },
  "productos": [
    { "producto": { "nombre": "Gaseosa" } }
  ]
}
```

### 3. Crear paquete base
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
  "imagen_url": "https://...",
  "descripcion": "Ideal para el frio"
}
```

### 4. Actualizar paquete base
**Endpoint:** `PUT /api/paquetes-base/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**
✅ **200 OK** (Retorna el paquete actualizado)

### 5. Eliminar paquete base
**Endpoint:** `DELETE /api/paquetes-base/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**
✅ **200 OK** (Retorna el paquete borrado)

### 6. Agregar productos a paquete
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

### 7. Obtener productos de un paquete base
**Endpoint:** `GET /api/paquetes-base/:id/productos`

**Respuestas:**
✅ **200 OK**
```json
[
  { "id_producto": 4, "nombre": "Producto 4", "precio": 100 },
  { "id_producto": 5, "nombre": "Producto 5", "precio": 200 }
]
```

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
    "paqueteBase": { "nombre": "Pack Verano", "imagen_url": "https://..." }
  }
]
```

### 2. Obtener paquetes por cerrarse
**Endpoint:** `GET /api/paquetes-publicados/por-cerrarse`

**Respuestas:**
✅ **200 OK**
```json
[
  {
     "id_paquete_publicado": 2,
     "fecha_cierre": "2024-12-01T00:00:00.000Z",
     "paqueteBase": { "nombre": "Pack Navidad" }
  }
]
```

### 3. Obtener paquetes relacionados
**Endpoint:** `GET /api/paquetes-publicados/relacionados/:id`

**Respuestas:**
✅ **200 OK** (Igual al listado de paquetes publicados)

### 4. Obtener paquetes por zona
**Endpoint:** `GET /api/paquetes-publicados/zona`
**Query Params:** `localidadId` (Opcional, si no envías token ni localidad devuelve error)
*(Opcionalmente autenticado para tomar la zona del usuario)*

**Respuestas:**
✅ **200 OK** (Igual al listado de paquetes publicados de esa localidad/zona)

### 5. Obtener paquetes por ID de producto
**Endpoint:** `GET /api/paquetes-publicados/producto/:id`

**Respuestas:**
✅ **200 OK** (Igual al listado de paquetes publicados que contengan el producto)

### 6. Obtener por ID
**Endpoint:** `GET /api/paquetes-publicados/:id`

**Respuestas:**
✅ **200 OK**
```json
{
  "id_paquete_publicado": 1,
  "precio": 5000,
  "paqueteBase": {
    "nombre": "Pack Verano",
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

### 7. Crear paquete publicado
**Endpoint:** `POST /api/paquetes-publicados`
**Autenticación:** Requerida (Admin)

**Respuestas:**
✅ **201 Created** 
```json
{
  "id_paquete_publicado": 2,
  "paqueteBaseId": 1,
  "precio": 6000,
  "descuento": 5
}
```

### 8. Actualizar paquete publicado
**Endpoint:** `PUT /api/paquetes-publicados/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**
✅ **200 OK** (Retorna el paquete publicado actualizado)

### 9. Eliminar paquete publicado
**Endpoint:** `DELETE /api/paquetes-publicados/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**
✅ **200 OK**
```json
{ "message": "Paquete eliminado" }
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

### 2. Obtener pedido por ID
**Endpoint:** `GET /api/pedidos/:id`

**Respuestas:**
✅ **200 OK** (Objeto completo del pedido con detalles y pago asociado si existe)

### 3. Crear pedido (Sumarse a paquete)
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

### 4. Bajarse de un paquete
**Endpoint:** `DELETE /api/pedidos/:paqueteId/bajarse`

**Respuestas:**
✅ **200 OK**
```json
{ "ok": true }
```

### 5. Eliminar un producto del pedido
**Endpoint:** `DELETE /api/pedidos/:pedidoId/detalle/:detalleId`

**Respuestas:**
✅ **200 OK**
```json
{ "ok": true }
```

### 6. Actualizar cantidad de un producto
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

### 7. Iniciar Checkout (Pago)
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

### 2. Obtener zona por ID
**Endpoint:** `GET /api/zonas/:id`

**Respuestas:**
✅ **200 OK**
```json
{
   "id": 1,
   "nombre": "Zona Norte"
}
```

### 3. Crear zona
**Endpoint:** `POST /api/zonas`
**Autenticación:** Requerida (Admin)

**Body:**
```json
{
  "nombre": "Zona Norte",
  "localidades": [1, 2, 3]
}
```

**Respuestas:**
✅ **201 Created**
```json
{
   "id": 2,
   "nombre": "Zona Sur"
}
```

### 4. Actualizar zona
**Endpoint:** `PUT /api/zonas/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**
✅ **200 OK** (Retorna la zona actualizada)

### 5. Eliminar zona
**Endpoint:** `DELETE /api/zonas/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**
✅ **204 No Content**

### 6. Rutas de localidades de una zona
**Endpoint:** Subrutas bajo `/api/zonas/:id/localidades`

---

# 🏙️ Localidades

Base URL: `/api/localidades`

## Endpoints

### 1. Listar todas las localidades
**Endpoint:** `GET /api/localidades`

**Respuestas:**
✅ **200 OK**
```json
[
  {
    "id_localidad": 1,
    "nombre": "CABA",
    "codigo_postal": "1000"
  },
  {
    "id_localidad": 2,
    "nombre": "Vicente López",
    "codigo_postal": "1638"
  }
]
```

---

# 📋 Plantillas

Base URL: `/api/plantillas`

## Endpoints
**Nota:** Modificaciones requieren Admin.

### 1. Listar plantillas
**Endpoint:** `GET /api/plantillas`

**Respuestas:**
✅ **200 OK**
```json
[
  {
    "id": 1,
    "nombre": "Ropa",
    "caracteristicas": [
      {
        "id": 1,
        "nombre": "Talle",
        "opciones": [{ "id": 1, "nombre": "S" }]
      }
    ]
  }
]
```

### 2. Obtener plantilla por ID
**Endpoint:** `GET /api/plantillas/:id`

**Respuestas:**
✅ **200 OK** (Mismo formato que listar pero un objeto)

### 3. Crear plantilla
**Endpoint:** `POST /api/plantillas`

**Body:**
```json
{
  "nombre": "Ropa",
  "caracteristicas": [
    {
      "nombre": "Talle",
      "opciones": [{ "nombre": "S" }, { "nombre": "M" }, { "nombre": "L" }]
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

### 4. Actualizar plantilla
**Endpoint:** `PUT /api/plantillas/:id`

**Respuestas:**
✅ **200 OK** (Retorna plantilla actualizada)

### 5. Eliminar plantilla
**Endpoint:** `DELETE /api/plantillas/:id`

**Respuestas:**
✅ **204 No Content**

---

# 🏷️ Marcas

Base URL: `/api/marcas`

## Endpoints

### 1. Listar marcas
**Endpoint:** `GET /api/marcas`

**Respuestas:**
✅ **200 OK**
```json
[
  { "id": 1, "nombre": "Coca Cola" },
  { "id": 2, "nombre": "Apple" }
]
```

### 2. Obtener marca por ID
**Endpoint:** `GET /api/marcas/:id`

**Respuestas:**
✅ **200 OK**
```json
{ "id": 1, "nombre": "Coca Cola" }
```

### 3. Crear marca
**Endpoint:** `POST /api/marcas`

**Body:**
```json
{ "nombre": "Samsung" }
```

**Respuestas:**
✅ **201 Created**
```json
{ "id": 3, "nombre": "Samsung" }
```

---

# 🗂️ Categorías

Base URL: `/api/categorias`

## Endpoints

### 1. Listar categorías
**Endpoint:** `GET /api/categorias`

**Respuestas:**
✅ **200 OK**
```json
[
  { "id": 1, "nombre": "Bebidas" },
  { "id": 2, "nombre": "Electrónica" }
]
```

### 2. Obtener categoría por ID
**Endpoint:** `GET /api/categorias/:id`

**Respuestas:**
✅ **200 OK**
```json
{ "id": 1, "nombre": "Bebidas" }
```

### 3. Crear categoría
**Endpoint:** `POST /api/categorias`

**Body:**
```json
{ "nombre": "Hogar" }
```

**Respuestas:**
✅ **201 Created**
```json
{ "id": 3, "nombre": "Hogar" }
```

---

# 👑 Admin

Base URL: `/api/admin`
Endpoints exclusivos para administradores. Requieren rol `admin`.

## Endpoints

- `GET /api/admin/productos`: Obtener listado de productos admin-friendly
- `GET /api/admin/productos/:id`: Obtener producto para admin
- `POST /api/admin/productos`: Crear producto de forma delegada
- `PUT /api/admin/productos/:id`: Actualizar producto
- `DELETE /api/admin/productos/:id`: Eliminar producto
- `POST /api/admin/paquetes`: Crear paquete
- `POST /api/admin/paquetes/:id/productos`: Agregar productos a un paquete base de forma delegada

---

# 💳 Pagos (MercadoPago)

Base URL: `/api/pagos`

### 1. Webhook
**Endpoint:** `POST /api/pagos/webhook`
Se usa para recibir actualizaciones automáticas de MercadoPago sobre el estado del pago.

### 2. Rutas de redirección
- **Endpoint:** `GET /api/pagos/success` -> Redirige a `/mis-pedidos` en el frontend
- **Endpoint:** `GET /api/pagos/failure` -> Redirige a `/mis-pedidos`
- **Endpoint:** `GET /api/pagos/pending` -> Redirige a `/mis-pedidos`