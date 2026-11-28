# Principios de diseño (SOLID)

## Objetivo

Mostrar cómo se aplican los principios SOLID en el backend de SICNA **tal como está hoy el código**, con un ejemplo real por principio y señalando dónde se cumplen solo en parte.

## Contexto

- **Estilo:** monolito modular (Python + FastAPI), 22 módulos.
- **Capas por módulo:** ruta → handlers → servicios → repositorios → base de datos, con entidades en `domain/`.
- **Módulos de referencia:** Controles CRED (`child_control`), HIS-MINSA (`his`) y Portal familiar (`portal`).

> SICNA no usa interfaces formales (`typing.Protocol` ni clases abstractas). La separación se logra con **capas y archivos de una sola operación**, y se comprueba en CI con `srs-back/tests/quality/test_s7_mantenibilidad_arquitectura.py`. Por eso algunos principios se cumplen de forma parcial, como se indica abajo.

## SOLID en SICNA

| Principio | Grado | Cómo se cumple en SICNA | Archivos |
|---|---|---|---|
| **S** · Responsabilidad única | Se cumple, con excepciones | Cada operación vive en su propio archivo y cada capa tiene una tarea: la ruta declara el permiso, el handler traduce HTTP, el servicio coordina, `validate_child_control` aplica las reglas, el repositorio escribe el SQL y la entidad convierte fila ⇄ JSON | `child_control_route.py`, `child_control_create_handler.py`, `child_control_create_service.py`, `child_control_validate_service.py`, `child_control_create_repository.py`, `child_control_domain.py` |
| **O** · Abierto/cerrado | Se cumple en puntos concretos | Para que una nueva atención de HIS cuente como una prestación se **agrega una fila** en la tabla `his_service_rules`; `assign_services` no se modifica. Del mismo modo, proteger una ruta nueva es declarar `Depends(require_permission("..."))`, sin tocar `AuthMiddleware` ni `permission_guard.py` | `his/services/his_followup_service.py`, `his/repositories/his_rules_get_all_repository.py`, `core/db/sql/migrations/002_his_children.sql`, `core/security/permission_guard.py` |
| **L** · Sustitución de Liskov | Parcial (por *duck typing*) | `PooledConnection` sustituye a una `asyncpg.Connection` en todos los repositorios sin que estos cambien: responde igual a `fetchrow`, `fetch`, `execute`, `transaction` y `close`. En las pruebas, `get_by_id` de un servicio o `user_codes` de un repositorio se reemplazan por funciones en memoria y las reglas funcionan igual. No hay jerarquías de clases ni interfaces declaradas que lo formalicen | `core/db/connection.py`, `tests/unit/test_business_rules.py` (`fake_lookup`), `tests/unit/test_mejoras_rendimiento.py` |
| **I** · Segregación de interfaces | Parcial | Cada módulo expone una fachada pequeña con solo sus operaciones (`ChildControlService`: 5 métodos; `HisRepository`: 6; `PortalRepository`: 3). Pero no hay interfaces a medida del consumidor: `child_control` recibe la entidad `Child` completa de `childService` aunque solo usa `active`, `birth_date` y `birth_condition` | `child_controls_service.py`, `his/repositories/his_repositories.py`, `portal/repositories/portal_repositories.py`, `child_control_validate_service.py` |
| **D** · Inversión de dependencias | Parcial | Las reglas de negocio **no dependen de los detalles técnicos**: `domain/` y `services/` no importan FastAPI, Pydantic, asyncpg ni pymssql, y solo llegan a los datos por repositorios (0 violaciones en CI). `assign_services` es una función pura que recibe atenciones, reglas, prestaciones y paquetes ya cargados. Sin embargo, los servicios importan el repositorio **concreto** (`childControlRepository`), no una abstracción | `tests/quality/test_s7_mantenibilidad_arquitectura.py`, `his/services/his_followup_service.py`, `child_control_create_service.py` |

## Ejemplo por principio

### S · Responsabilidad única: registrar un control

| Pieza | Única tarea | Archivo |
|---|---|---|
| Ruta | Declarar `POST /api/child-controls` y el permiso `child_control.post` | `child_control_route.py` |
| Handler | Leer `ChildControlCreateRequest`, armar `ChildControl`, traducir el resultado a 201/400/409/500 | `handlers/child_control_create_handler.py` |
| Servicio | Validar y luego guardar | `services/child_control_create_service.py` |
| Validación | Reglas RN-01 a RN-07 | `services/child_control_validate_service.py` |
| Repositorio | `INSERT INTO child_controls ... RETURNING` | `repositories/child_control_create_repository.py` |
| Entidad | Representar el control y convertirlo (`from_row`, `to_dict`) | `domain/child_control_domain.py` |

**Excepciones:** `portal_overview_service.overview` reúne varias tareas (sincronizar con HIS, cargar hijos y controles de SICNA, consultar HIS y armar el catálogo); y los handlers, además de traducir HTTP, interpretan los errores de asyncpg.

### O · Abierto/cerrado: reglas de HIS como datos

```python
# his/services/his_followup_service.py
for rule in rules_by_code.get(attention.code.upper(), []):   # reglas leídas de his_service_rules
    if rule.dose_id is not None and rule.dose_id != attention.dose_id:
        continue
    ...
    if not service.min_age_days - EARLY_TOLERANCE_DAYS <= age <= service.max_age_days:
        continue
    assigned[rule.service_id] = attention
```

