# Nivel 3 · Diagrama de componentes

> **Proyecto:** SICNA · **Contenedor detallado:** API SICNA (`srs-back/`) · **Modelo:** C4 · Nivel 3 de 4

---

## 1. Objetivo

Abrir el contenedor **API SICNA** del nivel 2 y mostrar sus **componentes**: la entrada HTTP, los 22 módulos del monolito, el núcleo compartido y las tareas de fondo, qué hace cada uno y cómo se relacionan.

| Aspecto | Descripción |
|---|---|
| Pregunta que responde | ¿Cómo se divide el backend por dentro y qué hace cada parte? |
| Audiencia | Arquitectos y desarrolladores |
| Qué es un componente | En SICNA, cada **módulo** de `src/modules/` es un componente; además están la entrada HTTP y el núcleo (`src/core/`) |
| Nivel anterior | [Nivel 2 · Contenedores](nivel-2-contenedores.md) |
| Siguiente nivel | [Nivel 4 · Código](nivel-4-codigo.md) |

---

## 2. Diagrama general

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "titleColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}, "flowchart": {"wrappingWidth": 600}}}%%
flowchart TB
    Web["<b>Aplicación web</b><br/>Next.js (server actions)"]

    subgraph API["API#nbsp;SICNA#nbsp;·#nbsp;FastAPI#nbsp;·#nbsp;monolito#nbsp;modular"]
        direction TB
        Entrada["<b>Entrada HTTP</b><br/>SecurityHeadersMiddleware · AuthMiddleware<br/>routes.py (/api) · require_permission · throttle<br/>exception_handlers.py"]

            subgraph Acceso["🔐#nbsp;Acceso#nbsp;y#nbsp;seguridad"]
                direction LR
                auth[auth] ~~~ user[user] ~~~ role[role] ~~~ perm[permission] ~~~ session[session] ~~~ device[device] ~~~ alert[security_alert]
            end
            subgraph Territorio["🗺️#nbsp;Territorio"]
                direction LR
                region[region] ~~~ hf[health_facility] ~~~ ur[user_region]
            end
            subgraph Atencion["👶#nbsp;Atención#nbsp;del#nbsp;niño"]
                direction LR
                child[child] ~~~ guardian[guardian] ~~~ cg[child_guardian] ~~~ pkg[care_package] ~~~ srv[care_service] ~~~ ctrl[child_control]
            end
            subgraph Integracion["🔌#nbsp;Integración#nbsp;HIS-MINSA"]
                direction LR
                his[his] ~~~ ghc[guardian_his_child]
            end
            subgraph Reclamos["📝#nbsp;Reclamos"]
                direction LR
                claim[claim] ~~~ ev[claim_evidence]
            end
            subgraph Transv["👪#nbsp;Portal#nbsp;y#nbsp;📜#nbsp;auditoría"]
                direction LR
                portal[portal] ~~~ audit[audit_log]
            end
            subgraph Core["⚙️#nbsp;Núcleo#nbsp;(src/core)"]
                direction LR
                conn["db/connection.py<br/>pool asyncpg + contexto de auditoría"] ~~~ mssql["db/sqlserver.py<br/>solo SELECT · circuit breaker"] ~~~ leader["db/leader.py<br/>advisory lock"] ~~~ chain["db/audit_chain.py<br/>sellado HMAC"] ~~~ storage["storage/file_storage.py"]
            end
            subgraph Fondo["⏱️#nbsp;Tareas#nbsp;de#nbsp;fondo#nbsp;(main.py)"]
                direction LR
                seal["audit_chain.seal_loop<br/>+ verify_and_alert"] ~~~ cov["his_coverage_service<br/>.coverage_loop"]
            end
            Entrada -->|enruta cada petición al módulo| Acceso
            Acceso ~~~ Territorio ~~~ Atencion ~~~ Integracion ~~~ Reclamos ~~~ Transv ~~~ Core
            leader -->|ejecuta en un solo proceso| Fondo
    end

    BD[("<b>PostgreSQL</b>")]
    FS[("<b>Archivos</b><br/>uploads/")]
    HIS[("<b>HIS-MINSA</b><br/>SQL Server")]

    Web -->|HTTP/JSON| Entrada
    conn -->|"SQL · asyncpg"| BD
    leader -->|pg_try_advisory_lock| BD
    storage -->|disco| FS
    mssql -->|"SQL · pymssql · solo lectura"| HIS

    classDef mod fill:#ffffff,stroke:#475569,color:#111827
    classDef ext fill:#e5e7eb,stroke:#4b5563,color:#111827
    classDef entry fill:#1e3a8a,stroke:#1e3a8a,color:#ffffff
    class auth,user,role,perm,session,device,alert,region,hf,ur,child,guardian,cg,pkg,srv,ctrl,his,ghc,claim,ev,portal,audit,conn,mssql,leader,chain,storage,seal,cov mod
    class Web,BD,FS,HIS ext
    class Entrada entry
    style API fill:#f8fafc,stroke:#334155,stroke-width:2px,stroke-dasharray:8 5,color:#0f172a
    style Acceso fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style Territorio fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    style Atencion fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style Integracion fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    style Reclamos fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    style Transv fill:#e0f2fe,stroke:#0369a1,stroke-width:2px,color:#0c4a6e
    style Core fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    style Fondo fill:#fff7ed,stroke:#ea580c,stroke-width:2px,color:#7c2d12
