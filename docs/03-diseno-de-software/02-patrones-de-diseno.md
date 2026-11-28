# Patrones de diseño

## Objetivo

Documentar los patrones de diseño **que están aplicados hoy** en el backend de SICNA: dónde se usan, qué problema resuelven y en qué archivo se pueden ver. Solo se listan patrones que se pueden señalar en el código.

## Contexto

- **Estilo:** monolito modular (Python + FastAPI), 22 módulos en `srs-back/src/modules/`.
- **Capas por módulo:** ruta → handlers → servicios → repositorios → base de datos, con entidades en `domain/` (ver `01-diseno-interno-de-modulos.md`).
- **Datos:** PostgreSQL (asyncpg) como base propia; HIS-MINSA (SQL Server, pymssql) solo lectura.
- **Base:** diagrama de componentes (C4 nivel 3).

## Patrones aplicados

### De estructura de los módulos

| Patrón | Dónde se usa | Problema que resuelve | Archivos de ejemplo |
|---|---|---|---|
| **Repository** | Capa `repositories/` de cada módulo | Los servicios no escriben SQL ni conocen asyncpg o pymssql; piden `create(control)` o `find_children(dnis)` | `child_control/repositories/child_control_repositories.py` (`ChildControlRepository`), `his/repositories/his_repositories.py` (`HisRepository`), `portal/repositories/portal_repositories.py` (`PortalRepository`) |
| **Facade** (servicio del módulo) | Capa `services/` de cada módulo | Un solo punto de entrada a los casos de uso del módulo; los handlers y los otros módulos usan `childService.get_by_id(...)` sin conocer el archivo de cada caso de uso | `child/services/children_service.py` (`ChildService`), `child_control/services/child_controls_service.py`, `his/services/his_service.py`, `portal/services/portal_services.py` |
| **Facade** (handlers del módulo) | Capa `handlers/` | La ruta llama a `childControlHandler.create(...)` sin importar cada handler por separado | `child_control/handlers/child_control_handlers.py`, `portal/handlers/portal_handlers.py` |
| **Data Mapper** | Entidades del dominio | Convertir una fila de la BD en entidad (`from_row`) y la entidad en JSON (`to_dict`) en un solo lugar. Está **dentro de la entidad**, no en una clase aparte | `child_control/domain/child_control_domain.py` (`ChildControl.from_row`, `to_dict`), `his/domain/his_domain.py` (`HisAttention.from_row`, `HisChild.from_rows`) — 20 archivos de dominio tienen `from_row` |
| **Adapter** (traducción del esquema de HIS) | Repositorios y dominio de `his` | Las columnas de HIS-MINSA (`Fecha_Atencion`, `Codigo_Item`, `Id_Dosis`…) no llegan a los servicios: se traducen a `HisAttention`, `HisChild`, `HisGuardian` | `his/repositories/his_attentions_get_repository.py`, `his/domain/his_domain.py` |
| **Singleton** (instancia de módulo) | Repositorios, servicios y handlers agrupados | Una sola instancia compartida por proceso (`childControlService = ChildControlService()`), importada por quien la necesite | `child_controls_service.py`, `child_control_repositories.py`, `his_service.py` |

### Del núcleo (`src/core`)

| Patrón | Dónde se usa | Problema que resuelve | Archivos de ejemplo |
|---|---|---|---|
| **Inyección de dependencias** (FastAPI `Depends`) | Todas las rutas | Declarar en la ruta qué se comprueba antes del handler, sin repetir código en cada handler | `core/security/permission_guard.py` (`require_permission(code)`), `core/security/throttle.py` (`throttle(action, limit, window_seconds)`); uso en `child_control_route.py`, `his_route.py`, `portal_route.py` |
| **Factory** (de dependencias) | Las mismas funciones | `require_permission("child_control.post")` **fabrica** la dependencia con el permiso ya fijado, y además falla al arrancar si el código de permiso no está en `PERMISSIONS` | `core/security/permission_guard.py`, `core/security/throttle.py` |
| **Middleware / Chain of Responsibility** | Todas las peticiones | Cada eslabón decide si corta la petición (401/403) o la pasa al siguiente con `call_next` | `core/security/auth_middleware.py` (`AuthMiddleware`), `core/security/security_headers.py` (`SecurityHeadersMiddleware`); se encadenan en `main.py` con `app.add_middleware` |
| **Singleton** (pool con inicialización perezosa) | Conexión a PostgreSQL | Crear el pool una sola vez por proceso y event loop; un `asyncio.Lock` con doble comprobación evita crear dos | `core/db/connection.py` (`_pool`, `_get_pool`) |
| **Object Pool** | PostgreSQL y SQL Server | Abrir una conexión cuesta ~0,2 s (PostgreSQL) y ~0,4 s (pymssql): se reutilizan | `core/db/connection.py` (`asyncpg.create_pool`, `DB_POOL_MAX_SIZE` por proceso), `core/db/sqlserver.py` (`queue.LifoQueue(maxsize=5)`, descarta conexiones ociosas más de 300 s) |
| **Proxy** | Conexión prestada del pool | Los repositorios usan la conexión como una `asyncpg.Connection` normal y llaman `close()`, pero en realidad se **devuelve** al pool | `core/db/connection.py` (`PooledConnection`, `__getattr__`, `close()`) |
| **Circuit Breaker** | Consultas a HIS-MINSA | Si HIS no responde, durante 30 s se contesta "no disponible" al instante en vez de esperar 5 s de `login_timeout` en cada petición | `core/db/sqlserver.py` (`BREAKER_SECONDS = 30`, `his_available()`, `_down_until`) |
| **Retry** (un reintento) | Consultas a HIS-MINSA | Una conexión reutilizada del pool pudo caerse (p. ej. SQL Server reinició): se reintenta una vez con una conexión nueva | `core/db/sqlserver.py` (`_fetch`) |
| **Leader Election** (advisory lock) | Tareas de fondo con varios workers | Con `WEB_CONCURRENCY=4`, solo un proceso sella/verifica la auditoría y recalcula la cobertura; si se cae, otro toma el lock | `core/db/leader.py` (`pg_try_advisory_lock`, `run_as_leader`), `main.py` (`background_jobs`) |

