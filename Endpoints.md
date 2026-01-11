<h1>👤 Usuarios</h1>
<p>Base URL: <code>/api/usuarios</code></p>
<hr>
<h2>Endpoints</h2>
<h3>1. Registrar usuario</h3>
<p>Crea una nueva cuenta de usuario.</p>
<p><strong>Endpoint:</strong> <code>POST /api/usuarios/registrar</code></p>
<p><strong>Autenticación:</strong> No requerida</p>
<p><strong>Body:</strong></p>
<pre><code class="language-json">{
  "email": "usuario@example.com",
  "nombre": "Juan Pérez",
  "contraseña": "Password123!",
  "telefono": "1122334455",
  "fecha_nac": "1995-05-15",
  "rolId": 2
}
</code></pre>
<p><strong>Validaciones:</strong></p>
<ul>
<li><code>email</code>: Requerido, formato email válido, único</li>
<li><code>nombre</code>: Requerido, mínimo 2 caracteres</li>
<li><code>contraseña</code>: Requerido, mínimo 6 caracteres</li>
<li><code>telefono</code>: Requerido</li>
<li><code>rolId</code>: Requerido (1: Administrador, 2: Usuario)</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>201 Created</strong></p>
<pre><code class="language-json">{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": 1,
    "email": "usuario@example.com",
    "nombre": "Juan Pérez",
    "telefono": "1122334455",
    "imagen_url": "https://ui-avatars.com/api/?name=JP&amp;size=200",
    "rol": {
      "id": 2,
      "nombre": "Usuario"
    }
  }
}
</code></pre>
<p>❌ <strong>400 Bad Request</strong> - Email ya existe</p>
<pre><code class="language-json">{
  "error": "El email ya está registrado"
}
</code></pre>
<hr>
<h3>2. Iniciar sesión</h3>
<p>Inicia sesión con email y contraseña.</p>
<p><strong>Endpoint:</strong> <code>POST /api/usuarios/login</code></p>
<p><strong>Autenticación:</strong> No requerida</p>
<p><strong>Body:</strong></p>
<pre><code class="language-json">{
  "email": "usuario@example.com",
  "contraseña": "Password123!"
}
</code></pre>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
</code></pre>
<p>❌ <strong>401 Unauthorized</strong></p>
<pre><code class="language-json">{
  "message": "Credenciales incorrectas"
}
</code></pre>
<hr>
<h3>3. Login con Firebase</h3>
<p>Inicia sesión usando autenticación de Firebase.</p>
<p><strong>Endpoint:</strong> <code>POST /api/usuarios/login-firebase</code></p>
<p><strong>Autenticación:</strong> Token de Firebase requerido</p>
<p><strong>Headers:</strong></p>
<pre><code class="language-json">{
  "Authorization": "Bearer FIREBASE_TOKEN"
}
</code></pre>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": 1,
    "email": "usuario@example.com",
    "nombre": "Juan Pérez",
    "rol": {
      "id": 2,
      "nombre": "Usuario"
    }
  }
}
</code></pre>
<hr>
<h3>4. Obtener perfil</h3>
<p>Obtiene los datos del usuario autenticado.</p>
<p><strong>Endpoint:</strong> <code>GET /api/usuarios/me</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "id": 1,
  "email": "usuario@example.com",
  "nombre": "Juan Pérez",
  "telefono": "1122334455",
  "fecha_nac": "1995-05-15T00:00:00.000Z",
  "imagen_url": "https://...",
  "rol": {
    "id": 2,
    "nombre": "Usuario"
  },
  "direccion": {
    "id": 1,
    "calle": "Av. Santa Fe",
    "numero": 1234,
    "piso": 5,
    "departamento": "A",
    "codigo_postal": 1425,
    "localidad": {
      "nombre": "Palermo",
      "codigo_postal": 1425
    }
  }
}
</code></pre>
<p>❌ <strong>401 Unauthorized</strong></p>
<pre><code class="language-json">{
  "message": "Usuario no autenticado"
}
</code></pre>
<hr>
<h3>5. Actualizar perfil</h3>
<p>Actualiza los datos del usuario y opcionalmente su foto de perfil.</p>
<p><strong>Endpoint:</strong> <code>PATCH /api/usuarios/me</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Content-Type:</strong> <code>multipart/form-data</code></p>
<p><strong>Body (FormData):</strong></p>
<pre><code>nombre: "Juan Carlos Pérez"
telefono: "1199887766"
fecha_nac: "1995-05-15"
imagen: [archivo] (opcional)
</code></pre>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "message": "Perfil e imagen actualizados correctamente",
  "usuario": {
    "id": 1,
    "email": "usuario@example.com",
    "nombre": "Juan Carlos Pérez",
    "telefono": "1199887766",
    "imagen_url": "https://res.cloudinary.com/.../perfil.jpg"
  }
}
</code></pre>
<hr>
<h3>6. Registrar dirección</h3>
<p>Registra la dirección del usuario autenticado.</p>
<p><strong>Endpoint:</strong> <code>POST /api/usuarios/direccion</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Content-Type:</strong> <code>multipart/form-data</code></p>
<p><strong>Body (FormData):</strong></p>
<pre><code>localidadId: 1
codigo_postal: 1425
calle: "Av. Santa Fe"
numero: 1234
piso: 5 (opcional)
departamento: "A" (opcional)
imagen: [archivo] (opcional)
</code></pre>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>201 Created</strong></p>
<pre><code class="language-json">{
  "id": 1,
  "usuarioId": 1,
  "localidadId": 1,
  "codigo_postal": 1425,
  "calle": "Av. Santa Fe",
  "numero": 1234,
  "piso": 5,
  "departamento": "A",
  "localidad": {
    "nombre": "Palermo",
    "codigo_postal": 1425
  }
}
</code></pre>
<hr>
<h2>Notas importantes</h2>
<ul>
<li>El token JWT debe enviarse en el header <code>Authorization: Bearer TOKEN</code></li>
<li>Las contraseñas se hashean con bcrypt antes de guardarse</li>
<li>Al registrarse sin imagen, se genera un avatar automático con las iniciales</li>
<li>Firebase Auth se usa como alternativa de autenticación</li>
<li>La dirección es opcional y puede agregarse después del registro</li>
</ul>
<hr>
<h1>📦 Productos</h1>
<p>Base URL: <code>/api/productos</code></p>
<hr>
<h2>Endpoints</h2>
<h3>1. Listar productos</h3>
<p>Obtiene una lista paginada de productos.</p>
<p><strong>Endpoint:</strong> <code>GET /api/productos</code></p>
<p><strong>Autenticación:</strong> No requerida</p>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>name</code> (string, opcional): Filtrar por nombre (búsqueda parcial)</li>
<li><code>skip</code> (number, opcional): Cantidad de registros a saltar (default: 0)</li>
<li><code>take</code> (number, opcional): Cantidad de registros a devolver (default: 20)</li>
</ul>
<p><strong>Ejemplo:</strong> <code>GET /api/productos?name=iPhone&amp;skip=0&amp;take=10</code></p>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">[
  {
    "id_producto": 1,
    "nombre": "iPhone 14",
    "descripcion": "Smartphone de Apple con pantalla de 6.1\"...",
    "precio": 1200.00,
    "imagen_url": "https://...",
    "marca_id": 1,
    "categoria_id": 4,
    "altura": 14.7,
    "ancho": 7.1,
    "profundidad": 0.8,
    "peso": 0.17,
    "stock": 50,
    "plantillaId": 1,
    "createdAt": "2024-12-01T10:00:00.000Z",
    "updatedAt": "2024-12-01T10:00:00.000Z",
    "marca": {
      "id_marca": 1,
      "nombre": "Apple"
    },
    "categoria": {
      "id_categoria": 4,
      "nombre": "Tecnología"
    },
    "imagenes": [
      {
        "id": 1,
        "url": "https://...",
        "productoId": 1,
        "createdAt": "2024-12-01T10:00:00.000Z"
      }
    ]
  }
]
</code></pre>
<hr>
<h3>2. Listar productos filtrados</h3>
<p>Endpoint especializado para búsquedas con paginación.</p>
<p><strong>Endpoint:</strong> <code>GET /api/productos/filtrados</code></p>
<p><strong>Autenticación:</strong> No requerida</p>
<p><strong>Query Parameters:</strong></p>
<ul>
<li><code>search</code> (string, opcional): Término de búsqueda</li>
<li><code>offset</code> (number, opcional): Registros a saltar (default: 0)</li>
<li><code>limit</code> (number, opcional): Registros a devolver (default: 10)</li>
</ul>
<p><strong>Ejemplo:</strong> <code>GET /api/productos/filtrados?search=Samsung&amp;offset=0&amp;limit=10</code></p>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong> - Mismo formato que listar productos</p>
<hr>
<h3>3. Obtener producto por ID</h3>
<p>Obtiene los detalles completos de un producto específico.</p>
<p><strong>Endpoint:</strong> <code>GET /api/productos/:id</code></p>
<p><strong>Autenticación:</strong> No requerida</p>
<p><strong>Parámetros de ruta:</strong></p>
<ul>
<li><code>id</code> (number): ID del producto</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "producto": {
    "id_producto": 1,
    "nombre": "iPhone 14",
    "descripcion": "Smartphone de Apple...",
    "precio": 1200.00,
    "imagen_url": "https://...",
    "marca": {
      "nombre": "Apple"
    },
    "categoria": {
      "nombre": "Tecnología"
    },
    "imagenes": [
      {
        "url": "https://..."
      }
    ]
  },
  "cantPaquetes": 3
}
</code></pre>
<p>❌ <strong>404 Not Found</strong></p>
<pre><code class="language-json">{
  "error": "Producto no encontrado"
}
</code></pre>
<hr>
<h3>4. Crear producto</h3>
<p>Crea un nuevo producto con imágenes.</p>
<p><strong>Endpoint:</strong> <code>POST /api/productos</code></p>
<p><strong>Autenticación:</strong> Requerida (Admin)</p>
<p><strong>Content-Type:</strong> <code>multipart/form-data</code></p>
<p><strong>Body (FormData):</strong></p>
<pre><code>nombre: "iPhone 15"
descripcion: "Nuevo smartphone de Apple..."
precio: 1500
marca_id: 1
categoria_id: 4
peso: 0.17 (opcional)
altura: 14.7 (opcional)
ancho: 7.1 (opcional)
profundidad: 0.8 (opcional)
stock: 100 (opcional)
plantillaId: 1 (opcional)
icono: [archivo] (requerido - imagen principal)
imagenes: [archivos] (opcional - hasta 5 imágenes adicionales)
</code></pre>
<p><strong>Validaciones:</strong></p>
<ul>
<li><code>nombre</code>: Requerido, mínimo 3 caracteres</li>
<li><code>precio</code>: Requerido, número positivo</li>
<li><code>marca_id</code>: Requerido, debe existir</li>
<li><code>categoria_id</code>: Requerido, debe existir</li>
<li><code>icono</code>: Requerido (imagen principal)</li>
<li><code>imagenes</code>: Opcional, máximo 5 archivos</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>201 Created</strong></p>
<pre><code class="language-json">{
  "id_producto": 10,
  "nombre": "iPhone 15",
  "descripcion": "Nuevo smartphone de Apple...",
  "precio": 1500,
  "imagen_url": "https://res.cloudinary.com/.../icono.jpg",
  "marca_id": 1,
  "categoria_id": 4,
  "imagenes": [
    {
      "id": 20,
      "url": "https://res.cloudinary.com/.../img1.jpg"
    }
  ],
  "categoria": {
    "nombre": "Tecnología"
  },
  "marca": {
    "nombre": "Apple"
  }
}
</code></pre>
<p>❌ <strong>400 Bad Request</strong></p>
<pre><code class="language-json">{
  "message": "La imagen principal es obligatoria"
}
</code></pre>
<p>❌ <strong>404 Not Found</strong></p>
<pre><code class="language-json">{
  "error": "Categoria no encontrada"
}
</code></pre>
<hr>
<h3>5. Actualizar producto</h3>
<p>Actualiza un producto existente.</p>
<p><strong>Endpoint:</strong> <code>PUT /api/productos/:id</code></p>
<p><strong>Autenticación:</strong> Requerida (Admin)</p>
<p><strong>Content-Type:</strong> <code>multipart/form-data</code></p>
<p><strong>Body (FormData):</strong> Mismo formato que crear, todos los campos opcionales</p>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "id_producto": 1,
  "nombre": "iPhone 14 Actualizado",
  "precio": 1100,
  "imagenes": [...]
}
</code></pre>
<hr>
<h3>6. Eliminar producto</h3>
<p>Elimina un producto y todas sus relaciones.</p>
<p><strong>Endpoint:</strong> <code>DELETE /api/productos/:id</code></p>
<p><strong>Autenticación:</strong> Requerida (Admin)</p>
<p><strong>Parámetros de ruta:</strong></p>
<ul>
<li><code>id</code> (number): ID del producto</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "message": "Product deleted successfully",
  "deleted": {
    "id_producto": 1,
    "nombre": "iPhone 14"
  }
}
</code></pre>
<hr>
<h3>7. Duplicar producto</h3>
<p>Crea una copia de un producto existente.</p>
<p><strong>Endpoint:</strong> <code>POST /api/productos/:id/duplicate</code></p>
<p><strong>Autenticación:</strong> Requerida (Admin)</p>
<p><strong>Parámetros de ruta:</strong></p>
<ul>
<li><code>id</code> (number): ID del producto a duplicar</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "message": "Product duplicated successfully"
}
</code></pre>
<p>❌ <strong>404 Not Found</strong></p>
<pre><code class="language-json">{
  "error": "Producto no encontrado"
}
</code></pre>
<hr>
<h2>Notas importantes</h2>
<ul>
<li>Las imágenes se suben a Cloudinary automáticamente</li>
<li>Al eliminar un producto, se eliminan en cascada sus imágenes y relaciones con paquetes</li>
<li>El producto duplicado se crea con el sufijo "(Copia)" en el nombre</li>
<li>Los formatos de imagen aceptados: JPG, PNG, WEBP</li>
<li>Tamaño máximo por imagen: 10MB</li>
</ul>
<hr>
<h1>📦 Pedidos</h1>
<p>Base URL: <code>/api/pedidos</code></p>
<p>Todos los endpoints requieren autenticación (<code>authMiddleware</code>).</p>
<hr>
<h2>Endpoints</h2>
<h3>1. Sumarse a un paquete (Crear pedido)</h3>
<p>Permite al usuario sumarse a un paquete publicado comprando productos específicos.</p>
<p><strong>Endpoint:</strong> <code>POST /api/pedidos/:paqueteId</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Parámetros de ruta:</strong></p>
<ul>
<li><code>paqueteId</code> (number): ID del paquete publicado</li>
</ul>
<p><strong>Body:</strong></p>
<pre><code class="language-json">{
  "productoId": 1,
  "cantidad": 2
}
</code></pre>
<p><strong>Validaciones:</strong></p>
<ul>
<li><code>productoId</code>: Requerido, debe ser un número entero positivo</li>
<li><code>cantidad</code>: Requerido, debe ser un número entero positivo</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>201 Created</strong> - Pedido creado o actualizado exitosamente</p>
<pre><code class="language-json">{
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
</code></pre>
<p>❌ <strong>404 Not Found</strong> - Paquete no encontrado</p>
<pre><code class="language-json">{
  "error": "Paquete no encontrado"
}
</code></pre>
<p>❌ <strong>400 Bad Request</strong> - Validaciones fallidas</p>
<pre><code class="language-json">{
  "error": "El producto no pertenece a este paquete"
}
</code></pre>
<hr>
<h3>2. Obtener mis pedidos</h3>
<p>Lista todos los pedidos del usuario autenticado.</p>
<p><strong>Endpoint:</strong> <code>GET /api/pedidos/</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">[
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
</code></pre>
<hr>
<h3>3. Obtener pedido por ID</h3>
<p>Obtiene los detalles completos de un pedido específico.</p>
<p><strong>Endpoint:</strong> <code>GET /api/pedidos/:id</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Parámetros de ruta:</strong></p>
<ul>
<li><code>id</code> (number): ID del pedido</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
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
</code></pre>
<p>❌ <strong>404 Not Found</strong> - Pedido no encontrado</p>
<pre><code class="language-json">{
  "error": "Pedido no encontrado"
}
</code></pre>
<p>❌ <strong>403 Forbidden</strong> - Sin permiso para ver este pedido</p>
<pre><code class="language-json">{
  "error": "No tienes permiso para ver este pedido"
}
</code></pre>
<hr>
<h3>4. Actualizar cantidad de un producto</h3>
<p>Cambia la cantidad de un producto específico en el pedido.</p>
<p><strong>Endpoint:</strong> <code>PATCH /api/pedidos/:pedidoId/producto/:productoId</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Parámetros de ruta:</strong></p>
<ul>
<li><code>pedidoId</code> (number): ID del pedido</li>
<li><code>productoId</code> (number): ID del producto</li>
</ul>
<p><strong>Body:</strong></p>
<pre><code class="language-json">{
  "cantidad": 3
}
</code></pre>
<p><strong>Validaciones:</strong></p>
<ul>
<li><code>cantidad</code>: Requerido, número entero mínimo 1</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "id_pedido": 1,
  "monto_total": 3240.00,
  "detalles": [
    {
      "productoId": 1,
      "cantidad": 3,
      "precio_unitario": 1080.00,
      "subtotal": 3240.00
    }
  ]
}
</code></pre>
<p>❌ <strong>404 Not Found</strong></p>
<pre><code class="language-json">{
  "error": "Producto no encontrado en el pedido"
}
</code></pre>
<p>❌ <strong>400 Bad Request</strong></p>
<pre><code class="language-json">{
  "error": "Stock insuficiente"
}
</code></pre>
<hr>
<h3>5. Eliminar producto de un pedido</h3>
<p>Elimina un producto del pedido. Si era el único producto, elimina el pedido completo.</p>
<p><strong>Endpoint:</strong> <code>DELETE /api/pedidos/:pedidoId/producto/:productoId</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Parámetros de ruta:</strong></p>
<ul>
<li><code>pedidoId</code> (number): ID del pedido</li>
<li><code>productoId</code> (number): ID del producto</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong> - Pedido actualizado</p>
<pre><code class="language-json">{
  "id_pedido": 1,
  "monto_total": 1080.00,
  "detalles": [...]
}
</code></pre>
<p>✅ <strong>200 OK</strong> - Pedido eliminado (era el último producto)</p>
<pre><code class="language-json">null
</code></pre>
<p>❌ <strong>404 Not Found</strong></p>
<pre><code class="language-json">{
  "error": "Producto no encontrado en el pedido"
}
</code></pre>
<hr>
<h3>6. Bajarse de un paquete (Cancelar pedido)</h3>
<p>Cancela un pedido pendiente y libera los productos reservados.</p>
<p><strong>Endpoint:</strong> <code>GET /api/pedidos/bajarse/:paqueteId</code></p>
<p><strong>Autenticación:</strong> Requerida</p>
<p><strong>Parámetros de ruta:</strong></p>
<ul>
<li><code>paqueteId</code> (number): ID del paquete publicado</li>
</ul>
<p><strong>Respuestas:</strong></p>
<p>✅ <strong>200 OK</strong></p>
<pre><code class="language-json">{
  "message": "Te has dado de baja del paquete exitosamente",
  "pedidoEliminado": {
    "id_pedido": 1,
    "usuarioId": 1,
    "paquetePublicadoId": 1
  }
}
</code></pre>
<p>❌ <strong>404 Not Found</strong> - No hay pedido pendiente</p>
<pre><code class="language-json">{
  "error": "No tienes un pedido pendiente en este paquete"
}
</code></pre>
<p>❌ <strong>400 Bad Request</strong> - Pedido no se puede cancelar</p>
<pre><code class="language-json">{
  "error": "Este pedido ya no se puede cancelar"
}
</code></pre>
<hr>
<h2>Notas importantes</h2>
<ul>
<li>Solo se pueden cancelar/modificar pedidos en estado "Pendiente" (estadoId: 1)</li>
<li>Al sumarse a un paquete, NO se descuenta stock (se reserva al pagar)</li>
<li>Si ya existe un pedido pendiente, se actualiza en lugar de crear uno nuevo</li>
<li>El descuento se aplica según el configurado en el paquete publicado</li>
<li>Al eliminar un producto o bajarse, se liberan los productos reservados del paquete</li>
</ul>
<hr>
<h2>Estados de pedido</h2>

