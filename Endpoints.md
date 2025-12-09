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

---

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
stock: 100 (opcional)
plantillaId: 1 (opcional)
icono: [archivo] (requerido - imagen principal)
imagenes: [archivos] (opcional - hasta 5 imágenes adicionales)
```

**Validaciones:**
- `nombre`: Requerido, mínimo 3 caracteres
- `precio`: Requerido, número positivo
- `marca_id`: Requerido, debe existir
- `categoria_id`: Requerido, debe existir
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
  "imagenes": [...]
}
```

---

### 6. Eliminar producto

Elimina un producto y todas sus relaciones.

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

Crea una copia de un producto existente.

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

## Notas importantes

- Las imágenes se suben a Cloudinary automáticamente
- Al eliminar un producto, se eliminan en cascada sus imágenes y relaciones con paquetes
- El producto duplicado se crea con el sufijo "(Copia)" en el nombre
- Los formatos de imagen aceptados: JPG, PNG, WEBP
- Tamaño máximo por imagen: 10MB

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

### 4. Actualizar cantidad de un producto

Cambia la cantidad de un producto específico en el pedido.

**Endpoint:** `PATCH /api/pedidos/:pedidoId/producto/:productoId`

**Autenticación:** Requerida

**Parámetros de ruta:**
- `pedidoId` (number): ID del pedido
- `productoId` (number): ID del producto

**Body:**
```json
{
  "cantidad": 3
}
```

**Validaciones:**
- `cantidad`: Requerido, número entero mínimo 1

**Respuestas:**

✅ **200 OK**
```json
{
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
  "error": "Stock insuficiente"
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

**Respuestas:**

✅ **200 OK** - Pedido actualizado
```json
{
  "id_pedido": 1,
  "monto_total": 1080.00,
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

## Notas importantes

- Solo se pueden cancelar/modificar pedidos en estado "Pendiente" (estadoId: 1)
- Al sumarse a un paquete, NO se descuenta stock (se reserva al pagar)
- Si ya existe un pedido pendiente, se actualiza en lugar de crear uno nuevo
- El descuento se aplica según el configurado en el paquete publicado
- Al eliminar un producto o bajarse, se liberan los productos reservados del paquete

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
