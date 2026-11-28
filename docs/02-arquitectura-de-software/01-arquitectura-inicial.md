# Arquitectura inicial del sistema

Esta fue la arquitectura planteada al inicio del proyecto. El texto y el diagrama se actualizaron para que coincidan con lo que hoy está implementado en el código (`srs-back/` y `srs-front/`). Los cambios respecto del planteamiento original se explican en la sección [Evolución respecto del Sprint 1](#evolución-respecto-del-sprint-1).

## Diagrama de arquitectura

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#ffffff", "primaryTextColor": "#111827", "primaryBorderColor": "#475569", "lineColor": "#64748b", "textColor": "#111827", "titleColor": "#111827", "edgeLabelBackground": "#ffffff", "clusterBkg": "#f8fafc", "clusterBorder": "#94a3b8"}, "flowchart": {"wrappingWidth": 600}}}%%
flowchart TD

%% =========================
%% ACTORES
%% =========================
subgraph ACTORES["ACTORES"]
    direction LR
    AG["Administrador general<br/>(admin)"]
    CO["Coordinador<br/>(health_staff)"]
    PA["Padre / apoderado<br/>(guardian)"]
end

%% =========================
%% PRESENTACIÓN
%% =========================
subgraph PRESENTACION["CAPA DE PRESENTACIÓN"]
    direction LR
    Web["Aplicación web (Next.js)<br/>panel administrativo · portal familiar"]
    API["API REST (FastAPI)<br/>autenticación · sesión · permisos"]
end

%% =========================
%% LÓGICA DE NEGOCIO
%% =========================
subgraph NEGOCIO["CAPA DE LÓGICA DE NEGOCIO"]
    direction LR
    Acceso["Acceso y seguridad"]
    Territorio["Territorio"]
    Ninos["Niños y familias"]
    Catalogo["Catálogo CRED"]
    Controles["Controles CRED"]
    Reclamos["Reclamos"]
    Portal["Portal familiar"]
    HIS["Integración HIS-MINSA"]
    Auditoria["Auditoría"]
end

%% =========================
%% TAREAS DE FONDO
%% =========================
subgraph PROCESOS["TAREAS DE FONDO (un solo proceso · advisory lock)"]
    direction LR
    Sello["Sellado y verificación<br/>de la cadena de auditoría"]
    Cobertura["Recálculo de cobertura CRED<br/>y sincronización de territorio"]
end

%% =========================
%% DATOS
%% =========================
subgraph DATOS["CAPA DE DATOS"]
    direction LR
    BD[("PostgreSQL")]
    Archivos[("Evidencias<br/>(carpeta uploads/)")]
end

%% =========================
%% SISTEMA EXTERNO
%% =========================
subgraph EXTERNOS["SISTEMA EXTERNO"]
    BDHIS[("HIS-MINSA<br/>SQL Server · solo lectura")]
end

%% =========================
%% FLUJO PRINCIPAL
%% =========================
ACTORES --> PRESENTACION
PRESENTACION --> NEGOCIO
Web ~~~ API
NEGOCIO --> DATOS

%% =========================
%% INTEGRACIÓN EXTERNA
%% =========================
PROCESOS --> NEGOCIO
HIS -->|SELECT| EXTERNOS

%% =========================
%% DISTRIBUCIÓN HORIZONTAL
%% =========================
AG ~~~ CO
CO ~~~ PA

Acceso ~~~ Territorio
Territorio ~~~ Ninos
Ninos ~~~ Catalogo
Catalogo ~~~ Controles
Controles ~~~ Reclamos
Reclamos ~~~ Portal
Portal ~~~ HIS
HIS ~~~ Auditoria

Sello ~~~ Cobertura
BD ~~~ Archivos

%% =========================
%% ESTILOS
%% =========================
style ACTORES fill:#e0f2fe,stroke:#0369a1,stroke-width:2px,color:#0c4a6e
style PRESENTACION fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
style NEGOCIO fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
style PROCESOS fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#831843
style DATOS fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
style EXTERNOS fill:#e5e7eb,stroke:#4b5563,stroke-width:2px,color:#111827

classDef box fill:#ffffff,stroke:#475569,color:#111827
class AG,CO,PA,Web,API,Acceso,Territorio,Ninos,Catalogo,Controles,Reclamos,Portal,HIS,Auditoria,Sello,Cobertura,BD,Archivos,BDHIS box
```

## Descripción

La arquitectura se organiza en **tres capas principales**:

- **Presentación:** la aplicación web en Next.js (`srs-front/`: panel administrativo y portal familiar) y la API REST en FastAPI (`srs-back/`, prefijo `/api`). La web llama al backend solo desde el servidor (server actions de `lib/actions/`), reenviando la cookie de sesión. Antes de llegar al negocio, cada petición se **autentica** (`AuthMiddleware`: JWT en cookie httpOnly y sesión activa en la BD) y se verifica que el usuario tenga **permiso** para la operación (`require_permission()`).
- **Lógica de negocio:** los 22 módulos de `srs-back/src/modules/`, agrupados en nueve áreas: acceso y seguridad, territorio, niños y familias, catálogo CRED, controles CRED, reclamos, portal familiar, integración HIS-MINSA y auditoría.
- **Datos:** una sola base de datos PostgreSQL (con auditoría por triggers) y la carpeta `uploads/` (`UPLOAD_DIR`) para los archivos de evidencia de los reclamos.

Además:

- El módulo **his** lee la base **HIS-MINSA** (SQL Server) en **solo lectura**: `src/core/db/sqlserver.py` solo admite consultas `SELECT`/`WITH`, usa un pool de 5 conexiones, `login_timeout=5` y un *circuit breaker* de 30 s.
- Las **tareas de fondo** (sellar y verificar la cadena de auditoría; recalcular la cobertura CRED precalculada y sincronizar micro redes y establecimientos desde HIS) se lanzan en `main.py` y corren en **un solo proceso** aunque haya varios workers, gracias a un *advisory lock* de PostgreSQL (`src/core/db/leader.py`).

## Módulos de la lógica de negocio

| Área | Módulos (`src/modules/`) | Responsabilidad | Usuario principal |
|---|---|---|---|
| **Acceso y seguridad** | `auth`, `user`, `role`, `permission`, `session`, `device`, `security_alert` | Login, MFA TOTP, usuarios, roles, permisos, sesiones, dispositivos de confianza y alertas de seguridad | Administrador general |
| **Territorio** | `region`, `health_facility`, `user_region` | Micro redes, establecimientos de salud y asignación del personal a micro redes | Administrador general |
| **Niños y familias** | `child`, `guardian`, `child_guardian`, `guardian_his_child` | Padrón de niños, padres o apoderados, su vínculo y el vínculo verificado con niños de HIS | Coordinador |
| **Catálogo CRED** | `care_package`, `care_service` | Paquetes y prestaciones de atención según la edad del niño | Administrador general |
| **Controles CRED** | `child_control` | Controles programados, realizados y vencidos de cada niño | Coordinador |
| **Reclamos** | `claim`, `claim_evidence` | Reclamos de las familias y sus evidencias (JPG, PNG o PDF) | Padre / Coordinador |
| **Portal familiar** | `portal` | Vista del padre: sus hijos, el avance de sus controles y sus reclamos | Padre / apoderado |
| **Integración HIS-MINSA** | `his` | Seguimiento CRED de niños de HIS, población y apoderados, cobertura precalculada y sincronización de territorio | Administrador general / Coordinador |
| **Auditoría** | `audit_log` | Historial de cambios (quién, qué y cuándo) y verificación de la cadena HMAC (`/api/audit-logs/verify`) | Administrador general |

## Evolución respecto del Sprint 1

| Planteamiento inicial | Implementación actual | Dónde está |
|---|---|---|
| Integración con la **API de RENIEC** para consultar DNI | **Eliminada.** No existe módulo de identidad ni adaptador de RENIEC | — |
| "BD externa de atenciones" genérica | **HIS-MINSA** en SQL Server, solo lectura, vía `pymssql` | `src/core/db/sqlserver.py`, `src/modules/his/` |
| **Importador nocturno** que copiaba atenciones a controles | No hay importador: las atenciones de HIS se **leen en vivo** y se asignan a prestaciones (`assign_services`, tolerancia de 7 días); la **cobertura CRED se precalcula** periódicamente en PostgreSQL (tablas `his_coverage_*`, migración `009_his_coverage.sql`) | `his_followup_service.py`, `his_coverage_service.py` |
| Un solo proceso del servidor | Varios procesos (`WEB_CONCURRENCY=4`) y pool de PostgreSQL configurable (`DB_POOL_MAX_SIZE`) | `Dockerfile`, `src/core/db/connection.py` |
| Proceso programado aparte | Tareas de fondo dentro del mismo backend, en un solo proceso con *advisory lock* | `src/core/db/leader.py`, `main.py` |
| Permisos consultados en cada petición | **Caché de permisos** por usuario de 30 s, que se vacía al cambiar roles, permisos o usuarios | `permission_user_has_service.py` |
| Sin protección ante la caída del sistema externo | **Circuit breaker** de HIS (30 s) y sincronización del portal con HIS como máximo cada 10 min por padre | `sqlserver.py`, `portal_overview_service.py` |
| Auditoría como historial | Auditoría por triggers con **cadena HMAC** encadenada y verificable | `src/core/db/audit_chain.py`, migración `006_audit_chain.sql` |

### Evidencia medida

Según `srs-back/tests/quality/RESULTADOS.md`, con esta arquitectura se verificó:

| Escenario | Atributo | Resultado medido | Herramienta |
|---|---|---|---|
| El padre solo accede a sus hijos | Seguridad | 100 % de intentos rechazados (403), sin revelar datos | Postman/Newman |
| El coordinador no administra la plataforma | Seguridad | 100 % rechazado con el permiso que falta | Postman/Newman |
| Usuarios concurrentes | Rendimiento | Hasta **1 000** usuarios concurrentes con p95 < 2 s y 0 % de errores (4 workers); antes de las mejoras, solo 100 | k6 |
| HIS-MINSA no responde | Disponibilidad | SICNA sigue operando; HIS responde 503 al instante (*circuit breaker*); portal en ~15 ms | Postman/Newman |
| Controles CRED válidos y sin duplicados | Integridad | 0 controles inválidos y 0 duplicados (400/409, `UNIQUE (child_id, service_id)`) | Postman/Newman |
| Todo cambio queda auditado | Trazabilidad | 100 % con autor, acción y valores; cadena HMAC íntegra | Postman/Newman |
| Capas sin dependencias de framework ni BD | Mantenibilidad | 0 violaciones en `domain/` y `services/` (prueba de arquitectura en CI) | pytest |
