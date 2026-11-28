# Diseño interno de módulos

> **Proyecto:** SICNA · **Backend:** Python + FastAPI · **Módulos de referencia:** Controles CRED (`child_control`), HIS-MINSA (`his`) y Portal familiar (`portal`)
> **Enfoque arquitectónico:** monolito modular; cada módulo separado en capas (ruta, handlers, servicios, repositorios, dominio)
> **Nivel C4:** 4 – Código

---

## 1. Propósito

Este documento describe **cómo está organizado hoy el código dentro de un módulo** del backend, para que:

- los 22 módulos de `srs-back/src/modules/` se lean y se construyan con la misma estructura;
- las reglas de negocio (`domain/` y `services/`) queden libres de FastAPI, Pydantic, asyncpg y pymssql;
- cualquier integrante del equipo sepa dónde va cada archivo y de qué puede depender.

Se describen tres módulos porque cubren los tres tipos de flujo del sistema:

| Módulo | Por qué es representativo |
|---|---|
| `child_control` | Núcleo del negocio (controles CRED) y CRUD sobre PostgreSQL con reglas de negocio |
| `his` | Integración externa: lee HIS-MINSA (SQL Server, solo lectura) y precalcula la cobertura en PostgreSQL |
| `portal` | Vista del padre o apoderado: combina datos de SICNA y de HIS y controla que solo vea a sus hijos |

---

## 2. Estructura de carpetas

Todos los módulos siguen el mismo esqueleto (el módulo `auth` no tiene `domain/` y algunos no tienen `seeders/`):

```text
srs-back/src/modules/<modulo>/
├── <modulo>_route.py        Rutas FastAPI + permisos (require_permission, throttle)
├── handlers/                Traducen HTTP ⇄ servicio (esquemas Pydantic, códigos de respuesta)
│   ├── <modulo>_<accion>_handler.py   Un handler por operación
│   └── <modulo>_handlers.py           Clase que agrupa los handlers
├── services/                Casos de uso y reglas de negocio
│   ├── <modulo>_<accion>_service.py   Un caso de uso por archivo
│   ├── <modulo>_validate_service.py   Reglas de validación (cuando aplica)
│   └── <modulo>s_service.py           Clase que agrupa los casos de uso
├── repositories/            Acceso a datos (SQL)
│   ├── <modulo>_<accion>_repository.py  Una consulta por archivo
│   └── <modulo>_repositories.py         Clase que agrupa las consultas
├── domain/                  Entidades (dataclass) y errores del módulo
└── seeders/                 Datos de prueba
```

### 2.1 `child_control`

```text
child_control/
├── child_control_route.py                      Rutas /api/child-controls
├── domain/
│   ├── child_control_domain.py                 ChildControl, ControlStatus, from_row(), to_dict()
│   └── child_control_errors.py                 ChildControlValidationError
├── handlers/
│   ├── child_control_create_handler.py         ChildControlCreateRequest + create_child_control_handler
│   ├── child_control_update_handler.py         ChildControlUpdateRequest + update_child_control_handler
│   ├── child_control_get_all_handler.py
│   ├── child_control_get_by_id_handler.py
│   ├── child_control_delete_handler.py
│   ├── child_control_errors_handler.py         Error de restricción de BD → mensaje HTTP
│   └── child_control_handlers.py               ChildControlHandler (childControlHandler)
├── services/
│   ├── child_control_create_service.py         Valida y guarda
│   ├── child_control_update_service.py
│   ├── child_control_get_all_service.py
│   ├── child_control_get_by_id_service.py
│   ├── child_control_delete_service.py
│   ├── child_control_validate_service.py       validate_child_control (reglas RN-01 a RN-07)
│   └── child_controls_service.py               ChildControlService (childControlService)
├── repositories/
│   ├── child_control_create_repository.py      INSERT INTO child_controls
│   ├── child_control_update_repository.py
│   ├── child_control_get_all_repository.py
│   ├── child_control_get_by_id_repository.py
│   ├── child_control_delete_repository.py
│   └── child_control_repositories.py           ChildControlRepository (childControlRepository)
└── seeders/
```