```

> El diagrama general muestra **cómo se agrupan** los componentes. Todos los módulos acceden a PostgreSQL a través de `db/connection.py`; solo los repositorios del módulo `his` consultan HIS-MINSA a través de `db/sqlserver.py`. Las dependencias entre módulos se muestran por separado abajo.

---

## 3. Entrada HTTP: recorrido de una petición

```mermaid
flowchart LR
    R["Petición<br/>/api/..."] --> SH["SecurityHeadersMiddleware<br/>(security_headers.py)"]
    SH --> AM["AuthMiddleware<br/>(auth_middleware.py)"]
    AM --> RT["router<br/>(core/routes/routes.py)"]
    RT --> DEP["Dependencias de la ruta<br/>require_permission(código)<br/>throttle(acción, límite, ventana)"]
    DEP --> H["Handler del módulo"]
```

| Componente | Archivo | Responsabilidad |
|---|---|---|
| **SecurityHeadersMiddleware** | `src/core/security/security_headers.py` | Agrega a toda respuesta `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Cross-Origin-*-Policy`, `Permissions-Policy`, `Content-Security-Policy` y `Cache-Control: no-store`; en producción, `Strict-Transport-Security` |
| **AuthMiddleware** | `src/core/security/auth_middleware.py` | Salvo las rutas públicas (`/api`, login, login MFA, logout, registro), exige la cookie `access_token`, valida el JWT, comprueba la sesión en la base de datos, la cierra por inactividad, fija el contexto de auditoría (`set_audit_context`), obliga a cambiar la contraseña temporal o activar MFA si el rol lo exige y registra los 403 como evento `ACCESS_DENIED` |
| **Router** | `src/core/routes/routes.py` | Registra los 22 routers de los módulos (`*_route.py`) bajo el prefijo `/api` |
| **Guard de permisos** | `src/core/security/permission_guard.py` | `require_permission("modulo.accion")` comprueba que el permiso exista en el catálogo y que el usuario lo tenga (`permissionService.user_has`, con caché de 30 s por usuario); si no, responde 403 |
| **Throttle** | `src/core/security/throttle.py` | `throttle(acción, límite, ventana)` limita por usuario las operaciones costosas (consultas a HIS, exportaciones, subida de evidencias, verificación de auditoría) y responde 429. El login tiene además un límite por IP (`auth/handlers/login_rate_limiter.py`) y bloqueo por intentos fallidos |
| **Manejadores de errores** | `src/core/http/exception_handlers.py` | Traducen errores de validación, `HTTPException` y errores no controlados a respuestas JSON uniformes |

---

## 4. Dependencias entre módulos

Cada flecha significa "**usa a**". Un módulo usa a otro importando su fachada de servicios (p. ej. `childService`, `hisService`) y, en algunos casos, su repositorio o su entidad de dominio.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "titleColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}, "flowchart": {"wrappingWidth": 600}}}%%
flowchart TB
    portal[portal]
    claim[claim]
    ev[claim_evidence]
    his[his]
    ghc[guardian_his_child]
    cg[child_guardian]
    ctrl[child_control]
    child[child]
    guardian[guardian]
    srv[care_service]
    pkg[care_package]
    hf[health_facility]
    region[region]

    portal --> claim & ev & ctrl & his & ghc & guardian & child & pkg & srv & hf
    ev --> claim
    claim --> child & srv & hf
    ctrl --> child & srv & pkg & hf
    cg --> child & guardian
    guardian --> child & cg & ghc & his
    ghc --> his & guardian
    his --> srv & pkg & ghc & guardian
    child --> hf
    srv --> pkg
    hf --> region

    classDef rec fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
    classDef int fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
    classDef ate fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef bas fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    class portal,claim,ev rec
    class his,ghc int
    class cg,ctrl,child,guardian,srv,pkg ate
    class hf,region bas
```

**Colores:** 🟨 Reclamos y portal · 🟩 Atención del niño · 🩷 Integración HIS-MINSA · 🟪 Territorio.

