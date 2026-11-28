# Nivel 4 · Diagrama de código

> **Proyecto:** SICNA · **Módulo detallado:** Controles CRED (`src/modules/child_control/`) y, como complemento, el seguimiento HIS (`src/modules/his/`) · **Modelo:** C4 · Nivel 4 de 4 · **Notación:** UML

---

## 1. Objetivo

Mostrar **cómo está organizado el código** de un componente del nivel 3: sus archivos, clases y funciones, y cómo colaboran. Se detalla el flujo **Registrar control CRED** y, como complemento, el flujo **Seguimiento CRED de un niño de HIS-MINSA** en el portal.

| Aspecto | Descripción |
|---|---|
| Pregunta que responde | ¿Qué clases y funciones existen dentro de un módulo y cómo se relacionan? |
| Audiencia | Desarrolladores |
| Por qué solo un módulo | El nivel 4 es opcional en C4 y se dibuja solo para los componentes más importantes. Los otros 21 módulos siguen la misma estructura |
| Nivel anterior | [Nivel 3 · Componentes](nivel-3-componentes.md) |

---

## 2. Estructura del módulo `child_control`

```
src/modules/child_control/
├── child_control_route.py              # rutas FastAPI + require_permission
├── domain/
│   ├── child_control_domain.py         # ChildControl, ControlStatus
│   └── child_control_errors.py         # ChildControlValidationError
├── handlers/
│   ├── child_control_handlers.py       # ChildControlHandler (fachada) → childControlHandler
│   ├── child_control_create_handler.py # ChildControlCreateRequest, create_child_control_handler
│   ├── child_control_update_handler.py · …_get_all_… · …_get_by_id_… · …_delete_…
│   └── child_control_errors_handler.py # foreign_key_violation_error, check_violation_error
├── services/
│   ├── child_controls_service.py       # ChildControlService (fachada) → childControlService
│   ├── child_control_create_service.py # create()
│   ├── child_control_validate_service.py # validate_child_control()
│   └── child_control_update_service.py · …_get_all_… · …_get_by_id_… · …_delete_…
├── repositories/
│   ├── child_control_repositories.py   # ChildControlRepository (fachada) → childControlRepository
│   ├── child_control_create_repository.py # create_child_control()
│   └── child_control_update_repository.py · …_get_all_… · …_get_by_id_… · …_delete_…
└── seeders/child_control_seeder.py
```

Cada operación vive en su propio archivo (una función por archivo) y una **fachada** por capa (`ChildControlHandler`, `ChildControlService`, `ChildControlRepository`) las agrupa como métodos estáticos y exporta una instancia única (`childControlHandler`, `childControlService`, `childControlRepository`).

---