ID | Nombre | Descripción
-- | -- | --
1 | Pendiente | Pedido creado, esperando confirmación
2 | Confirmado | Pedido confirmado por el usuario
3 | Pagado | Pago procesado exitosamente
4 | Enviado | Pedido en camino
5 | Entregado | Pedido recibido por el cliente
6 | Cancelado | Pedido cancelado

</body></html><!--EndFragment-->
</body>
</html># 📚 Documentación de Endpoints

## Índice
- [[Usuarios](https://claude.ai/chat/33c6ff93-813f-4768-8186-a8094eea518d#-usuarios)](#-usuarios)
- [[Productos](https://claude.ai/chat/33c6ff93-813f-4768-8186-a8094eea518d#-productos)](#-productos)
- [[Pedidos](https://claude.ai/chat/33c6ff93-813f-4768-8186-a8094eea518d#-pedidos)](#-pedidos)

---

# 👤 Usuarios

Base URL: `/api/usuarios`

---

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
  "fecha_nac": "1995-05-15",
  "rolId": 2
}
```

**Validaciones:**
- `email`: Requerido, formato email válido, único
- `nombre`: Requerido, mínimo 2 caracteres
- `contraseña`: Requerido, mínimo 6 caracteres
- `telefono`: Requerido
- `rolId`: Requerido (1: Administrador, 2: Usuario)

**Respuestas:**

✅ **201 Created**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "usuario": {
    "id": 1,
    "email": "usuario@example.com",
    "nombre": "Juan Pérez",
    "telefono": "1122334455",
    "imagen_url": "https://ui-avatars.com/api/?name=JP&size=200",
    "rol": {
      "id": 2,
      "nombre": "Usuario"
    }
  }
}
```

❌ **400 Bad Request** - Email ya existe
```json
{
  "error": "El email ya está registrado"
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

Inicia sesión usando autenticación de Firebase.

**Endpoint:** `POST /api/usuarios/login-firebase`

**Autenticación:** Token de Firebase requerido

**Headers:**
```json
{
  "Authorization": "Bearer FIREBASE_TOKEN"
}
```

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
      "id": 2,
      "nombre": "Usuario"
    }
  }
}
```

---

### 4. Obtener perfil

Obtiene los datos del usuario autenticado.

**Endpoint:** `GET /api/usuarios/me`

**Autenticación:** Requerida

**Respuestas:**

✅ **200 OK**
```json
{
  "id": 1,
  "email": "usuario@example.com",
  "nombre": "Juan Pérez",
  "telefono": "1122334455",
  "fecha_nac": "1995-05-15T00:00:00.000Z",
  "imagen_url": "https://...",
  "rol": {
    "id": 2,
    "nombre": "Usuario"
  },
  "direccion": {
    "id": 1,
    "calle": "Av. Santa Fe",
    "numero": 1234,
    "piso": 5,
    "departamento": "A",
    "codigo_postal": 1425,
    "localidad": {
      "nombre": "Palermo",
      "codigo_postal": 1425
    }
  }
}
```

❌ **401 Unauthorized**
```json
{
  "message": "Usuario no autenticado"
}
```

---

### 5. Actualizar perfil

Actualiza los datos del usuario y opcionalmente su foto de perfil.

**Endpoint:** `PATCH /api/usuarios/me`

**Autenticación:** Requerida

**Content-Type:** `multipart/form-data`

**Body (FormData):**
```
nombre: "Juan Carlos Pérez"
telefono: "1199887766"
fecha_nac: "1995-05-15"
imagen: [archivo] (opcional)
```

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Perfil e imagen actualizados correctamente",
  "usuario": {
    "id": 1,
    "email": "usuario@example.com",
    "nombre": "Juan Carlos Pérez",
    "telefono": "1199887766",
    "imagen_url": "https://res.cloudinary.com/.../perfil.jpg"
  }
}
```

---

### 6. Registrar dirección

Registra la dirección del usuario autenticado.

**Endpoint:** `POST /api/usuarios/direccion`

**Autenticación:** Requerida

**Content-Type:** `multipart/form-data`

**Body (FormData):**
```
localidadId: 1
codigo_postal: 1425
calle: "Av. Santa Fe"
numero: 1234
piso: 5 (opcional)
departamento: "A" (opcional)
imagen: [archivo] (opcional)
```

**Respuestas:**

✅ **201 Created**
```json
{
  "id": 1,
  "usuarioId": 1,
  "localidadId": 1,
  "codigo_postal": 1425,
  "calle": "Av. Santa Fe",
  "numero": 1234,
  "piso": 5,
  "departamento": "A",
  "localidad": {
    "nombre": "Palermo",
    "codigo_postal": 1425
  }
}
```

---

## Notas importantes

- El token JWT debe enviarse en el header `Authorization: Bearer TOKEN`
- Las contraseñas se hashean con bcrypt antes de guardarse
- Al registrarse sin imagen, se genera un avatar automático con las iniciales
- Firebase Auth se usa como alternativa de autenticación
- La dirección es opcional y puede agregarse después del registro

# 📦 Productos
Base URL: `/api/productos`

---

## Endpoints

### 1. Listar productos
Obtiene una lista paginada de productos.

**Endpoint:** `GET /api/productos`

**Autenticación:** No requerida

**Query Parameters:**
- `name` (string, opcional): Filtrar por nombre (búsqueda parcial)
- `skip` (number, opcional): Cantidad de registros a saltar (default: 0)
- `take` (number, opcional): Cantidad de registros a devolver (default: 20)

**Ejemplo:** `GET /api/productos?name=iPhone&skip=0&take=10`

**Respuestas:**

✅ **200 OK**
```json
[
  {
    "id_producto": 1,
    "nombre": "iPhone 14",
    "descripcion": "Smartphone de Apple con pantalla de 6.1\"...",
    "precio": 1200.00,
    "imagen_url": "https://...",
    "marca_id": 1,
    "categoria_id": 4,
    "altura": 14.7,
    "ancho": 7.1,
    "profundidad": 0.8,
    "peso": 0.17,
    "stock": null,
    "plantillaId": 1,
    "tipo": "SINERGICO",
    "createdAt": "2024-12-01T10:00:00.000Z",
    "updatedAt": "2024-12-01T10:00:00.000Z",
    "marca": {
      "id_marca": 1,
      "nombre": "Apple"
    },
    "categoria": {
      "id_categoria": 4,
      "nombre": "Tecnología"
    },
    "imagenes": [
      {
        "id": 1,
        "url": "https://...",
        "productoId": 1,
        "createdAt": "2024-12-01T10:00:00.000Z"
      }
    ]
  }
]
```

---

### 2. Listar productos filtrados
Endpoint especializado para búsquedas con paginación.

**Endpoint:** `GET /api/productos/filtrados`

**Autenticación:** No requerida

**Query Parameters:**
- `search` (string, opcional): Término de búsqueda
- `offset` (number, opcional): Registros a saltar (default: 0)
- `limit` (number, opcional): Registros a devolver (default: 10)

**Ejemplo:** `GET /api/productos/filtrados?search=Samsung&offset=0&limit=10`

**Respuestas:**

✅ **200 OK** - Mismo formato que listar productos

---

### 3. Obtener producto por ID
Obtiene los detalles completos de un producto específico.

**Endpoint:** `GET /api/productos/:id`

**Autenticación:** No requerida

**Parámetros de ruta:**
- `id` (number): ID del producto

**Respuestas:**

✅ **200 OK**
```json
{
  "producto": {
    "id_producto": 1,
    "nombre": "iPhone 14",
    "descripcion": "Smartphone de Apple...",
    "precio": 1200.00,
    "imagen_url": "https://...",
    "tipo": "SINERGICO",
    "plantillaId": 1,
    "marca": {
      "nombre": "Apple"
    },
    "categoria": {
      "nombre": "Tecnología"
    },
    "imagenes": [
      {
        "url": "https://..."
      }
    ],
    "plantilla": {
      "id": 1,
      "nombre": "Plantilla Celular",
      "caracteristicas": [
        {
          "id": 1,
          "nombre": "Color",
          "opciones": [
            { "id": 1, "nombre": "Negro" },
            { "id": 2, "nombre": "Blanco" }
          ]
        }
      ]
    }
  },
  "cantPaquetes": 3
}
```

❌ **404 Not Found**
```json
{
  "error": "Producto no encontrado"
}
```

---

### 4. Crear producto
Crea un nuevo producto con imágenes.

**Endpoint:** `POST /api/productos`

**Autenticación:** Requerida (Admin)

**Content-Type:** `multipart/form-data`

**Body (FormData):**
```
nombre: "iPhone 15"
descripcion: "Nuevo smartphone de Apple..."
precio: 1500
marca_id: 1
categoria_id: 4
peso: 0.17 (opcional)
altura: 14.7 (opcional)
ancho: 7.1 (opcional)
profundidad: 0.8 (opcional)
stock: 100 (opcional - solo si plantillaId es null)
plantillaId: 1 (opcional - para productos con variantes)
tipo: "SINERGICO" | "ENERGETICO" | "POR_DEFINIR" (opcional, default: POR_DEFINIR)
opcionesDisponibles: {"1": [1,2,3], "2": [5,6]} (opcional - JSON string de características disponibles)
icono: [archivo] (requerido - imagen principal)
imagenes: [archivos] (opcional - hasta 5 imágenes adicionales)
```

**Validaciones:**
- `nombre`: Requerido, mínimo 3 caracteres
- `precio`: Requerido, número positivo
- `marca_id`: Requerido, debe existir
- `categoria_id`: Requerido, debe existir
- `tipo`: Opcional, debe ser SINERGICO, ENERGETICO o POR_DEFINIR
- `stock`: Requerido si `plantillaId` es null, ignorado si tiene plantilla
- `plantillaId`: Si se especifica, el producto tendrá variantes
- `opcionesDisponibles`: Requerido si `plantillaId` está presente
- `icono`: Requerido (imagen principal)
- `imagenes`: Opcional, máximo 5 archivos

**Respuestas:**

✅ **201 Created**
```json
{
  "id_producto": 10,
  "nombre": "iPhone 15",
  "descripcion": "Nuevo smartphone de Apple...",
  "precio": 1500,
  "imagen_url": "https://res.cloudinary.com/.../icono.jpg",
  "marca_id": 1,
  "categoria_id": 4,
  "tipo": "SINERGICO",
  "plantillaId": 1,
  "imagenes": [
    {
      "id": 20,
      "url": "https://res.cloudinary.com/.../img1.jpg"
    }
  ],
  "categoria": {
    "nombre": "Tecnología"
  },
  "marca": {
    "nombre": "Apple"
  }
}
```

❌ **400 Bad Request**
```json
{
  "message": "La imagen principal es obligatoria"
}
```

❌ **404 Not Found**
```json
{
  "error": "Categoria no encontrada"
}
```

---

### 5. Actualizar producto
Actualiza un producto existente.

**Endpoint:** `PUT /api/productos/:id`

**Autenticación:** Requerida (Admin)

**Content-Type:** `multipart/form-data`

**Body (FormData):** Mismo formato que crear, todos los campos opcionales

**Respuestas:**

✅ **200 OK**
```json
{
  "id_producto": 1,
  "nombre": "iPhone 14 Actualizado",
  "precio": 1100,
  "tipo": "ENERGETICO",
  "imagenes": [...]
}
```

---

### 6. Eliminar producto
Elimina un producto y todas sus relaciones (variantes, imágenes, etc).

**Endpoint:** `DELETE /api/productos/:id`

**Autenticación:** Requerida (Admin)

**Parámetros de ruta:**
- `id` (number): ID del producto

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Product deleted successfully",
  "deleted": {
    "id_producto": 1,
    "nombre": "iPhone 14"
  }
}
```

---

### 7. Duplicar producto
Crea una copia de un producto existente (incluyendo variantes si las tiene).

**Endpoint:** `POST /api/productos/:id/duplicate`

**Autenticación:** Requerida (Admin)

**Parámetros de ruta:**
- `id` (number): ID del producto a duplicar

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Product duplicated successfully"
}
```

❌ **404 Not Found**
```json
{
  "error": "Producto no encontrado"
}
```

---

## 🎨 Endpoints de Variantes

### 8. Obtener variantes de un producto
Lista todas las variantes de un producto específico con sus opciones.

**Endpoint:** `GET /api/productos/:id/variantes`

**Autenticación:** No requerida

**Parámetros de ruta:**
- `id` (number): ID del producto

**Respuestas:**

✅ **200 OK**
```json
{
  "producto": {
    "id_producto": 1,
    "nombre": "iPhone 14",
    "tipo": "SINERGICO",
    "plantillaId": 1
  },
  "variantes": [
    {
      "id": 1,
      "sku": "IPH14-NEG-128-61-4",
      "stockFisico": null,
      "precioExtra": 0,
      "activo": true,
      "opciones": [
        {
          "caracteristica": "Color",
          "opcion": "Negro"
        },
        {
          "caracteristica": "Capacidad de almacenamiento",
          "opcion": "128 GB"
        },
        {
          "caracteristica": "Tamaño de pantalla",
          "opcion": "6.1\""
        },
        {
          "caracteristica": "Memoria RAM",
          "opcion": "4 GB"
        }
      ]
    }
  ]
}
```

❌ **404 Not Found**
```json
{
  "error": "Producto no encontrado"
}
```

---

### 9. Generar variantes automáticamente
Genera todas las combinaciones posibles de variantes según las opciones disponibles.

**Endpoint:** `POST /api/productos/:id/generar-variantes`

**Autenticación:** Requerida (Admin)

**Parámetros de ruta:**
- `id` (number): ID del producto

**Body:**
```json
{
  "opcionesDisponibles": {
    "1": [1, 2, 3],
    "2": [6, 7]
  }
}
```

**Donde:**
- Las claves son IDs de características
- Los valores son arrays de IDs de opciones disponibles

**Validaciones:**
- `opcionesDisponibles`: Requerido, debe ser un objeto con al menos una característica
- El producto debe tener una plantilla asignada
- No debe tener variantes previamente generadas

**Respuestas:**

✅ **201 Created**
```json
{
  "mensaje": "Variantes generadas correctamente",
  "cantidadGeneradas": 6,
  "variantes": [
    {
      "id": 1,
      "sku": "PROD-1-OPC-1-6",
      "stockFisico": null,
      "precioExtra": 0,
      "activo": true,
      "opciones": [...]
    }
  ]
}
```

❌ **400 Bad Request**
```json
{
  "error": "El producto ya tiene variantes generadas"
}
```

❌ **404 Not Found**
```json
{
  "error": "Producto no encontrado o sin plantilla"
}
```

---

### 10. Actualizar stock de variantes (bulk)
Actualiza el stock de múltiples variantes de un producto ENERGÉTICO.

**Endpoint:** `PATCH /api/productos/:id/variantes/stock`

**Autenticación:** Requerida (Admin)

**Parámetros de ruta:**
- `id` (number): ID del producto

**Body:**
```json
{
  "variantes": [
    {
      "varianteId": 1,
      "stockFisico": 100
    },
    {
      "varianteId": 2,
      "stockFisico": 50
    }
  ]
}
```

**Validaciones:**
- `variantes`: Requerido, array con al menos una variante
- `varianteId`: Requerido en cada elemento
- `stockFisico`: Requerido, número mayor o igual a 0
- El producto debe ser de tipo ENERGETICO

**Respuestas:**

✅ **200 OK**
```json
{
  "mensaje": "Stock actualizado correctamente",
  "variantesActualizadas": [
    {
      "id": 1,
      "sku": "IPH14-NEG-128",
      "stockFisico": 100
    },
    {
      "id": 2,
      "sku": "IPH14-BLA-256",
      "stockFisico": 50
    }
  ]
}
```

❌ **400 Bad Request**
```json
{
  "error": "Solo productos ENERGETICO pueden tener stock físico"
}
```

---

### 11. Obtener stock global del producto
Calcula el stock total disponible sumando todas las variantes.

**Endpoint:** `GET /api/productos/:id/stock`

**Autenticación:** No requerida

**Parámetros de ruta:**
- `id` (number): ID del producto

**Respuestas:**

✅ **200 OK** - Producto ENERGETICO con variantes
```json
{
  "productoId": 1,
  "tipo": "ENERGETICO",
  "tieneVariantes": true,
  "stockGlobal": 150,
  "detalleVariantes": [
    {
      "varianteId": 1,
      "sku": "IPH14-NEG-128",
      "stockFisico": 100,
      "opciones": "Negro, 128 GB"
    },
    {
      "varianteId": 2,
      "sku": "IPH14-BLA-256",
      "stockFisico": 50,
      "opciones": "Blanco, 256 GB"
    }
  ]
}
```

✅ **200 OK** - Producto SINERGICO
```json
{
  "productoId": 3,
  "tipo": "SINERGICO",
  "tieneVariantes": true,
  "stockGlobal": null,
  "mensaje": "Producto bajo pedido sin límite de stock"
}
```

✅ **200 OK** - Producto sin variantes
```json
{
  "productoId": 5,
  "tipo": "ENERGETICO",
  "tieneVariantes": false,
  "stockGlobal": 75,
  "stockDirecto": 75
}
```

---

### 12. Actualizar una variante específica
Modifica los datos de una variante individual.

**Endpoint:** `PATCH /api/productos/variantes/:id`

**Autenticación:** Requerida (Admin)

**Parámetros de ruta:**
- `id` (number): ID de la variante

**Body:**
```json
{
  "sku": "IPH14-NEG-128-V2",
  "precioExtra": 50.00,
  "stockFisico": 120,
  "activo": true
}
```

**Validaciones:**
- Todos los campos son opcionales
- `sku`: Si se proporciona, debe ser único
- `precioExtra`: Número (puede ser negativo)
- `stockFisico`: Número >= 0 o null (solo para ENERGETICO)
- `activo`: Boolean

**Respuestas:**

✅ **200 OK**
```json
{
  "id": 1,
  "sku": "IPH14-NEG-128-V2",
  "stockFisico": 120,
  "precioExtra": 50.00,
  "activo": true,
  "productoId": 1,
  "opciones": [...]
}
```

❌ **400 Bad Request**
```json
{
  "error": "El SKU ya existe"
}
```

❌ **404 Not Found**
```json
{
  "error": "Variante no encontrada"
}
```

---

### 13. Eliminar una variante
Elimina una variante específica del producto.

**Endpoint:** `DELETE /api/productos/variantes/:id`

**Autenticación:** Requerida (Admin)

**Parámetros de ruta:**
- `id` (number): ID de la variante

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Variante eliminada correctamente"
}
```

❌ **400 Bad Request**
```json
{
  "error": "No se puede eliminar la última variante del producto"
}
```

❌ **404 Not Found**
```json
{
  "error": "Variante no encontrada"
}
```

---

## 📝 Tipos de Producto

| Tipo | Descripción | Stock |
|------|-------------|-------|
| `SINERGICO` | Producto bajo pedido | `null` (sin límite) |
| `ENERGETICO` | Producto con stock físico | Número >= 0 |
| `POR_DEFINIR` | Tipo aún no definido | Variable |

**Reglas importantes:**
- Productos **SINERGICO**: `stockFisico` debe ser `null` en todas sus variantes
- Productos **ENERGETICO**: `stockFisico` debe ser un número >= 0
- Productos **sin variantes**: Usan el campo `stock` del modelo Producto
- Productos **con variantes**: El stock se gestiona en cada variante

---

## 🎯 Flujo de trabajo con variantes

### Crear producto con variantes:

1. **Crear producto base**
   ```
   POST /api/productos
   - Especificar plantillaId
   - Indicar tipo (SINERGICO/ENERGETICO)
   - Incluir opcionesDisponibles
   ```

2. **Generar variantes automáticamente**
   ```
   POST /api/productos/:id/generar-variantes
   - Se crean todas las combinaciones
   ```

3. **Actualizar stock (solo ENERGETICO)**
   ```
   PATCH /api/productos/:id/variantes/stock
   - Asignar stock a cada variante
   ```

4. **Ajustes individuales (opcional)**
   ```
   PATCH /api/productos/variantes/:id
   - Modificar SKU, precio extra, etc.
   ```

### Consultar disponibilidad:

```
GET /api/productos/:id/stock
- Ver stock total y por variante
```

### Gestionar variantes:

```
GET /api/productos/:id/variantes
- Listar todas las variantes con opciones

PATCH /api/productos/variantes/:id
- Actualizar variante individual

DELETE /api/productos/variantes/:id
- Eliminar variante específica
```

---

## Notas importantes

- Las imágenes se suben a Cloudinary automáticamente
- Al eliminar un producto, se eliminan en cascada sus imágenes, variantes y relaciones
- El producto duplicado se crea con el sufijo "(Copia)" en el nombre
- Los formatos de imagen aceptados: JPG, PNG, WEBP
- Tamaño máximo por imagen: 10MB
- Las variantes solo aplican a productos con `plantillaId` asignado
- El SKU se genera automáticamente pero puede modificarse
- El precio final de una variante es: `producto.precio + variante.precioExtra`

---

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
  "varianteId": 3,
  "cantidad": 2
}
```

**Validaciones:**
- `productoId`: Requerido, debe ser un número entero positivo
- `varianteId`: Opcional, requerido si el producto tiene variantes
- `cantidad`: Requerido, debe ser un número entero positivo

**Respuestas:**

✅ **201 Created** - Pedido creado o actualizado exitosamente
```json
{
  "id_pedido": 1,
  "usuarioId": 1,
  "paquetePublicadoId": 1,
  "estadoId": 1,
  "monto_total": 1250.00,
  "descuento_aplicado": 10.0,
  "fecha": "2024-12-02T10:30:00.000Z",
  "createdAt": "2024-12-02T10:30:00.000Z",
  "updatedAt": "2024-12-02T10:30:00.000Z",
  "detalles": [
    {
      "id": 1,
      "pedidoId": 1,
      "productoId": 1,
      "varianteId": 3,
      "cantidad": 2,
      "precio_unitario": 625.00,
      "subtotal": 1250.00,
      "producto": {
        "id_producto": 1,
        "nombre": "iPhone 14",
        "precio": 1200.00,
        "imagen_url": "..."
      },
      "variante": {
        "id": 3,
        "sku": "IPH14-BLA-128",
        "precioExtra": 0,
        "opciones": [
          {
            "caracteristica": "Color",
            "opcion": "Blanco"
          },
          {
            "caracteristica": "Almacenamiento",
            "opcion": "128 GB"
          }
        ]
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
  "error": "El producto requiere seleccionar una variante"
}
```

❌ **400 Bad Request** - Variante no disponible
```json
{
  "error": "La variante seleccionada no está disponible en este paquete"
}
```

---

### 2. Obtener mis pedidos
Lista todos los pedidos del usuario autenticado.

**Endpoint:** `GET /api/pedidos/mis-paquetes`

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
    "monto_total": 1250.00,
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
        "precio_unitario": 1250.00,
        "subtotal": 1250.00,
        "producto": {
          "nombre": "iPhone 14",
          "imagen_url": "...",
          "marca": {
            "nombre": "Apple"
          }
        },
        "variante": {
          "sku": "IPH14-BLA-128",
          "opciones": [
            {
              "caracteristica": "Color",
              "opcion": "Blanco"
            }
          ]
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
  "monto_total": 1250.00,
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
      "precio_unitario": 1250.00,
      "subtotal": 1250.00,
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
      },
      "variante": {
        "id": 3,
        "sku": "IPH14-BLA-128",
        "precioExtra": 50,
        "opciones": [
          {
            "caracteristica": "Color",
            "opcion": "Blanco"
          },
          {
            "caracteristica": "Almacenamiento",
            "opcion": "128 GB"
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

### 4. Actualizar cantidad de un producto
Cambia la cantidad de un producto específico en el pedido.

**Endpoint:** `PATCH /api/pedidos/:pedidoId/producto/:productoId`

**Autenticación:** Requerida

**Parámetros de ruta:**
- `pedidoId` (number): ID del pedido
- `productoId` (number): ID del producto

**Query Parameters (opcional):**
- `varianteId` (number): ID de la variante si el producto tiene variantes

**Body:**
```json
{
  "cantidad": 3
}
```

**Validaciones:**
- `cantidad`: Requerido, número entero mínimo 1
- Si el producto tiene variantes, se debe especificar `varianteId`

**Respuestas:**

✅ **200 OK**
```json
{
  "id_pedido": 1,
  "monto_total": 3750.00,
  "detalles": [
    {
      "productoId": 1,
      "varianteId": 3,
      "cantidad": 3,
      "precio_unitario": 1250.00,
      "subtotal": 3750.00
    }
  ]
}
```

❌ **404 Not Found**
```json
{
  "error": "Producto no encontrado en el pedido"
}
```

❌ **400 Bad Request**
```json
{
  "error": "Stock insuficiente para la variante seleccionada"
}
```

---

### 5. Eliminar producto de un pedido
Elimina un producto del pedido. Si era el único producto, elimina el pedido completo.

**Endpoint:** `DELETE /api/pedidos/:pedidoId/producto/:productoId`

**Autenticación:** Requerida

**Parámetros de ruta:**
- `pedidoId` (number): ID del pedido
- `productoId` (number): ID del producto

**Query Parameters (opcional):**
- `varianteId` (number): ID de la variante si el producto tiene variantes

**Respuestas:**

✅ **200 OK** - Pedido actualizado
```json
{
  "id_pedido": 1,
  "monto_total": 1250.00,
  "detalles": [...]
}
```

✅ **200 OK** - Pedido eliminado (era el último producto)
```json
null
```

❌ **404 Not Found**
```json
{
  "error": "Producto no encontrado en el pedido"
}
```

---

### 6. Bajarse de un paquete (Cancelar pedido)
Cancela un pedido pendiente y libera los productos reservados.

**Endpoint:** `GET /api/pedidos/bajarse/:paqueteId`

**Autenticación:** Requerida

**Parámetros de ruta:**
- `paqueteId` (number): ID del paquete publicado

**Respuestas:**

✅ **200 OK**
```json
{
  "message": "Te has dado de baja del paquete exitosamente",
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
  "error": "No tienes un pedido pendiente en este paquete"
}
```

❌ **400 Bad Request** - Pedido no se puede cancelar
```json
{
  "error": "Este pedido ya no se puede cancelar"
}
```

---

## Notas importantes sobre pedidos con variantes

- Al sumarse a un paquete, si el producto tiene variantes, **es obligatorio** especificar `varianteId`
- Solo se pueden seleccionar variantes que estén disponibles en el paquete (`DisponibilidadVariantePaquete`)
- El precio final se calcula: `(producto.precio + variante.precioExtra) * cantidad - descuento`
- Para productos ENERGETICO, se valida que haya stock suficiente en la variante seleccionada
- Para productos SINERGICO, no hay límite de stock (bajo pedido)
- Al modificar/eliminar productos, se debe especificar tanto `productoId` como `varianteId` si aplica
- Solo se pueden cancelar/modificar pedidos en estado "Pendiente" (estadoId: 1)
- Al bajarse de un paquete, se liberan las reservas de todas las variantes del pedido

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

---

## Ejemplos de uso completos

### Ejemplo 1: Crear producto con variantes tipo SINERGICO

```javascript
// 1. Crear producto base
const formData = new FormData();
formData.append('nombre', 'iPhone 15 Pro');
formData.append('descripcion', 'Último modelo de Apple');
formData.append('precio', '1500');
formData.append('marca_id', '1');
formData.append('categoria_id', '4');
formData.append('plantillaId', '1');
formData.append('tipo', 'SINERGICO');
formData.append('opcionesDisponibles', JSON.stringify({
  "1": [1, 2, 3],      // Color: Negro, Blanco, Azul
  "2": [6, 7, 8]       // Almacenamiento: 128GB, 256GB, 512GB
}));
formData.append('icono', imagenFile);

const response = await fetch('/api/productos', {
  method: 'POST',
  body: formData,
  headers: { 'Authorization': `Bearer ${token}` }
});

const producto = await response.json();
// producto.id_producto = 10

// 2. Generar variantes automáticamente
await fetch(`/api/productos/10/generar-variantes`, {
  method: 'POST',
  headers: { 
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`
  },
  body: JSON.stringify({
    opcionesDisponibles: {
      "1": [1, 2, 3],
      "2": [6, 7, 8]
    }
  })
});
// Se generan 9 variantes (3 colores × 3 almacenamientos)

// 3. Consultar variantes generadas
const variantes = await fetch(`/api/productos/10/variantes`);
```

### Ejemplo 2: Producto ENERGETICO con stock

```javascript
// 1. Crear producto
const formData = new FormData();
formData.append('nombre', 'Samsung Galaxy S24');
formData.append('precio', '1100');
formData.append('tipo', 'ENERGETICO');
formData.append('plantillaId', '1');
// ... otros campos

const response = await fetch('/api/productos', {
  method: 'POST',
  body: formData
});

const producto = await response.json();

// 2. Generar variantes
await fetch(`/api/productos/${producto.id_producto}/generar-variantes`, {
  method: 'POST',
  body: JSON.stringify({
    opcionesDisponibles: {
      "1": [1, 2],     // 2 colores
      "2": [6, 7]      // 2 capacidades
    }
  })
});

// 3. Asignar stock a las variantes
await fetch(`/api/productos/${producto.id_producto}/variantes/stock`, {
  method: 'PATCH',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    variantes: [
      { varianteId: 1, stockFisico: 100 },
      { varianteId: 2, stockFisico: 75 },
      { varianteId: 3, stockFisico: 50 },
      { varianteId: 4, stockFisico: 25 }
    ]
  })
});

// 4. Consultar stock total
const stock = await fetch(`/api/productos/${producto.id_producto}/stock`);
// stockGlobal: 250 (100 + 75 + 50 + 25)
```

### Ejemplo 3: Comprar producto con variante

```javascript
// 1. Listar variantes disponibles en el paquete
const paquete = await fetch(`/api/paquetes/1`);
// paquete.productos[0].variantes = [...]

// 2. Crear pedido seleccionando variante
const pedido = await fetch('/api/pedidos/1', {
  method: 'POST',
  headers: { 
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`
  },
  body: JSON.stringify({
    productoId: 1,
    varianteId: 3,  // Variante: Blanco, 256GB
    cantidad: 2
  })
});

// 3. Modificar cantidad
await fetch('/api/pedidos/1/producto/1?varianteId=3', {
  method: 'PATCH',
  body: JSON.stringify({ cantidad: 5 })
});

// 4. Ver pedido con detalles de variante
const detalle = await fetch('/api/pedidos/1');
// detalle.detalles[0].variante = { sku: "...", opciones: [...] }
```

### Ejemplo 4: Actualizar variante individual

```javascript
// Modificar SKU y precio extra de una variante
await fetch('/api/productos/variantes/5', {
  method: 'PATCH',
  headers: { 
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`
  },
  body: JSON.stringify({
    sku: 'IPH15-BLUE-512-CUSTOM',
    precioExtra: 100,
    stockFisico: 200,
    activo: true
  })
});
```

---

## Consideraciones de diseño

### Gestión de stock
- **SINERGICO**: Las variantes tienen `stockFisico: null`, indicando que no hay límite
- **ENERGETICO**: Cada variante gestiona su propio stock físico independientemente
- El stock total del producto es la suma de todas sus variantes activas

### Precio de variantes
- El precio base se define en el producto
- Cada variante puede tener un `precioExtra` (positivo o negativo)
- Precio final = `producto.precio + variante.precioExtra`
- El descuento del paquete se aplica sobre el precio final

### Disponibilidad en paquetes
- No todas las variantes de un producto están disponibles en todos los paquetes
- La tabla `DisponibilidadVariantePaquete` controla qué variantes están disponibles
- Al crear un pedido, se valida que la variante esté disponible en ese paquete

### SKU automático
- Se genera automáticamente al crear la variante
- Formato: `PROD-{productoId}-OPC-{opcion1}-{opcion2}-...`
- Puede personalizarse posteriormente con PATCH

### Performance
- Las consultas de variantes incluyen las opciones en una sola query
- El stock global se calcula de forma eficiente sumando en la base de datos
- Las variantes inactivas no se cuentan en el stock global