| Archivo | Capa | Responsabilidad | Importa de |
|---|---|---|---|
| `child_control_domain.py` | Dominio | Representar un control, sus estados y su conversión fila ⇄ entidad ⇄ JSON | Solo biblioteca estándar |
| `child_control_validate_service.py` | Servicios | Aplicar las reglas del control | Dominio + servicios de `child`, `care_service`, `care_package`, `health_facility` |
| `child_control_create_service.py` | Servicios | Coordinar: validar y luego guardar | Dominio + `childControlRepository` |
| `child_control_create_repository.py` | Repositorios | Escribir el control en PostgreSQL | Dominio + `core/db/connection.py` |
| `child_control_create_handler.py` | Handlers | Leer la petición, armar la entidad, llamar al servicio y responder | Dominio + servicios + `core/http` + excepciones de asyncpg |
| `child_control_route.py` | Ruta | Declarar el endpoint y el permiso que exige | Handlers + `core/security/permission_guard.py` |

### 2.2 `his`

```text
his/
├── his_route.py                          Rutas /api/his (permiso his.get + throttle por usuario)
├── domain/
│   ├── his_domain.py                     HisChild, HisAttention, HisRule, HisGuardian, HisChildOfGuardian,
│   │                                     EARLY_TOLERANCE_DAYS = 7, birth_condition()
│   └── his_errors.py
├── handlers/
│   ├── his_handlers.py                   child_handler, guardian_handler (ficha de un niño / hijos de un padre)
│   └── his_population_handlers.py        Lista, exportación, estadísticas, cobertura, territorio
├── services/
│   ├── his_followup_service.py           followup(), assign_services(), map_controls()
│   ├── his_find_child_service.py
│   ├── his_guardians_service.py          guardians_of, children_of, confirm_guardian
│   ├── his_population_service.py         Población de HIS + cobertura precalculada
│   ├── his_coverage_service.py           compute(), refresh(), coverage_loop() (tarea de fondo)
│   ├── his_territory_service.py          sync_territory() (micro redes y establecimientos)
│   └── his_service.py                    HisService (hisService)
├── repositories/
│   ├── his_children_find_repository.py   SQL Server: MAESTRO_PACIENTE
│   ├── his_attentions_get_repository.py  SQL Server: NOMINAL_TRAMA_NUEVO
│   ├── his_rules_get_all_repository.py   PostgreSQL: reglas código HIS → prestación
│   ├── his_guardians_repository.py       SQL Server: MAESTRO_APODERADO / PACIENTE_APODERADO (si existen)
│   ├── his_population_repository.py      SQL Server: población por territorio
│   ├── his_coverage_repository.py        PostgreSQL: tablas his_coverage_*
│   ├── his_territory_repository.py       SQL Server (MAESTRO_HIS_ESTABLECIMIENTO) + PostgreSQL en una transacción
│   └── his_repositories.py               HisRepository (hisRepository)
└── seeders/
```

Los repositorios de `his` son los **únicos** que usan `core/db/sqlserver.py` (`sqlserver_fetch`), que solo acepta consultas `SELECT`/`WITH`.

### 2.3 `portal`

```text
portal/
├── portal_route.py                       Rutas /api/portal (permisos portal.get / portal.post)
├── domain/
│   └── portal_errors.py                  PortalAccessError, PortalNotFoundError
├── handlers/
│   ├── portal_overview_handler.py        GET /api/portal
│   ├── portal_link_child_handler.py      POST /api/portal/children
│   ├── portal_claims_handler.py          Reclamos del padre
│   ├── portal_evidence_handler.py        Subir y descargar evidencias
│   └── portal_handlers.py                PortalHandler (portalHandler)
├── services/
│   ├── portal_access_service.py          get_guardian, ensure_own_child, ensure_own_his_child, ensure_own_claim
│   ├── portal_overview_service.py        overview(), sync_from_his_if_due() (máx. cada 10 min por padre)
│   ├── portal_link_child_service.py
│   ├── portal_claims_service.py
│   └── portal_services.py                PortalService (portalService)
└── repositories/
    ├── portal_guardian_repository.py     Padre vinculado a la cuenta
    ├── portal_children_repository.py     Hijos del padre (y vínculos pendientes)
    └── portal_repositories.py            PortalRepository (portalRepository)
```

`portal` no tiene entidades propias: reutiliza las de otros módulos (`Guardian`, `Child`, `ChildControl`, `Claim`) a través de sus servicios.

