# Requisitos funcionales

## Requisitos funcionales

| ID | Requisito funcional |
|---|---|
| RF01 | El sistema debe permitir iniciar y cerrar sesión con usuario y contraseña y, si el usuario tiene activado el MFA, pedir además un código TOTP o un código de recuperación (`/auth/login`, `/auth/login/mfa`, `/auth/logout`). |
| RF02 | El sistema debe bloquear la cuenta tras `LOGIN_MAX_ATTEMPTS` intentos fallidos (5) durante `LOGIN_LOCK_MINUTES` (15) y limitar los intentos de login por IP (`LOGIN_RATE_LIMIT`). |
| RF03 | El sistema debe permitir a cada usuario cambiar su contraseña (pidiendo la actual y aplicando la política de contraseñas), activar o desactivar la verificación en dos pasos y ver o cerrar sus propias sesiones (`/auth/password`, `/auth/mfa/*`, `/auth/sessions`). |
| RF04 | El sistema debe cerrar una sesión tras `SESSION_IDLE_MINUTES` (30) de inactividad y al vencer el token (`JWT_EXPIRE_MINUTES`, 60). |
| RF05 | El sistema debe buscar un niño en HIS-MINSA por su DNI o CNV, o a un padre y sus hijos, y mostrar sus datos y sus atenciones traducidas a prestaciones CRED con su estado (cumplido, no cumplido, falta, próximo o no aplica), según las reglas `his_service_rules` y el rango de edad de cada prestación con una tolerancia de 7 días (`assign_services` en `his_followup_service.py`). |
| RF06 | El sistema debe listar, paginada, la población de niños de HIS-MINSA con su nivel de cumplimiento, con filtros por texto, micro red, establecimiento, edad, nivel y condición al nacer, y exportarla a CSV (`/his/children`, `/his/children/export`). |
| RF07 | El sistema debe listar los padres y apoderados de HIS-MINSA con sus hijos e indicar si ya tienen cuenta en SICNA (`/his/guardians`). |
| RF08 | El sistema debe recalcular periódicamente (cada `HIS_COVERAGE_HOURS`, 24 h por defecto) la cobertura CRED de los niños de HIS y guardarla en PostgreSQL (tablas `his_coverage_*`), mostrar el estado del último cálculo y permitir recalcularla a pedido sin ejecutar dos cálculos a la vez (`/his/coverage`, `/his/coverage/refresh`). |
| RF09 | El sistema debe mostrar un panel general y estadísticas de cumplimiento CRED por micro red, establecimiento, paquete y prestación, a partir de la cobertura precalculada (`/his/summary`, `/his/stats`). |
| RF10 | El sistema debe permitir registrar, consultar, actualizar y desactivar padres o apoderados y, opcionalmente, crearles una cuenta del portal (`/guardians`). |
| RF11 | El sistema debe permitir vincular a un padre con niños de HIS-MINSA (por DNI o CNV, con el parentesco), cambiar el nombre o el parentesco del vínculo y desvincularlo sin borrar nada en HIS (`/guardian-his-children`). |
| RF12 | El sistema debe vincular automáticamente a un padre verificado los hijos que figuren como suyos en las tablas de apoderados de HIS, y no volver a agregar un vínculo que fue rechazado (`guardian_his_child_sync_service.py`, tabla `guardian_his_exclusions`). |
| RF13 | El sistema debe listar los vínculos padre–hijo pendientes de verificación y permitir aprobarlos o rechazarlos (`/guardians/pending-links`). |
| RF14 | El sistema debe permitir consultar, actualizar y desactivar a los niños registrados en SICNA y gestionar sus vínculos con los padres indicando el parentesco (`/children`, `/child-guardians`). |
| RF15 | El sistema debe permitir gestionar paquetes de atención y prestaciones con su rango de edad en días (`/care-packages`, `/care-services`). |
| RF16 | El sistema debe permitir registrar, actualizar y eliminar los controles de cada niño de SICNA con su estado (pendiente, realizado, vencido o no aplica) (`/child-controls`). |
| RF17 | El sistema debe validar que el control corresponda a un niño activo y a una prestación activa, que la fecha de realización esté entre el nacimiento y hoy, que solo un control realizado tenga fecha de realización, que las prestaciones de riesgo solo se registren a recién nacidos en riesgo, y que no exista otro control del mismo niño para la misma prestación (`child_control_validate_service.py`, restricción `UNIQUE (child_id, service_id)`). |
| RF18 | El sistema debe permitir gestionar micro redes y establecimientos, asignar micro redes al personal y sincronizar el territorio con `MAESTRO_HIS_ESTABLECIMIENTO` de HIS-MINSA (`/regions`, `/health-facilities`, `/user-regions`, `/his/territory/sync`). |
| RF19 | El sistema debe permitir gestionar usuarios, roles y los permisos de cada rol, y resetear el MFA de un usuario (`/users`, `/roles`, `/permissions`, `DELETE /users/{id}/mfa`). |
| RF20 | Si el registro público está activo (`PUBLIC_REGISTRATION=true`), el sistema debe permitir que un padre cree su cuenta con su DNI y el DNI o CNV y la fecha de nacimiento de un hijo (`/auth/register`). |
| RF21 | El padre o apoderado debe poder consultar desde el portal solo a sus hijos con vínculo verificado y el estado de sus prestaciones; los vínculos pendientes se muestran enmascarados (`/portal`). |
| RF22 | El padre o apoderado debe poder presentar reclamos sobre sus hijos (como máximo 3 abiertos por niño) y adjuntar hasta 5 evidencias por reclamo (JPG, PNG o PDF de hasta 10 MB, con el tipo detectado por su contenido) (`/portal/claims`, `/portal/claim-evidences`). |
| RF23 | El coordinador debe poder revisar, responder, resolver o rechazar reclamos y descargar sus evidencias, verificando que el archivo no cambió (SHA-256) (`/claims`, `/claim-evidences`). |
| RF24 | El sistema debe registrar cada dispositivo y sesión, y permitir al administrador cerrar sesiones y bloquear dispositivos para una cuenta o para el navegador (`/sessions`, `/devices`). |
| RF25 | El sistema debe detectar actividad de riesgo (dispositivos compartidos, cuentas con muchos dispositivos, fuerza bruta por cuenta o por IP, cadena de auditoría rota), generar alertas y permitir resolverlas o descartarlas (`/security-alerts`). |
| RF26 | El sistema debe registrar en una auditoría todo cambio sobre los datos y los eventos de autenticación (quién, qué, cuándo, desde qué IP y dispositivo), encadenada con HMAC, y permitir verificar su integridad (`/audit-logs`, `/audit-logs/verify`). |