### De datos y rendimiento

| Patrón | Dónde se usa | Problema que resuelve | Archivos de ejemplo |
|---|---|---|---|
| **Cache-Aside con TTL** | Permisos por usuario | Evitar una consulta de 4 JOIN en cada petición: se busca en memoria y, si falta o venció (30 s), se lee de la BD y se guarda. Se vacía al cambiar roles, permisos o usuarios | `permission/services/permission_user_has_service.py` (`user_has`, `invalidate_permission_cache`); invalidación en `role_create_service.py`, `role_update_service.py`, `permission_update_service.py`… |
| **Cache-Aside con TTL** | Existencia de tablas de apoderados en HIS | No preguntar a SQL Server en cada consulta si existen `MAESTRO_APODERADO` y `PACIENTE_APODERADO` (se recuerda 5 min) | `his/repositories/his_guardians_repository.py` (`has_guardian_tables`, `_TABLES_TTL_SECONDS`) |
| **Unit of Work** (transacción) | Sincronización de territorio con HIS | Todas las altas, cambios y desactivaciones de micro redes y establecimientos se confirman juntas o no se confirma ninguna | `his/repositories/his_territory_repository.py` (`territory_transaction`, `TerritoryTransaction`), usado en `his/services/his_territory_service.py` |
| **Precálculo periódico** (tarea de fondo por lotes) | Cobertura CRED de HIS | Calcular la cobertura de todos los niños de HIS es caro: se hace en segundo plano por tandas de 2 000 niños y se guardan solo los conteos; Estadísticas lee de PostgreSQL al instante | `his/services/his_coverage_service.py` (`coverage_loop`, `refresh`, `compute`, `BATCH`), tablas `his_coverage_*` |
| **Degradación controlada** (fallback) | Portal y fichas cuando HIS falla | Si HIS no responde, el portal sigue mostrando los datos de SICNA y un aviso (`his_error`); la vinculación automática no interrumpe la operación | `portal/services/portal_overview_service.py` (captura `SqlServerUnavailableError`), `guardian_his_child/services/guardian_his_child_sync_service.py` (`safe_sync_from_his`) |

## Cómo funciona cada patrón

| Patrón | En pocas palabras |
|---|---|
| Repository | `childControlService.create` llama a `childControlRepository.create(control)`; el repositorio escribe el `INSERT` y devuelve `ChildControl.from_row(row)`. |
| Facade | `ChildControlService` agrupa `create`, `get_all`, `get_by_id`, `update` y `delete`, cada uno en su propio archivo. |
| Data Mapper | `ChildControl.from_row(row)` arma la entidad; `to_dict()` arma el JSON de la respuesta. |
| Adapter | `get_his_attentions` lee `NOMINAL_TRAMA_NUEVO` y devuelve `HisAttention`, con nombres de SICNA. |
| Inyección de dependencias | `@router.post("", dependencies=[Depends(require_permission("child_control.post"))])`: FastAPI ejecuta la comprobación antes del handler. |
| Middleware | `AuthMiddleware` valida cookie, JWT y sesión; si todo está bien deja `request.state.user` y pasa la petición; `SecurityHeadersMiddleware` añade las cabeceras de seguridad a la respuesta. |
| Object Pool + Proxy | `get_connection()` presta una conexión envuelta en `PooledConnection`; `close()` la devuelve. |
| Circuit Breaker | Fallo de conexión → `_down_until = ahora + 30 s`; mientras tanto `sqlserver_fetch` lanza `SqlServerUnavailableError` sin intentar conectar. |
| Leader Election | Cada worker intenta `pg_try_advisory_lock`; el que lo obtiene ejecuta las tareas y comprueba la conexión cada 30 s; los demás reintentan cada 60 s. |
| Cache-Aside | `user_has` mira `_cache[user_id]`; si no está o tiene más de 30 s, consulta `permissionRepository.user_codes` y lo guarda. |
| Unit of Work | `async with territory_transaction() as tx:` abre `conn.transaction()` y entrega un objeto con todas las escrituras. |

