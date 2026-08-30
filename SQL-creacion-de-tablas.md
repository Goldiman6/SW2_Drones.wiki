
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