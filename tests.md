---
name: scripts-de-prueba-multitenant
description: >
  Patrón para crear scripts de prueba de API multi-tenant estandarizados.
  Disparador: Al crear o actualizar scripts en multitennats_scripts/ o probar APIs multi-tenant.
license: Apache-2.0
metadata:
  author: brayans
  version: "1.0"
---

## Cuándo Usar

Usa este skill cuando estés desarrollando o manteniendo scripts de prueba interactivos en Python para los microservicios del proyecto `gdgcopan-multitenant`.

## Patrones Críticos

### 1. Flujo Interactivo
Cada script DEBE seguir esta secuencia al inicio:
- **Selección de Tenant**: Permitir al usuario elegir el `app_id` (usualmente mediante `select_tenant_flow()`).
- **Selección de Entorno**: Usar `get_environment_choice()` de `api_config.py`.
- **Autenticación**: Usar `get_bearer_token()` de `api_config.py` para manejar tanto el caché de `credentials.json` como el bootstrapping de la DB.

### 2. Salida Estandarizada (Paridad Visual)
- **Cabecera**: Usar `print_header()` para cada sección de prueba.
- **Información de Request**: Imprimir `⚡ METHOD URL` usando `print_request()`.
- **Parámetros**: Usar `print_params("body" | "query" | "none", { ... })` para documentar las entradas esperadas.
- **Cuerpo (Body)**: Usar `print_body(payload)` antes de enviar peticiones POST/PUT.
- **Respuesta**: Usar `print_response(response)` para mostrar el código de estado y la salida JSON.

### 3. Flujo "Ejecutar TODAS"
- La opción **1** en el menú principal DEBE ser `Ejecutar TODAS las pruebas`.
- Debe ejecutar un flujo de principio a fin (ej. Crear -> Listar -> Eliminar/Completar).
- DEBE imprimir un `RESUMEN DE PRUEBAS` al final con el conteo de `Pasadas` y `Fallidas`.

### 4. Interfaz de Menú
- Usar `colorama` para una TUI profesional.
- **Amarillo**: Opciones de menú y parámetros.
- **Verde**: Mensajes de éxito y entradas de usuario.
- **Rojo**: Errores y fallos.
- **Cian**: Cabeceras y separadores informativos.
- Incluir una opción para `Cambiar Tenant` sin reiniciar el script.

## Ejemplo de Estructura de Código

```python
def run_all_tests():
    print_header(f"EJECUTANDO TODAS LAS PRUEBAS — {ACTIVE_APP_ID.upper()}")
    results = {"passed": 0, "failed": 0}
    
    # 1. Acción A
    if test_action_a(): results["passed"] += 1
    else: results["failed"] += 1
    
    # ... resumen ...
    print_header("RESUMEN DE PRUEBAS")
    print_success(f"Pasadas: {results['passed']}")
    print_error(f"Fallidas: {results['failed']}")
```

## Comandos

```bash
python test_<servicio>_api.py
```
