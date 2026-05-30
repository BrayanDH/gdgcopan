# Product Requirements Document (PRD): User Management API (General CRUD)

**Estado:** Borrador  
**Dueño del Producto:** brayans  
**Fecha:** 29 de mayo de 2026

---

## 1. Resumen Ejecutivo
El objetivo de este proyecto es centralizar la gestión de identidades y perfiles de usuario en un microservicio robusto e independiente. Esta API permitirá la administración total del ciclo de vida de los usuarios, desde su creación y asignación de roles hasta la gestión de estados (activar/suspender) y eliminación, sirviendo como fuente única de verdad para otros servicios del ecosistema.

## 2. Objetivos de Negocio
*   **Consistencia de Datos:** Evitar la duplicidad de información de usuarios en múltiples bases de datos.
*   **Seguridad:** Centralizar la lógica de permisos y roles para facilitar auditorías y control de acceso.
*   **Eficiencia Operativa:** Permitir que el equipo de soporte y administración gestione cuentas de forma masiva o individual mediante un panel administrativo.

## 3. Usuarios de la API (Personas)
*   **Admin/Superadmin:** Necesita control total para crear, editar, listar y suspender cualquier cuenta.
*   **Usuario Final (Owner):** Necesita consultar su propia información y actualizar datos limitados (perfil, avatar, metadata).
*   **Desarrolladores:** Necesitan una interfaz clara y documentada con respuestas estandarizadas.

## 4. Requerimientos Funcionales

### 4.1 Ciclo de Vida del Usuario (CRUD)
*   **REQ-01:** El sistema debe permitir crear nuevos usuarios con validación de unicidad para `email` y `username`.
*   **REQ-02:** El sistema debe permitir la actualización parcial (`PATCH`) de datos para evitar sobreescritura accidental.
*   **REQ-03:** El sistema debe soportar eliminación lógica (marcar como `deleted`) para mantener integridad referencial histórica.

### 4.2 Gestión de Estados y Seguridad
*   **REQ-04:** Capacidad de suspender o banear usuarios por violaciones de términos de servicio.
*   **REQ-05:** Integración con sistema de roles para restringir el acceso a ciertos endpoints según el JWT.

### 4.3 Consultas Avanzadas
*   **REQ-06:** El endpoint de listado debe soportar paginación obligatoria para evitar sobrecarga del servidor.
*   **REQ-07:** Búsqueda full-text o por campos clave (`email`, `fullName`) para facilitar la localización de usuarios en el panel administrativo.

## 5. Requerimientos No Funcionales
*   **Resta de Rendimiento:** Las consultas de búsqueda deben responder en menos de 200ms para un volumen de hasta 100k usuarios.
*   **Seguridad:** Comunicación vía HTTPS y validación estricta de tokens RS256.
*   **Escalabilidad:** El servicio debe ser stateless para permitir replicación horizontal en Kubernetes.
*   **Auditoría:** Cada cambio de estado (`status`) debe quedar registrado con fecha y autor.

## 6. Historias de Usuario (User Stories)
1. **Como Administrador**, quiero poder filtrar usuarios por estado `suspended` para ver quiénes no tienen acceso actualmente.
2. **Como Usuario**, quiero poder actualizar mi nombre y teléfono desde la app para mantener mis datos al día.
3. **Como Desarrollador**, quiero recibir códigos de error claros (409 Conflict, 422 Unprocessable Entity) para manejar validaciones en el frontend de forma sencilla.

## 7. Criterios de Aceptación
*   Todas las respuestas de la API deben estar en formato JSON.
*   No se puede cambiar el rol de un usuario desde el endpoint público `/me`.
*   Las contraseñas nunca deben ser retornadas en las respuestas de la API.

---

## 8. Roadmap de Lanzamiento
*   **Fase 1 (MVP):** Backend con CRUD básico y seguridad por roles. Estructura de carpetas definida.
*   **Fase 2:** Implementación de búsqueda avanzada y almacenamiento de avatares.
*   **Fase 3:** Logs de auditoría y reportes de actividad.
