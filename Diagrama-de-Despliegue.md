# 🌍 Diagrama de Vista de Despliegue

El diagrama de vista de despliegue (o diagrama de despliegue) representa la arquitectura física del Sistema de Gestión de Pedidos de Cafetería, mostrando los nodos de hardware y software donde se ejecutan los componentes del sistema en el entorno de producción. Este diagrama ilustra cómo está distribuida la aplicación en la infraestructura cloud: **Vercel** para el frontend (React/Next.js), **Railway** para el backend (Spring Boot API), y **MongoDB Atlas** para la base de datos. Cada nodo incluye especificaciones de recursos (CPU, memoria, almacenamiento) que definen la capacidad de despliegue.

El diagrama muestra las conexiones entre nodos mediante protocolos de comunicación específicos: el Cliente accede al frontend en Vercel a través de HTTPS, el frontend consume la API REST del backend en Railway también por HTTPS, y el backend se conecta a MongoDB Atlas usando el driver nativo de MongoDB. Esta arquitectura distribuida en servicios cloud garantiza escalabilidad, disponibilidad y separación de responsabilidades, donde cada capa puede desplegarse, actualizarse y escalar de forma independiente, facilitando el mantenimiento y la operación del sistema en producción.

## Diagrama

<img width="652" height="973" alt="DIAGRAMA DE DESPLIEGUE CAFE" src="https://github.com/user-attachments/assets/dd85b0f1-a13e-46c5-b6f0-93f15834fefc" />


---
