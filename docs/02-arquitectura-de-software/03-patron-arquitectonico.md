# Patrón arquitectónico

Se utiliza el patrón arquitectónico **Clean Architecture** (Arquitectura Limpia), en una versión **pragmática**: se respeta la separación en capas y la regla de que el dominio y las reglas del negocio no dependen del framework ni de la base de datos, pero sin interfaces (puertos) ni contenedor de inyección de dependencias.

| Elemento | Descripción aplicada a SICNA |
|---|---|
| Patrón / enfoque arquitectónico | Clean Architecture, aplicada **dentro de cada uno de los 22 módulos** del monolito (`srs-back/src/modules/*`). |
| Objetivo | Que las reglas del negocio (por ejemplo, "un control `completed` debe tener `completed_date`" o "la fecha del control debe estar entre el nacimiento y hoy") no dependan de FastAPI, de Pydantic, de PostgreSQL (asyncpg) ni de HIS-MINSA (pymssql). |
| ¿Qué problema resuelve? | Evita el acoplamiento entre la interfaz HTTP, las reglas del negocio y las tecnologías de datos (PostgreSQL, SQL Server de HIS-MINSA y almacenamiento de archivos). Cambiar el framework web o la tecnología de datos afecta a `handlers/` y `repositories/`, no a `domain/` ni a `services/`. |
| Capas definidas | Presentación (`*_route.py` + `handlers/`), Aplicación (`services/`), Dominio (`domain/`) e Infraestructura (`repositories/` + `src/core/db` + `src/core/storage`). |
| Regla de dependencia | El dominio no conoce a ninguna otra capa. Los servicios conocen el dominio y los repositorios de su módulo, pero no el framework, los drivers ni los handlers. |
| Verificación | `srs-back/tests/quality/test_s7_mantenibilidad_arquitectura.py` analiza el código (AST) y corre en el CI: **0 violaciones** en `domain/` y `services/` (escenario S7 de `RESULTADOS.md`). |
| Beneficios | • Las reglas se prueban con pruebas unitarias sin levantar el servidor.<br>• Un cambio de tecnología de datos queda acotado a los repositorios.<br>• Todos los módulos siguen la misma estructura de carpetas, así que es fácil ubicar cada cosa. |

## Las capas en el código

| Capa | Carpeta | Qué contiene | Ejemplo real (módulo `child_control`) |
|---|---|---|---|
| **Presentación** | `<módulo>_route.py`, `handlers/` | Endpoints FastAPI protegidos con `require_permission()` y `throttle()`; modelos de entrada Pydantic; traducción de errores del dominio y de restricciones de la BD a códigos HTTP; respuesta con `success()`/`error()` de `src/core/http` | `child_control_route.py` (`POST /child-controls` con `child_control.post`) → `child_control_create_handler.py` (`ChildControlCreateRequest`; `ChildControlValidationError` → 400; `UniqueViolationError` → 409) |
| **Aplicación** | `services/` | Reglas del negocio y coordinación con otros módulos a través de sus servicios | `child_control_create_service.py` → `child_control_validate_service.py` (valida estado y fechas contra `childService`, `careServiceService`, `carePackageService`, `healthFacilityService`) |
| **Dominio** | `domain/` | `@dataclass` de las entidades (con `from_row()` y `to_dict()`), tipos, constantes y errores del dominio. Solo usa la biblioteca estándar (`dataclasses`, `datetime`, `decimal`, `json`, `typing`, `uuid`) | `child_control_domain.py` (`ChildControl`, `ControlStatus`) y `child_control_errors.py` (`ChildControlValidationError`) |
| **Infraestructura** | `repositories/`, `src/core/db/`, `src/core/storage/` | SQL parametrizado con asyncpg sobre el pool de `connection.py`; en el módulo `his`, consultas `SELECT` a SQL Server con `sqlserver_fetch()` de `sqlserver.py`; archivos de evidencias con `file_storage.py` | `child_control_create_repository.py` (`INSERT INTO child_controls … RETURNING …`), agrupado en `childControlRepository` |

Otros ejemplos de reglas del negocio en `services/` y `domain/`:

