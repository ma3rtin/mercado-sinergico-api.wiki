# 📚 Documentación de Endpoints

## Índice
- [Usuarios](#-usuarios)
- [Productos](#-productos)
- [Productos - Excel](#-productos---excel)
- [Paquetes Base](#-paquetes-base)
- [Paquetes Publicados](#-paquetes-publicados)
- [Pedidos](#-pedidos)
- [Zonas](#-zonas)
- [Localidades](#-localidades)
- [Plantillas](#-plantillas)
- [Marcas](#-marcas)
- [Categorías](#-categorías)
- [Pagos](#-pagos-mercadopago)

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

---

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

---

### 3. Login con Firebase
Inicia sesión usando un token de Firebase.

**Endpoint:** `POST /api/usuarios/login-firebase`
**Autenticación:** Firebase Token (Bearer Token en `Authorization` header)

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

---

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

---

### 5. Actualizar perfil
Actualiza datos del usuario y opcionalmente su imagen o dirección.

**Endpoint:** `PATCH /api/usuarios/me`
**Autenticación:** Requerida (JWT)
**Content-Type:** `multipart/form-data`

**Body (FormData):**
| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | string | No | Nombre del usuario |
| `telefono` | string | No | Teléfono |
| `fecha_nac` | string (YYYY-MM-DD) | No | Fecha de nacimiento |
| `localidad_id` | number | No | ID de la localidad |
| `calle` | string | No | Nombre de la calle |
| `numero` | number | No | Número de puerta |
| `piso` | number | No | Piso (opcional) |
| `dpto` | string | No | Departamento (opcional) |
| `cp` | string | No | Código postal |
| `imagen` | File | No | Imagen de perfil |

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Perfil actualizado correctamente",
  "usuario": {
    "id": 1,
    "email": "usuario@example.com",
    "nombre": "Juan Carlos"
  }
}
```

---

### 6. Registrar dirección
Registra una dirección para el usuario actual.

**Endpoint:** `POST /api/usuarios/direccion`
**Autenticación:** Requerida (JWT)
**Content-Type:** `multipart/form-data`

**Body (FormData):**
| Campo | Tipo | Requerido |
|-------|------|-----------|
| `localidad_id` | number | Sí |
| `codigo_postal` | number | Sí |
| `calle` | string | Sí |
| `numero` | number | Sí |
| `piso` | number | No |
| `departamento` | string | No |
| `imagen` | File | No |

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
}
```

---

# 📦 Productos

Base URL: `/api/productos`

## Endpoints

### 1. Listar productos
**Endpoint:** `GET /api/productos`
**Autenticación:** No requerida

**Query Params:**
| Param | Tipo | Default | Descripción |
|-------|------|---------|-------------|
| `name` | string | - | Filtro parcial por nombre |
| `skip` | number | 0 | Paginación: registros a saltar |
| `take` | number | 20 | Paginación: cantidad a retornar |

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

---

### 2. Listar productos filtrados
**Endpoint:** `GET /api/productos/filtrados`
**Autenticación:** No requerida

**Query Params:**
| Param | Tipo | Default | Descripción |
|-------|------|---------|-------------|
| `search` | string | - | Búsqueda por nombre |
| `offset` | number | 0 | Registros a saltar |
| `limit` | number | 10 | Cantidad a retornar |

**Respuestas:**

✅ **200 OK** (misma estructura que listar productos)

---

### 3. Obtener producto por ID
**Endpoint:** `GET /api/productos/:id`
**Autenticación:** No requerida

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
        "opciones": []
      }
    ]
  },
  "cantPaquetes": 2
}
```

❌ **404 Not Found**

---

### 4. Crear producto
**Endpoint:** `POST /api/productos`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body (FormData):**
| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | string | Sí | |
| `descripcion` | string | Sí | |
| `precio` | number | Sí | |
| `marca_id` | number | Sí | |
| `categoria_id` | number | Sí | |
| `plantillaId` | number | No | ID de plantilla de variantes |
| `stock` | number | No | Solo si no usa variantes/plantilla |
| `tipo` | string | No | `SINERGICO`, `ENERGICO` o `POR_DEFINIR` |
| `peso` | number | No | |
| `altura` | number | No | |
| `ancho` | number | No | |
| `profundidad` | number | No | |
| `opcionesDisponibles` | string (JSON) | No | `{"<caracId>": [<opcionId>]}` |
| `icono` | File | Sí | Imagen principal |
| `imagenes` | File[] | No | Hasta 5 imágenes adicionales |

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

---

### 5. Actualizar producto
**Endpoint:** `PUT /api/productos/:id`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body:** Mismos campos que Crear Producto (todos opcionales).

**Respuestas:**

✅ **200 OK** (retorna el producto actualizado)

---

### 6. Eliminar producto
**Endpoint:** `DELETE /api/productos/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK** (retorna el producto eliminado)

---

### 7. Duplicar producto
**Endpoint:** `POST /api/productos/:id/duplicate`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Producto duplicado correctamente"
}
```

---

### 8. Obtener variantes de un producto
**Endpoint:** `GET /api/productos/:id/variantes`
**Autenticación:** No requerida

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

---

### 9. Generar variantes
**Endpoint:** `POST /api/productos/:id/generar-variantes`
**Autenticación:** Requerida (Admin)

> Límite de 200 combinaciones por llamada.

**Body:**
```json
{
  "opcionesDisponibles": {
    "1": [1, 2],
    "2": [3, 4]
  }
}
```
*(Clave: ID de característica → Valor: array de IDs de opciones)*

**Respuestas:**

✅ **201 Created**
```json
{
  "message": "4 variantes generadas correctamente"
}
```

---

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

---

### 11. Actualizar variantes en masa (Bulk Update)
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

---

### 12. Obtener stock global de un producto
**Endpoint:** `GET /api/productos/:id/stock`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
{
  "stockTotal": 150
}
```

---

### 13. Actualizar una variante individual
**Endpoint:** `PATCH /api/productos/variantes/:id`
**Autenticación:** No requerida
**Content-Type:** `multipart/form-data`

**Body (FormData):**
| Campo | Tipo | Requerido |
|-------|------|-----------|
| `sku` | string | No |
| `stockFisico` | number | No |
| `precioExtra` | number | No |
| `activo` | string (`'true'`/`'false'`) | No |
| `imagen` | File | No |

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

---

### 14. Eliminar una variante
**Endpoint:** `DELETE /api/productos/variantes/:id`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Variante eliminada correctamente"
}
```

---

# 📊 Productos - Excel

Base URL: `/api/productos/excel`

## Endpoints

### 1. Importar productos desde Excel
**Endpoint:** `POST /api/productos/excel/importar`
**Autenticación:** No requerida
**Content-Type:** `multipart/form-data`

**Body:**
| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `file` | File | Sí | Archivo `.xls` o `.xlsx` (máx. 10MB) |

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Importación completada",
  "creados": 5,
  "errores": []
}
```

❌ **400 Bad Request**
```json
{
  "message": "Formato de archivo inválido"
}
```

---

### 2. Exportar productos a Excel
**Endpoint:** `GET /api/productos/excel/exportar`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK** — Descarga de archivo `.xlsx` con todos los productos.

---

### 3. Descargar plantilla Excel
**Endpoint:** `GET /api/productos/excel/plantilla`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK** — Descarga de archivo `.xlsx` con la plantilla de importación vacía.

---

# 📦 Paquetes Base

Base URL: `/api/paquetes-base`

Gestión de plantillas de paquetes.

## Endpoints

### 1. Listar paquetes base
**Endpoint:** `GET /api/paquetes-base`
**Autenticación:** No requerida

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

---

### 2. Obtener paquete base por ID
**Endpoint:** `GET /api/paquetes-base/:id`
**Autenticación:** No requerida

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

❌ **404 Not Found**

---

### 3. Crear paquete base
**Endpoint:** `POST /api/paquetes-base`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body (FormData):**
| Campo | Tipo | Requerido |
|-------|------|-----------|
| `nombre` | string | Sí |
| `descripcion` | string | No |
| `categoria_id` | number | Sí |
| `marcaId` | number | Sí |
| `productos` | number[] | Sí — IDs de productos |
| `imagen` | File | Sí |

**Respuestas:**

✅ **201 Created**
```json
{
  "id_paquete_base": 2,
  "nombre": "Pack Invierno",
  "imagen_url": "https://...",
  "descripcion": "Ideal para el frío"
}
```

---

### 4. Actualizar paquete base
**Endpoint:** `PUT /api/paquetes-base/:id`
**Autenticación:** Requerida (Admin)

**Body:** Mismos campos que Crear (todos opcionales).

**Respuestas:**

✅ **200 OK** (retorna el paquete actualizado)

---

### 5. Eliminar paquete base
**Endpoint:** `DELETE /api/paquetes-base/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK** (retorna el paquete eliminado)

---

### 6. Agregar productos a un paquete base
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

✅ **200 OK** (retorna el paquete actualizado)

---

### 7. Obtener productos de un paquete base
**Endpoint:** `GET /api/paquetes-base/:id/productos`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
[
  { "id_producto": 4, "nombre": "Producto 4", "precio": 100 },
  { "id_producto": 5, "nombre": "Producto 5", "precio": 200 }
]
```

---

### 8. Duplicar paquete base
**Endpoint:** `POST /api/paquetes-base/:id/duplicar`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **201 Created** (retorna el nuevo paquete duplicado)

---

# 📢 Paquetes Publicados

Base URL: `/api/paquetes-publicados`

## Endpoints

### 1. Listar paquetes publicados
**Endpoint:** `GET /api/paquetes-publicados`
**Autenticación:** No requerida

**Query Params:**
| Param | Tipo | Default |
|-------|------|---------|
| `skip` | number | 0 |
| `take` | number | 20 |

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

---

### 2. Obtener paquetes por cerrarse
**Endpoint:** `GET /api/paquetes-publicados/por-cerrarse`
**Autenticación:** No requerida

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

---

### 3. Obtener paquetes relacionados
**Endpoint:** `GET /api/paquetes-publicados/relacionados/:id`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK** (misma estructura que listar paquetes publicados)

---

### 4. Obtener paquetes por zona
**Endpoint:** `GET /api/paquetes-publicados/zona`
**Autenticación:** Opcional (JWT)

**Query Params:**
| Param | Tipo | Descripción |
|-------|------|-------------|
| `localidadId` | number | Opcional si el usuario está autenticado (se toma de su perfil) |

**Respuestas:**

✅ **200 OK** (misma estructura que listar paquetes publicados, filtrados por zona)

---

### 5. Obtener paquetes por ID de producto
**Endpoint:** `GET /api/paquetes-publicados/producto/:id`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK** (misma estructura que listar paquetes publicados que contengan el producto)

---

### 6. Obtener paquete publicado por ID
**Endpoint:** `GET /api/paquetes-publicados/:id`
**Autenticación:** No requerida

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
          "variantes": []
        }
      }
    ]
  }
}
```

---

### 7. Crear paquete publicado
**Endpoint:** `POST /api/paquetes-publicados`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body (FormData):**
| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `nombre` | string | Sí | |
| `paqueteBaseId` | number | Sí | ID del paquete base |
| `zonaId` | number | Sí | ID de la zona de entrega |
| `fecha_inicio` | string (ISO 8601) | Sí | |
| `fecha_fin` | string (ISO 8601) | Sí | |
| `cant_productos` | number | No | Cantidad máxima de participantes |
| `descuento` | number | No | Porcentaje de descuento |
| `imagen` | File | No | |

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

---

### 8. Actualizar paquete publicado
**Endpoint:** `PUT /api/paquetes-publicados/:id`
**Autenticación:** Requerida (Admin)
**Content-Type:** `multipart/form-data`

**Body:** Mismos campos que Crear (todos opcionales).

**Respuestas:**

✅ **200 OK** (retorna el paquete actualizado)

---

### 9. Eliminar paquete publicado
**Endpoint:** `DELETE /api/paquetes-publicados/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**
```json
{ "message": "Paquete eliminado" }
```

