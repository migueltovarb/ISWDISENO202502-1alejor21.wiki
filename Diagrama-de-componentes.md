# 🔧 Diagrama de Componentes

El diagrama de componentes representa la arquitectura física del Sistema de Gestión de Pedidos de Cafetería, mostrando los componentes de software principales y sus interfaces de comunicación. Este diagrama ilustra cómo el sistema está organizado en componentes reutilizables (ProductController, OrderController, UserController, ReportController, y sus servicios y repositorios correspondientes), las funcionalidades expuestas a los actores externos (Cliente, Empleado, Administrador), y las conexiones con sistemas externos como MongoDB Atlas para la persistencia de datos.

En el diagrama, las funcionalidades del lado izquierdo representan los puntos de entrada al sistema (explorar menú, gestionar carrito, pagar en línea, gestionar pedidos, administrar catálogo, ver reportes), el subsistema central contiene los componentes organizados por capas (Controllers, Services, Repositories), y el lado derecho muestra las salidas del sistema (comprobante del pedido, notificaciones de pedido listo). Las flechas indican el flujo de comunicación entre componentes, demostrando cómo cada funcionalidad se conecta a los controladores apropiados, que a su vez invocan servicios de negocio y acceden a datos mediante repositorios, siguiendo una arquitectura en capas clara y mantenible.

## Diagrama
<img width="1338" height="653" alt="DIAGRAMA DE COMPONENTES" src="https://github.com/user-attachments/assets/0cd12069-fc57-4e4c-b966-a943749b4830" />

---
