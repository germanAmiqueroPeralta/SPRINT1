# Estilo arquitectónico

Se utiliza el estilo arquitectónico: **monolito modular + capas**.

| Pregunta | Respuesta en SICNA |
|---|---|
| ¿Cómo se despliega? | **Monolito**: todo el backend es una sola aplicación FastAPI (`srs-back/main.py`), con una sola imagen Docker y una sola base de datos PostgreSQL. Puede correr con varios procesos (`WEB_CONCURRENCY=4`) o varias instancias, pero siempre es el mismo código. |
| ¿Cómo se divide? | **Modular**: 22 módulos en `srs-back/src/modules/`, uno por cada concepto del negocio (`child`, `child_control`, `claim`, `his`, `portal`, etc.), agrupados en nueve áreas: acceso y seguridad, territorio, niños y familias, catálogo CRED, controles CRED, reclamos, portal familiar, integración HIS-MINSA y auditoría. |
| ¿Cómo se organiza por dentro? | **Capas**: cada módulo tiene las mismas carpetas: `*_route.py` y `handlers/` (presentación), `services/` y `domain/` (lógica de negocio), `repositories/` (datos) y, cuando aplica, `seeders/` (datos iniciales). Lo transversal está en `srs-back/src/core/`. |

> *Capas = organización lógica; monolito = unidad de despliegue. Ambos coexisten.*

## Estructura en el código

```text
srs-back/
├── main.py                      # crea la app, middlewares, rutas /api y tareas de fondo
└── src/
    ├── core/                    # transversal a todos los módulos
    │   ├── config/              # config.py: variables de entorno
    │   ├── db/                  # connection.py (pool asyncpg), sqlserver.py (HIS), leader.py,
    │   │                        # audit_chain.py, audit_context.py, sql/ (init.sql y migraciones)
    │   ├── http/                # respuestas success/error y manejadores de excepciones
    │   ├── logger/
    │   ├── routes/              # routes.py: une los routers de los 22 módulos
    │   ├── security/            # auth_middleware, permission_guard, throttle, jwt, password,
    │   │                        # totp, secret_box, security_headers, cookies, client_ip…
    │   └── storage/             # file_storage.py: evidencias en UPLOAD_DIR
    └── modules/
        └── <módulo>/            # p. ej. child_control/
            ├── <módulo>_route.py   # endpoints FastAPI + require_permission()
            ├── handlers/           # validan la entrada (Pydantic) y traducen errores a HTTP
            ├── services/           # reglas del negocio y coordinación con otros módulos
            ├── domain/             # dataclasses de la entidad y errores del dominio
            ├── repositories/       # SQL (asyncpg en PostgreSQL; pymssql en HIS)
            └── seeders/            # datos iniciales (scripts/seed.py)

srs-front/                       # Next.js 16 · React 19 · Tailwind 4 (Bun)
├── app/                         # App Router: login, registro, dashboard, session-expired,
│                                # signed-out, files/claim-evidences/[id] (descarga de evidencias)
├── components/dashboard/        # vistas del panel (admin/, views/) y del portal (guardian/)
├── lib/actions/                 # server actions que llaman al backend
├── lib/api/server.ts            # backend(): reenvía la cookie de sesión e IP al backend
├── lib/sisnat/                  # lógica CRED del lado del cliente (fechas, estados)
├── lib/csp.ts                   # Content-Security-Policy con nonce
└── proxy.ts                     # redirige según la sesión y aplica la CSP
```

El módulo `auth` es el único sin carpeta `domain/`: no tiene entidades propias, porque sus casos de uso (iniciar y cerrar sesión, cambiar la contraseña, MFA) trabajan con las entidades de `user`, `session` y `device`, a las que accede mediante los servicios de esos módulos. Solo los repositorios del módulo `his` consultan SQL Server.

