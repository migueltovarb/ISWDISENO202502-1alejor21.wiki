

### RF1 - Gestión del Menú de Productos

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF1.1 | El sistema debe permitir al administrador registrar nuevos productos con nombre, categoría, descripción y precio unitario | Alta | HU001, HU002 |
| RF1.2 | El sistema debe permitir al administrador editar los datos de productos existentes | Alta | HU002 |
| RF1.3 | El sistema debe permitir al administrador eliminar productos del menú | Alta | HU002 |
| RF1.4 | El sistema debe evitar el registro de productos duplicados (mismo nombre y categoría) | Media | HU001 |
| RF1.5 | El sistema debe mostrar el menú organizado por categorías a clientes y empleados | Alta | HU001 |
| RF1.6 | El sistema debe permitir buscar productos por nombre | Media | HU001 |
| RF1.7 | El sistema debe permitir filtrar productos por categoría | Media | HU001 |

**Categorías de productos:** Bebida caliente, Bebida fría, Comida rápida, Postre

---

### RF2 - Gestión de Usuarios y Roles

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF2.1 | El sistema debe permitir al administrador crear usuarios empleados | Alta | HU009 |
| RF2.2 | El sistema debe permitir asignar a cada usuario un rol (ADMIN, EMPLOYEE) | Alta | HU009 |
| RF2.3 | El sistema debe controlar el acceso a funcionalidades según el rol | Alta | HU009 |
| RF2.4 | El sistema debe almacenar los datos de usuario y su rol en MongoDB | Alta | HU009 |

**Roles del sistema:**
- **ADMIN**: Gestión completa del menú, usuarios, promociones y reportes
- **EMPLOYEE**: Gestión de pedidos y actualización de estados

---

### RF3 - Creación y Gestión de Pedidos

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF3.1 | El sistema debe permitir seleccionar productos del menú y registrar cantidad de cada uno | Alta | HU003 |
| RF3.2 | El sistema debe calcular automáticamente el total a pagar del pedido | Alta | HU003 |
| RF3.3 | El sistema debe permitir registrar la información del cliente (nombre, identificación) | Alta | HU003 |
| RF3.4 | El sistema debe permitir seleccionar un método de pago | Alta | HU003 |
| RF3.5 | El sistema debe crear el pedido con ID único y estado inicial "Pendiente" | Alta | HU003 |
| RF3.6 | El sistema debe permitir modificar un pedido solo mientras su estado sea "Pendiente" | Media | HU004 |
| RF3.7 | El sistema debe permitir eliminar un pedido antes de su confirmación/preparación | Media | HU004 |
| RF3.8 | El sistema debe mantener un historial de cambios del pedido | Media | HU007 |

---

### RF4 - Actualización de Estado del Pedido

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF4.1 | El sistema debe permitir actualizar el estado del pedido siguiendo la secuencia: Pendiente → Preparación → Listo → Entregado | Alta | HU005 |
| RF4.2 | El sistema no debe permitir retroceder estados | Alta | HU005 |
| RF4.3 | El sistema debe registrar fecha, hora y usuario que realizó cada cambio de estado | Media | HU007 |
| RF4.4 | El sistema debe reflejar el estado actualizado al cliente en tiempo real | Alta | HU005 |

**Flujo de estados:**
Pendiente → Preparación → Listo → Entregado

text

---

### RF5 - Tiempo Estimado de Entrega

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF5.1 | El sistema debe calcular y almacenar un tiempo estimado de entrega en minutos | Alta | HU006 |
| RF5.2 | El sistema debe mostrar al cliente el tiempo estimado mientras el pedido está en preparación | Alta | HU006 |
| RF5.3 | Cuando el pedido esté en estado "Listo", debe informar que puede ser retirado | Alta | HU006 |
| RF5.4 | Cuando el pedido esté en estado "Entregado", debe actualizar el pedido como finalizado | Alta | HU006 |

---

### RF6 - Historial y Auditoría de Pedidos

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF6.1 | El sistema debe guardar un registro completo de todos los pedidos realizados | Alta | HU007 |
| RF6.2 | El sistema debe permitir consultar pedidos por rango de fechas e identificador | Media | HU007 |
| RF6.3 | El sistema debe mostrar el historial de estados y cambios de cada pedido | Media | HU007 |
| RF6.4 | El sistema debe permitir filtrar pedidos por estado | Media | HU007 |

---

### RF7 - Reportes de Ventas

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF7.1 | El sistema debe generar un reporte diario con número de pedidos e ingreso total | Alta | HU008 |
| RF7.2 | El sistema debe permitir ver los productos más vendidos en un periodo de tiempo | Media | HU008 |
| RF7.3 | El sistema debe mostrar los ingresos totales en un periodo | Alta | HU008 |
| RF7.4 | El sistema debe permitir obtener las ventas por turno y/o por empleado | Baja | HU008 |

**Métricas del reporte:**
- Total de pedidos
- Ingresos totales
- Productos más vendidos
- Ventas por empleado
- Ventas por turno

---

### RF8 - Promociones para Estudiantes Frecuentes

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF8.1 | El sistema debe permitir configurar promociones (descuentos o combos) para clientes frecuentes | Baja | - |
| RF8.2 | El sistema debe aplicar automáticamente las promociones cuando un pedido cumpla las condiciones | Baja | - |

---

### RF9 - Comprobante de Pedido

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF9.1 | El sistema debe generar un comprobante con: ID, lista de productos, cantidades, precios, total, fecha/hora y método de pago | Alta | HU010 |
| RF9.2 | El sistema debe permitir visualizar el comprobante en pantalla | Alta | HU010 |
| RF9.3 | El sistema debe permitir imprimir o exportar el comprobante | Media | HU010 |

---

### RF10 - Pago en Línea

| **ID** | **Descripción** | **Prioridad** | **Historias Relacionadas** |
|--------|-----------------|---------------|---------------------------|
| RF10.1 | El sistema debe integrarse con una pasarela de pago en línea | Media | HU003 |
| RF10.2 | El sistema debe enviar a la pasarela: referencia de pedido, monto total y datos del cliente | Media | HU003 |
| RF10.3 | El sistema debe recibir la respuesta de la pasarela (aprobado/rechazado) y actualizar el estado de pago | Media | HU003 |