# Nivel 1 · Diagrama de contexto del sistema

> **Proyecto:** SICNA · **Modelo:** C4 · Nivel 1 de 4

---

## 1. Objetivo

Mostrar **SICNA como una sola caja**: quiénes lo usan y con qué sistemas externos se comunica.

| Aspecto | Descripción |
|---|---|
| Pregunta que responde | ¿Qué es el sistema, quién lo usa y con quién se integra? |
| Audiencia | Todos: red de salud, docentes, equipo de desarrollo |
| Qué **no** muestra | Tecnologías, servidores ni módulos internos |
| Siguiente nivel | [Nivel 2 · Contenedores](nivel-2-contenedores.md) |

---

## 2. Diagrama

```mermaid
flowchart TB
    AG["👤 <b>Administrador general</b><br/><i>[Persona]</i><br/>Acceso total: usuarios, permisos,<br/>catálogo, territorio, seguridad<br/>y auditoría"]
    AL["👤 <b>Coordinador</b><br/><i>[Persona]</i><br/>Registra niños, padres<br/>y controles; consulta HIS-MINSA;<br/>atiende reclamos"]
    PA["👤 <b>Padre / apoderado</b><br/><i>[Persona]</i><br/>Consulta a sus hijos<br/>y presenta reclamos"]

    SICNA["<b>SICNA</b><br/><i>[Sistema de software]</i><br/>Sistema de Control del Niño:<br/>seguimiento CRED de los niños<br/>de la red de salud y portal familiar"]

    HIS[("<b>HIS-MINSA</b><br/><i>[Sistema externo · SQL Server]</i><br/>Pacientes, atenciones y<br/>establecimientos registrados<br/>por la red de salud")]

    AG -->|"Administra la plataforma,<br/>el territorio y la seguridad"| SICNA
    AL -->|"Registra niños, vínculos<br/>y controles; responde reclamos"| SICNA
    PA -->|"Consulta controles<br/>y presenta reclamos"| SICNA
    SICNA -->|"Lee niños, atenciones,<br/>establecimientos y apoderados<br/>[SQL · solo lectura]"| HIS

    classDef persona fill:#08427b,color:#fff,stroke:#052e56
    classDef sistema fill:#1168bd,color:#fff,stroke:#0b4884
    classDef externo fill:#999,color:#fff,stroke:#6b6b6b
    class AG,AL,PA persona
    class SICNA sistema
    class HIS externo
```

---

## 3. Personas (usuarios)

| Persona | Rol | Qué hace en el sistema |
|---|---|---|
| **Administrador general** | `admin` | Tiene todos los permisos. Gestiona usuarios, roles, permisos, micro redes, establecimientos y el catálogo SISNAT; sincroniza el territorio (micro redes y establecimientos) desde HIS-MINSA; revisa la auditoría y verifica su integridad, las sesiones, los dispositivos y las alertas de seguridad |
| **Coordinador** | `health_staff` | Coordinador de un establecimiento o micro red. Registra niños y padres, los vincula (también con niños que solo existen en HIS-MINSA), registra y corrige controles CRED, consulta los niños, apoderados y estadísticas de cobertura de HIS-MINSA y responde los reclamos. No administra la plataforma |
| **Padre / apoderado** | `guardian` | Usa el portal familiar para ver a sus hijos (registrados en SICNA o en HIS-MINSA) y sus controles, vincular a un hijo y presentar reclamos con evidencias. Puede crear su cuenta solo si está activo el registro público (`PUBLIC_REGISTRATION=true`) |

---

## 4. Sistemas

| Sistema | Tipo | Responsabilidad | Quién lo construye |
|---|---|---|---|
| **SICNA** | Sistema en alcance | Seguimiento de los controles CRED, cobertura por establecimiento y portal familiar | El equipo del proyecto |
| **HIS-MINSA** | Sistema externo (base de datos SQL Server de la red de salud) | Guardar los pacientes (`MAESTRO_PACIENTE`), las atenciones (`NOMINAL_TRAMA_NUEVO`), los establecimientos (`MAESTRO_HIS_ESTABLECIMIENTO`) y sus catálogos (`MAESTRO_HIS_CIE_CPMS`, `MAESTRO_HIS_DOSIS`); en la base de prueba, también los apoderados (`MAESTRO_APODERADO`, `PACIENTE_APODERADO`) | MINSA / red de salud |

---

## 5. Relaciones

| Origen | Destino | Descripción | Protocolo |
|---|---|---|---|
| Administrador general | SICNA | Administra la plataforma, el territorio y la seguridad | — |
| Coordinador | SICNA | Registra la atención de los niños y consulta HIS-MINSA a través de SICNA | — |
| Padre / apoderado | SICNA | Consulta y reclama | — |
| SICNA | HIS-MINSA | Lee en vivo los niños y sus atenciones para el seguimiento CRED, y de forma periódica para calcular la cobertura y sincronizar el territorio | SQL de solo lectura (SQL Server) |

> En el nivel 1 no se indica el protocolo entre personas y sistema: eso se detalla en el nivel 2.

---

## 6. Decisiones y supuestos

| # | Decisión o supuesto | Motivo |
|---|---|---|
| 1 | SICNA **solo lee** HIS-MINSA; nunca escribe en ella. El acceso rechaza cualquier consulta que no sea `SELECT`/`WITH` (`src/core/db/sqlserver.py`) | Es un sistema del MINSA y de la red de salud |
| 2 | Las credenciales de HIS-MINSA (`MSSQL_USER`, `MSSQL_PASSWORD`) están solo en el servidor | No se exponen al navegador |
| 3 | Si HIS-MINSA no responde, SICNA sigue funcionando: las consultas a HIS responden 503 al instante (circuit breaker de 30 s) y el resto del sistema y el portal siguen operando | Disponibilidad verificada en las pruebas de calidad |
| 4 | Las atenciones de HIS-MINSA no se copian como controles: se leen en vivo y se traducen a prestaciones del catálogo; solo la **cobertura** se precalcula y se guarda en SICNA | Una sola fuente de verdad para las atenciones; las estadísticas responden al instante |
| 5 | Los padres solo ven información de sus propios hijos | Protección de datos de menores (Ley N.° 29733); verificado: 100 % de accesos ajenos rechazados (403) |

### Notas sobre HIS-MINSA

| Tema | Detalle |
|---|---|
| Base configurada | Se elige con `MSSQL_DB` (por defecto `BDHIS_MINSA`); para pruebas se usa una copia (`BDHIS_PRUEBA`) |
| Tablas de apoderados | El HIS-MINSA real no tiene padres; la base de prueba sí. SICNA comprueba si existen `MAESTRO_APODERADO` y `PACIENTE_APODERADO`; si no existen, el vínculo padre ↔ hijo se registra y verifica solo en SICNA (módulo `guardian_his_child`) |
