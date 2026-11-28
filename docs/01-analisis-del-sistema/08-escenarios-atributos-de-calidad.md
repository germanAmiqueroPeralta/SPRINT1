# Escenarios de atributos de calidad

Solo se incluyen los escenarios que el sistema **cumple** y que se verificaron con pruebas el 28/11/2026. Los resultados completos, con el antes y el después de las mejoras, están en `srs-back/tests/quality/RESULTADOS.md`; la colección de Postman en `tests/quality/postman/`, el script de k6 en `tests/quality/k6/` y las salidas en `tests/quality/resultados/`.

Entorno de medición: laptop Intel Core Ultra 5 225U (14 hilos), 23 GB de RAM, Windows 11, con el backend FastAPI, PostgreSQL 18 y SQL Server (base de prueba de HIS) en la misma máquina. Newman ejecutó **84 comprobaciones, 0 fallidas**.

## EQ-01. Seguridad: un padre intenta ver datos de otro niño

| Elemento | Descripción |
|---|---|
| **Atributo de calidad** | Seguridad |
| **Fuente** | Padre o apoderado autenticado |
| **Estímulo** | Pide el listado de usuarios, el padrón completo, la ficha de un niño ajeno y la auditoría; intenta crear un control CRED y presentar un reclamo sobre un niño que no es su hijo. |
| **Condición** | El padre tiene una sesión válida y su rol (`guardian`) solo tiene los permisos `user.get:me`, `portal.get` y `portal.post`. |
| **Respuesta** | El sistema rechaza cada operación con 403 y no revela datos ni el nombre del otro niño; su portal no muestra niños ajenos. |
| **Medida** | El 100 % de los intentos son rechazados, sin datos sensibles en la respuesta. |
| **Verificación** | Postman/Newman. Resultado: **6/6 intentos rechazados** y el portal no muestra al niño ajeno. |
| **Estado** | Verificado |

## EQ-02. Seguridad: el coordinador intenta una operación del administrador general

| Elemento | Descripción |
|---|---|
| **Atributo de calidad** | Seguridad |
| **Fuente** | Coordinador autenticado |
| **Estímulo** | Intenta crear un usuario, cambiar los permisos de su propio rol, bloquear un dispositivo, eliminar un usuario y sincronizar el territorio con HIS. |
| **Condición** | Su rol (`health_staff`) no tiene los permisos `user.post`, `role.put`, `device.put`, `user.delete` ni `region.post`. |
| **Respuesta** | El sistema responde 403 indicando el permiso que falta y no ejecuta el cambio. |
| **Medida** | El 100 % de las operaciones administrativas son rechazadas para este rol. |
| **Verificación** | Postman/Newman. Resultado: **5/5 operaciones rechazadas**, cada una con el permiso indicado. |
| **Estado** | Verificado |

## EQ-03. Rendimiento y escalabilidad: muchos usuarios concurrentes

| Elemento | Descripción |
|---|---|
| **Atributo de calidad** | Rendimiento y escalabilidad |
| **Fuente** | Usuarios concurrentes: 70 % coordinadores (padrón, catálogo, estadísticas CRED, controles de un niño) y 30 % padres (portal familiar y reclamos), con 1 a 3 s de pausa entre acciones. |
| **Estímulo** | La carga sube por escalones (100, 250, 500 y 1 000 usuarios) y se mantiene en cada uno. |
| **Condición** | Backend con 4 workers (`WEB_CONCURRENCY=4`, como en el `Dockerfile`), pool de PostgreSQL de 15 conexiones por proceso, caché de permisos y estadísticas leídas de la cobertura precalculada. |
| **Respuesta** | El sistema atiende todas las peticiones sin errores. |
| **Medida** | Hasta **1 000 usuarios concurrentes** con p95 < 2 s y errores < 1 %. |
| **Verificación** | k6 (`carga-2000-usuarios.js`). Resultado con 4 workers: p95 de 21 ms (100 usuarios), 25 ms (250), 70 ms (500) y **1 793 ms con 1 000 usuarios**, siempre con 0 % de errores; throughput máximo ~630 req/s. Antes de las mejoras (un solo proceso) el objetivo solo se cumplía con 100 usuarios (~200 req/s). |
| **Estado** | Verificado |

## EQ-04. Disponibilidad: HIS-MINSA no responde