---

## 3. Capas del módulo y regla de dependencia

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "titleColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}}}%%
flowchart LR
    subgraph route["RUTA · <modulo>_route.py"]
        R[child_control_route]
    end
    subgraph handlers["HANDLERS · handlers/"]
        H[childControlHandler.create]
    end
    subgraph services["SERVICIOS · services/"]
        S[childControlService.create]
        V[validate_child_control]
    end
    subgraph repositories["REPOSITORIOS · repositories/"]
        REPO[childControlRepository.create]
    end
    subgraph domain["DOMINIO · domain/"]
        E["ChildControl<br/>from_row() · to_dict()"]
        ERR[ChildControlValidationError]
    end
    subgraph core["NÚCLEO · src/core"]
        PG[(core/db/connection.py<br/>pool asyncpg)]
        SEC[permission_guard.require_permission]
    end
    OTROS["Servicios de otros módulos<br/>childService · careServiceService<br/>carePackageService · healthFacilityService"]

    R --> SEC
    R --> H
    H --> S
    S --> V
    V --> OTROS
    S --> REPO
    REPO --> PG
    H --> E
    S --> E
    REPO --> E
    V --> ERR

    style route fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    style handlers fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style services fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style repositories fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    style domain fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style core fill:#f1f5f9,stroke:#64748b,stroke-width:2px,color:#0f172a
```

**Regla de dependencia:** las llamadas van siempre en el sentido ruta → handler → servicio → repositorio → base de datos, y todas las capas pueden usar el dominio. El dominio no importa nada de las demás capas.

| Capa | Contiene | Puede depender de | **No** puede depender de |
|---|---|---|---|
| **Dominio** (`domain/`) | Entidades `@dataclass`, errores, constantes de negocio, `from_row()`/`to_dict()` | Biblioteca estándar | FastAPI, Starlette, Pydantic, asyncpg, pymssql, `core.db.connection`, `core.db.sqlserver`, repositorios, handlers |
| **Servicios** (`services/`) | Casos de uso, validaciones, cálculos (p. ej. `assign_services`) | Dominio, repositorios propios, **servicios** de otros módulos, `core/config`, `core/logger` | FastAPI, Starlette, Pydantic, asyncpg, pymssql, handlers. A la BD solo por repositorios (se permite importar la clase `SqlServerUnavailableError` para degradar el servicio) |
| **Repositorios** (`repositories/`) | SQL de PostgreSQL (`get_connection`) o de SQL Server (`sqlserver_fetch`) | Dominio, `core/db` | Handlers, rutas |
| **Handlers** (`handlers/`) | Esquemas Pydantic de entrada, traducción de errores a códigos HTTP (`core/http/error.py`, `core/http/succes.py`) | Servicios, dominio, excepciones de asyncpg | — |
| **Ruta** (`*_route.py`) | `APIRouter`, `Depends(require_permission(...))`, `Depends(throttle(...))` | Handlers, `core/security` | Repositorios |

Estas reglas se comprueban en CI con `srs-back/tests/quality/test_s7_mantenibilidad_arquitectura.py`, que analiza los imports (AST) de los 22 módulos. Resultado actual: **0 violaciones** (`tests/quality/RESULTADOS.md`, escenario S7):

- `domain/` y `services/` no dependen de frameworks ni drivers.
- Los handlers llaman a servicios, no a repositorios. Única excepción, a propósito: `his_population_handlers.py` lee las estadísticas del modelo de lectura precalculado (`his_coverage_*`), que es el lado de consulta de CQRS.
- Ningún módulo usa el repositorio de otro: siempre pasa por su servicio (por ejemplo, `auth` usa `userService` y `sessionService`).

Lo que conviene saber:

- Los handlers sí dependen de asyncpg para traducir errores de la BD a códigos HTTP: `child_control_create_handler.py` captura `UniqueViolationError`, `ForeignKeyViolationError` y `CheckViolationError` para responder 409/400. Es la capa de adaptadores de interfaz, donde ese conocimiento es aceptable.
- Entre módulos no hay interfaces: un servicio importa directamente el servicio del otro módulo (`child_control_validate_service.py` importa `childService`, `careServiceService`, `carePackageService` y `healthFacilityService`).

---

## 4. Reglas de negocio del control CRED

Están en `services/child_control_validate_service.py` (`validate_child_control`). La base de datos las refuerza en `core/db/sql/init.sql` con el trigger `check_child_control_dates` y las restricciones `child_controls_completed_check` (RN-01) y `child_controls_unique` (`UNIQUE (child_id, service_id)`, RN-08).

| Código | Regla | Respuesta si no se cumple |
|---|---|---|
| RN-01 | Un control `completed` debe tener `completed_date`, y solo ese estado puede tenerla | 400 |
| RN-02 | El niño debe existir; al registrar un control nuevo, además debe estar activo | 400 |
| RN-03 | `completed_date` debe estar entre la fecha de nacimiento y hoy | 400 |
| RN-04 | `scheduled_date` no puede ser anterior a la fecha de nacimiento | 400 |
| RN-05 | La prestación debe existir y estar activa | 400 |
| RN-06 | Si el paquete es solo para recién nacidos en riesgo, el niño debe ser prematuro o de bajo peso | 400 |
| RN-07 | Si se indica un establecimiento, debe existir y estar activo | 400 |
| RN-08 | Un niño no puede tener dos controles de la misma prestación | 409 |

---

## 5. Flujo de ejecución: registrar un control (`child_control`)

```mermaid
sequenceDiagram
    actor PS as Coordinador
    participant MW as AuthMiddleware
    participant R as child_control_route
    participant G as require_permission
    participant H as create_child_control_handler
    participant S as childControlService.create
    participant V as validate_child_control
    participant O as childService / careServiceService /<br/>carePackageService / healthFacilityService
    participant RP as childControlRepository.create
    participant DB as PostgreSQL

    PS->>MW: POST /api/child-controls (cookie access_token)
    MW->>MW: decodifica JWT y valida la sesión en BD
    MW->>R: request.state.user = payload
    R->>G: Depends(require_permission("child_control.post"))
    G-->>R: permitido (caché de permisos 30 s)
    R->>H: childControlHandler.create(request, body)
    H->>S: create(ChildControl)
    S->>V: validate_child_control(control, is_new=True, facility_changed=True)
    V->>O: get_by_id(child_id), get_by_id(service_id), ...
    O-->>V: Child, CareService, CarePackage, HealthFacility
    alt alguna regla no se cumple
        V-->>H: ChildControlValidationError
        H-->>PS: 400 + mensaje
    else todo válido
        S->>RP: create(control)
        RP->>DB: INSERT INTO child_controls ... RETURNING
        alt ya existe (child_id, service_id)
            DB-->>H: UniqueViolationError
            H-->>PS: 409 "El nino ya tiene un control para esa prestacion"
        else insertado
            DB-->>RP: fila
            RP-->>S: ChildControl.from_row(row)
            S-->>H: ChildControl
            H-->>PS: 201 + to_dict()
        end
    end
