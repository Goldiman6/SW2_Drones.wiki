# 🗄️ Creación de las tablas de la base de datos

La base de datos está diseñada para gestionar información relacionada con **drones, pilotos, sensores y misiones**. 

El modelo utiliza una tabla principal `drones` y varias tablas relacionadas que permiten representar diferentes tipos de drones, sus pilotos, sensores y las misiones en las que participan.

---

## 1. Tabla `drones`

La tabla `drones` almacena la información general de cada dron.

```sql
CREATE TABLE drones (
    id VARCHAR(50) PRIMARY KEY,
    serial VARCHAR(100) UNIQUE NOT NULL,
    modelo VARCHAR(100),
    fabricante VARCHAR(100),
    peso DOUBLE PRECISION
);
```

### Campos principales

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `VARCHAR(50)` | `PRIMARY KEY` | Identificador único del dron |
| `serial` | `VARCHAR(100)` | `UNIQUE`, `NOT NULL` | Número de serie del dron |
| `modelo` | `VARCHAR(100)` | — | Modelo del dron |
| `fabricante` | `VARCHAR(100)` | — | Fabricante |
| `peso` | `DOUBLE PRECISION` | — | Peso del dron |

---

## 2. Tabla `drones_agricultura`

Esta tabla representa los drones especializados en **actividades agrícolas**.

Se utiliza una relación de tipo **1:1** con la tabla `drones`, ya que `id_drone` es al mismo tiempo clave primaria y clave foránea.

```sql
CREATE TABLE drones_agricultura (
    id_drone VARCHAR(50) PRIMARY KEY,
    capacidad_tanque DOUBLE PRECISION NOT NULL,

    CONSTRAINT fk_drone_agr
        FOREIGN KEY (id_drone)
        REFERENCES drones(id)
        ON DELETE CASCADE
);
```

### Campos

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id_drone` | `VARCHAR(50)` | `PRIMARY KEY`, `FOREIGN KEY` | Identificador del dron |
| `capacidad_tanque` | `DOUBLE PRECISION` | `NOT NULL` | Capacidad del tanque |

> `ON DELETE CASCADE` permite eliminar automáticamente la información especializada cuando se elimina el dron asociado.

---

## 3. Tabla `drones_vigilancia`

Almacena las características específicas de los drones utilizados para **vigilancia**.

```sql
CREATE TABLE drones_vigilancia (
    id_drone VARCHAR(50) PRIMARY KEY,
    deteccion_termica BOOLEAN NOT NULL,

    CONSTRAINT fk_drone_vig
        FOREIGN KEY (id_drone)
        REFERENCES drones(id)
        ON DELETE CASCADE
);
```

### Campos

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id_drone` | `VARCHAR(50)` | `PRIMARY KEY`, `FOREIGN KEY` | Identificador del dron |
| `deteccion_termica` | `BOOLEAN` | `NOT NULL` | Indica si dispone de detección térmica |

---

## 4. Tabla `piloto`

La tabla `piloto` contiene la información de los pilotos y permite asociar un piloto con un dron.

```sql
CREATE TABLE piloto (
    id VARCHAR(50) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    licencia VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    id_drone VARCHAR(50) UNIQUE,

    CONSTRAINT fk_piloto_drone
        FOREIGN KEY (id_drone)
        REFERENCES drones(id)
        ON DELETE SET NULL
);
```

### Campos

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `VARCHAR(50)` | `PRIMARY KEY` | Identificador del piloto |
| `nombre` | `VARCHAR(100)` | `NOT NULL` | Nombre del piloto |
| `licencia` | `VARCHAR(100)` | `NOT NULL` | Número o código de licencia |
| `telefono` | `VARCHAR(20)` | — | Teléfono de contacto |
| `id_drone` | `VARCHAR(50)` | `UNIQUE`, `FOREIGN KEY` | Dron asignado al piloto |

La restricción `UNIQUE` sobre `id_drone` evita que un mismo dron sea asignado a varios pilotos mediante esta relación.

Por otro lado, `ON DELETE SET NULL` hace que, si el dron es eliminado, el piloto permanezca registrado pero su `id_drone` pase a ser `NULL`.

---

## 5. Tabla `sensor`

La tabla `sensor` almacena los sensores instalados en los drones.

```sql
CREATE TABLE sensor (
    id VARCHAR(50) PRIMARY KEY,
    tipo VARCHAR(100) NOT NULL,
    fabricante VARCHAR(100),
    id_drone VARCHAR(50) NOT NULL,

    CONSTRAINT fk_sensor_drone
        FOREIGN KEY (id_drone)
        REFERENCES drones(id)
        ON DELETE CASCADE
);
```

### Campos

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `VARCHAR(50)` | `PRIMARY KEY` | Identificador del sensor |
| `tipo` | `VARCHAR(100)` | `NOT NULL` | Tipo de sensor |
| `fabricante` | `VARCHAR(100)` | — | Fabricante del sensor |
| `id_drone` | `VARCHAR(50)` | `NOT NULL`, `FOREIGN KEY` | Dron al que pertenece |

Un dron puede tener **varios sensores**, mientras que cada sensor pertenece a un único dron.

---

## 6. Tabla `mision`

La tabla `mision` registra las misiones realizadas o planificadas por los drones.