| Elemento | Descripción |
|---|---|
| **Atributo de calidad** | Disponibilidad y tolerancia a fallos |
| **Fuente** | Coordinador o padre |
| **Estímulo** | Consulta a un niño en HIS, el resumen CRED o el portal mientras HIS-MINSA (SQL Server) no responde. |
| **Condición** | Se levantó un backend apuntando a una IP sin servidor (`MSSQL_HOST=10.255.255.1`). |
| **Respuesta** | La primera consulta descubre la caída en 5 s (`login_timeout=5`); desde ahí el *circuit breaker* responde "no disponible" al instante durante 30 s. El resto de SICNA sigue operando. |
| **Medida** | Cada consulta responde en 6 s como máximo y las funciones que no dependen de HIS siguen disponibles. |
| **Verificación** | Postman/Newman (16 comprobaciones). Resultado: consulta directa a HIS 503 en **12 ms**; `/his/summary` 200 con aviso en 13 ms; portal del padre 200 en **~15 ms**; `/his/stats` 200 en 26 ms (lee PostgreSQL); padrón y catálogo 200 en 13 ms. |
| **Estado** | Verificado |

## EQ-05. Integridad: controles CRED inválidos o duplicados

| Elemento | Descripción |
|---|---|
| **Atributo de calidad** | Integridad de datos |
| **Fuente** | Coordinador |
| **Estímulo** | Registra sobre un niño de prueba un control con fecha anterior al nacimiento, uno con fecha futura, uno `completed` sin fecha, uno válido y el mismo control válido otra vez. |
| **Condición** | Funcionamiento normal. |
| **Respuesta** | Los inválidos se rechazan con 400 (`child_control_validate_service.py`); el válido se guarda (201); el repetido se rechaza con 409 por la restricción `UNIQUE (child_id, service_id)`. |
| **Medida** | 0 controles inválidos y 0 duplicados guardados. |
| **Verificación** | Postman/Newman. Resultado: 400, 400, 400, 201 y 409; queda **1** control para esa prestación. |
| **Estado** | Verificado |

## EQ-06. Trazabilidad: todo cambio queda auditado

| Elemento | Descripción |
|---|---|
| **Atributo de calidad** | Trazabilidad |
| **Fuente** | Administrador general y coordinador |
| **Estímulo** | Se da de alta un niño, el administrador modifica su dirección y el coordinador le registra un control. |
| **Condición** | Funcionamiento normal. |
| **Respuesta** | Por cada cambio se crea un registro de auditoría (trigger) con el autor, la acción, la tabla y los valores; la cadena HMAC sigue íntegra. |
| **Medida** | El 100 % de las operaciones sobre las tablas auditadas quedan registradas y la verificación de la cadena es correcta. |
| **Verificación** | Postman/Newman. Resultado: registros `INSERT` del niño, `UPDATE` con el `user_id` del administrador y el valor nuevo, `INSERT` del control con el `user_id` del coordinador, y `GET /audit-logs/verify` con `ok = true`. |
| **Estado** | Verificado |

## EQ-07. Mantenibilidad: capas sin dependencias de framework ni de base de datos

| Elemento | Descripción |
|---|---|
| **Atributo de calidad** | Mantenibilidad |
| **Fuente** | Equipo de desarrollo |
| **Estímulo** | Se agrega o modifica código en cualquiera de los 22 módulos. |
| **Condición** | Cada cambio pasa por el workflow "Pruebas" de GitHub Actions. |
| **Respuesta** | La prueba de arquitectura analiza el código (AST) y falla si `domain/` importa FastAPI, Pydantic, asyncpg, pymssql, repositorios o handlers, o si `services/` importa frameworks, drivers o handlers, o accede a datos sin pasar por un repositorio. |
| **Medida** | 0 violaciones en `domain/` y `services/`. |
| **Verificación** | pytest (`tests/quality/test_s7_mantenibilidad_arquitectura.py`). Resultado: 0 violaciones; la única que había (`his_territory_service.py`) se corrigió moviendo su SQL a `his_territory_repository.py`. |
| **Estado** | Verificado |

## Resumen de escenarios

| Código | Atributo | Qué se comprobó | Herramienta | Estado |
|---|---|---|---|---|
| EQ-01 | Seguridad | Que un padre solo acceda a sus propios hijos (100 % rechazado) | Postman/Newman | Verificado |
| EQ-02 | Seguridad | Que el coordinador no administre la plataforma (100 % rechazado) | Postman/Newman | Verificado |
| EQ-03 | Rendimiento y escalabilidad | 1 000 usuarios concurrentes con p95 < 2 s y 0 % de errores | k6 | Verificado |
| EQ-04 | Disponibilidad | Que una caída de HIS-MINSA no detenga SICNA (503 al instante) | Postman/Newman | Verificado |
| EQ-05 | Integridad | 0 controles CRED inválidos y 0 duplicados | Postman/Newman | Verificado |
| EQ-06 | Trazabilidad | Que todo cambio quede auditado con la cadena HMAC íntegra | Postman/Newman | Verificado |
| EQ-07 | Mantenibilidad | 0 violaciones de dependencias entre capas | pytest | Verificado |
