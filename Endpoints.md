# 📦 Pedidos

Base URL: `/api/pedidos`

Todos los endpoints requieren autenticación (`authMiddleware`).

---

## Endpoints

### 1. Sumarse a un paquete (Crear pedido)

Permite al usuario sumarse a un paquete publicado comprando productos específicos.

**Endpoint:** `POST /api/pedidos/:paqueteId`

**Autenticación:** Requerida

**Parámetros de ruta:**
- `paqueteId` (number): ID del paquete publicado

**Body:**
```json
{
  "productoId": 1,
  "cantidad": 2
}
```

**Validaciones:**
- `productoId`: Requerido, debe ser un número entero positivo
- `cantidad`: Requerido, debe ser un número entero positivo

**Respuestas:**

✅ **201 Created** - Pedido creado o actualizado exitosamente
```json
{
  "id_pedido": 1,
  "usuarioId": 1,
  "paquetePublicadoId": 1,
  "estadoId": 1,
  "monto_total": 1080.00,
  "descuento_aplicado": 10.0,
  "fecha": "2024-12-02T10:30:00.000Z",
  "createdAt": "2024-12-02T10:30:00.000Z",
  "updatedAt": "2024-12-02T10:30:00.000Z",
  "detalles": [
    {
      "id": 1,
      "pedidoId": 1,
      "productoId": 1,
      "cantidad": 2,
      "precio_unitario": 540.00,
      "subtotal": 1080.00,
      "producto": {
        "id_producto": 1,
        "nombre": "iPhone 14",
        "precio": 1200.00,
        "imagen_url": "..."
      }
    }
  ]
}
```

❌ **404 Not Found** - Paquete no encontrado
```json
{
  "error": "Paquete no encontrado"
}
```

❌ **400 Bad Request** - Validaciones fallidas
```json
{
  "error": "El producto no pertenece a este paquete"
}
```

---

### 2. Obtener mis pedidos

Lista todos los pedidos del usuario autenticado.

**Endpoint:** `GET /api/pedidos`

**Autenticación:** Requerida

**Respuestas:**

✅ **200 OK**
```json
[
  {
    "id_pedido": 1,
    "usuarioId": 1,
    "paquetePublicadoId": 1,
    "estadoId": 2,
    "monto_total": 1080.00,
    "descuento_aplicado": 10.0,
    "fecha": "2024-12-01T10:30:00.000Z",
    "estado": {
      "id_estado": 2,
      "nombre": "Confirmado"
    },
    "paquetePublicado": {
      "id_paquete_publicado": 1,
      "imagen_url": "...",
      "paqueteBase": {
        "nombre": "Pack iPhone Experience",
        "descripcion": "...",
        "marca": {
          "nombre": "Apple"
        },
        "categoria": {
          "nombre": "Tecnología"
        }
      },
      "zona": {
        "nombre": "Zona Norte"
      },
      "estado": {
        "nombre": "Activo"
      }
    },
    "detalles": [
      {
        "id": 1,
        "cantidad": 1,
        "precio_unitario": 1080.00,
        "subtotal": 1080.00,
        "producto": {
          "nombre": "iPhone 14",
          "imagen_url": "...",
          "marca": {
            "nombre": "Apple"
          }
        }
      }
    ]
  }
]
```

---

### 3. Obtener pedido por ID

Obtiene los detalles completos de un pedido específico.

**Endpoint:** `GET /api/pedidos/:id`

**Autenticación:** Requerida

**Parámetros de ruta:**
- `id` (number): ID del pedido

**Respuestas:**