```sql
CREATE TABLE mision (
    id VARCHAR(50) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    ubicacion VARCHAR(150),
    fecha VARCHAR(50)
);
```

### Campos

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `VARCHAR(50)` | `PRIMARY KEY` | Identificador de la misión |
| `nombre` | `VARCHAR(100)` | `NOT NULL` | Nombre de la misión |
| `ubicacion` | `VARCHAR(150)` | — | Lugar donde se realiza |
| `fecha` | `VARCHAR(50)` | — | Fecha de la misión |

---

## 7. Tabla intermedia `mision_drones`

La tabla `mision_drones` permite relacionar las misiones con los drones que participan en ellas.

Esta tabla representa una relación **muchos a muchos (N:M)**:

- Una misión puede tener varios drones.
- Un dron puede participar en varias misiones.

```sql
CREATE TABLE mision_drones (
    id_mision VARCHAR(50),
    id_drone VARCHAR(50),

    PRIMARY KEY (id_mision, id_drone),

    CONSTRAINT fk_md_mision
        FOREIGN KEY (id_mision)
        REFERENCES mision(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_md_drone
        FOREIGN KEY (id_drone)
        REFERENCES drones(id)
        ON DELETE CASCADE
);
```

### Campos

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id_mision` | `VARCHAR(50)` | `PRIMARY KEY`, `FOREIGN KEY` | Misión asociada |
| `id_drone` | `VARCHAR(50)` | `PRIMARY KEY`, `FOREIGN KEY` | Dron asociado |

La clave primaria compuesta `(id_mision, id_drone)` evita registrar dos veces la misma combinación de misión y dron.

---

# 🔗 Relaciones entre las tablas

El modelo de datos puede resumirse de la siguiente manera:

```text
                         ┌─────────────────────┐
                         │       drones        │
                         ├─────────────────────┤
                         │ id (PK)             │
                         │ serial              │
                         │ modelo              │
                         │ fabricante          │
                         │ peso                │
                         └──────────┬──────────┘
                                    │
                    ┌───────────────┼────────────────┐
                    │               │                │
                    │               │                │
                    ▼               ▼                ▼
          ┌────────────────┐ ┌───────────────┐ ┌───────────────┐
          │drones_agricultura│ │drones_vigilancia│ │    sensor     │
          ├────────────────┤ ├───────────────┤ ├───────────────┤
          │ id_drone (PK/FK)│ │ id_drone (PK/FK)│ │ id (PK)       │
          │ capacidad_tanque│ │ deteccion_termica│ │ tipo          │
          └────────────────┘ └───────────────┘ │ fabricante    │
                                               │ id_drone (FK) │
                                               └───────────────┘

                         ┌─────────────────────┐
                         │       piloto        │
                         ├─────────────────────┤
                         │ id (PK)             │
                         │ nombre              │
                         │ licencia            │
                         │ telefono            │
                         │ id_drone (FK)       │
                         └─────────────────────┘

                         ┌─────────────────────┐
                         │       mision        │
                         ├─────────────────────┤
                         │ id (PK)             │
                         │ nombre              │
                         │ ubicacion           │
                         │ fecha               │
                         └──────────┬──────────┘
                                    │
                                    │ N:M
                                    ▼
                         ┌─────────────────────┐
                         │   mision_drones     │
                         ├─────────────────────┤
                         │ id_mision (PK/FK)   │
                         │ id_drone (PK/FK)    │
                         └──────────┬──────────┘
                                    │
                                    ▼
                                  drones
```

## 📌 Resumen de relaciones

| Relación | Cardinalidad | Descripción |
|---|---:|---|
| `drones` → `drones_agricultura` | 1:1 | Un dron puede tener características agrícolas |
| `drones` → `drones_vigilancia` | 1:1 | Un dron puede tener características de vigilancia |
| `drones` → `sensor` | 1:N | Un dron puede tener varios sensores |
| `drones` → `piloto` | 1:1* | Un dron puede estar asociado a un piloto |
| `mision` → `mision_drones` | 1:N | Una misión puede involucrar varios drones |
| `drones` → `mision_drones` | 1:N | Un dron puede participar en varias misiones |
| `mision` ↔ `drones` | N:M | Relación muchos a muchos mediante `mision_drones` |

> **Nota:** La cardinalidad exacta de `piloto` depende de las reglas del negocio. Con el diseño actual, un `id_drone` no puede repetirse en `piloto`, pero varios pilotos podrían tener `id_drone = NULL`.

---

## ⚙️ Consideraciones de diseño

El modelo utiliza **claves primarias (PK)** para identificar de forma única cada registro y **claves foráneas (FK)** para mantener la integridad referencial entre las tablas.

También se utilizan diferentes acciones al eliminar registros:

- **`ON DELETE CASCADE`**: elimina automáticamente los registros dependientes.
- **`ON DELETE SET NULL`**: conserva el registro dependiente, pero elimina su asociación con el registro principal.
- **`UNIQUE`**: evita valores duplicados en campos que deben ser únicos.
- **`NOT NULL`**: obliga a que un campo tenga un valor.

Este diseño permite mantener separada la información general de los drones de sus características especializadas, sensores, pilotos y misiones, facilitando el mantenimiento y la escalabilidad de la base de datos.