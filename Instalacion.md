# Guia de Instalacion y Puesta en Marcha

Esta guia proporciona los pasos necesarios para desplegar el Sistema de Gestion de Farmacia (SGF) localmente en un entorno de desarrollo.

---

### 1. Prerrequisitos del Sistema

| Componente | Requisito Minimo | Comprobacion en Consola |
| :--- | :--- | :--- |
| Sistema Operativo | Windows 10/11, macOS o Linux | cmd / bash |
| Java JDK | Java SE 21 LTS | java -version |
| Apache Maven | 3.9+ (o ./mvnw incluido) | mvn -version |
| Node.js | v18.x o superior con NPM | node -v y npm -v |
| Base de Datos | MySQL Server 8.0+ | mysql -u root -p |

---

### 2. Configuracion de la Base de Datos (MySQL)

1. Iniciar el servicio de MySQL Server en el puerto local por defecto (3306).
2. Crear el esquema principal ejecutando el siguiente script en tu cliente de base de datos (HeidiSQL, DBeaver, MySQL Workbench o CLI):

```sql
CREATE DATABASE farmacia_db 
  CHARACTER SET utf8mb4 
  COLLATE utf8mb4_unicode_ci;
```

3. (Opcional) Importar datos iniciales si se cuenta con el script farmacia_bd.sql:

```bash
mysql -u root -p farmacia_db < farmacia_bd.sql
```

---

### 3. Configuracion y Ejecucion del Backend (Spring Boot)

1. Ubicarse en el directorio backend/:
   ```bash
   cd backend
   ```
2. Validar o ajustar las credenciales en src/main/resources/application.properties:
   ```properties
   spring.application.name=farmacia
   server.port=8080

   # Parametros de Conexion
   spring.datasource.url=jdbc:mysql://localhost:3306/farmacia_db?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
   spring.datasource.username=root
   spring.datasource.password=tu_contrasena

   # Hibernate ORM
   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.format_sql=true
   ```
3. Iniciar el servidor backend:
   - Windows:
     ```cmd
     .\mvnw.cmd spring-boot:run
     ```
   - Linux / macOS:
     ```bash
     ./mvnw spring-boot:run
     ```
4. El servidor estara disponible en http://localhost:8080.

---

### 4. Configuracion y Ejecucion del Frontend (Next.js)

1. Abrir otra terminal y dirigirse a frontend/:
   ```bash
   cd frontend
   ```
2. Instalar los paquetes de dependencias:
   ```bash
   npm install
   ```
3. Iniciar el entorno de desarrollo:
   ```bash
   npm run dev
   ```
4. Ingresar desde el navegador a: http://localhost:3000.