## 3. Diagrama de clases

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "titleColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}}}%%
classDiagram
    direction TB

    namespace RUTAS_Y_HANDLERS {
        class child_control_route {
            <<router /child-controls>>
            +create_child_control(request, body)
            +get_all_child_controls(child_id, service_id, status)
            +get_child_control_by_id(id)
            +update_child_control(id, body)
            +delete_child_control(id)
        }
        class ChildControlCreateRequest {
            <<pydantic BaseModel>>
            +child_id: UUID
            +service_id: UUID
            +status: ControlStatus
            +scheduled_date: date
            +completed_date: date
            +health_facility_id: UUID
        }
        class ChildControlHandler {
            <<facade>>
            +create(request, body)
            +get_all(child_id, service_id, status)
            +get_by_id(id)
            +update(id, body)
            +delete(id)
        }
        class child_control_errors_handler {
            <<module>>
            +foreign_key_violation_error(err)
            +check_violation_error(err)
        }
    }

    namespace SERVICIOS {
        class ChildControlService {
            <<facade>>
            +create(control)
            +get_all(child_id, service_id, status)
            +get_by_id(id)
            +update(control)
            +delete(id)
        }
        class child_control_validate_service {
            <<module>>
            +validate_child_control(control, is_new, facility_changed)
        }
    }

    namespace DOMINIO {
        class ChildControl {
            <<dataclass>>
            +id: UUID
            +child_id: UUID
            +service_id: UUID
            +status: ControlStatus
            +scheduled_date: date
            +completed_date: date
            +registered_by: UUID
            +from_row(row)$ ChildControl
            +to_dict() dict
        }
        class ChildControlValidationError {
            <<exception>>
        }
    }

    namespace REPOSITORIOS {
        class ChildControlRepository {
            <<facade>>
            +create(control) ChildControl
            +get_all(...)
            +get_by_id(id) ChildControl
            +update(control) ChildControl
            +delete(id)
        }
    }

    namespace OTROS_MODULOS {
        class childService {
            <<child>>
            +get_by_id(child_id) Child
        }
        class careServiceService {
            <<care_service>>
            +get_by_id(id) CareService
        }
        class carePackageService {
            <<care_package>>
            +get_by_id(id) CarePackage
        }
        class healthFacilityService {
            <<health_facility>>
            +get_by_id(id) HealthFacility
        }
    }

    class get_connection {
        <<core/db/connection.py>>
        +get_connection() PooledConnection
    }

    child_control_route ..> ChildControlCreateRequest : valida el JSON
    child_control_route ..> ChildControlHandler : llama
    ChildControlHandler ..> ChildControlService : usa
    ChildControlHandler ..> child_control_errors_handler : traduce errores
    ChildControlHandler ..> ChildControl : crea
    ChildControlService ..> child_control_validate_service : valida
    ChildControlService ..> ChildControlRepository : guarda
    child_control_validate_service ..> childService
    child_control_validate_service ..> careServiceService
    child_control_validate_service ..> carePackageService
    child_control_validate_service ..> healthFacilityService
    child_control_validate_service ..> ChildControlValidationError : lanza
    ChildControlRepository ..> get_connection : SQL
    ChildControlRepository ..> ChildControl : from_row

    style child_control_route fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style ChildControlCreateRequest fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style ChildControlHandler fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style child_control_errors_handler fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style ChildControlService fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style child_control_validate_service fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style ChildControl fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style ChildControlValidationError fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style ChildControlRepository fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    style get_connection fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    style childService fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    style careServiceService fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    style carePackageService fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    style healthFacilityService fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
