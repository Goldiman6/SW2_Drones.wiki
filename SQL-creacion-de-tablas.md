<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🗄️ Creación de las tablas de la base de datos</h1><p>La base de datos está diseñada para gestionar información relacionada con <strong>drones, pilotos, sensores y misiones</strong>.</p><p>El modelo utiliza una tabla principal <code inline="">drones</code> y varias tablas relacionadas que permiten representar diferentes tipos de drones, sus pilotos, sensores y las misiones en las que participan.</p><hr><h2>1. Tabla <code inline="">drones</code></h2><p>La tabla <code inline="">drones</code> almacena la información general de cada dron.</p><pre><code class="language-sql">CREATE TABLE drones (
    id VARCHAR(50) PRIMARY KEY,
    serial VARCHAR(100) UNIQUE NOT NULL,
    modelo VARCHAR(100),
    fabricante VARCHAR(100),
    peso DOUBLE PRECISION
);
</code></pre><h3>Campos principales</h3>
Campo | Tipo | Restricciones | Descripción
-- | -- | -- | --
id | VARCHAR(50) | PRIMARY KEY | Identificador único del dron
serial | VARCHAR(100) | UNIQUE, NOT NULL | Número de serie del dron
modelo | VARCHAR(100) | — | Modelo del dron
fabricante | VARCHAR(100) | — | Fabricante
peso | DOUBLE PRECISION | — | Peso del dron

<blockquote><p><strong>Nota:</strong> La cardinalidad exacta de <code inline="">piloto</code> depende de las reglas del negocio. Con el diseño actual, un <code inline="">id_drone</code> no puede repetirse en <code inline="">piloto</code>, pero varios pilotos podrían tener <code inline="">id_drone = NULL</code>.</p></blockquote><hr><h2>⚙️ Consideraciones de diseño</h2><p>El modelo utiliza <strong>claves primarias (PK)</strong> para identificar de forma única cada registro y <strong>claves foráneas (FK)</strong> para mantener la integridad referencial entre las tablas.</p><p>También se utilizan diferentes acciones al eliminar registros:</p><ul><li><p><strong><code inline="">ON DELETE CASCADE</code></strong>: elimina automáticamente los registros dependientes.</p></li><li><p><strong><code inline="">ON DELETE SET NULL</code></strong>: conserva el registro dependiente, pero elimina su asociación con el registro principal.</p></li><li><p><strong><code inline="">UNIQUE</code></strong>: evita valores duplicados en campos que deben ser únicos.</p></li><li><p><strong><code inline="">NOT NULL</code></strong>: obliga a que un campo tenga un valor.</p></li></ul><p>Este diseño permite mantener separada la información general de los drones de sus características especializadas, sensores, pilotos y misiones, facilitando el mantenimiento y la escalabilidad de la base de datos.</p></body></html><!--EndFragment-->
</body>
</html>