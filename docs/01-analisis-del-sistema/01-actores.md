# Actores

## Actores principales (usuarios)

SICNA tiene **3 tipos de usuario**. Cada uno corresponde a un rol del sistema (`admin`, `health_staff` y `guardian`) con sus propios permisos.

| Actor | Rol en el sistema | ¿Qué necesita realizar? |
|---|---|---|
| **Administrador general** | `admin` | Tiene acceso total. Administra usuarios, roles y permisos; micro redes y establecimientos (y los sincroniza con HIS-MINSA); y el catálogo de paquetes y prestaciones. Consulta el panel general y las estadísticas de cobertura CRED. Revisa la seguridad (sesiones, dispositivos, alertas de riesgo) y la auditoría de cambios. |
| **Coordinador** | `health_staff` | Atiende el seguimiento del niño. Busca padres y niños en HIS-MINSA y revisa qué prestaciones CRED cumplió cada niño; registra padres, les crea su cuenta del portal y les vincula sus hijos de HIS; aprueba o rechaza los vínculos pendientes; registra y corrige controles CRED; y responde los reclamos de las familias. **No puede** gestionar usuarios, roles, permisos, el territorio, el catálogo ni la seguridad. |
| **Padre, madre o apoderado** | `guardian` | Usa el portal familiar: consulta a sus hijos (los de HIS-MINSA con vínculo verificado y los registrados en SICNA) y el estado de sus prestaciones, presenta reclamos y adjunta evidencias (JPG, PNG o PDF). Si el registro público está activo (`PUBLIC_REGISTRATION`), puede crear su propia cuenta indicando el DNI o CNV y la fecha de nacimiento de un hijo. Solo ve la información de sus propios hijos. |

Los tres pueden gestionar su propia cuenta: cambiar la contraseña, activar la verificación en dos pasos (MFA) y ver o cerrar sus sesiones abiertas.

### Comparación de permisos

| Funcionalidad | Administrador general | Coordinador | Padre / apoderado |
|---|:---:|:---:|:---:|
| Usuarios, roles y permisos (incluye resetear el MFA de un usuario) | ✅ | — | — |
| Micro redes y establecimientos | ✅ | Solo consulta | — |
| Sincronizar el territorio con HIS-MINSA | ✅ | — | — |
| Catálogo de paquetes y prestaciones | ✅ | Solo consulta | Solo consulta (portal) |
| Población de HIS-MINSA (niños y apoderados) y seguimiento CRED | ✅ | ✅ | Solo sus hijos (portal) |
| Exportar la lista de niños de HIS-MINSA (CSV) | ✅ | ✅ | — |
| Padres, niños de SICNA y vínculos (incluidos los vínculos con niños de HIS) | ✅ | ✅ | Solo sus hijos |
| Aprobar o rechazar vínculos pendientes | ✅ | ✅ | — |
| Controles CRED registrados en SICNA | ✅ | ✅ | Solo los de sus hijos |
| Panel general y estadísticas de cobertura CRED | ✅ | —¹ | — |
| Reclamos | ✅ | Revisar y responder | Presentar y adjuntar evidencias |
| Sesiones, dispositivos, alertas de riesgo y auditoría | ✅ | — | — |
| Su propia cuenta (contraseña, MFA, mis sesiones) | ✅ | ✅ | ✅ |

¹ El coordinador tiene el permiso `his.get`, que también da acceso a la API de estadísticas, pero el menú del frontend (`lib/dashboard/cred.ts`) solo muestra el panel y las estadísticas al administrador general.

> Los permisos no están fijos en el código: se asignan a cada rol desde la base de datos (RBAC, tabla `role_permission`). El catálogo está en `permission_catalog.py` y los permisos iniciales de cada rol en `permission_seeder.py`, así que el administrador general puede ampliar o reducir lo que hace el coordinador.

## Actores secundarios (sistemas externos)

| Actor | Tipo | ¿Qué hace? |
|---|---|---|
| **HIS-MINSA** | Base de datos SQL Server de la red de salud (solo lectura) | Contiene los pacientes, sus apoderados, las atenciones registradas en los establecimientos y el catálogo de establecimientos (`MAESTRO_PACIENTE`, `MAESTRO_APODERADO`, `PACIENTE_APODERADO`, `NOMINAL_TRAMA_NUEVO`, `MAESTRO_HIS_ESTABLECIMIENTO`, `MAESTRO_HIS_CIE_CPMS`, `MAESTRO_HIS_DOSIS`). SICNA la **lee en vivo** para el seguimiento CRED (las atenciones se traducen a prestaciones con las reglas `his_service_rules`), para listar la población y los apoderados, y **periódicamente** para recalcular la cobertura y sincronizar el territorio. SICNA nunca escribe en ella. |

## Actores secundarios (internos)

| Actor | Tipo | ¿Qué hace? |
|---|---|---|
| **Tareas de fondo** | Proceso programado (`background_jobs` en `main.py`) | Corren en **un solo** proceso del backend gracias a un *advisory lock* de PostgreSQL (`core/db/leader.py`). Sellan la cadena HMAC de la auditoría cada 60 s y la verifican periódicamente (si se rompe, generan una alerta `audit_chain_broken`), y cada `HIS_COVERAGE_HOURS` (24 h por defecto) sincronizan el territorio y recalculan la cobertura CRED de HIS (`his_coverage_service.py`). |
| **Base de datos PostgreSQL** | Almacén de datos | Guarda la información del negocio, la cobertura precalculada de HIS (tablas `his_coverage_*`) y las sesiones, y ejecuta las reglas de integridad y la auditoría (triggers). |
| **Almacenamiento de archivos** | Carpeta del servidor (`UPLOAD_DIR`) | Guarda las evidencias de los reclamos fuera del webroot, con permisos privados (`core/storage/file_storage.py`) y su hash SHA-256, que se verifica en cada descarga (`claim_evidence_verify_service.py`). |

## Diagrama de contexto

```mermaid
flowchart LR
    admin([Administrador general])
    coord([Coordinador])
    padre([Padre / apoderado])

    subgraph SICNA
        front[Frontend Next.js]
        back[Backend FastAPI]
        jobs[Tareas de fondo<br/>advisory lock]
        pg[(PostgreSQL)]
        files[(Evidencias<br/>UPLOAD_DIR)]
    end

    his[(HIS-MINSA<br/>SQL Server<br/>solo lectura)]

    admin --> front
    coord --> front
    padre --> front
    front -->|API REST JSON| back
    back --> pg
    back --> files
    back -->|SELECT en vivo| his
    jobs -->|cobertura y territorio| his
    jobs --> pg
```
