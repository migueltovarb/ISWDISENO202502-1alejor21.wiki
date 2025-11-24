## ⚙️ Requerimientos No Funcionales (RNF)

### RNF1 - Plataforma y Arquitectura

| **ID** | **Descripción** | **Categoría** | **Prioridad** |
|--------|-----------------|---------------|---------------|
| RNF1.1 | El backend debe estar desarrollado en Spring Boot (Java 17) | Tecnología | Alta |
| RNF1.2 | El sistema debe usar MongoDB Atlas como base de datos | Tecnología | Alta |
| RNF1.3 | El sistema debe exponer una API REST para ser consumida por frontend o aplicaciones móviles | Arquitectura | Alta |

---

### RNF2 - Rendimiento

| **ID** | **Descripción** | **Métrica** | **Prioridad** |
|--------|-----------------|-------------|---------------|
| RNF2.1 | Operaciones básicas (consultar menú, crear pedido, cambiar estado) deben responder en menos de 2 segundos | < 2s | Alta |
| RNF2.2 | Las consultas de reportes diarios deben ejecutarse en menos de 5 segundos | < 5s | Media |

---

### RNF3 - Seguridad

| **ID** | **Descripción** | **Categoría** | **Prioridad** |
|--------|-----------------|---------------|---------------|
| RNF3.1 | El sistema debe manejar autenticación básica con contraseñas cifradas | Autenticación | Alta |
| RNF3.2 | El sistema debe restringir el acceso a funcionalidades de administración solo a rol ADMIN | Autorización | Alta |
| RNF3.3 | El sistema no debe exponer datos sensibles del cliente en logs ni en respuestas de la API | Privacidad | Alta |

---

### RNF4 - Confiabilidad y Disponibilidad

| **ID** | **Descripción** | **Categoría** | **Prioridad** |
|--------|-----------------|---------------|---------------|
| RNF4.1 | El sistema debe tolerar cortes breves de conexión a la base de datos | Tolerancia a fallos | Media |
| RNF4.2 | El sistema debe garantizar que los pedidos no se pierdan (persistencia en MongoDB) | Confiabilidad | Alta |

---

### RNF5 - Usabilidad

| **ID** | **Descripción** | **Categoría** | **Prioridad** |
|--------|-----------------|---------------|---------------|
| RNF5.1 | La interfaz de usuario debe ser simple y responsiva (PC, celular, tablet) | UI/UX | Alta |
| RNF5.2 | Las pantallas deben mostrar mensajes claros de error y confirmación | Feedback | Alta |

---

### RNF6 - Mantenibilidad

| **ID** | **Descripción** | **Categoría** | **Prioridad** |
|--------|-----------------|---------------|---------------|
| RNF6.1 | El código debe estar organizado en capas (controladores, servicios, repositorios, dominio) | Arquitectura | Alta |
| RNF6.2 | El sistema debe incluir logs básicos de las operaciones principales | Observabilidad | Media |

---

### RNF7 - Portabilidad

| **ID** | **Descripción** | **Categoría** | **Prioridad** |
|--------|-----------------|---------------|---------------|
| RNF7.1 | El sistema debe poder ejecutarse en cualquier entorno con Java 17 y acceso a MongoDB Atlas | Portabilidad | Media |

---
