<html>
<body>
<!--StartFragment--><h1><span>🗄️ Creación de las tablas de la base de datos</span></h1><p class="isSelectedEnd"><span>La base de datos está diseñada para gestionar información relacionada con </span><strong><span>drones, pilotos, sensores y misiones</span></strong><span>.</span></p><p class="isSelectedEnd"><span>El modelo utiliza una tabla principal </span><code dir="ltr"><span>drones</span></code><span> y varias tablas relacionadas que permiten representar diferentes tipos de drones, sus pilotos, sensores y las misiones en las que participan.</span></p><div contenteditable="false"><hr></div><h2><span>1. Tabla </span><code dir="ltr"><span>drones</span></code></h2><p class="isSelectedEnd"><span>La tabla </span><code dir="ltr"><span>drones</span></code><span> almacena la información general de cada dron.</span></p><pre dir="ltr"><code dir="ltr"><span>CREATE TABLE drones (
    id VARCHAR(50) PRIMARY KEY,
    serial VARCHAR(100) UNIQUE NOT NULL,
    modelo VARCHAR(100),
    fabricante VARCHAR(100),
    peso DOUBLE PRECISION
);</span></code></pre><h3><span>Campos principales</span></h3>
Campo | Tipo | Restricciones | Descripción
-- | -- | -- | --
id | VARCHAR(50) | PRIMARY KEY | Identificador único del dron
serial | VARCHAR(100) | UNIQUE, NOT NULL | Número de serie del dron
modelo | VARCHAR(100) | — | Modelo del dron
fabricante | VARCHAR(100) | — | Fabricante
peso | DOUBLE PRECISION | — | Peso del dron

<p class="isSelectedEnd"><span>La clave primaria compuesta </span><code dir="ltr"><span>(id_mision, id_drone)</span></code><span> evita registrar dos veces la misma combinación de misión y dron.</span></p><div contenteditable="false"><hr></div><h1></h1><!--EndFragment-->
</body>
</html>