```

| Paso | Origen → destino | Acción | Archivo |
|---|---|---|---|
| 1 | Coordinador → middleware | Verifica cookie, JWT, sesión activa e inactividad | `core/security/auth_middleware.py` |
| 2 | Ruta | Exige el permiso `child_control.post` | `child_control_route.py`, `core/security/permission_guard.py` |
| 3 | Ruta → handler | Pydantic valida `ChildControlCreateRequest`; el handler arma `ChildControl` con `registered_by` = usuario | `handlers/child_control_create_handler.py` |
| 4 | Handler → servicio | `childControlService.create(control)` | `services/child_controls_service.py`, `services/child_control_create_service.py` |
| 5 | Servicio → validación | Reglas RN-01 a RN-07 consultando los servicios de otros módulos | `services/child_control_validate_service.py` |
| 6 | Servicio → repositorio | `childControlRepository.create(control)` | `repositories/child_control_create_repository.py` |
| 7 | Repositorio → PostgreSQL | `INSERT` con una conexión del pool; la fila vuelve como entidad con `ChildControl.from_row` | `core/db/connection.py`, `domain/child_control_domain.py` |
| 8 | Handler → cliente | `201` con `to_dict()`, o `400`/`409` según el error | `core/http/succes.py`, `core/http/error.py` |

---

## 6. Flujo de ejecución: ficha de un niño de HIS (`his`)

Las atenciones de HIS-MINSA **se leen en vivo** y se convierten en prestaciones del catálogo de SICNA; no se guardan como controles.

```mermaid
sequenceDiagram
    actor PS as Coordinador
    participant R as his_route
    participant H as his_handlers.child_handler
    participant S as hisService.followup
    participant RP as hisRepository
    participant SQ as core/db/sqlserver.py
    participant HIS as HIS-MINSA (SQL Server)
    participant CAT as careServiceService /<br/>carePackageService
    participant PG as PostgreSQL

    PS->>R: GET /api/his/children/{document_number}
    R->>R: require_permission("his.get") + throttle("get_his_child", 60, 600)
    R->>H: child_handler(document_number)
    H->>H: valida 8 dígitos (si no, 400)
    H->>S: followup([{document_number}], with_attentions=True)
    S->>RP: find_children([...])
    RP->>SQ: sqlserver_fetch(SELECT ... MAESTRO_PACIENTE)
    alt circuit breaker abierto o HIS no responde
        SQ-->>H: SqlServerUnavailableError
        H-->>PS: 503
    else HIS responde
        SQ->>HIS: SELECT (pool de 5 conexiones, login_timeout=5)
        HIS-->>RP: filas → HisChild.from_rows
        S->>RP: get_attentions(patient_ids)
        RP->>HIS: SELECT ... NOMINAL_TRAMA_NUEVO
        HIS-->>RP: filas → HisAttention.from_row
        S->>RP: get_rules()
        RP->>PG: reglas código HIS → prestación
        S->>CAT: get_all() prestaciones y paquetes
        S->>S: map_controls → assign_services (tolerancia de 7 días)
        S-->>H: children, controls, attentions
        H-->>PS: 200 (niño, controles, atenciones, vínculos, apoderados de HIS)
    end