- `his/services/his_followup_service.py`: `assign_services()` asigna las atenciones leídas de HIS a las prestaciones CRED según la edad, con la tolerancia `EARLY_TOLERANCE_DAYS = 7` definida en `his/domain/his_domain.py`.
- `permission/services/permission_user_has_service.py`: `user_has()` decide si el usuario tiene un permiso, con caché de 30 s por usuario.
- `portal/services/portal_overview_service.py`: el portal sincroniza con HIS como máximo cada 10 min por padre (`SYNC_EVERY_SECONDS`).

## Diagrama de Clean Architecture en SICNA

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "titleColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}, "flowchart": {"wrappingWidth": 600}}}%%
flowchart TB
    U(["👤 Usuario<br/>(navegador)"]) --> FE["«frontend»<br/><b>Aplicación web (Next.js)</b><br/>server actions de lib/actions"]

    subgraph SICNA["«aplicación»#nbsp;SICNA#nbsp;Backend#nbsp;[Python#nbsp;·#nbsp;FastAPI]"]
        direction TB
        subgraph PRES["CAPA#nbsp;DE#nbsp;PRESENTACIÓN#nbsp;—#nbsp;depende#nbsp;de#nbsp;FastAPI#nbsp;y#nbsp;Pydantic"]
            direction LR
            p1["«middleware»<br/><b>AuthMiddleware</b><br/>JWT en cookie · sesión activa"]
            p2["«ruta»<br/><b>*_route.py</b><br/>require_permission() · throttle()"]
            p3["«handler»<br/><b>handlers/</b><br/>valida la entrada (Pydantic) e invoca el servicio"]
            p4["«respuesta»<br/><b>core/http</b><br/>success() · error() · error → código HTTP"]
            p1 ~~~ p2 ~~~ p3 ~~~ p4
        end

        subgraph UC["CAPA#nbsp;DE#nbsp;APLICACIÓN#nbsp;—#nbsp;services/"]
            direction LR
            a1["«servicio»<br/><b>child_control_validate_service</b><br/>reglas del control CRED"]
            a2["«servicio»<br/><b>his_followup_service</b><br/>assign_services()"]
            a3["«servicio»<br/><b>claim_evidence_create_service</b><br/>evidencias del reclamo"]
            a4["«servicio»<br/><b>permission_user_has_service</b><br/>user_has() con caché"]
            a1 ~~~ a2 ~~~ a3 ~~~ a4
        end

        subgraph DOM["CAPA#nbsp;DE#nbsp;DOMINIO#nbsp;—#nbsp;domain/#nbsp;(sin#nbsp;dependencias#nbsp;externas)"]
            direction LR
            d1["«dataclass»<br/><b>Child</b>"]
            d2["«dataclass»<br/><b>ChildControl</b><br/>ControlStatus"]
            d3["«dataclass»<br/><b>Claim</b>"]
            d4["«dataclass»<br/><b>HisAttention · HisChild</b><br/>EARLY_TOLERANCE_DAYS"]
            d5["«error»<br/><b>*ValidationError</b><br/>errores del dominio"]
            d1 ~~~ d2 ~~~ d3 ~~~ d4 ~~~ d5
        end

        subgraph INFRA["CAPA#nbsp;DE#nbsp;INFRAESTRUCTURA#nbsp;—#nbsp;repositories/#nbsp;+#nbsp;src/core"]
            direction LR
            i1["«repositorio»<br/><b>childControlRepository</b><br/>SQL asyncpg"]
            i2["«repositorio»<br/><b>his_*_repository</b><br/>SQL pymssql · SELECT"]
            i3["«núcleo»<br/><b>connection.py</b><br/>pool asyncpg"]
            i4["«núcleo»<br/><b>sqlserver.py</b><br/>pool 5 · circuit breaker"]
            i5["«núcleo»<br/><b>file_storage.py</b><br/>UPLOAD_DIR"]
            i1 ~~~ i2 ~~~ i3 ~~~ i4 ~~~ i5
        end
    end

    DB[("«base de datos»<br/><b>PostgreSQL</b>")]
    HIS[("«sistema externo»<br/><b>HIS-MINSA</b><br/>SQL Server · solo lectura")]
    FS[("«almacenamiento»<br/><b>uploads/</b><br/>archivos de evidencias")]

    FE -->|HTTP/JSON| PRES
    PRES -->|invoca| UC
    PRES -.->|construye / serializa| DOM
    UC -.->|usa| DOM
    UC -->|llama| INFRA
    INFRA -.->|devuelve entidades de| DOM
    INFRA -->|SQL| DB
    INFRA -->|SQL · SELECT| HIS
    INFRA -->|archivos| FS

    classDef card fill:#ffffff,stroke:#475569,color:#111827
    classDef ext fill:#e5e7eb,stroke:#4b5563,color:#111827
    class p1,p2,p3,p4,a1,a2,a3,a4,d1,d2,d3,d4,d5,i1,i2,i3,i4,i5 card
    class U,FE,DB,HIS,FS ext

    style SICNA fill:#f8fafc,stroke:#334155,stroke-width:2px,stroke-dasharray:8 5,color:#0f172a
    style PRES fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style UC fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style DOM fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style INFRA fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