✅ **200 OK**
```json
{
  "id_pedido": 1,
  "usuarioId": 1,
  "monto_total": 1080.00,
  "descuento_aplicado": 10.0,
  "fecha": "2024-12-01T10:30:00.000Z",
  "usuario": {
    "id": 1,
    "nombre": "Juan Pérez",
    "email": "juan@example.com",
    "telefono": "1122334455",
    "imagen_url": "..."
  },
  "estado": {
    "nombre": "Confirmado"
  },
  "paquetePublicado": {
    "paqueteBase": {
      "nombre": "Pack iPhone Experience",
      "descripcion": "...",
      "marca": {
        "nombre": "Apple"
      }
    },
    "zona": {
      "nombre": "Zona Norte"
    },
    "fecha_inicio": "2024-12-01T00:00:00.000Z",
    "fecha_fin": "2024-12-06T00:00:00.000Z",
    "descuento": 10.0
  },
  "detalles": [
    {
      "cantidad": 1,
      "precio_unitario": 1080.00,
      "subtotal": 1080.00,
      "producto": {
        "nombre": "iPhone 14",
        "descripcion": "...",
        "precio": 1200.00,
        "marca": {
          "nombre": "Apple"
        },
        "categoria": {
          "nombre": "Tecnología"
        },
        "imagenes": [
          {
            "url": "..."
          }
        ]
      }
    }
  ]
}
```

❌ **404 Not Found** - Pedido no encontrado
```json
{
  "error": "Pedido no encontrado"
}
```

❌ **403 Forbidden** - Sin permiso para ver este pedido
```json
{
  "error": "No tienes permiso para ver este pedido"
}
```

---

### 4. Bajarse de un paquete (Cancelar pedido)

Cancela un pedido pendiente y devuelve los productos reservados al paquete.

**Endpoint:** `GET /api/pedidos/bajarse/:paqueteId`

**Autenticación:** Requerida

**Parámetros de ruta:**
- `paqueteId` (number): ID del paquete publicado

**Respuestas:**

✅ **200 OK**
```json
{
 
  "pedidoEliminado": {
    "id_pedido": 1,
    "usuarioId": 1,
    "paquetePublicadoId": 1
  }
}
```

❌ **404 Not Found** - No hay pedido pendiente
```json
{
  "error": "No tenés un pedido pendiente en este paquete"
}
```

❌ **400 Bad Request** - Pedido no se puede cancelar
```json
{
  "error": "Este pedido ya no se puede cancelar"
}
```

---
### 5. Eliminar producto de un pedido
 Elimina un producto del detalle del pedido y si era el único elimina todo el pedido. 

**Endpoint:** `DELETE /api/pedidos/:pedidoId/producto/:productoId`

**Autenticación:** Requerida
**Respuestas:**

✅ **200 OK**

``` json
{
  "pedidoActualizado": { ... }
}
```

Si el pedido queda vacío:

``` json
null
```
---
### 6. Actualizar cantidad de un producto
Cambia la cantidad en el detalle del pedido para un producto en específico, pudiendo aumentar o disminuir. 

**Endpoint:** `PATCH /api/pedidos/:pedidoId/producto/:productoId`

**Autenticación:** Requerida

**Body:** Requerido

``` json
{
  "cantidad": 3
}
```
**Respuestas:**

✅ **200 OK**

``` json
{
  "pedidoActualizado": { ... }
}
```

Si el pedido queda vacío:

``` json
null
```
---

## Notas importantes

- Solo se pueden cancelar pedidos en estado "Pendiente" o "Confirmado"
- Al sumarse a un paquete, se reservan productos pero no se descuenta stock
- Si ya existe un pedido pendiente, se actualiza en lugar de crear uno nuevo
- El descuento se aplica según el configurado en el paquete publicado
- Al bajarse, se liberan los productos reservados del paquete

---

## Estados de pedido

| ID | Nombre | Descripción |
|----|--------|-------------|
| 1  | Pendiente | Pedido creado, esperando confirmación |
| 2  | Confirmado | Pedido confirmado por el usuario |
| 3  | Pagado | Pago procesado exitosamente |
| 4  | Enviado | Pedido en camino |
| 5  | Entregado | Pedido recibido por el cliente |
| 6  | Cancelado | Pedido cancelado |
