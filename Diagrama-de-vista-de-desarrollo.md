# 🏗️ Diagrama de Vista de Desarrollo

El diagrama de vista de desarrollo (también conocido como diagrama de paquetes) representa la organización estática del código fuente del Sistema de Gestión de Pedidos de Cafetería. Muestra cómo está estructurado el sistema en capas y paquetes, ilustrando la arquitectura del backend basada en Spring Boot. Este diagrama identifica los paquetes principales: **domain** (entidades del modelo de datos), **repository** (acceso a datos con MongoDB), **service** (lógica de negocio), y **web** (controladores REST API), así como las dependencias entre ellos.

La arquitectura sigue el patrón de capas donde cada paquete tiene una responsabilidad específica: los controladores (web) exponen endpoints REST y delegan en los servicios (service), los servicios implementan la lógica de negocio y orquestan operaciones usando repositorios (repository), y los repositorios interactúan directamente con MongoDB Atlas para persistir las entidades del dominio (domain). Las flechas de dependencia muestran que las capas superiores dependen de las inferiores, siguiendo principios de arquitectura limpia y facilitando el mantenimiento y escalabilidad del sistema.

## Diagrama

<img width="1697" height="1267" alt="DIAGRAMA DE VISTA DE DESARROLLO" src="https://github.com/user-attachments/assets/b649c26d-1685-4bb6-b2cc-c6892a609e79" />


---
