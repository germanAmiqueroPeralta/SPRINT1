# Componentes arquitectónicos · Modelo C4

Vista de componentes de SICNA según el **Modelo C4 · Nivel 3 (componentes)**, con el estilo **monolito modular en capas**. Se abre el contenedor **API SICNA** (`srs-back/`) y se muestran sus componentes: el núcleo transversal (`src/core/`) y los 22 módulos del negocio (`src/modules/`) agrupados por área, cómo se relacionan entre sí y con los contenedores y el sistema externo HIS-MINSA.

## Diagrama de componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "titleColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}, "flowchart": {"wrappingWidth": 600}}}%%
flowchart TB
    P1["<b>Administrador general</b><br/>[Persona · rol admin]<br/>Gestiona usuarios, permisos,<br/>territorio, catálogo y auditoría"]
    P2["<b>Coordinador</b><br/>[Persona · rol health_staff]<br/>Registra niños y controles,<br/>sigue a los niños de HIS y atiende reclamos"]
    P3["<b>Padre / apoderado</b><br/>[Persona · rol guardian]<br/>Consulta a sus hijos<br/>y presenta reclamos"]

    WEB["<b>Aplicación web</b><br/>[Contenedor: Next.js 16 · React 19]<br/>Panel administrativo y portal familiar;<br/>server actions (lib/actions) · proxy.ts · CSP con nonce"]

    P1 & P2 & P3 -->|"Usa [HTTPS]"| WEB

    subgraph API["API#nbsp;SICNA#nbsp;[Contenedor:#nbsp;Python#nbsp;+#nbsp;FastAPI#nbsp;·#nbsp;monolito#nbsp;modular]"]
        direction TB
        subgraph CORE["NÚCLEO#nbsp;TRANSVERSAL#nbsp;—#nbsp;src/core"]
            direction LR
            SEC["<b>security</b><br/>[Componente]<br/>auth_middleware · permission_guard<br/>throttle · jwt · password · totp<br/>secret_box · security_headers"]
            HTTP["<b>http + routes</b><br/>[Componente]<br/>routes.py (/api) · success/error<br/>exception_handlers"]
            DBC["<b>db</b><br/>[Componente]<br/>connection.py (pool asyncpg)<br/>audit_chain · audit_context · leader.py"]
            SQLS["<b>db/sqlserver.py</b><br/>[Componente]<br/>pymssql · solo SELECT · pool 5<br/>circuit breaker 30 s"]
            STO["<b>storage</b><br/>[Componente]<br/>file_storage.py (UPLOAD_DIR)"]
        end

        subgraph MODS["MÓDULOS#nbsp;DEL#nbsp;NEGOCIO#nbsp;—#nbsp;src/modules"]
            direction TB
            ACC["<b>Acceso y seguridad</b><br/>[Componentes: auth · user · role · permission<br/>session · device · security_alert]<br/>Login, MFA, RBAC, sesiones, alertas"]
            TER["<b>Territorio</b><br/>[Componentes: region · health_facility<br/>user_region]<br/>Micro redes y establecimientos"]
            NIN["<b>Niños y familias</b><br/>[Componentes: child · guardian<br/>child_guardian · guardian_his_child]<br/>Padrón y vínculos padre ↔ hijo"]
            CAT["<b>Catálogo CRED</b><br/>[Componentes: care_package · care_service]<br/>Paquetes y prestaciones por edad"]
            CON["<b>Controles CRED</b><br/>[Componente: child_control]<br/>Controles y su estado"]
            REC["<b>Reclamos</b><br/>[Componentes: claim · claim_evidence]<br/>Reclamos y evidencias"]
            POR["<b>Portal familiar</b><br/>[Componente: portal]<br/>Vista del padre sobre sus hijos"]
            HISM["<b>Integración HIS-MINSA</b><br/>[Componente: his]<br/>Seguimiento CRED, población,<br/>cobertura y territorio desde HIS"]
            AUD["<b>Auditoría</b><br/>[Componente: audit_log]<br/>Historial y verificación de la cadena HMAC"]
        end
    end

    DB[("<b>Base de datos</b><br/>[Contenedor: PostgreSQL]<br/>Datos del negocio, sesiones,<br/>auditoría por triggers, his_coverage_*")]
    FS[("<b>Almacenamiento de evidencias</b><br/>[Contenedor: carpeta uploads/]<br/>JPG, PNG y PDF de los reclamos")]
    HIS[("<b>HIS-MINSA</b><br/>[Sistema externo: SQL Server]<br/>Atenciones, pacientes, apoderados<br/>y MAESTRO_HIS_ESTABLECIMIENTO")]

    WEB -->|"Llama a la API desde el servidor<br/>[HTTP / JSON · cookie access_token]"| HTTP
    HTTP -->|Autentica y verifica permiso| SEC
    SEC -->|Sesión y permisos del usuario| ACC
    HTTP -->|Deriva al módulo| MODS

    CON -->|Valida niño, prestación<br/>y establecimiento| NIN & CAT & TER
    REC -->|Verifica niño y prestación| NIN & CAT
    POR -->|Consulta hijos, controles<br/>y reclamos| NIN & CON & REC
    POR -->|Sincroniza hijos de HIS<br/>como máx. cada 10 min| HISM
    NIN -->|Vincula niños de HIS| HISM
    HISM -->|Usa reglas del catálogo| CAT
    HISM -->|Sincroniza micro redes<br/>y establecimientos| TER
    AUD -->|Genera alerta si la cadena<br/>no es íntegra| ACC

    MODS -->|"Lee y escribe<br/>[SQL · asyncpg]"| DBC
    HISM -->|"Consulta<br/>[SQL · SELECT]"| SQLS
    REC -->|Guarda y lee evidencias| STO
    DBC -->|"[SQL]"| DB
    SQLS -->|"[TDS · pymssql]"| HIS
    STO -->|archivos| FS

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class P1,P2,P3 person
    class WEB,DB,FS container
    class SEC,HTTP,DBC,SQLS,STO,ACC,TER,NIN,CAT,CON,REC,POR,HISM,AUD component
    class HIS external
    style API fill:#f8fafc,stroke:#334155,stroke-width:2px,stroke-dasharray:8 5,color:#0f172a
    style CORE fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style MODS fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
