# Nivel 2 · Diagrama de contenedores

> **Proyecto:** SICNA · **Modelo:** C4 · Nivel 2 de 4

---

## 1. Objetivo

Abrir la caja «SICNA» del nivel 1 y mostrar los **contenedores**: las aplicaciones y los almacenes de datos que se ejecutan por separado, su tecnología y cómo se comunican.

| Aspecto | Descripción |
|---|---|
| Pregunta que responde | ¿De qué piezas ejecutables se compone el sistema y con qué tecnología? |
| Audiencia | Arquitectos y desarrolladores |
| Qué es un contenedor | Algo que se ejecuta o guarda datos de forma independiente (no es lo mismo que un contenedor Docker) |
| Nivel anterior | [Nivel 1 · Contexto](nivel-1-contexto.md) |
| Siguiente nivel | [Nivel 3 · Componentes](nivel-3-componentes.md) |

---

## 2. Diagrama

```mermaid
flowchart TB
    AG["👤 Administrador general"]
    AL["👤 Coordinador"]
    PA["👤 Padre / apoderado"]
    NAV["<b>Navegador web</b>"]

    subgraph SICNA["SICNA · límite del sistema"]
        direction TB
        Web["<b>Aplicación web</b><br/><i>[Next.js 16 + React 19 · Node.js]</i><br/>Panel del administrador general,<br/>panel del coordinador y portal familiar.<br/>Server actions, proxy.ts y CSP con nonce"]
        API["<b>API SICNA</b><br/><i>[Python + FastAPI · uvicorn, 4 workers]</i><br/>Monolito modular de 22 módulos:<br/>reglas de negocio, seguridad, permisos<br/>y tareas de fondo"]
        BD[("<b>Base de datos</b><br/><i>[PostgreSQL]</i><br/>Datos del negocio, sesiones,<br/>auditoría con triggers y cadena HMAC,<br/>cobertura HIS precalculada")]
        FS[("<b>Archivos</b><br/><i>[Sistema de archivos · uploads/]</i><br/>Evidencias de reclamos")]
    end

    HIS[("<b>HIS-MINSA</b><br/><i>[Sistema externo · SQL Server]</i>")]

    AG & AL & PA --> NAV
    NAV -->|"Usa<br/>[HTTPS · cookies httpOnly]"| Web
    Web -->|"Llama a la API desde el servidor<br/>[HTTP/JSON · cookie access_token con JWT]"| API
    API -->|"Lee y escribe<br/>[SQL · asyncpg con pool]"| BD
    API -->|"Guarda, lee y borra evidencias<br/>[acceso a disco]"| FS
    API -->|"Consulta en vivo y cálculo periódico<br/>[SQL · pymssql · solo SELECT]"| HIS

    classDef persona fill:#08427b,color:#fff,stroke:#052e56
    classDef cont fill:#438dd5,color:#fff,stroke:#2e6295
    classDef ext fill:#999,color:#fff,stroke:#6b6b6b
    class AG,AL,PA persona
    class Web,API,BD,FS cont
    class HIS,NAV ext
```

> El navegador **nunca** llama directamente a la API: todas las llamadas salen del servidor de Next.js, que es el único que conoce la URL del backend (`API_BACKEND_URL`) y el token de sesión.

---

## 3. Contenedores

| Contenedor | Tecnología | Responsabilidad | Datos que maneja |
|---|---|---|---|
| **Aplicación web** (`srs-front/`) | Next.js 16, React 19, Tailwind 4; se construye con Bun y corre como servidor Node.js (`server.js`, salida *standalone*, puerto 3000) | Tres interfaces, una por rol. Las páginas y las *server actions* (`lib/actions/*`, `"use server"`) llaman a la API con `backend()` de `lib/api/server.ts`. `app/files/claim-evidences/[id]/route.ts` descarga las evidencias reenviando la sesión. `proxy.ts` redirige a `/login` si no hay sesión y fija la CSP con *nonce* (`lib/csp.ts`) en cada respuesta | Ninguno persistente; guarda en cookies `httpOnly` el token de sesión, el del dispositivo y el rol (`lib/cookie-names.ts`, prefijo `__Host-` en producción) |
| **API SICNA** (`srs-back/`) | Python 3.14, FastAPI, uvicorn con `WEB_CONCURRENCY=4` procesos (puerto 8000), asyncpg, pymssql | Expone la API REST bajo `/api` (OpenAPI en `/docs` y `/redoc` fuera de producción), aplica la autenticación, los permisos, las reglas de negocio y el rate limit. Ejecuta las tareas de fondo (sellado de auditoría y cálculo de cobertura) en **un solo** proceso elegido con un *advisory lock* (`src/core/db/leader.py`) | Ninguno propio; cachés en memoria por proceso (permisos 30 s, última sincronización con HIS por padre) |
| **Base de datos** | PostgreSQL (esquema en `src/core/db/sql/init.sql` y migraciones `001`–`012`) | Guarda la información; ejecuta la auditoría (`audit_changes()`) y las reglas de integridad con triggers; sella la auditoría en una cadena HMAC (`seal_audit_log`, `verify_audit_chain`) | Usuarios, roles, permisos, territorio, niños, padres, vínculos (también con niños de HIS), catálogo SISNAT y reglas HIS → prestación (`his_service_rules`), controles, reclamos y evidencias, sesiones, dispositivos, alertas, auditoría y cobertura precalculada (`his_coverage_runs`, `his_coverage_children`, `his_coverage_packages`, `his_coverage_services`) |
| **Archivos** | Sistema de archivos (`UPLOAD_DIR`, por defecto `uploads/`; en Docker `/app/uploads`, único directorio escribible) | Guarda las evidencias de los reclamos (`src/core/storage/file_storage.py`) | JPG, PNG y PDF (tipo comprobado por su firma de bytes) |