```

Puntos de diseño del módulo `his`:

| Aspecto | Cómo está resuelto | Archivo |
|---|---|---|
| Solo lectura | `sqlserver_fetch` rechaza todo lo que no empiece con `SELECT`/`WITH` o contenga `INSERT`, `UPDATE`, `DELETE`, `EXEC`, `INTO`… (`SqlServerReadOnlyError`) | `core/db/sqlserver.py` |
| HIS caído | Tras un fallo de conexión, durante 30 s se responde "no disponible" sin intentar conectar; el handler devuelve 503 | `core/db/sqlserver.py` (`BREAKER_SECONDS`), `handlers/his_handlers.py` |
| Atención → prestación | `assign_services` aplica código HIS, dosis, valor de laboratorio, paquete activo, niño en riesgo y rango de edad con `EARLY_TOLERANCE_DAYS = 7`; la usan la ficha y el cálculo de cobertura | `services/his_followup_service.py`, `domain/his_domain.py` |
| Cobertura | Se **precalcula**: `coverage_loop` revisa cada 15 min si el último cálculo tiene más de `HIS_COVERAGE_HOURS` (24 h por defecto); entonces sincroniza el territorio y llama a `refresh()`, que procesa niños en tandas de 2 000 y guarda solo los conteos en las tablas `his_coverage_*` | `services/his_coverage_service.py`, `repositories/his_coverage_repository.py` |
| Territorio | `sync_territory` lee `MAESTRO_HIS_ESTABLECIMIENTO` y crea, actualiza o desactiva micro redes y establecimientos dentro de una sola transacción de PostgreSQL | `services/his_territory_service.py`, `repositories/his_territory_repository.py` |
| Apoderados de HIS | Solo si existen las tablas `MAESTRO_APODERADO` y `PACIENTE_APODERADO`; la comprobación se recuerda 5 min | `repositories/his_guardians_repository.py` |

---

## 7. Flujo de ejecución: portal del padre (`portal`)

```mermaid
sequenceDiagram
    actor P as Padre / apoderado
    participant R as portal_route
    participant H as portal_overview_handler
    participant S as portal_overview_service.overview
    participant A as portal_access_service.get_guardian
    participant RP as portalRepository
    participant SY as safe_sync_from_his
    participant CC as childControlService
    participant HS as hisService.followup
    participant DB as PostgreSQL

    P->>R: GET /api/portal
    R->>R: require_permission("portal.get")
    R->>H: portalHandler.overview(request)
    H->>S: overview(user_id)
    S->>A: get_guardian(user_id)
    A->>RP: get_guardian_by_user(user_id)
    alt la cuenta no tiene padre vinculado
        A-->>H: PortalAccessError
        H-->>P: 403
    else padre encontrado
        S->>SY: sync_from_his_if_due (máx. 1 vez cada 10 min por padre)
        S->>RP: get_children_of_guardian(guardian.id)
        RP->>DB: SELECT hijos del padre
        loop por cada hijo de SICNA
            S->>CC: get_all(child.id)
        end
        S->>HS: followup(vínculos HIS verificados)
        alt HIS no disponible
            HS-->>S: SqlServerUnavailableError
            S->>S: his_error = mensaje (el resto del portal sigue)
        end
        S-->>H: guardian, children, controls, his_error, pending_links, catálogo
        H-->>P: 200
    end