Un código HIS nuevo, una dosis o un valor de laboratorio se incorporan con una fila en `his_service_rules` (`his/seeders/his_seeder.py` las carga), sin cambiar el algoritmo. Lo mismo ocurre con las prestaciones y sus rangos de edad, que vienen del catálogo (`careServiceService`, `carePackageService`).

**Límite:** agregar un módulo nuevo sí exige modificar `core/routes/routes.py` para registrar su router, y un permiso nuevo exige agregarlo a `permission/domain/permission_catalog.py` (`require_permission` falla al arrancar si no está).

### L · Sustitución: la conexión prestada del pool

```python
# core/db/connection.py
class PooledConnection:
    """Conexion prestada del pool: se usa igual que una asyncpg.Connection y close() la devuelve."""
    def __getattr__(self, name):
        return getattr(self._conn, name)
    async def close(self) -> None:
        await self._pool.release(self._conn)
```

Todos los repositorios siguen el mismo uso de una conexión (`conn = await get_connection()` … `await conn.close()`). `get_connection()` devuelve un `PooledConnection` y los repositorios lo tratan como una conexión de asyncpg cualquiera: el sustituto respeta el contrato (incluido `close()`), solo que devuelve la conexión al pool en vez de cerrarla. Así el pool queda encapsulado en `core/db/connection.py` sin que los repositorios lo sepan.

### I · Segregación: fachadas pequeñas por módulo

```python
# portal/repositories/portal_repositories.py
class PortalRepository:
    get_guardian_by_user = staticmethod(get_guardian_by_user)
    get_children_of_guardian = staticmethod(get_children_of_guardian)
    get_pending_children_of_guardian = staticmethod(get_pending_children_of_guardian)
```

El portal tiene un repositorio propio con las tres consultas que necesita, en lugar de usar los repositorios completos de `guardian` y `child`. Lo que **no** existe son referencias reducidas entre módulos: quien llama a `childService.get_by_id` recibe el `Child` entero.

### D · Inversión de dependencias: dirección de las dependencias

```mermaid
flowchart TB
    subgraph alto["Reglas de negocio (domain/ + services/)"]
        S[child_control_create_service.create]
        V[validate_child_control]
        AS["assign_services<br/>(función pura)"]
        E[ChildControl · HisAttention]
    end
    subgraph bajo["Detalles técnicos"]
        REPO[childControlRepository]
        HREPO[hisRepository]
        PG[(core/db/connection.py · asyncpg)]
        SQ[(core/db/sqlserver.py · pymssql)]
        H["handlers/ · FastAPI · Pydantic"]
    end
    H --> S
    S --> V
    S --> REPO
    REPO --> PG
    HREPO --> SQ
    S --> E
    REPO --> E
    HREPO --> E
    AS --> E
    T{{"test_s7_mantenibilidad_arquitectura.py<br/>0 imports de fastapi, pydantic, asyncpg, pymssql<br/>en domain/ y services/"}}
    T -. verifica .-> alto
```

Las reglas de negocio no conocen FastAPI ni los drivers, y las entidades del dominio no dependen de nadie. Lo que falta para cumplir el principio completo es que los servicios dependan de una **abstracción** del repositorio en vez del objeto concreto `childControlRepository`; hoy, para cambiar la implementación de datos se modifica el repositorio (o se reemplaza con `monkeypatch` en las pruebas).

## Qué ganamos y qué falta

| Situación real | Cómo responde el diseño actual |
|---|---|
| Cambiar una consulta de PostgreSQL o de HIS-MINSA | Solo se modifica el archivo del repositorio; la prueba S7 impide que el SQL se filtre a `services/` |
| HIS-MINSA cambia el nombre de una columna | Se ajusta el repositorio de `his` y el `from_row` de la entidad (`HisAttention`, `HisChild`) |
| Mapear un nuevo código de atención de HIS a una prestación | Se agrega una fila en `his_service_rules`; `assign_services` no cambia |
| Probar la regla "control completado necesita fecha" | Se prueba sin PostgreSQL reemplazando `get_by_id` con `monkeypatch` (`tests/unit/test_business_rules.py`) |
| El módulo `child` cambia su entidad `Child` | **Puede afectar** a `child_control`, `portal` y otros que usan sus campos directamente: no hay una referencia reducida que lo aísle |
| Cambiar asyncpg por otro driver | Afecta a los repositorios **y** a los handlers, porque estos capturan `UniqueViolationError`, `ForeignKeyViolationError` y `CheckViolationError` |

## Relación con la arquitectura y los patrones

| Principio | Lo sostienen en el proyecto |
|---|---|
| Responsabilidad única | Un archivo por operación y los agrupadores `*_repositories.py`, `*s_service.py`, `*_handlers.py` (Facade) |
| Abierto/cerrado | Reglas de HIS como datos (`his_service_rules`) y dependencias parametrizadas (`require_permission`, `throttle`) |
| Sustitución de Liskov | Proxy `PooledConnection` y dobles de prueba con `monkeypatch` |
| Segregación de interfaces | Fachadas pequeñas por módulo (`PortalRepository`, `HisRepository`) |
| Inversión de dependencias | Regla de capas verificada en CI (`test_s7_mantenibilidad_arquitectura.py`) y funciones puras de negocio (`assign_services`) |
