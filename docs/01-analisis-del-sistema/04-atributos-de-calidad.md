# Atributos de calidad

Solo se listan los atributos de calidad que el sistema **cumple** y que se verificaron con pruebas. El detalle de cada escenario (fuente, estímulo, condición, respuesta, medida y resultado) está en [08-escenarios-atributos-de-calidad.md](08-escenarios-atributos-de-calidad.md) y el informe completo de las mediciones en `srs-back/tests/quality/RESULTADOS.md` (28/11/2026).

| ID | Atributo de calidad | Escenario de calidad | Medida cumplida | Herramienta | Estado |
|---|---|---|---|---|---|
| AC01 | **Seguridad** | Un padre autenticado solo accede a sus propios hijos: no puede ver el padrón, la ficha de un niño ajeno, los usuarios ni la auditoría, ni registrar controles o reclamos sobre un niño que no es suyo. | 100 % de los intentos rechazados (403), sin revelar datos ni el nombre del otro niño (6/6). | Postman/Newman | Verificado |
| AC02 | **Seguridad** | El coordinador no administra la plataforma: no puede crear ni eliminar usuarios, cambiar los permisos de un rol, bloquear dispositivos ni sincronizar el territorio. | 100 % de las operaciones rechazadas (403) indicando el permiso que falta (5/5). | Postman/Newman | Verificado |
| AC03 | **Rendimiento y escalabilidad** | Muchos coordinadores y padres usan el sistema al mismo tiempo (70 % coordinadores, 30 % padres). | Hasta **1 000 usuarios concurrentes** con p95 < 2 s (1 793 ms) y 0 % de errores, con 4 workers (~630 req/s). Antes de las mejoras solo se cumplía con 100. | k6 | Verificado |
| AC04 | **Disponibilidad** | HIS-MINSA (SQL Server) no responde. | SICNA sigue operando: las consultas a HIS responden 503 al instante (12 ms) gracias al *circuit breaker*, el portal carga en ~15 ms y el padrón, el catálogo y las estadísticas siguen respondiendo. | Postman/Newman | Verificado |
| AC05 | **Integridad de datos** | Se intenta registrar controles CRED inválidos o duplicados. | 0 controles inválidos (400) y 0 duplicados (409, restricción `UNIQUE (child_id, service_id)`). | Postman/Newman | Verificado |
| AC06 | **Trazabilidad** | Se crea o modifica un niño o un control CRED. | El 100 % de los cambios queda en la auditoría con autor, acción y valores; la cadena HMAC está íntegra (`/audit-logs/verify` devuelve `ok = true`). | Postman/Newman | Verificado |
| AC07 | **Mantenibilidad** | Las capas `domain/` y `services/` de los 22 módulos no dependen de frameworks, drivers de base de datos ni handlers. | 0 violaciones (prueba de arquitectura `test_s7_mantenibilidad_arquitectura.py`, que corre en GitHub Actions). | pytest | Verificado |

Normativa asociada a la seguridad: los datos personales y de salud de los niños se protegen conforme a la Ley N.° 29733 y el sistema sigue OWASP ASVS 5.0 nivel 2 (`srs-back/ASVS.md`).