---

### 10. Duplicar paquete publicado
**Endpoint:** `POST /api/paquetes-publicados/:id/duplicar`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **201 Created** (retorna el nuevo paquete duplicado)

---

## Gestión de estados

El ciclo de vida de un paquete publicado sigue el flujo:
`Activo → Completo → Confirmado → En camino → Entregado`
(o `→ Cancelado` desde cualquier estado)

### 11. Completar paquete
Marca el paquete como completo cuando se alcanzó el cupo.

**Endpoint:** `POST /api/paquetes-publicados/:id/completar`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**

---

### 12. Confirmar paquete
Confirma el paquete para iniciar la logística de entrega.

**Endpoint:** `POST /api/paquetes-publicados/:id/confirmar`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**

---

### 13. Marcar en camino
Marca el paquete (y opcionalmente pedidos específicos) como en camino.

**Endpoint:** `POST /api/paquetes-publicados/:id/marcar-en-camino`
**Autenticación:** Requerida (Admin)

**Body:**
```json
{
  "pedidoIds": [1, 2, 3]
}
```
*(Opcional: si no se envía, se marcan todos los pedidos del paquete)*

**Respuestas:**

✅ **200 OK**

---

### 14. Marcar como entregado
Marca el paquete como entregado.

**Endpoint:** `POST /api/paquetes-publicados/:id/entregar`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**