```

### Leyenda

| Color | Elemento |
|---|---|
| Azul oscuro | Persona |
| Azul | Contenedor |
| Celeste | Componente |
| Gris | Sistema externo |

Flecha: relación con verbo y [protocolo]. Línea discontinua: límite del contenedor.

### Notas

- Cada componente es un módulo (o un grupo de módulos) del monolito: todos se despliegan juntos en la misma imagen.
- Las relaciones entre módulos del diagrama son las importaciones reales entre `src/modules/*` (por ejemplo, `child_control_validate_service.py` usa los servicios de `child`, `care_service`, `care_package` y `health_facility`). Un módulo usa a otro siempre a través de su servicio, nunca de su repositorio (lo verifica la prueba de arquitectura en CI). La única escritura en tablas de otro módulo es la sincronización de territorio de `his`, que actualiza `regions` y `health_facilities` desde `his_territory_repository.py` dentro de una transacción.
- **Tareas de fondo:** al arrancar, `main.py` lanza `run_as_leader(background_jobs)`. Solo el proceso que obtiene el *advisory lock* de PostgreSQL (`leader.py`) ejecuta `audit_chain.seal_loop` (sella la auditoría cada 60 s y verifica la cadena) y `coverage_loop` (cada 15 min revisa si toca recalcular la cobertura CRED y sincronizar el territorio desde HIS). No hay un contenedor aparte ni un importador nocturno.
- Si HIS-MINSA no responde, `sqlserver.py` lanza `SqlServerUnavailableError` y abre el *circuit breaker* durante 30 s: los endpoints de HIS responden 503 al instante y el resto de SICNA sigue operando (escenario S4 de `RESULTADOS.md`).

## Componentes

### Núcleo transversal (`srs-back/src/core/`)

| Componente | Archivo(s) | Responsabilidad |
|---|---|---|
| **Configuración** | `config/config.py` | Variables de entorno (BD, HIS, `UPLOAD_DIR`, `PUBLIC_REGISTRATION`, `DB_POOL_MAX_SIZE`, `HIS_COVERAGE_HOURS`…) y validación al arrancar (`config.ensure_valid()`) |
| **Conexión a PostgreSQL** | `db/connection.py`, `db/audit_context.py` | Pool asyncpg (tamaño máximo configurable por proceso); fija el contexto de auditoría (`app.user_id`, `app.device_id`, `app.ip_address`, `app.user_agent`) que leen los triggers |
| **Cadena de auditoría** | `db/audit_chain.py` | Sella los registros de auditoría con HMAC (`seal_audit_log`) y verifica la cadena (`verify_audit_chain`) |
| **Líder de tareas de fondo** | `db/leader.py` | *Advisory lock* para que las tareas de fondo corran en un solo proceso aunque haya varios workers o instancias |
| **Conexión a HIS-MINSA** | `db/sqlserver.py` | pymssql, solo `SELECT`/`WITH`, pool de 5 conexiones, `login_timeout=5`, *circuit breaker* de 30 s |
| **Migraciones** | `db/sql/init.sql`, `db/sql/migrations/001…012` | Esquema, triggers de auditoría, restricciones (p. ej. `UNIQUE (child_id, service_id)`), tablas `his_coverage_*` |
| **HTTP y rutas** | `http/*`, `routes/routes.py` | Formato de respuesta `success()`/`error()`, manejadores de excepciones y registro de los 22 routers bajo `/api` |
| **Seguridad** | `security/auth_middleware.py` | Valida el JWT de la cookie httpOnly, la sesión activa en la BD (no revocada, no expirada, en un dispositivo de confianza) y la expiración por inactividad; exige cambiar la contraseña temporal y activar el MFA cuando el rol lo requiere |
| | `security/permission_guard.py` | `require_permission()`: permiso por rol en cada endpoint (con caché de permisos de 30 s en `permission_user_has_service.py`) |
| | `security/throttle.py` | Límite de peticiones por usuario y acción |
| | `security/totp.py`, `security/secret_box.py` | MFA TOTP con códigos de recuperación; secreto cifrado con AES-GCM |
| | `security/password.py`, `security/password_policy.py`, `security/jwt.py`, `security/security_headers.py`, `security/client_ip.py` | Argon2 y política de contraseñas, emisión del JWT, cabeceras de seguridad e IP real del cliente |
| **Almacenamiento** | `storage/file_storage.py` | Guarda, lee y borra las evidencias dentro de `UPLOAD_DIR` (por defecto `uploads/`) con permisos restringidos |

### Módulos del negocio (`srs-back/src/modules/`)

| Área | Módulo | Responsabilidad |
|---|---|---|
| Acceso y seguridad | `auth` | Login, logout, registro público de padres (si `PUBLIC_REGISTRATION`), cambio de contraseña, MFA, bloqueo por intentos y límite de login |
| | `user` | Usuarios del sistema |
| | `role` | Roles (`admin`, `health_staff`, `guardian`) y sus permisos |
| | `permission` | Catálogo de permisos y consulta `user_has()` con caché |
| | `session` | Sesiones en la BD: listado y revocación |
| | `device` | Dispositivos de confianza y su bloqueo |
| | `security_alert` | Alertas de seguridad (p. ej. cadena de auditoría alterada) |
| Territorio | `region` | Micro redes (con `his_code` si se sincronizan con HIS) |
| | `health_facility` | Establecimientos de salud |
| | `user_region` | Asignación del personal a micro redes |
| Niños y familias | `child` | Padrón de niños de SICNA |
| | `guardian` | Padres o apoderados y su cuenta |
| | `child_guardian` | Vínculo entre niño y apoderado |
| | `guardian_his_child` | Vínculo verificado entre un padre y un niño de HIS, exclusiones y sincronización desde las tablas de apoderados de HIS |
| Catálogo CRED | `care_package` | Paquetes de atención por edad |
| | `care_service` | Prestaciones de cada paquete |
| Controles CRED | `child_control` | Controles de cada niño (`pending`, `completed`, `overdue`, `not_applicable`) y sus validaciones |
| Reclamos | `claim` | Reclamos de las familias |
| | `claim_evidence` | Archivos de evidencia (JPG, PNG o PDF) y su verificación |
| Portal familiar | `portal` | Vista del padre: solo sus hijos (de SICNA y de HIS), sus controles y sus reclamos |
| Integración HIS-MINSA | `his` | Seguimiento CRED de niños de HIS en vivo (`his_followup_service.py`), población y apoderados, cobertura precalculada (`his_coverage_service.py`) y sincronización de territorio (`his_territory_service.py`) |
| Auditoría | `audit_log` | Consulta del historial de cambios y verificación de la cadena (`/api/audit-logs/verify`) |

### Contenedores y sistema externo

| Elemento | Tipo | Responsabilidad |
|---|---|---|
| **Aplicación web** (`srs-front/`) | Contenedor (Next.js 16, React 19, Tailwind 4, Bun) | Panel administrativo y portal familiar. Las server actions de `lib/actions/` llaman al backend con `backend()` de `lib/api/server.ts`, de modo que el token nunca llega al navegador; `proxy.ts` redirige según la sesión y aplica la CSP con nonce (`lib/csp.ts`) |
| **API SICNA** (`srs-back/`) | Contenedor (Python, FastAPI, uvicorn) | API REST bajo `/api`; OpenAPI/Swagger en `/docs` y `/redoc` solo fuera de producción |
| **Base de datos** | Contenedor (PostgreSQL) | Datos del negocio, sesiones, auditoría por triggers con cadena HMAC y cobertura CRED precalculada |
| **Almacenamiento de evidencias** | Contenedor (carpeta `uploads/` del servidor) | Archivos de los reclamos; en Docker, `/app/uploads` es la única carpeta escribible |
| **HIS-MINSA** | Sistema externo (SQL Server) | Atenciones (`NOMINAL_TRAMA_NUEVO`), maestros (`MAESTRO_HIS_ESTABLECIMIENTO`, `MAESTRO_HIS_CIE_CPMS`…), pacientes y apoderados. SICNA solo lo lee |

## Despliegue e integración continua

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}}}%%
flowchart LR
    subgraph CI["GitHub#nbsp;Actions#nbsp;(srs-back#nbsp;y#nbsp;srs-front)"]
        direction TB
        T1["<b>Pruebas</b><br/>back: pytest (422 pruebas, incluye la prueba de arquitectura)<br/>front: bun test (44 pruebas) + lint"]
        T2["<b>Auditoría de dependencias</b><br/>pip-audit / bun audit<br/>SBOM CycloneDX"]
        T3["<b>Dependabot</b><br/>actualiza dependencias e imagen base"]
    end

    subgraph RUN["Ejecución#nbsp;(Docker)"]
        direction TB
        FE["<b>srs-front</b><br/>imagen Node (build con Bun) · Next.js standalone<br/>puerto 3000"]
        BE["<b>srs-back</b><br/>imagen Python · uvicorn<br/>WEB_CONCURRENCY=4 · DB_POOL_MAX_SIZE=15<br/>puerto 8000 · usuario sin privilegios"]
        UP[("/app/uploads")]
    end

    PG[("PostgreSQL")]
    MS[("HIS-MINSA<br/>SQL Server")]

    CI -.->|valida cada push / PR| RUN
    FE -->|HTTP /api| BE
    BE --> UP
    BE -->|SQL| PG
    BE -->|SELECT| MS
```

- Cada repositorio (`srs-back/`, `srs-front/`) tiene su `Dockerfile` (con `HEALTHCHECK`) y sus workflows en `.github/workflows/` (`tests.yml` y `dependency-audit.yml`), además de `dependabot.yml`.
- El backend corre con 4 procesos de uvicorn; las sesiones están en PostgreSQL, así que también puede correr en varias instancias, y el *advisory lock* deja las tareas de fondo en una sola.

## Seguridad en capas (defensa en profundidad)

```mermaid
flowchart LR
    P["Petición"] --> L0["⓪ proxy.ts + CSP con nonce<br/>server actions: el token no llega al navegador"]
    L0 --> L1["① Cookie httpOnly<br/>el JS no puede leer el token"]
    L1 --> L2["② JWT firmado<br/>y no expirado"]
    L2 --> L3["③ Sesión activa en la BD<br/>no revocada, no inactiva, en un dispositivo de confianza"]
    L3 --> L4["④ Permiso de la operación<br/>require_permission() · RBAC"]
    L4 --> L5["⑤ Límite de peticiones<br/>throttle() · bloqueo de login"]
    L5 --> L6["⑥ Reglas del negocio<br/>ej.: el padre solo ve a sus hijos"]
    L6 --> L7["⑦ Restricciones<br/>en la base de datos"]
    L7 --> L8["⑧ Auditoría por triggers<br/>cadena HMAC verificable"]
```