| Origen | Destino | Para qué |
|---|---|---|
| child | health_facility | Validar que el establecimiento exista y esté activo |
| child_control | child, care_service, care_package, health_facility | Validar las reglas del control (`child_control_validate_service.py`) |
| claim | child, care_service, health_facility | Validar el reclamo y completar los datos del niño |
| claim_evidence | claim | Verificar que el reclamo exista y no esté cerrado |
| his | care_service, care_package | Traducir las atenciones de HIS a prestaciones del catálogo (`assign_services`) |
| his *(handlers)* | guardian, guardian_his_child | Mostrar los apoderados y vínculos de un niño de HIS y sincronizar los hijos de un padre |
| guardian_his_child | his, guardian | Verificar en HIS que el niño exista (`hisService.find_child`) y sincronizar los hijos desde las tablas de apoderados de HIS (`guardian_his_child_sync_service.py`) |
| guardian | user, role, child, child_guardian, guardian_his_child, his | Crear la cuenta del portal del padre y vincularle hijos de SICNA o de HIS |
| portal | claim, claim_evidence, child_control, his, guardian_his_child, catálogo, … | Armar la vista del padre: sus hijos de SICNA y de HIS, sus controles y sus reclamos |
| auth | user, role, guardian, device, session, security_alert | Iniciar sesión de forma segura, registrar padres y detectar riesgos |
| user | role, permission, session | Gestionar cuentas y revocar sus sesiones |
| role → permission; user_region → user, role, region; audit_log → security_alert | — | Permisos por rol, asignación de territorio al personal y alerta si la cadena de auditoría se rompe |

> `his` y `guardian_his_child` se usan mutuamente: `his` usa la sincronización de vínculos en sus handlers y `guardian_his_child` usa la búsqueda de niños en HIS en sus servicios.

---

## 5. Componentes

| Grupo | Componente | Responsabilidad | Ruta de la API | Usuario principal |
|---|---|---|---|---|
| Acceso y seguridad | **auth** | Login (con MFA TOTP y códigos de recuperación), logout, registro público, usuario actual, cambio de contraseña y sesiones propias | `/api/auth` | Todos |
| | **user** · **role** · **permission** | Cuentas, roles y permisos por rol | `/api/users`, `/api/roles`, `/api/permissions` | Administrador general |
| | **session** · **device** · **security_alert** | Sesiones, dispositivos de confianza y alertas de seguridad | `/api/sessions`, `/api/devices`, `/api/security-alerts` | Administrador general |
| Territorio | **region** · **health_facility** · **user_region** | Micro redes, establecimientos y su asignación al personal | `/api/regions`, `/api/health-facilities`, `/api/user-regions` | Administrador general |
| Atención del niño | **child** | Niños del padrón de SICNA | `/api/children` | Coordinador |
| | **guardian** · **child_guardian** | Padres o apoderados y su vínculo con los niños de SICNA | `/api/guardians`, `/api/child-guardians` | Coordinador |
| | **care_package** · **care_service** | Catálogo SISNAT: paquetes y prestaciones por edad | `/api/care-packages`, `/api/care-services` | Administrador general |
| | **child_control** | Controles CRED de cada niño (único por niño y prestación) | `/api/child-controls` | Coordinador |
| Integración HIS-MINSA | **his** | Niños y apoderados de HIS (búsqueda, listado paginado, exportación), seguimiento CRED (`his_followup_service.py`), cobertura precalculada y estadísticas (`his_coverage_service.py`), sincronización de territorio (`his_territory_service.py`) | `/api/his` | Coordinador y administrador general |
| | **guardian_his_child** | Vínculos padre ↔ niño de HIS: verificación, exclusiones y sincronización automática | `/api/guardian-his-children` | Coordinador |
| Reclamos | **claim** · **claim_evidence** | Reclamos (también sobre niños de HIS) y sus evidencias | `/api/claims`, `/api/claim-evidences` | Coordinador |
| Portal y auditoría | **portal** | Vista del padre: sus hijos, controles, vínculos pendientes, reclamos y evidencias | `/api/portal` | Padre / apoderado |
| | **audit_log** | Consulta de la auditoría y verificación de la cadena HMAC | `/api/audit-logs`, `/api/audit-logs/verify` | Administrador general |

Cada módulo tiene la misma estructura interna: `domain/`, `services/`, `repositories/`, `handlers/` y un `*_route.py` (y a veces `seeders/`). Ver el [nivel 4](nivel-4-codigo.md).

---

## 6. Núcleo y tareas de fondo