---

### 15. Cancelar paquete
Cancela el paquete y emite reembolsos automáticamente.

**Endpoint:** `POST /api/paquetes-publicados/:id/cancelar`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**

---

### 16. Notificar compradores
Envía una notificación a todos los compradores del paquete.

**Endpoint:** `POST /api/paquetes-publicados/:id/notificar`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **200 OK**

---

# 🛒 Pedidos

Base URL: `/api/pedidos`
**Autenticación:** Requerida en todos los endpoints.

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

---

### 2. Obtener pedido por ID
**Endpoint:** `GET /api/pedidos/:id`

**Respuestas:**

✅ **200 OK** (objeto completo del pedido con detalles y pago asociado si existe)

---

### 3. Crear pedido (sumarse a un paquete)
**Endpoint:** `POST /api/pedidos/:paqueteId`

**Body:**
```json
{
  "productoId": 10,
  "varianteId": 5,
  "cantidad": 2
}
```
*`varianteId` es opcional si el producto no tiene variantes.*

**Respuestas:**

✅ **201 Created**
```json
{
  "pedidoId": 100
}
```

---

### 4. Bajarse de un paquete
Elimina el pedido completo del usuario de un paquete.

**Endpoint:** `DELETE /api/pedidos/:paqueteId/bajarse`

