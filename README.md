# SICNA · Sistema de Control del Niño

## Integrantes

- *(completar)*

## Descripción

SICNA es un sistema web para que una red de salud haga el **seguimiento del control de crecimiento y desarrollo (CRED)** de los niños de su jurisdicción. Organiza el catálogo de paquetes y prestaciones de atención por edad (catálogo SISNAT), registra los controles de cada niño y ofrece a los padres un **portal familiar** donde ven el avance de sus hijos y pueden presentar reclamos con evidencias.

Además, SICNA se **integra con HIS-MINSA**, la base de datos SQL Server de la red de salud, en **solo lectura**:
- lee las atenciones de los niños y las asigna a las prestaciones del catálogo para mostrar su seguimiento CRED;
- precalcula la **cobertura CRED** de toda la población en PostgreSQL para las estadísticas;
- sincroniza el **territorio** (micro redes y establecimientos);
- confirma los vínculos entre padres e hijos.

## Usuarios

| Usuario | Rol | Qué hace |
|---|---|---|
| **Administrador general** | `admin` | Acceso total: usuarios, roles y permisos, catálogo, territorio, población de HIS, estadísticas, seguridad (sesiones, dispositivos, alertas) y auditoría |
| **Coordinador** | `health_staff` | Seguimiento CRED, padres, niños, controles y reclamos |
| **Padre / apoderado** | `guardian` | Portal familiar: consulta a sus hijos (registrados en SICNA o en HIS) y presenta reclamos con evidencias |

## Caso de estudio

Red de salud con micro redes y establecimientos (centros y puestos de salud) que atienden a niños de 0 a 11 años. Los establecimientos registran sus atenciones en HIS-MINSA. SICNA las lee para mostrar el avance CRED de cada niño, el coordinador completa la información y los padres la consultan desde el portal.

## Repositorios