```

## Flujo de ejemplo: registrar un control CRED

```mermaid
sequenceDiagram
    autonumber
    participant W as Web (server action)
    participant M as AuthMiddleware
    participant R as child_control_route.py
    participant H as child_control_create_handler.py
    participant S as child_control_validate_service.py
    participant Rep as childControlRepository
    participant DB as PostgreSQL

    W->>M: POST /api/child-controls (cookie access_token)
    M->>M: JWT válido y sesión activa
    M->>R: petición autenticada
    R->>R: require_permission("child_control.post")
    R->>H: ChildControlCreateRequest (Pydantic)
    H->>H: construye ChildControl (dominio)
    H->>S: childControlService.create()
    S->>S: reglas: estado/fecha, niño activo, prestación activa y condición al nacer, establecimiento activo
    S->>Rep: create(child_control)
    Rep->>DB: INSERT INTO child_controls …
    DB-->>Rep: fila (o UNIQUE child_id+service_id)
    Rep-->>H: ChildControl
    H-->>W: 201 · o 400 (ChildControlValidationError) · o 409 (duplicado)
```

### Reglas de dependencia

1. `domain/` no importa FastAPI, Starlette, Pydantic, asyncpg, pymssql, repositorios ni handlers.
2. `services/` no importa frameworks, drivers ni handlers, y accede a los datos solo mediante repositorios (como única excepción permitida, puede importar la clase `SqlServerUnavailableError` para degradar el servicio cuando HIS no responde).
3. Los repositorios son los únicos que ejecutan SQL: asyncpg sobre `src/core/db/connection.py` y, en el módulo `his`, `sqlserver_fetch()` de `src/core/db/sqlserver.py`. Los handlers no ejecutan SQL.
4. Los handlers llaman a servicios, no a repositorios (salvo la consulta de estadísticas de HIS, que lee el modelo de lectura precalculado: lado de consulta de CQRS), y ningún módulo usa el repositorio de otro, sino su servicio.
5. Las reglas 1, 2 y 4 se comprueban en cada ejecución del CI con `srs-back/tests/quality/test_s7_mantenibilidad_arquitectura.py`; una nueva violación hace fallar el workflow "Pruebas".

### Diferencias con la Clean Architecture "de libro"

| Aspecto | Clean Architecture clásica | SICNA hoy |
|---|---|---|
| Acceso a datos | Interfaces (puertos) en el dominio implementadas por adaptadores | Los servicios importan el repositorio **concreto** de su módulo (objetos como `childControlRepository`); no hay clases de interfaz |
| Composición | Contenedor o raíz de composición que inyecta los adaptadores | No hay contenedor de dependencias: cada módulo importa directamente sus servicios y repositorios |
| Sistemas externos | Un puerto por proveedor | La única integración externa es HIS-MINSA, encapsulada en los repositorios de `his` y en `sqlserver.py` |
| Errores de la BD | Traducidos en la infraestructura | Algunas restricciones de PostgreSQL (`UniqueViolationError`, `ForeignKeyViolationError`) se traducen a HTTP en los handlers |
| Archivos | Puerto de almacenamiento | Los servicios de `claim_evidence` usan directamente `src/core/storage/file_storage.py` |

La independencia del dominio y de las reglas del negocio respecto del framework y de los drivers sí se cumple y está verificada; la inversión de dependencias mediante interfaces no está implementada.