```

### 3.1 Capas del módulo

| Capa | Carpeta | Contiene | Regla |
|---|---|---|---|
| **Rutas y handlers** | `*_route.py`, `handlers/` | Rutas FastAPI con su permiso, modelos Pydantic de la petición, handlers que responden con `success()` / `error()` | Traduce HTTP a llamadas de servicio y los errores a códigos 400, 409 o 500 |
| **Servicios** | `services/` | Una función por caso de uso y la validación de las reglas | No importa FastAPI, Pydantic, asyncpg ni pymssql; accede a los datos solo por repositorios |
| **Dominio** | `domain/` | `ChildControl` (dataclass), `ControlStatus`, `ChildControlValidationError` | No importa nada de framework, drivers, repositorios ni handlers |
| **Repositorios** | `repositories/` | Una función SQL por operación, sobre `get_connection()` | Único lugar con SQL de PostgreSQL del módulo |

> **Colores:** 🟦 Rutas y handlers · 🟩 Servicios · 🟨 Dominio · 🟪 Repositorios y acceso a datos · ⬜ Otros módulos.
>
> Las reglas de dependencia de las capas `domain/` y `services/` se comprueban en CI con `tests/quality/test_s7_mantenibilidad_arquitectura.py` (0 violaciones).

### 3.2 Elementos del módulo

| Elemento | Tipo | Archivo | Responsabilidad |
|---|---|---|---|
| `create_child_control` | Ruta | `child_control_route.py` | `POST /api/child-controls` con `require_permission("child_control.post")` |
| `ChildControlCreateRequest` | Modelo Pydantic | `handlers/child_control_create_handler.py` | Valida el JSON (UUID, fechas, longitud máxima de los textos) |
| `create_child_control_handler` | Handler | `handlers/child_control_create_handler.py` | Arma `ChildControl` (estado `completed` si trae `completed_date`, `registered_by` = usuario de la sesión) y responde 201, 400 o 409 |
| `ChildControlHandler` / `ChildControlService` / `ChildControlRepository` | Fachadas | `*_handlers.py`, `child_controls_service.py`, `child_control_repositories.py` | Agrupan las 5 operaciones del módulo |
| `create` | Servicio | `services/child_control_create_service.py` | Valida y guarda |
| `validate_child_control` | Servicio | `services/child_control_validate_service.py` | Reglas del control: estado y fecha coherentes, niño existente y activo, fechas entre el nacimiento y hoy, prestación existente y activa, paquete solo para recién nacidos en riesgo, establecimiento existente y activo |
| `ChildControl` | Entidad (dataclass) | `domain/child_control_domain.py` | Representa un control CRED; `from_row()` y `to_dict()` |
| `create_child_control` | Repositorio | `repositories/child_control_create_repository.py` | `INSERT INTO child_controls … RETURNING …` |
| `foreign_key_violation_error`, `check_violation_error` | Traductores de errores | `handlers/child_control_errors_handler.py` | Convierten los errores de PostgreSQL en mensajes 400 claros |

### 3.3 Notación UML utilizada

| Símbolo | Significado | Ejemplo |
|---|---|---|
| Línea discontinua con flecha | Dependencia: la usa o la llama | `ChildControlService` ⇢ `ChildControlRepository` |
| «facade» | Clase que agrupa funciones como métodos estáticos | `ChildControlService` |
| «module» | Archivo de Python con funciones sueltas | `child_control_validate_service` |
| «dataclass» | Entidad de dominio (`@dataclass`) | `ChildControl` |
| Método subrayado o con `$` | Método de clase | `ChildControl.from_row()` |

---

## 4. Diagrama de secuencia: registrar control CRED

```mermaid
sequenceDiagram
    autonumber
    actor PS as Coordinador
    participant SA as Server action<br/>createChildControl (lib/actions/admin/catalog.ts)
    participant MW as AuthMiddleware
    participant G as require_permission
    participant H as create_child_control_handler
    participant S as childControlService.create
    participant V as validate_child_control
    participant O as childService / careServiceService /<br/>carePackageService / healthFacilityService
    participant R as create_child_control (repositorio)
    participant DB as PostgreSQL

    PS->>SA: Guarda el formulario del control
    SA->>MW: POST /api/child-controls<br/>Cookie access_token + X-Forwarded-For
    MW->>MW: valida el JWT, la sesión activa y la inactividad,<br/>y llama a set_audit_context(usuario, dispositivo, IP, navegador)
    MW->>G: require_permission("child_control.post")
    G->>G: permissionService.user_has (caché 30 s)
    G->>H: body validado como ChildControlCreateRequest
    H->>S: create(ChildControl)
    S->>V: validate_child_control(control, is_new=True, facility_changed=True)
    V->>O: get_by_id(child_id), get_by_id(service_id),<br/>get_by_id(package_id), get_by_id(health_facility_id)
    O-->>V: Child, CareService, CarePackage, HealthFacility
    alt regla incumplida
        V-->>H: ChildControlValidationError
        H-->>SA: 400 Bad Request
    else datos válidos
        S->>R: create(control)
        R->>DB: get_connection() fija app.user_id, app.device_id…<br/>INSERT INTO child_controls
        DB->>DB: trigger trg_child_controls_dates<br/>y trigger de auditoría audit_changes()
        alt ya existe un control para ese niño y prestación
            DB-->>R: UniqueViolationError (child_controls_unique)
            R-->>H: UniqueViolationError
            H-->>SA: 409 Conflict
        else
            DB-->>R: fila
            R-->>S: ChildControl.from_row(fila)
            S-->>H: ChildControl
            H-->>SA: 201 Created + to_dict()
        end
    end
    SA-->>PS: Resultado en pantalla
