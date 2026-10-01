# Manual de Operaciones y Usuario Final

Este manual detalla el funcionamiento operativo de los distintos modulos del Sistema de Gestion de Farmacia (SGF) para el personal de farmacia, cajeros y administradores.

---

### 1. Modulo Punto de Venta (POS)

* Objetivo: Registro agil de ventas en mostrador.
* Flujo Operativo:
  1. Ingresar a /dashboard/pos desde el menu lateral.
  2. Escanear el codigo de barras del farmaco con la lectora o buscarlo manualmente por nombre comercial o principio activo.
  3. Ingresar el DNI/RUC del cliente para aplicar automaticamente el descuento de Cliente Amigo (si aplica).
  4. Seleccionar metodo de pago (Efectivo, Tarjeta, Yape/Plin).
  5. Confirmar venta: el sistema descuenta existencias en tiempo real y genera el comprobante digital imprimible.

---

### 2. Modulo de Inventario y Catalogo de Farmacos

* Objetivo: Administracion de existencias y control de mermas.
* Funciones Clave:
  - Semaforo de Caducidad:
    - Rojo: Alerta criticas para lotes con vencimiento menor a 30 dias.
    - Amarillo: Alerta preventiva para vencimiento entre 30 y 90 dias.
    - Verde: Condicion optima con vencimiento mayor a 90 dias.
  - Ajuste de Stock: Permite realizar inventario fisico y correcciones por desmedro o donaciones.
  - Creacion de Medicamentos: Registro con validacion de codigo unico y asignacion a una familia terapeutica.

---

### 3. Modulo de Categorias y Familias Terapeuticas

* Objetivo: Organizacion taxonomica para busqueda agil en dispensacion.
* Operaciones: Alta, modificacion y desactivacion logica de categorias sin romper la integridad referencial de los productos asociados.

---

### 4. Modulo de Clientes ("Cliente Amigo")

* Objetivo: Fidelizacion y emision de comprobantes con RUC o DNI.
* Clasificacion:
  - REGULAR: Cliente estandar.
  - CLIENTE_AMIGO: Paciente frecuente con descuentos especiales en productos seleccionados.