| Sistema externo | Tecnología | Uso |
|---|---|---|
| **HIS-MINSA** | Microsoft SQL Server (puerto 1433) | Fuente de pacientes, atenciones y establecimientos. SICNA solo lee |

---

## 4. Relaciones

| Origen | Destino | Descripción | Protocolo |
|---|---|---|---|
| Usuarios | Aplicación web | Usan el sistema desde el navegador | HTTPS (en producción) |
| Aplicación web | API SICNA | Server actions, páginas y el route handler de evidencias llaman a `${API_BACKEND_URL}/api/...`; reenvían la cookie `access_token`, el `User-Agent` y la IP del usuario (`X-Forwarded-For`, `lib/api/forwarded.ts`). Tiempo límite: 30 s (120 s al subir archivos) | HTTP/JSON (multipart al subir evidencias) |
| API SICNA | Base de datos | Lee y escribe datos; en cada conexión fija el contexto de auditoría (`app.user_id`, `app.device_id`, `app.ip_address`, `app.user_agent`) que leen los triggers | SQL sobre TCP con asyncpg; pool por proceso (`DB_POOL_MAX_SIZE`, 15 en el Dockerfile); TLS según `DB_SSLMODE` |
| API SICNA | Archivos | Guarda, lee y borra evidencias | Acceso a disco |
| API SICNA | HIS-MINSA | Lee en vivo los niños y atenciones (ficha del niño, portal, listados) y, en segundo plano, todo el padrón para precalcular la cobertura y sincronizar micro redes y establecimientos | SQL con pymssql: solo `SELECT`/`WITH`, pool de 5 conexiones, `login_timeout=5`, circuit breaker de 30 s, cifrado según `MSSQL_ENCRYPTION` (`require` por defecto) |

---

## 5. Decisiones arquitectónicas reflejadas

| Decisión | Alternativa descartada | Motivo |
|---|---|---|
| Un único backend (monolito modular) | Microservicios | Equipo pequeño y plazo de un ciclo |
| Varios procesos de uvicorn y tareas de fondo en un solo líder (*advisory lock* de PostgreSQL) | Un solo proceso, o un proceso programado aparte | Verificado: hasta 1 000 usuarios concurrentes con p95 < 2 s y 0 % de errores con 4 workers; las tareas de fondo no se duplican |
| Atenciones de HIS leídas en vivo; solo la cobertura se precalcula en PostgreSQL | Copiar las atenciones de HIS a SICNA como controles | HIS-MINSA sigue siendo la fuente de verdad; las estadísticas se responden desde PostgreSQL sin consultar SQL Server |
| Circuit breaker en el acceso a HIS-MINSA | Esperar el tiempo límite en cada petición | Si HIS cae, responde 503 al instante y el resto de SICNA sigue operando |
| Frontend separado del backend (Next.js + API REST) | Páginas generadas por el backend | Cada parte evoluciona por separado |
| Solo el servidor de Next.js llama a la API | Llamar a la API desde el navegador | El token nunca llega a JavaScript del navegador y la API no se expone al público |
| PostgreSQL | Base de datos NoSQL | Los datos son relacionales y se necesitan transacciones, restricciones y triggers |
| JWT en cookie `httpOnly` + sesión en base de datos | JWT en `localStorage` | El token no es accesible desde JavaScript y la sesión se puede revocar o cerrar por inactividad |

---

## 6. Seguridad entre contenedores

| Comunicación | Medida |
|---|---|
| Navegador → aplicación web | HTTPS en producción; cookies `httpOnly`, `SameSite=Lax` y prefijo `__Host-`; CSP con *nonce* por petición (`proxy.ts`, `lib/csp.ts`) |
| Aplicación web → API | Cookie `access_token` con el JWT; en cada petición `AuthMiddleware` verifica el JWT, que la sesión siga activa en la base de datos y la inactividad (`SESSION_IDLE_MINUTES`). La API responde con cabeceras de seguridad (`SecurityHeadersMiddleware`) |
| API → base de datos | Credenciales en variables de entorno (`.env`), que no se suben al repositorio; TLS obligatorio en producción si el servidor no es local |
| API → HIS-MINSA | Credenciales en variables de entorno; solo consultas de lectura (validadas en `sqlserver.py`); cifrado `require` exigido en producción si el servidor no es local |
| API → archivos | Directorio privado (permisos `0700`); el tipo del archivo se valida por su contenido y se guarda su SHA-256, que se verifica antes de entregarlo |
| Contraseñas | Guardadas con Argon2, nunca en texto plano; el secreto de MFA TOTP se guarda cifrado (AES-GCM) |