### Ejemplo: Circuit Breaker de HIS-MINSA

```python
# core/db/sqlserver.py
BREAKER_SECONDS = 30
_down_until = 0.0

def his_available() -> bool:
    return time.monotonic() >= _down_until

async def sqlserver_fetch(query: str, params: tuple = ()) -> list[dict]:
    global _down_until
    if not READ_ONLY.match(query) or WRITE_WORDS.search(query):
        raise SqlServerReadOnlyError("HIS-MINSA es de solo lectura: solo se permiten consultas SELECT")
    ...
    if not his_available():
        raise SqlServerUnavailableError("No se pudo conectar con HIS-MINSA (SQL Server)")
    try:
        return await asyncio.to_thread(_fetch, query, params)
    except SqlServerUnavailableError:
        _down_until = time.monotonic() + BREAKER_SECONDS
        raise
```

Medido en `srs-back/tests/quality/RESULTADOS.md`: una consulta a HIS caído pasó de 5 s a 12 ms.

### Ejemplo: Leader Election con advisory lock

```mermaid
sequenceDiagram
    participant W1 as Worker 1
    participant W2 as Worker 2
    participant PG as PostgreSQL

    W1->>PG: pg_try_advisory_lock(LOCK_KEY)
    PG-->>W1: true
    W1->>W1: background_jobs() (auditoría + cobertura HIS)
    W2->>PG: pg_try_advisory_lock(LOCK_KEY)
    PG-->>W2: false
    W2->>W2: espera RETRY_SECONDS (60 s)
    loop cada HEARTBEAT_SECONDS (30 s)
        W1->>PG: SELECT 1
    end
    Note over W1,PG: si la conexión de W1 se cierra, PostgreSQL libera el lock
    W2->>PG: pg_try_advisory_lock(LOCK_KEY)
    PG-->>W2: true
```

### Ejemplo: cadena de middlewares

```mermaid
flowchart LR
    C[Cliente] --> SH[SecurityHeadersMiddleware]
    SH --> AM[AuthMiddleware]
    AM -- "ruta pública" --> RT[Router /api]
    AM -- "sin cookie / JWT inválido / sesión cerrada" --> E401[401]
    AM -- "contraseña temporal / MFA obligatorio sin activar" --> E403[403]
    AM -- "sesión válida" --> RT
    RT --> DEP["Depends: require_permission · throttle"]
    DEP --> HD[Handler]
```

`SecurityHeadersMiddleware` se registra al último en `main.py`, por eso es el más externo: también añade las cabeceras a las respuestas 401/403 de `AuthMiddleware`.

## Beneficio

- Cambiar una consulta o la base de datos solo afecta a los repositorios: la prueba `tests/quality/test_s7_mantenibilidad_arquitectura.py` garantiza en CI que `domain/` y `services/` no importan asyncpg, pymssql ni FastAPI.
- Si HIS-MINSA cae, SICNA sigue operando: circuit breaker, degradación del portal y cobertura precalculada.
- Con 4 workers, el pool, la caché de permisos y el advisory lock permitieron pasar de 100 a 1 000 usuarios concurrentes con p95 < 2 s (escenario de rendimiento en `RESULTADOS.md`).
- Los 22 módulos usan la misma estructura y los mismos agrupadores (`*_repositories.py`, `*s_service.py`, `*_handlers.py`), así que todos se leen igual.

## Limitaciones conocidas

| Aspecto | Situación actual |
|---|---|
| Interfaces entre módulos | No hay puertos ni adaptadores entre módulos: un servicio importa directamente el servicio de otro módulo (p. ej. `child_control_validate_service.py` usa `childService`). |
| Traducción de errores de BD | No hay un decorador común: cada handler captura las excepciones de asyncpg (`UniqueViolationError` → 409) y algunos usan funciones propias como `child_control_errors_handler.py`. |
| Cachés en memoria | La caché de permisos y la de tablas de HIS son por proceso: con varios workers, un cambio de permisos tarda como máximo 30 s en verse en los demás procesos. |