| Parte | Repositorio |
|---|---|
| Backend (incluye las pruebas de calidad y su informe en `tests/quality/RESULTADOS.md`) | [GERMAN_BACK](https://github.com/germanAmiqueroPeralta/GERMAN_BACK) |
| Frontend | [GERMAN_FRONT](https://github.com/germanAmiqueroPeralta/GERMAN_FRONT) |

## Curso

Arquitectura de Software

## Presentación

📊 [Ver la presentación de SICNA (Google Slides)](https://docs.google.com/presentation/d/1gAM5p2Ky8-unwpY0YS4lJdHS1bbBbJMW/edit?usp=drive_link&ouid=117345692440675930542&rtpof=true&sd=true)

## Tecnologías

| Parte | Tecnología |
|---|---|
| Frontend | Next.js 16 + React 19 + Tailwind 4, con Bun (`srs-front/`) |
| Backend | Python + FastAPI, uvicorn con varios procesos (`srs-back/`) |
| Base de datos | PostgreSQL: datos, sesiones, auditoría con triggers y cobertura CRED precalculada |
| Integración | HIS-MINSA (SQL Server, solo lectura) mediante `pymssql` |
| Archivos | Almacenamiento local (`uploads/`) para las evidencias de reclamos |
| API | REST documentada con OpenAPI/Swagger (`/docs`, `/redoc`) |
| Seguridad | OWASP ASVS 5.0 nivel 2: sesiones en BD, MFA TOTP, Argon2, permisos por rol, auditoría con cadena HMAC, CSP |
| Pruebas | pytest (backend), `bun test` (frontend), Postman/Newman y k6 (escenarios de calidad) |
| CI/CD | GitHub Actions: pruebas, lint y auditoría de dependencias en cada cambio. Docker para el despliegue |

---

## Índice del informe

### 1. Análisis del sistema
1. [Actores](docs/01-analisis-del-sistema/01-actores.md)
2. [Historias de usuario](docs/01-analisis-del-sistema/02-historias-de-usuario.md)
3. [Requisitos funcionales](docs/01-analisis-del-sistema/03-requisitos-funcionales.md)
4. [Atributos de calidad](docs/01-analisis-del-sistema/04-atributos-de-calidad.md)
5. [Restricciones](docs/01-analisis-del-sistema/05-restricciones.md)
6. [Drivers arquitectónicos](docs/01-analisis-del-sistema/06-drivers-arquitectonicos.md)
7. [Decisiones arquitectónicas](docs/01-analisis-del-sistema/07-decisiones-arquitectonicas.md)
8. [Escenarios de atributos de calidad](docs/01-analisis-del-sistema/08-escenarios-atributos-de-calidad.md)

### 2. Arquitectura de software
1. [Arquitectura inicial](docs/02-arquitectura-de-software/01-arquitectura-inicial.md)
2. [Estilo arquitectónico](docs/02-arquitectura-de-software/02-estilo-arquitectonico.md)
3. [Patrón arquitectónico](docs/02-arquitectura-de-software/03-patron-arquitectonico.md)
4. [Componentes arquitectónicos](docs/02-arquitectura-de-software/04-componentes-arquitectonicos.md)

### 3. Diseño de software
1. [Diseño interno de módulos](docs/03-diseno-de-software/01-diseno-interno-de-modulos.md)
2. [Patrones de diseño](docs/03-diseno-de-software/02-patrones-de-diseno.md)
3. [Principios de diseño (SOLID)](docs/03-diseno-de-software/03-principios-de-diseno.md)

### 4. Modelo C4
1. [Nivel 1 · Contexto](docs/04-modelo-c4/nivel-1-contexto.md)
2. [Nivel 2 · Contenedores](docs/04-modelo-c4/nivel-2-contenedores.md)
3. [Nivel 3 · Componentes](docs/04-modelo-c4/nivel-3-componentes.md)
4. [Nivel 4 · Código](docs/04-modelo-c4/nivel-4-codigo.md)

---

## Resumen de la arquitectura

| Pregunta | Respuesta |
|---|---|
| **Estilo arquitectónico** | Monolito modular + capas |
| **Patrón arquitectónico** | Clean Architecture |
| **Módulos del backend** | 22, todos implementados |
| **Usuarios** | 3: administrador general, coordinador y padre o apoderado |
| **Sistema externo** | HIS-MINSA (SQL Server de la red de salud, solo lectura) |
| **Capas de cada módulo** | Dominio (`domain/`), Aplicación (`services/`), Infraestructura (`repositories/`) y Presentación (`handlers/` + rutas) |

## Atributos de calidad verificados

Cada escenario se probó contra el sistema en funcionamiento. El detalle está en los [escenarios de atributos de calidad](docs/01-analisis-del-sistema/08-escenarios-atributos-de-calidad.md).

| Atributo | Qué se comprobó | Herramienta | Resultado |
|---|---|---|---|
| Seguridad | Un padre solo accede a sus propios hijos | Postman/Newman | 100 % de intentos ajenos rechazados (403) |
| Seguridad | El coordinador no administra la plataforma | Postman/Newman | 100 % rechazado, indicando el permiso que falta |
| Rendimiento | Usuarios concurrentes con p95 < 2 s y errores < 1 % | k6 | Cumple hasta **1 000** usuarios (antes de las mejoras, 100) |
| Disponibilidad | HIS-MINSA no responde | Postman/Newman | SICNA sigue operando; HIS responde 503 al instante (*circuit breaker*) |
| Integridad | Controles CRED con fechas imposibles o duplicados | Postman/Newman | 0 controles inválidos y 0 duplicados |
| Trazabilidad | Todo cambio queda auditado | Postman/Newman | 100 % con autor, acción y valores; cadena HMAC íntegra |
| Mantenibilidad | Las capas no dependen del framework ni de la BD | pytest (en CI) | 0 violaciones en `domain/` y `services/` |

> Los diagramas están escritos en **Mermaid**. Se ven directamente en GitHub y en VS Code (con la extensión *Markdown Preview Mermaid Support*).
