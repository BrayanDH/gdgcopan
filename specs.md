# API de Gestión de Usuarios (CRUD General) — User Service

Especificación para la **gestión administrativa y operativa** de usuarios. Este servicio centraliza el ciclo de vida completo de la entidad `User`.

---

## 1. Objetivos

1. Proveer operaciones CRUD completas para la entidad de usuarios.
2. Gestionar estados de cuenta (`active`, `inactive`, `banned`).
3. Permitir la búsqueda y filtrado avanzado para paneles de administración.
4. Mantener la consistencia con el sistema de autenticación central.

---

## 2. Tecnologías y Base de Datos

- **Framework:** FastAPI.
- **ORM:** SQLAlchemy.
- **Base de Datos:** SQLite (para desarrollo y pruebas locales).
- **Namespace:** `gdgcopan`.

---

## 3. Estructura de Proyecto

Siguiendo el patrón de microservicios de la carpeta `backend`, la organización de archivos debe ser:

```text
users-api/
├── main.py              # Punto de entrada de la aplicación (FastAPI)
├── database.py          # Configuración de la conexión a Base de Datos
├── models/              # Definiciones de tablas (SQLAlchemy)
├── routes/              # Controladores y definición de rutas
├── services/            # Lógica de negocio técnica
├── repositories/        # Capa de acceso a datos (Queries/CRUD)
├── .env                 # Variables de entorno
├── Dockerfile           # Configuración de contenedor
└── requirements.txt     # Dependencias de Python
```

---

## 3. Modelo de datos `User` (Schema)

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | UUID | Identificador único (Primary Key). |
| `username` | string | Nombre de usuario único para login. |
| `email` | string | Correo electrónico principal (único). |
| `fullName` | string | Nombre y apellidos del usuario. |
| `role_id` | UUID/int | Referencia al rol asignado. |
| `avatar_url`| string | URL de la imagen de perfil (opcional). |
| `status` | enum | `active` \| `inactive` \| `banned` \| `pending` |
| `metadata` | JSON | Datos adicionales (teléfono, dirección, preferencias). |
| `last_login`| ISO 8601 | Fecha y hora del último acceso exitoso. |
| `created_at`| ISO 8601 | Fecha de registro inicial. |

---

## 4. Seguridad y Headers

| Header | Valor | Requerido |
|--------|-------|-----------|
| `Authorization` | `Bearer <JWT>` | Sí (excepto Health Check) |
| `X-App-ID` | ID de la aplicación solicitante | Opcional |
| `Content-Type` | `application/json` | Sí (POST/PUT/PATCH) |

**Autorización por Rol:**
- `GET /`, `POST`, `DELETE`: Solo usuarios con rol `admin` o `superadmin`.
- `GET /{id}`, `PATCH /{id}`: Dueño del recurso o `admin`.

---

## 5. Endpoints — Usuarios

Base: `https://{host}/api/v1/users`

### 5.1 Crear Usuario

| Método | Ruta |
|--------|------|
| `POST` | `/api/v1/users` |

**Body**
```json
{
  "username": "jdoe_dev",
  "email": "jdoe@example.com",
  "fullName": "John Doe",
  "role_id": "role-uuid-123",
  "password": "TemporaryPassword123!",
  "metadata": {
    "phone": "+503 7000-0000",
    "country": "SV"
  }
}
```

**Respuesta `201 Created`**

### 5.2 Listado con Filtros

| Método | Ruta |
|--------|------|
| `GET` | `/api/v1/users` |

**Query Parameters**
- `page`: (int) Página actual (default: 1).
- `limit`: (int) Registros por página (default: 10).
- `status`: Filtrar por estado.
- `search`: Búsqueda por email o nombre.

**Respuesta `200 OK`**
```json
{
  "items": [...],
  "meta": {
    "total": 150,
    "pages": 15
  }
}
```

### 5.3 Obtener Detalle

| Método | Ruta |
|--------|------|
| `GET` | `/api/v1/users/{user_id}` |

### 5.4 Actualización Parcial (Update)

| Método | Ruta |
|--------|------|
| `PATCH` | `/api/v1/users/{user_id}` |

**Body (Ejemplo)**
```json
{
  "fullName": "John Updated Doe",
  "status": "active"
}
```

### 5.5 Eliminación (Lógica o Física)

| Método | Ruta |
|--------|------|
| `DELETE` | `/api/v1/users/{user_id}` |

---

## 6. Códigos de Error Comunes

- `400 Bad Request`: Datos de entrada inválidos (ej. email mal formado).
- `401 Unauthorized`: Token ausente o expirado.
- `403 Forbidden`: No tiene permisos para editar/ver este usuario.
- `404 Not Found`: El `user_id` no existe en la base de datos.
- `409 Conflict`: El email o username ya está en uso.
```