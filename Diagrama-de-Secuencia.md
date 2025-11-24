# ⏱️ Diagrama de Secuencia

El diagrama de secuencia ilustra las interacciones dinámicas entre los componentes del Sistema de Gestión de Pedidos de Cafetería a lo largo del tiempo. Muestra cómo los objetos (actores, controladores, servicios, repositorios y la base de datos) intercambian mensajes en un orden específico para completar una funcionalidad del sistema. Este diagrama representa el flujo temporal de ejecución desde que un actor inicia una acción hasta que se obtiene una respuesta.

El diagrama captura escenarios clave como la creación de un pedido, donde el Cliente envía una petición al OrderController, este invoca al OrderService para procesar la lógica de negocio (validar productos, calcular total, calcular tiempo estimado), el servicio persiste la información mediante OrderRepository en MongoDB Atlas, y finalmente se retorna la confirmación al cliente con los datos del pedido creado. Las líneas de vida de cada participante muestran su periodo de activación durante la ejecución del proceso, facilitando la comprensión del flujo de control y la colaboración entre capas de la arquitectura.

## Diagrama

<img width="1049" height="804" alt="DIAGRAMA DE SECUENCIA CAFE" src="https://github.com/user-attachments/assets/21a7a264-7db4-4b2d-88c9-820fe1fde9be" />


---