**Respuestas:**

✅ **200 OK**
```json
{ "ok": true }
```

---

### 5. Eliminar un producto del pedido
**Endpoint:** `DELETE /api/pedidos/:pedidoId/detalle/:detalleId`

**Respuestas:**

✅ **200 OK**
```json
{ "ok": true }
```

---

### 6. Actualizar cantidad de un producto
**Endpoint:** `PATCH /api/pedidos/:pedidoId/detalle/:detalleId/cantidad`

**Body:**
```json
{ "cantidad": 5 }
```
*`cantidad` mínimo: 1*

**Respuestas:**

✅ **200 OK**
```json
{ "ok": true }
```

---

### 7. Iniciar checkout (pago)
**Endpoint:** `POST /api/pedidos/:pedidoId/checkout`

**Respuestas:**

✅ **200 OK**
```json
{
  "checkoutUrl": "https://www.mercadopago.com.ar/checkout/..."
}
```

---

### 8. Solicitar reembolso
**Endpoint:** `POST /api/pedidos/:pedidoId/solicitar-reembolso`

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Reembolso solicitado correctamente"
}
```

---

# 🗺️ Zonas

Base URL: `/api/zonas`

## Endpoints

### 1. Listar zonas
**Endpoint:** `GET /api/zonas`
**Autenticación:** No requerida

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

### 2. Obtener zona por ID
**Endpoint:** `GET /api/zonas/:id`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
{
  "id": 1,
  "nombre": "Zona Norte"
}
```

❌ **404 Not Found**

---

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

---

### 4. Actualizar zona
**Endpoint:** `PUT /api/zonas/:id`
**Autenticación:** Requerida (Admin)

**Body:** Mismos campos que Crear (todos opcionales).

**Respuestas:**

✅ **200 OK** (retorna la zona actualizada)

---