## Diagrama del estilo

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "titleColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}, "flowchart": {"wrappingWidth": 600}}}%%
flowchart TB
    A1["👤 Administrador general"]
    A2["👤 Coordinador"]
    A3["👤 Padre / apoderado"]

    WEB["<b>Aplicación web</b><br/>[Next.js · server actions · proxy.ts]"]

    subgraph MONO["«monolito»#nbsp;SICNA#nbsp;Backend#nbsp;[Python#nbsp;·#nbsp;FastAPI]#nbsp;—#nbsp;una#nbsp;sola#nbsp;aplicación#nbsp;·#nbsp;un#nbsp;solo#nbsp;despliegue"]
        direction TB

        subgraph L1["1#nbsp;·#nbsp;CAPA#nbsp;DE#nbsp;PRESENTACIÓN#nbsp;—#nbsp;*_route.py#nbsp;+#nbsp;handlers/"]
            direction TB
            MW["<b>Middleware transversal (src/core)</b><br/>SecurityHeadersMiddleware · AuthMiddleware (JWT + sesión activa) · require_permission() · throttle() · exception_handlers"]
            subgraph P[" "]
                direction LR
                p1["Acceso y seguridad<br/><i>rutas → handlers</i>"]
                p2["Territorio<br/><i>rutas → handlers</i>"]
                p3["Niños y familias<br/><i>rutas → handlers</i>"]
                p4["Catálogo CRED<br/><i>rutas → handlers</i>"]
                p5["Controles CRED<br/><i>rutas → handlers</i>"]
                p7["Portal familiar<br/><i>rutas → handlers</i>"]
                p9["Auditoría<br/><i>rutas → handlers</i>"]
                p6["Reclamos<br/><i>rutas → handlers</i>"]
                p8["Integración HIS<br/><i>rutas → handlers</i>"]
            end
            MW --> P
        end

        subgraph L2["2#nbsp;·#nbsp;CAPA#nbsp;DE#nbsp;LÓGICA#nbsp;DE#nbsp;NEGOCIO#nbsp;—#nbsp;services/#nbsp;+#nbsp;domain/"]
            direction LR
            s1["<b>Acceso y seguridad</b><br/>auth, user, role, permission,<br/>session, device, security_alert"]
            s2["<b>Territorio</b><br/>region, health_facility,<br/>user_region"]
            s3["<b>Niños y familias</b><br/>child, guardian, child_guardian,<br/>guardian_his_child"]
            s4["<b>Catálogo CRED</b><br/>care_package, care_service"]
            s5["<b>Controles CRED</b><br/>child_control"]
            s7["<b>Portal familiar</b><br/>portal"]
            s9["<b>Auditoría</b><br/>audit_log"]
            s6["<b>Reclamos</b><br/>claim, claim_evidence"]
            s8["<b>Integración HIS</b><br/>his"]
        end

        subgraph L3["3#nbsp;·#nbsp;CAPA#nbsp;DE#nbsp;DATOS#nbsp;—#nbsp;repositories/#nbsp;+#nbsp;src/core/db"]
            direction TB
                r1["Repositorios · Acceso y seguridad"]
                r2["Repositorios · Territorio"]
                r3["Repositorios · Niños y familias"]
                r4["Repositorios · Catálogo CRED"]
                r5["Repositorios · Controles CRED"]
                r7["Repositorios · Portal familiar"]
                r9["Repositorios · Auditoría"]
                r6["Repositorios · Reclamos"]
                r8["Repositorios · HIS"]
            DA["<b>connection.py</b><br/>pool asyncpg · contexto de auditoría"]
            SS["<b>sqlserver.py</b><br/>pymssql · solo SELECT · circuit breaker"]
        end

        BG["«tareas de fondo»<br/><b>leader.py</b> (advisory lock)<br/>audit_chain.seal_loop · coverage_loop"]
    end

    DB[("<b>PostgreSQL</b><br/>una sola base de datos")]
    FS[("<b>uploads/</b><br/>evidencias · file_storage.py")]
    HIS[("«sistema externo»<br/><b>HIS-MINSA</b><br/>SQL Server · solo lectura")]

    A1 & A2 & A3 -->|usan| WEB
    WEB -->|"HTTP · JSON<br/>/api (desde el servidor)"| MW

    p1 --> s1 --> r1
    p2 --> s2 --> r2
    p3 --> s3 --> r3
    p4 --> s4 --> r4
    p5 --> s5 --> r5
    p6 --> s6 --> r6
    p7 --> s7 --> r7
    p8 --> s8 --> r8
    p9 --> s9 --> r9

    r1 & r2 & r3 & r4 & r5 & r6 & r7 & r8 & r9 --> DA
    r8 --> SS
    DA -->|"SQL"| DB
    SS -->|"SQL · SELECT"| HIS
    s6 -->|guarda evidencias| FS
    BG -->|ejecuta| s8 & s9

    classDef actor fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef pres fill:#ffffff,stroke:#2563eb,color:#111827
    classDef serv fill:#ffffff,stroke:#16a34a,color:#111827
    classDef repo fill:#ffffff,stroke:#d97706,color:#111827
    classDef ext fill:#e5e7eb,stroke:#4b5563,color:#111827
    class A1,A2,A3,WEB actor
    class MW,p1,p2,p3,p4,p5,p6,p7,p8,p9 pres
    class s1,s2,s3,s4,s5,s6,s7,s8,s9 serv
    class r1,r2,r3,r4,r5,r6,r7,r8,r9,DA,SS repo
    class DB,FS,HIS,BG ext

    style MONO fill:#f8fafc,stroke:#334155,stroke-width:2px,stroke-dasharray:8 5,color:#0f172a
    style L1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    style P fill:none,stroke:none
    style L2 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    style L3 fill:#fef3c7,stroke:#d97706,stroke-width:2px,color:#78350f
