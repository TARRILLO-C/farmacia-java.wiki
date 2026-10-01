# Bienvenido a la Wiki Oficial del Sistema de Gestion de Farmacia (SGF)

El Sistema de Gestion de Farmacia (SGF) es una plataforma web integral disenada para automatizar la dispensacion farmaceutica, el control de inventario de medicamentos por lotes y caducidad, la fidelizacion de clientes ("Cliente Amigo") y la facturacion electronica en el punto de venta (POS).

---

### Indice de la Documentacion

* [[Guia de Instalacion y Despliegue|Instalacion]]: Prerrequisitos, configuracion de MySQL, variables de entorno y arranque de servicios.
* [[Arquitectura y Tecnologias|Arquitectura]]: Diagrama multicapa, modelo relacional de datos y diseno tecnico.
* [[Manual de Usuario y Operaciones|Manual-Usuario]]: Guia operativa de POS, inventario, clientes, categorias y reportes.
* [[Catalogo de Endpoints RESTful|API-Endpoints]]: Especificacion de contratos JSON, codigos de respuesta y seguridad JWT.
* [[Equipo y Control de Versiones|Equipo-Git]]: Integrantes del proyecto, flujo GitFlow y releases.

---

### Resumen Modular

| Modulo | Descripcion Principal |
| :--- | :--- |
| Punto de Venta (POS) | Registro agil de ventas, escaneo por codigo de barras/SKU, calculo de IGV e impresion de tickets. |
| Inventario y Lotes | Gestion de farmacos con semaforo de caducidad, stock de seguridad y ajuste de existencias. |
| Clientes ("Cliente Amigo") | Gestion de clientes por DNI/RUC con asignacion de programa de fidelizacion y descuentos. |
| API RESTful | Backend robusto en Spring Boot 3 con Java 21 LTS y arquitectura orientada a DTOs. |