```

---

## 5. Complemento: seguimiento CRED de un niño de HIS-MINSA en el portal

Los niños que solo existen en HIS-MINSA no tienen filas en `child_controls`: sus controles se calculan en cada consulta a partir de las atenciones de HIS, con la misma regla (`assign_services`) que usa el cálculo periódico de cobertura.

```mermaid
sequenceDiagram
    autonumber
    actor PA as Padre / apoderado
    participant P as portal_overview_handler
    participant OV as portal_overview_service.overview
    participant GS as safe_sync_from_his<br/>(guardian_his_child)
    participant F as his_followup_service.followup
    participant HR as hisRepository
    participant SQL as sqlserver_fetch
    participant HIS as HIS-MINSA (SQL Server)
    participant PG as PostgreSQL

    PA->>P: GET /api/portal (require_permission("portal.get"))
    P->>OV: overview(user_id)
    OV->>GS: sync_from_his_if_due(guardian)<br/>(como máximo cada 10 min por padre)
    OV->>PG: hijos de SICNA, controles y vínculos verificados con niños de HIS
    OV->>F: followup(vínculos de HIS)
    F->>HR: find_children(documentos)
    HR->>SQL: SELECT … FROM dbo.MAESTRO_PACIENTE
    alt circuit breaker abierto o HIS no responde
        SQL-->>OV: SqlServerUnavailableError
        OV-->>PA: portal con los datos de SICNA y his_error
    else HIS responde
        SQL->>HIS: consulta de solo lectura
        HIS-->>HR: pacientes
        F->>HR: get_attentions(patient_ids)
        HR->>SQL: SELECT … FROM dbo.NOMINAL_TRAMA_NUEVO
        SQL-->>HR: atenciones
        F->>HR: get_rules()
        HR->>PG: SELECT … FROM his_service_rules
        F->>F: birth_condition(atenciones)<br/>map_controls() → assign_services()<br/>(tolerancia de 7 días antes de la edad mínima)
        F-->>OV: children, controls (source = "his")
        OV-->>PA: hijos y controles de SICNA + HIS
    end
```

| Elemento | Archivo | Responsabilidad |
|---|---|---|
| `followup(links, with_attentions)` | `his/services/his_followup_service.py` | Busca los niños en HIS, agrupa sus atenciones y las traduce a controles |
| `assign_services(birth_date, attentions, rules_by_code, services, packages, condition)` | `his/services/his_followup_service.py` | Asigna a cada prestación la primera atención que la cumple: código HIS, dosis y valor de laboratorio según `his_service_rules`; prestación y paquete activos; edad dentro del rango con `EARLY_TOLERANCE_DAYS = 7`; un paquete por atención |
| `birth_condition(attentions)` | `his/domain/his_domain.py` | Detecta prematuro o bajo peso por los códigos `P070`–`P073` |
| `find_his_children`, `get_his_attentions` | `his/repositories/his_children_find_repository.py`, `his_attentions_get_repository.py` | Consultas de solo lectura a HIS-MINSA mediante `sqlserver_fetch` |
| `get_all_his_rules` | `his/repositories/his_rules_get_all_repository.py` | Reglas de equivalencia HIS → prestación, guardadas en PostgreSQL |

---

## 6. Patrones y principios que se ven en este nivel

| Elemento del diagrama | Patrón o principio |
|---|---|
| `ChildControlHandler`, `ChildControlService`, `ChildControlRepository`, `hisService`, `hisRepository` | Patrón **Facade** |
| Carpeta `repositories/` con una función SQL por operación | Patrón **Repository** |
| `require_permission()` y `throttle()` como dependencias de la ruta | Inyección de dependencias de FastAPI |
| `sqlserver_fetch` con `SqlServerUnavailableError` y apertura de 30 s | Patrón **Circuit Breaker** |
| Un archivo por caso de uso | Principio de **responsabilidad única** (SOLID) |
| `domain/` y `services/` sin framework ni drivers, comprobado en CI | Separación de capas (Clean Architecture) |

> Detalle en [Patrones de diseño](../03-diseno-de-software/02-patrones-de-diseno.md) y [Principios de diseño](../03-diseno-de-software/03-principios-de-diseno.md).
