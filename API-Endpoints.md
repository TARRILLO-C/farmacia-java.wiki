# Catalogo de Endpoints de la API REST

Todas las respuestas del backend siguen el estandar de respuesta unificada:

```json
{
  "success": true,
  "message": "Operacion exitosa",
  "data": { ... },
  "timestamp": "2026-09-30T22:00:00Z"
}
```

---

### 1. Modulo de Productos (/api/productos)

| Metodo | Ruta | Descripcion | Payload Request |
| :---: | :--- | :--- | :--- |
| GET | /api/productos | Listar catalogo de productos activos | Ninguno |
| GET | /api/productos/{id} | Obtener detalle por ID | Ninguno |
| GET | /api/productos/codigo/{codigo} | Busqueda para escaner POS | Ninguno |
| POST | /api/productos | Crear nuevo medicamento | ProductoRequestDTO |
| PUT | /api/productos/{id} | Actualizar datos del producto | ProductoRequestDTO |
| PATCH | /api/productos/{id}/stock | Ajuste directo de existencias | {"cantidad": 10, "motivo": "Ajuste"} |
| DELETE | /api/productos/{id} | Baja logica del producto | Ninguno |

---

### 2. Modulo de Categorias (/api/categorias)

| Metodo | Ruta | Descripcion | Payload Request |
| :---: | :--- | :--- | :--- |
| GET | /api/categorias | Obtener todas las categorias | Ninguno |
| POST | /api/categorias | Registrar nueva categoria | {"nombre": "Analgesicos", "descripcion": "..."} |
| PUT | /api/categorias/{id} | Actualizar categoria | {"nombre": "...", "descripcion": "..."} |

---

### 3. Modulo de Clientes (/api/clientes)

| Metodo | Ruta | Descripcion | Payload Request |
| :---: | :--- | :--- | :--- |
| GET | /api/clientes | Directorio de clientes | Ninguno |
| GET | /api/clientes/buscar | Buscar por DNI o RUC (?doc=...) | Ninguno |
| POST | /api/clientes | Registrar cliente | ClienteRequestDTO |

---

### 4. Modulo de Ventas / POS (/api/ventas)

| Metodo | Ruta | Descripcion | Payload Request |
| :---: | :--- | :--- | :--- |
| POST | /api/ventas | Registrar transaccion de venta | VentaRequestDTO (items, cliente, pago) |
| GET | /api/ventas/{id} | Obtener ticket de venta | Ninguno |
| GET | /api/ventas/reporte-diario | Resumen de ventas del dia | Ninguno |