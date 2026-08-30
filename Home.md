Este proyecto NO expone las contraseñas en el código Java. Para conectar la base de datos:

Diríjase a la carpeta: src/main/resources/
Encontrará un archivo llamado database.properties.example.
Cópielo o renómbrelo a database.properties (sin el .example).
Ábralo y reemplace las credenciales con su usuario y contraseña locales: `properties db.url=jdbc:postgresql://localhost:5432/drones db.user=postgres db.password=su_contraseña_aqui `
 (Nota: El archivo database.properties está excluido del control de versiones mediante .gitignore para proteger la privacidad).

