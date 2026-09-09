erDiagram
    drones ||--o| drones_agricultura : "extiende"
    drones ||--o| drones_vigilancia : "extiende"
    drones ||--o| piloto : "operado por"
    drones ||--o{ sensor : "equipado con"
    mision ||--o{ mision_drones : "contiene"
    drones ||--o| mision_drones : "participa en"

    drones {
        VARCHAR(50) id PK
        VARCHAR(100) serial UK
    }
    piloto {
        VARCHAR(50) id PK
        VARCHAR(50) id_drone FK "UK"
    }
    mision {
        VARCHAR(50) id PK
    }