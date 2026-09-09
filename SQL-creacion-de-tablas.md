
CREATE TABLE drones (
    id VARCHAR(50) PRIMARY KEY,
    serial VARCHAR(100) UNIQUE NOT NULL,
    modelo VARCHAR(100),
    fabricante VARCHAR(100),
    peso DOUBLE PRECISION
);

CREATE TABLE drones_agricultura (
    id_drone VARCHAR(50) PRIMARY KEY,
    capacidad_tanque DOUBLE PRECISION NOT NULL,
    CONSTRAINT fk_drone_agr FOREIGN KEY(id_drone) REFERENCES drones(id) ON DELETE CASCADE
);

CREATE TABLE drones_vigilancia (
    id_drone VARCHAR(50) PRIMARY KEY,
    deteccion_termica BOOLEAN NOT NULL,
    CONSTRAINT fk_drone_vig FOREIGN KEY(id_drone) REFERENCES drones(id) ON DELETE CASCADE
);

CREATE TABLE piloto (
    id VARCHAR(50) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    licencia VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    id_drone VARCHAR(50) UNIQUE,
    CONSTRAINT fk_piloto_drone FOREIGN KEY (id_drone) REFERENCES drones(id) ON DELETE SET NULL
);

CREATE TABLE sensor (
    id VARCHAR(50) PRIMARY KEY,
    tipo VARCHAR(100) NOT NULL,
    fabricante VARCHAR(100),
    id_drone VARCHAR(50) NOT NULL,
    CONSTRAINT fk_sensor_drone FOREIGN KEY (id_drone) REFERENCES drones(id) ON DELETE CASCADE
);

CREATE TABLE mision (
    id VARCHAR(50) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    ubicacion VARCHAR(150),
    fecha VARCHAR(50) 
);

//Tabla Intermedia

CREATE TABLE mision_drones (
    id_mision VARCHAR(50),
    id_drone VARCHAR(50) UNIQUE,
    PRIMARY KEY (id_mision, id_drone),
    CONSTRAINT fk_md_mision FOREIGN KEY (id_mision) REFERENCES mision(id) ON DELETE CASCADE,
    CONSTRAINT fk_md_drone FOREIGN KEY (id_drone) REFERENCES drones(id) ON DELETE CASCADE
);