---

## Relación entre historias de usuario y requisitos funcionales

| Historia de usuario | Requisitos funcionales relacionados |
|---|---|
| HU01 Seguimiento CRED desde HIS | RF05 |
| HU02 Población de niños de HIS | RF06, RF08 |
| HU03 Padres de HIS | RF07 |
| HU04 Registrar padres | RF10 |
| HU05 Vincular hijos de HIS | RF11, RF12 |
| HU06 Vínculos pendientes | RF13 |
| HU07 Niños registrados en SICNA | RF14 |
| HU08 Registrar controles CRED | RF16, RF17 |
| HU09 Registro público de padres | RF20, RF12 |
| HU10 Portal familiar | RF01, RF21 |
| HU11 Presentar reclamos | RF22 |
| HU12 Atender reclamos | RF23 |
| HU13 Gestionar catálogo | RF15 |
| HU14 Territorio y sincronización con HIS | RF18 |
| HU15 Usuarios, roles y permisos | RF19 |
| HU16 Panel y estadísticas | RF08, RF09 |
| HU17 Seguridad de la propia cuenta | RF01, RF02, RF03, RF04 |
| HU18 Sesiones y dispositivos | RF24 |
| HU19 Alertas de seguridad | RF25 |
| HU20 Auditoría | RF26 |
