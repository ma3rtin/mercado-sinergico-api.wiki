<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Guía de cambios en la base de datos</h1>
<blockquote>
<p>Stack: Prisma ORM + MariaDB/MySQL · Deploy en Northflank via Heroku Buildpack</p>
</blockquote>
<hr>
<h2>Flujo estándar para cualquier cambio en la DB</h2>
<h3>1. Modificar el schema</h3>
<p>Editar <code>prisma/schema.prisma</code> con los cambios necesarios (nuevo modelo, campo, enum, relación, etc.).</p>
<blockquote>
<p>⚠️ Nunca modificar la DB directamente desde un cliente SQL (Workbench, DBeaver, etc.). Todos los cambios estructurales parten del schema.</p>
</blockquote>
<hr>
<h3>2. Crear la migración en local</h3>
<pre><code class="language-bash">npx prisma migrate dev --name descripcion_corta_del_cambio
</code></pre>
<p>Esto aplica el cambio a la DB de desarrollo y genera el archivo SQL en <code>prisma/migrations/</code>.</p>
<p>El nombre debe ser descriptivo, en snake_case:</p>
<pre><code>add_observaciones_to_direccion
add_por_definir_to_tipo_paquete
create_tabla_notificaciones
</code></pre>
<hr>
<h3>3. Actualizar el cliente Prisma</h3>
<p><code>migrate dev</code> corre <code>prisma generate</code> automáticamente. Si por alguna razón necesitás regenerarlo manualmente:</p>
<pre><code class="language-bash">npx prisma generate
</code></pre>
<hr>
<h3>4. Commitear todo junto</h3>
<p>El commit debe incluir siempre estos archivos en conjunto:</p>
<ul>
<li><code>prisma/schema.prisma</code></li>
<li><code>prisma/migrations/&lt;timestamp&gt;_nombre/migration.sql</code></li>
<li>Cualquier cambio en el código que consuma el nuevo campo o modelo</li>
</ul>
<blockquote>
<p>⚠️ Nunca commitear un cambio de schema sin su migración correspondiente.</p>
</blockquote>
<hr>
<h2>En producción (deploy a Northflank)</h2>
<p>El comando a correr antes de iniciar el servidor es:</p>
<pre><code class="language-bash">npx prisma migrate deploy
</code></pre>
<p><code>migrate deploy</code> solo aplica las migraciones pendientes que aún no se ejecutaron en esa DB. Es seguro, idempotente y nunca borra datos.</p>
<h3>Configuración recomendada en <code>package.json</code></h3>
<pre><code class="language-json">"scripts": {
  "migrate:deploy": "prisma migrate deploy",
  "start": "prisma migrate deploy &amp;&amp; node dist/app.js"
}
</code></pre>
<p>De esta forma, cada deploy aplica automáticamente las migraciones pendientes antes de levantar el servidor.</p>
<hr>
<h2>Reglas que nunca romper</h2>

❌ Nunca | Motivo
-- | --
Usar db push en producción | No genera historial, puede perder datos silenciosamente
Modificar archivos en prisma/migrations/ a mano (una vez commiteados) | Rompe la integridad del historial de migraciones
Borrar la carpeta prisma/migrations/ | Se pierde todo el historial; producción no sabría qué aplicar
Correr prisma migrate reset en producción | Borra todos los datos
Commitear schema sin migración | El deploy no va a aplicar el cambio en la DB


<hr>
<h2>Situaciones especiales</h2>
<h3>Renombrar un campo</h3>
<p>Prisma interpreta un renombre como <code>DROP COLUMN</code> + <code>ADD COLUMN</code>, lo que implica pérdida de datos. Antes de commitear, editar el SQL generado en <code>migration.sql</code> para usar <code>RENAME COLUMN</code>:</p>
<pre><code class="language-sql">-- En lugar de lo que genera Prisma:
-- ALTER TABLE `Tabla` DROP COLUMN `nombreViejo`;
-- ALTER TABLE `Tabla` ADD COLUMN `nombreNuevo` VARCHAR(191);

-- Usar:
ALTER TABLE `Tabla` RENAME COLUMN `nombreViejo` TO `nombreNuevo`;
</code></pre>
<hr>
<h3>Cambiar el tipo de una columna</h3>
<p>Si el nuevo tipo es incompatible con el anterior, revisar el SQL generado y ajustarlo antes de aplicar la migración.</p>
<hr>
<h3>Agregar un campo <code>NOT NULL</code> a una tabla con datos existentes</h3>
<p>Hacerlo en <strong>dos migraciones separadas</strong>:</p>
<ol>
<li>Agregar el campo como <code>nullable</code> o con <code>@default(...)</code> → deployar</li>
<li>Rellenar los datos existentes si es necesario</li>
<li>En una segunda migración, quitar el <code>?</code> o el default para hacerlo obligatorio</li>
</ol>
<p>Intentar hacerlo en un solo paso va a fallar si la tabla ya tiene registros.</p>
<hr>
<h3>Trabajo en paralelo (dos personas cambian el schema)</h3>
<ol>
<li>Resolver los conflictos en <code>schema.prisma</code> primero (como cualquier conflicto de Git)</li>
<li>Generar <strong>una sola migración</strong> que combine ambos cambios</li>
<li>Nunca mergear dos migraciones que toquen la misma tabla sin revisión</li>
</ol>
<hr>
<h2>Resumen del flujo completo</h2>
<pre><code>Cambio de requisito
      │
      ▼
Editar prisma/schema.prisma
      │
      ▼
npx prisma migrate dev --name nombre
      │
      ├─ Aplica cambio en DB local
      ├─ Genera prisma/migrations/.../migration.sql
      └─ Regenera el cliente Prisma
      │
      ▼
Actualizar código que usa el nuevo campo/modelo
      │
      ▼
Commitear schema + migration.sql + código juntos
      │
      ▼
Push → Deploy en Northflank
      │
      ▼
prisma migrate deploy (corre automático antes del start)
      │
      ▼
✅ DB de producción actualizada sin pérdida de datos
</code></pre></body></html><!--EndFragment-->
</body>
</html>