```

### Leyenda

| Símbolo | Significado |
|---|---|
| Flecha continua | Llamada síncrona entre capas (de arriba hacia abajo) |
| Recuadro punteado | Límite del monolito: una sola aplicación y un solo despliegue |
| Columna | Un área del negocio (uno o varios módulos), que atraviesa las tres capas |
| Recuadro gris | Sistema externo, almacenamiento o tarea fuera de la petición HTTP |

### Reglas de la arquitectura

1. Las peticiones bajan por las capas: ruta → handler → servicio → repositorio. Los handlers no ejecutan SQL y los servicios no conocen FastAPI.
2. `domain/` no importa frameworks (FastAPI, Starlette, Pydantic), drivers (asyncpg, pymssql), repositorios ni handlers.
3. `services/` no importa frameworks, drivers ni handlers, y accede a los datos solo a través de repositorios. Solo puede importar la clase de error `SqlServerUnavailableError` para degradar el servicio cuando HIS no responde.
4. La comunicación entre módulos se hace siempre llamando al servicio del otro módulo, nunca a su repositorio (por ejemplo, `child_control_validate_service.py` usa los servicios de `child`, `care_package`, `care_service` y `health_facility`; `auth` usa `userService` y `sessionService`).
5. Los handlers llaman a servicios, no a repositorios. Única excepción, a propósito: las estadísticas de HIS (`his_population_handlers.py`) leen directamente el modelo de lectura precalculado (tablas `his_coverage_*`); es el lado de consulta de CQRS, sin reglas de negocio.
6. Todo el backend se despliega como una sola aplicación con una sola base de datos PostgreSQL; HIS-MINSA solo se lee.

Las reglas 1 a 5 se comprueban automáticamente en el CI con `srs-back/tests/quality/test_s7_mantenibilidad_arquitectura.py` (análisis AST de los 22 módulos): hoy **0 violaciones** y sin deuda técnica registrada (ver `srs-back/tests/quality/RESULTADOS.md`, escenario S7).

## ¿Por qué este estilo?

| Estilo | Motivo de la elección |
|---|---|
| **Monolito** | Un solo despliegue y una sola base de datos: simple para un equipo pequeño (RC09) y con transacciones consistentes entre niños, controles y reclamos. Escala con varios procesos sin cambiar la arquitectura: las sesiones están en PostgreSQL y las tareas de fondo corren en un solo proceso gracias al *advisory lock* (`leader.py`). Con 4 workers se midieron hasta 1 000 usuarios concurrentes con p95 < 2 s y 0 % de errores (k6, `RESULTADOS.md`). |
| **Modular** | Cada módulo tiene su propio dominio y se comunica con los demás principalmente a través de su servicio, así que un cambio en un módulo no rompe a otros (DA06). Todos los routers se registran en un solo punto (`src/core/routes/routes.py`). |
| **Capas** | Separa la forma de recibir datos (HTTP), las reglas del negocio y la tecnología de almacenamiento dentro de cada módulo. La prueba de arquitectura en el CI impide que se mezclen. |