```

El portal solo devuelve los hijos **del padre de la sesión**: la consulta parte de `request.state.user["sub"]` y, para acciones sobre un niño o un reclamo concreto, `portal_access_service.py` comprueba la propiedad (`ensure_own_child`, `ensure_own_his_child`, `ensure_own_claim`) antes de continuar.

---

## 8. Código de referencia

### 8.1 Dominio · entidad con su conversión

```python
# child_control/domain/child_control_domain.py
ControlStatus = Literal["pending", "completed", "overdue", "not_applicable"]

@dataclass
class ChildControl:
    id: UUID
    child_id: UUID
    service_id: UUID
    status: ControlStatus = "pending"
    scheduled_date: Optional[date] = None
    completed_date: Optional[date] = None
    health_facility_id: Optional[UUID] = None
    # … lote, libro, notas, registered_by, created_at, updated_at

    @classmethod
    def from_row(cls, row) -> "ChildControl": ...   # fila de la BD → entidad
    def to_dict(self) -> dict: ...                   # entidad → JSON
```

### 8.2 Servicios · caso de uso y agrupador

```python
# child_control/services/child_control_create_service.py
async def create(child_control: ChildControl) -> ChildControl:
    await validate_child_control(child_control, is_new=True, facility_changed=True)
    return await childControlRepository.create(child_control)
```

```python
# child_control/services/child_controls_service.py
class ChildControlService:
    create = staticmethod(create)
    get_all = staticmethod(get_all)
    get_by_id = staticmethod(get_by_id)
    update = staticmethod(update)
    delete = staticmethod(delete)

childControlService = ChildControlService()
```

### 8.3 Repositorio · una consulta y su agrupador

```python
# child_control/repositories/child_control_create_repository.py
async def create_child_control(child_control: ChildControl) -> ChildControl:
    conn = await get_connection()          # conexión prestada del pool
    try:
        row = await conn.fetchrow("INSERT INTO child_controls (...) VALUES ($1, ...) RETURNING ...", ...)
        return ChildControl.from_row(row)
    finally:
        await conn.close()                 # la devuelve al pool
```

```python
# child_control/repositories/child_control_repositories.py
class ChildControlRepository:
    create = staticmethod(create_child_control)
    get_all = staticmethod(get_all_child_controls)
    # …

childControlRepository = ChildControlRepository()
```

### 8.4 Handler · HTTP ⇄ servicio

```python
# child_control/handlers/child_control_create_handler.py
async def create_child_control_handler(request: Request, body: ChildControlCreateRequest):
    try:
        child_control = ChildControl(id=uuid4(), ..., registered_by=UUID(request.state.user["sub"]))
        created = await childControlService.create(child_control)
        return success(201, "Control registrado correctamente", created.to_dict())
    except ChildControlValidationError as err:
        return error(400, str(err), err)
    except UniqueViolationError as err:
        return error(409, "El nino ya tiene un control para esa prestacion", err)
    # … ForeignKeyViolationError / CheckViolationError → 400, Exception → 500
```

### 8.5 Ruta · permiso como dependencia

```python
# child_control/child_control_route.py
router = APIRouter(prefix="/child-controls", tags=["child-controls"])

@router.post("", dependencies=[Depends(require_permission("child_control.post"))])
async def create_child_control(request: Request, body: ChildControlCreateRequest):
    return await childControlHandler.create(request, body)
```

Todas las rutas de los 22 módulos se registran en `core/routes/routes.py` y se montan bajo `/api` en `main.py`.
