# Historias de usuario

| ID | Historia de usuario | Actor |
|---|---|---|
| HU01 | Como coordinador, quiero buscar a un padre o a un niño de HIS-MINSA por su DNI o CNV y ver qué prestaciones CRED cumplió, cuáles faltan y cuáles no se cumplieron, para hacerle seguimiento sin digitar de nuevo las atenciones. | Coordinador |
| HU02 | Como coordinador, quiero ver la lista de todos los niños de 0 a 11 años de HIS-MINSA con su nivel de cumplimiento, filtrarla por micro red, establecimiento, edad, nivel o condición al nacer y exportarla a CSV, para priorizar a los niños atrasados. | Coordinador / Administrador general |
| HU03 | Como coordinador, quiero ver los padres y apoderados registrados en HIS-MINSA, con sus hijos y si ya tienen cuenta en SICNA, para invitarlos al portal. | Coordinador |
| HU04 | Como coordinador, quiero registrar a un padre o apoderado y crearle su cuenta del portal, para que pueda consultar a sus hijos. | Coordinador |
| HU05 | Como coordinador, quiero vincular a un padre con sus hijos de HIS-MINSA (indicando el parentesco), corregir ese vínculo o quitarlo, para que el padre vea a sus hijos en el portal. | Coordinador |
| HU06 | Como coordinador, quiero revisar los vínculos padre–hijo pendientes y aprobarlos o rechazarlos, para que ningún padre vea a un niño que no es suyo. | Coordinador |
| HU07 | Como coordinador, quiero consultar, corregir y dar de baja a los niños registrados directamente en SICNA y sus vínculos con los padres, para mantener el padrón al día. | Coordinador |
| HU08 | Como coordinador, quiero registrar y corregir los controles CRED de cada niño de SICNA según los paquetes que le corresponden, para llevar el control de las prestaciones realizadas y pendientes. | Coordinador |
| HU09 | Como padre o apoderado, quiero crear mi cuenta del portal con mi DNI y los datos de uno de mis hijos, para no tener que ir al establecimiento a pedirla. | Padre / apoderado |
| HU10 | Como padre o apoderado, quiero ver a mis hijos y el estado de sus prestaciones CRED en el portal familiar, para saber si están al día. | Padre / apoderado |
| HU11 | Como padre o apoderado, quiero presentar un reclamo sobre la atención de mi hijo y adjuntar evidencias, para que el establecimiento lo revise. | Padre / apoderado |
| HU12 | Como coordinador, quiero revisar y responder los reclamos, para resolver los problemas de atención. | Coordinador |
| HU13 | Como administrador general, quiero gestionar el catálogo de paquetes y prestaciones por edad, para que el seguimiento siga la norma vigente. | Administrador general |
| HU14 | Como administrador general, quiero gestionar micro redes y establecimientos y sincronizarlos con el catálogo de establecimientos de HIS-MINSA, para que el territorio coincida con el de la red de salud. | Administrador general |
| HU15 | Como administrador general, quiero gestionar usuarios, roles y permisos, asignar micro redes al personal y resetear el MFA de un usuario, para organizar quién trabaja dónde y qué puede hacer cada uno. | Administrador general |
| HU16 | Como administrador general, quiero ver un panel general y estadísticas de cobertura CRED por micro red, establecimiento y paquete, y poder recalcularlas, para conocer la situación de la red. | Administrador general |
| HU17 | Como usuario, quiero cambiar mi contraseña, activar la verificación en dos pasos y ver o cerrar mis sesiones abiertas, para proteger mi cuenta. | Todos |
| HU18 | Como administrador general, quiero ver las sesiones y los dispositivos de los usuarios, y poder cerrarlas o bloquearlos, para proteger las cuentas. | Administrador general |
| HU19 | Como administrador general, quiero recibir alertas de riesgo (cuentas o dispositivos compartidos, intentos de fuerza bruta, auditoría alterada) y resolverlas o descartarlas, para reaccionar ante un posible ataque. | Administrador general |
| HU20 | Como administrador general, quiero consultar la auditoría de cambios y verificar que no fue alterada, para saber quién modificó qué información, cuándo y desde dónde. | Administrador general |

## Dónde está implementada cada historia

| Historia | Backend (ruta) | Frontend (vista en `components/dashboard`) |
|---|---|---|
| HU01 | `/his/children/lookup`, `/his/guardians/{id}`, `/his/children/followup` | `admin/tracking-view.tsx` (Seguimiento) |
| HU02 | `/his/children`, `/his/children/export`, `/his/facilities` | `admin/children-view.tsx`, `admin/his-population-view.tsx` |
| HU03 | `/his/guardians` | `admin/guardian-views.tsx`, `admin/his-guardians-view.tsx` |
| HU04 | `/guardians` | `admin/guardian-views.tsx`, `admin/guardian-user-form.tsx` |
| HU05 | `/guardian-his-children` | `admin/his-children.tsx` |
| HU06 | `/guardians/pending-links`, `/approve`, `/reject` | `admin/guardian-views.tsx` (panel de vínculos pendientes) |
| HU07 | `/children`, `/child-guardians` | `admin/children-view.tsx`, `admin/child-form-modal.tsx` |
| HU08 | `/child-controls` | `admin/child-controls-view.tsx` |
| HU09 | `/auth/register` | `app/registro` |
| HU10 | `/portal` | `guardian/portal-views.tsx` (Mis hijos) |
| HU11 | `/portal/claims`, `/portal/claim-evidences` | `guardian/portal-views.tsx` (Mis reclamos) |
| HU12 | `/claims`, `/claim-evidences` | `admin/claims-views.tsx` |
| HU13 | `/care-packages`, `/care-services` | `admin/catalog-views.tsx` |
| HU14 | `/regions`, `/health-facilities`, `/his/territory/sync` | `admin/territory-views.tsx` |
| HU15 | `/users`, `/roles`, `/permissions`, `/user-regions`, `DELETE /users/{id}/mfa` | `admin/users-view.tsx`, `admin/roles-view.tsx`, `admin/permissions-view.tsx` |
| HU16 | `/his/summary`, `/his/stats`, `/his/coverage`, `/his/coverage/refresh` | `admin/dashboard-view.tsx`, `views/stats-view.tsx` |
| HU17 | `/auth/password`, `/auth/mfa/*`, `/auth/sessions` | `change-password-modal.tsx`, `account-security.tsx` |
| HU18 | `/sessions`, `/devices` | `admin/audit-views.tsx` |
| HU19 | `/security-alerts` | `admin/security-views.tsx` |
| HU20 | `/audit-logs`, `/audit-logs/verify` | `admin/audit-views.tsx` |
