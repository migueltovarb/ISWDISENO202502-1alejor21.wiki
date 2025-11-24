## 📚 Casos de Uso del Sistema

### CU01 - Gestionar Menú de Productos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Administrador |
| **Descripción** | El administrador crea, edita o elimina productos del menú de la cafetería |
| **Precondición** | El administrador ha iniciado sesión |
| **Postcondición** | El menú queda actualizado y disponible para clientes/empleados |

**Flujo Básico:**
1. El administrador accede a la opción "Gestión de menú"
2. El sistema muestra la lista de productos actuales
3. El administrador selecciona crear, editar o eliminar un producto
4. El sistema valida la información (no duplicados, campos obligatorios)
5. El sistema guarda los cambios en MongoDB y muestra confirmación

---

### CU02 - Visualizar Menú

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Cliente (o Empleado en ventanilla) |
| **Descripción** | El usuario consulta el menú por categorías para elegir productos |
| **Precondición** | El sistema tiene productos registrados |
| **Postcondición** | El cliente tiene una lista de productos seleccionados para su pedido |

**Flujo Básico:**
1. El cliente abre la pantalla de menú
2. El sistema muestra las categorías y los productos con nombre y precio
3. El cliente puede buscar por nombre o filtrar por categoría
4. El cliente selecciona productos para agregarlos a un pedido (enlaza con CU03)

---

### CU03 - Crear Pedido

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Cliente / Empleado |
| **Descripción** | Se crea un nuevo pedido con productos, cantidades y datos del cliente |
| **Precondición** | El menú está disponible (CU02) |
| **Postcondición** | El pedido está registrado en estado "Pendiente" y listo para ser preparado |

**Flujo Básico:**
1. El cliente selecciona productos y cantidades
2. El sistema calcula el total del pedido
3. El cliente ingresa su nombre/identificación y elige método de pago
4. El sistema asigna un ID único y estado "Pendiente" al pedido
5. El sistema calcula un tiempo estimado de entrega
6. El sistema guarda el pedido en la base de datos

---

### CU04 - Modificar / Eliminar Pedido

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Cliente / Empleado |
| **Descripción** | El usuario corrige o cancela un pedido antes de que sea preparado |
| **Precondición** | El pedido está en estado "Pendiente" |
| **Postcondición** | El pedido queda actualizado o anulado |

**Flujo Básico:**
1. El usuario consulta su pedido
2. El sistema verifica que el estado sea "Pendiente"
3. El usuario elige editar o eliminar
4. El sistema actualiza o elimina el pedido y registra el cambio en el historial

---

### CU05 - Actualizar Estado del Pedido

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Empleado |
| **Descripción** | El empleado gestiona el avance del pedido en la cocina/ventanilla |
| **Precondición** | Pedido existente en estado válido |
| **Postcondición** | El pedido refleja su estado real y el historial queda actualizado |

**Flujo Básico:**
1. El empleado ve la lista de pedidos pendientes
2. Selecciona un pedido y cambia su estado a "Preparación"
3. Al terminar, actualiza el estado a "Listo"
4. Cuando entrega el producto al cliente, cambia el estado a "Entregado"
5. El sistema registra fecha/hora y usuario en cada cambio

---

### CU06 - Consultar Tiempo Estimado y Estado del Pedido

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Cliente |
| **Descripción** | El cliente revisa cómo va su pedido y cuánto falta |
| **Precondición** | Pedido creado (CU03) |
| **Postcondición** | El cliente conoce el estado y tiempo de su pedido |

**Flujo Básico:**
1. El cliente ingresa el ID del pedido o accede a su listado de pedidos
2. El sistema muestra el estado actual y el tiempo estimado
3. Si el pedido está "Listo", el sistema indica que puede pasar a recogerlo

---

### CU07 - Consultar Historial de Pedidos

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Administrador |
| **Descripción** | El administrador revisa pedidos pasados con fines de control y auditoría |
| **Precondición** | Deben existir pedidos registrados |
| **Postcondición** | El administrador obtiene la información histórica necesaria |

**Flujo Básico:**
1. El administrador abre la opción "Historial de pedidos"
2. El sistema permite filtrar por fecha, estado, ID, cliente o empleado
3. El administrador selecciona un pedido específico
4. El sistema muestra el detalle del pedido y su historial de estados/cambios

---

### CU08 - Generar Reportes de Ventas

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Administrador |
| **Descripción** | El administrador obtiene métricas de ventas para la cafetería |
| **Precondición** | Debe existir historial de pedidos |
| **Postcondición** | El administrador visualiza los indicadores de ventas |

**Flujo Básico:**
1. El administrador accede a "Reportes de ventas"
2. Selecciona el rango de fechas y tipo de reporte (diario, por producto, por turno, por empleado)
3. El sistema consulta MongoDB y calcula: número de pedidos, ingresos totales, productos más vendidos, ventas por empleado/turno
4. El sistema muestra el reporte en pantalla (opcionalmente permite exportarlo)

---

### CU09 - Gestionar Usuarios y Roles

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Administrador |
| **Descripción** | El administrador administra cuentas de empleados y permisos |
| **Precondición** | El administrador ha iniciado sesión |
| **Postcondición** | La lista de usuarios y sus permisos queda actualizada |

**Flujo Básico:**
1. El administrador abre "Gestión de usuarios"
2. El sistema muestra la lista de usuarios actuales
3. El administrador crea, edita o desactiva usuarios, y asigna un rol (ADMIN / EMPLOYEE)
4. El sistema guarda los cambios en la base de datos

---

### CU10 - Generar Comprobante de Pedido

| **Campo** | **Descripción** |
|-----------|-----------------|
| **Actor Principal** | Cliente / Empleado |
| **Descripción** | Se emite un comprobante con el detalle del pedido |
| **Precondición** | Pedido creado y, si aplica, pago realizado |
| **Postcondición** | El cliente dispone de un comprobante de su compra |

**Flujo Básico:**
1. El usuario solicita el comprobante desde el pedido
2. El sistema recupera los datos del pedido (productos, cantidades, precios, total, fecha, método de pago)
3. El sistema genera el comprobante y lo muestra en pantalla
4. Opcionalmente, el usuario lo imprime o lo guarda

---