| Componente | Archivo | Responsabilidad |
|---|---|---|
| **Conexión PostgreSQL** | `src/core/db/connection.py` | Pool asyncpg por proceso (`DB_POOL_MAX_SIZE`); al prestar una conexión fija las variables `app.user_id`, `app.device_id`, `app.ip_address` y `app.user_agent` (de `audit_context.py`) que lee el trigger `audit_changes()` |
| **Conexión HIS-MINSA** | `src/core/db/sqlserver.py` | `sqlserver_fetch()`: rechaza todo lo que no sea `SELECT`/`WITH`, reutiliza hasta 5 conexiones pymssql, `login_timeout=5`, y abre un circuit breaker de 30 s (`SqlServerUnavailableError`) si HIS no responde |
| **Líder de tareas de fondo** | `src/core/db/leader.py` | `run_as_leader()`: cada proceso intenta `pg_try_advisory_lock`; solo el que lo obtiene ejecuta las tareas, los demás reintentan cada 60 s por si el líder se cae |
| **Cadena de auditoría** | `src/core/db/audit_chain.py` | `seal()` llama a `seal_audit_log` y `verify()` a `verify_audit_chain` en PostgreSQL (HMAC con `AUDIT_CHAIN_KEY`) |
| **Archivos** | `src/core/storage/file_storage.py` | `save_file()`, `delete_file()`, `resolve_path()` dentro de `UPLOAD_DIR`, con permisos privados |
| **Seguridad** | `src/core/security/` | JWT (`jwt.py`), cookies (`cookies.py`), Argon2 (`password.py`), política de contraseñas (`password_policy.py`), TOTP (`totp.py`), cifrado AES-GCM de secretos (`secret_box.py`), IP real del cliente (`client_ip.py`) |

| Tarea de fondo | Dónde | Qué hace |
|---|---|---|
| **Sellado y verificación de la auditoría** | `audit_chain.seal_loop(verify_and_alert)` | Sella los registros nuevos cada 60 s; cada 60 sellos verifica toda la cadena y, si está rota, crea una alerta `audit_chain_broken` (`audit_log_verify_handler.py`). También verifica al arrancar |
| **Cálculo de cobertura CRED** | `his_coverage_service.coverage_loop()` | Cada 15 min revisa si el último cálculo tiene más de `HIS_COVERAGE_HOURS` (24 h por defecto) o viene de otra base; si toca, sincroniza el territorio (`sync_territory`) y recalcula la cobertura de todos los niños de HIS (`refresh`), guardando solo los conteos en las tablas `his_coverage_*`. Un *advisory lock* propio evita dos cálculos a la vez. También se puede forzar con `POST /api/his/coverage/refresh` |

Ambas tareas se lanzan en `main.py` (`background_jobs`) dentro de `run_as_leader`, así que con 4 workers se ejecutan una sola vez.

---

## 7. Relaciones con datos y sistemas externos

| Componente | Destino | Descripción | Patrón aplicado |
|---|---|---|---|
| Todos los módulos | PostgreSQL | Cada módulo lee y escribe sus propias tablas desde su carpeta `repositories/` | Repository |
| `his/repositories/*` | HIS-MINSA | Leer pacientes, atenciones, establecimientos y apoderados (`his_children_find_repository.py`, `his_attentions_get_repository.py`, `his_population_repository.py`, `his_guardians_repository.py`, `his_territory_repository.py`) | Repository sobre `sqlserver_fetch` |
| `his_coverage_repository.py` | PostgreSQL | Guardar y leer la cobertura precalculada (`replace_snapshot`, `get_stats`, `list_by_coverage`) | Repository |
| claim, claim_evidence | Archivos | Guardar, verificar y borrar evidencias | `file_storage.py` |
| AuthMiddleware + `connection.py` | PostgreSQL | Enviar usuario, dispositivo, IP y navegador a la auditoría | Contexto de auditoría (`contextvars`) |

---

## 8. Reglas del monolito modular

| # | Regla | Cómo se cumple |
|---|---|---|
| 1 | Todos los módulos se despliegan juntos en un solo proceso por worker | Es un monolito: una sola base de código y una sola imagen Docker |
| 2 | `domain/` no depende de frameworks, drivers ni de la base de datos | Prueba de arquitectura `tests/quality/test_s7_mantenibilidad_arquitectura.py` en CI: 0 violaciones |
| 3 | `services/` no importa FastAPI, Starlette, Pydantic, asyncpg ni pymssql, ni la capa `handlers/` | Misma prueba: 0 violaciones |
| 4 | Los servicios acceden a los datos solo a través de los repositorios | Misma prueba; solo se permite importar la clase `SqlServerUnavailableError` para degradar el servicio |
| 5 | HIS-MINSA se consulta solo desde los repositorios del módulo `his` | La integración queda en un solo lugar; los demás módulos usan `hisService` |
| 6 | Toda ruta, salvo las públicas, declara su permiso con `require_permission()` | El permiso debe existir en `permission_catalog.PERMISSIONS` o la API no arranca |

> **Módulos agregadores:** `portal` arma la vista del padre a partir de varios módulos (incluido `his`), y `his` usa el catálogo (`care_service`, `care_package`) para traducir atenciones. Por eso son los módulos con más dependencias.