### 5. Eliminar zona
**Endpoint:** `DELETE /api/zonas/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **204 No Content**

---

# 🏙️ Localidades

Base URL: `/api/localidades`

## Endpoints

### 1. Listar todas las localidades
**Endpoint:** `GET /api/localidades`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
[
  { "id_localidad": 1, "nombre": "CABA", "codigo_postal": "1000" },
  { "id_localidad": 2, "nombre": "Vicente López", "codigo_postal": "1638" }
]
```

---

# 📋 Plantillas

Base URL: `/api/plantillas`

> Las operaciones de escritura requieren rol Admin.

## Endpoints

### 1. Listar plantillas
**Endpoint:** `GET /api/plantillas`
**Autenticación:** No requerida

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

---

### 2. Obtener plantilla por ID
**Endpoint:** `GET /api/plantillas/:id`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK** (mismo formato que listar, pero un objeto)

❌ **404 Not Found**

---

### 3. Crear plantilla
**Endpoint:** `POST /api/plantillas`
**Autenticación:** Requerida (Admin)

**Body:**
```json
{
  "nombre": "Ropa",
  "caracteristicas": [
    {
      "nombre": "Talle",
      "opciones": [
        { "nombre": "S" },
        { "nombre": "M" },
        { "nombre": "L" }
      ]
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
  "caracteristicas": []
}
```

---

### 4. Actualizar plantilla
**Endpoint:** `PUT /api/plantillas/:id`
**Autenticación:** Requerida (Admin)

**Body:** Mismo formato que Crear.

**Respuestas:**

✅ **200 OK** (retorna la plantilla actualizada)

❌ **404 Not Found**

---

### 5. Eliminar plantilla
**Endpoint:** `DELETE /api/plantillas/:id`
**Autenticación:** Requerida (Admin)

**Respuestas:**

✅ **204 No Content**

❌ **404 Not Found**

---

# 🏷️ Marcas

Base URL: `/api/marcas`

## Endpoints

### 1. Listar marcas
**Endpoint:** `GET /api/marcas`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
[
  { "id": 1, "nombre": "Coca Cola" },
  { "id": 2, "nombre": "Apple" }
]
```

---

### 2. Obtener marca por ID
**Endpoint:** `GET /api/marcas/:id`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
{ "id": 1, "nombre": "Coca Cola" }
```

❌ **404 Not Found**

---

### 3. Crear marca
**Endpoint:** `POST /api/marcas`
**Autenticación:** No requerida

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
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
[
  { "id": 1, "nombre": "Bebidas" },
  { "id": 2, "nombre": "Electrónica" }
]
```

---

### 2. Obtener categoría por ID
**Endpoint:** `GET /api/categorias/:id`
**Autenticación:** No requerida

**Respuestas:**

✅ **200 OK**
```json
{ "id": 1, "nombre": "Bebidas" }
```

❌ **404 Not Found**

---

### 3. Crear categoría
**Endpoint:** `POST /api/categorias`
**Autenticación:** No requerida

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

# 💳 Pagos (MercadoPago)

Base URL: `/api/pagos`

## Endpoints

### 1. Webhook
Recibe actualizaciones automáticas de MercadoPago sobre el estado de un pago.

**Endpoint:** `POST /api/pagos/webhook`
**Autenticación:** No requerida

**Body (enviado por MercadoPago):**
```json
{
  "type": "payment",
  "data": {
    "id": "123456789"
  }
}
```

**Respuestas:**

✅ **200 OK** `"OK"`

---

### 2. Rutas de redirección post-pago

| Endpoint | Redirección |
|----------|-------------|
| `GET /api/pagos/success` | `/mis-pedidos` en el frontend |
| `GET /api/pagos/failure` | `/mis-pedidos` en el frontend |
| `GET /api/pagos/pending` | `/mis-pedidos` en el frontend |

---

## Códigos de respuesta HTTP

| Código | Significado |
|--------|-------------|
| `200 OK` | Operación exitosa |
| `201 Created` | Recurso creado |
| `204 No Content` | Operación exitosa sin cuerpo de respuesta |
| `400 Bad Request` | Datos de entrada inválidos |
| `401 Unauthorized` | Token ausente o inválido |
| `403 Forbidden` | Sin permisos suficientes |
| `404 Not Found` | Recurso no encontrado |
| `409 Conflict` | Conflicto (ej.: email duplicado) |
| `500 Internal Server Error` | Error del servidor |
