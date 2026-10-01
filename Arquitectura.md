# Arquitectura del Sistema y Diseno Tecnico

El sistema adopta una arquitectura en Capas Desacopladas (Decoupled Client-Server) bajo un esquema de Monorepositorio, comunicandose exclusivamente a traves de servicios HTTP REST con formato de intercambio JSON.

---

### Diagrama de Arquitectura Multicapa

```
+-------------------------------------------------------------+
|                 CAPA DE PRESENTACION (FRONTEND)             |
|   Next.js 16 (App Router) + TypeScript + Tailwind CSS 4     |
|   Components (Radix UI) ---> Services (Axios HTTP Client)   |
+------------------------------+------------------------------+
                               |  JSON over HTTP / HTTPS
                               v
+-------------------------------------------------------------+
|                  CAPA DE APLICACION (BACKEND)               |
|   Spring Boot 3 (Java 21 LTS)                               |
|   |-- Security & JWT Filter (CORS / RBAC)                   |
|   |-- Controllers (@RestController)                         |
|   |-- Business Services (@Service Transaccional)            |
|   |-- Data Transfer Objects (DTOs + Jakarta Validation)     |
|   +-- Global Exception Handler (@ControllerAdvice)          |
+------------------------------+------------------------------+
                               |  Spring Data JPA / Hibernate
                               v
+-------------------------------------------------------------+
|                    CAPA DE PERSISTENCIA (BD)                |
|   MySQL 8.0 Server (Motor InnoDB - Transacciones ACID)      |
+-------------------------------------------------------------+
```

---

### Modelo de Dominio y Entidades Principales

1. Producto (productos): Almacena el catalogo de medicamentos, codigo de barras SKU/EAN, principio activo, laboratorio fabricante, precio venta/compra, stock actual y stock de seguridad.
2. Categoria (categorias): Clasificacion terapeutica (ej. Antibioticos, Analgesicos, Antiinflamatorios, Cuidado Personal).
3. Cliente (clientes): Registro de pacientes/clientes con soporte de tipo de documento (DNI/RUC) y programa de beneficios "Cliente Amigo".
4. Venta & DetalleVenta (ventas, detalle_ventas): Registro de dispensacion, tickets emitidos, metodo de pago, desglose de impuestos (IGV) y descuento aplicado.
5. Usuario (usuarios): Credenciales encriptadas con BCrypt y roles (ADMIN, FARMACEUTICO, CAJERO).

---

### Principios y Patrones de Diseno Implementados

* DTO Pattern: Desacoplamiento de las entidades ORM de la capa de API.
* Service Layer: Centralizacion de la logica de negocio y transaccionalidad mediante @Transactional.
* Repository Pattern: Interaccion con base de datos abstraida con Spring Data JPA.
* Global Exception Handling: Manejo centralizado de errores con @ControllerAdvice y ProblemDetail.