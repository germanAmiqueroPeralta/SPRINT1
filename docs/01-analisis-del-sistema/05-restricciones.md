# Restricciones

Restricciones que condicionan las decisiones de diseño y de arquitectura del sistema.

| ID | Restricción | Descripción |
|---|---|---|
| RC01 | **Aplicación web** | El sistema debe usarse desde un navegador web, en computadora y en celular. |
| RC02 | **API REST** | La comunicación entre el frontend y el backend debe hacerse mediante una API REST con JSON, bajo el prefijo `/api`. En desarrollo la API se documenta con OpenAPI/Swagger (`/docs`, `/redoc`); en producción esa documentación se apaga. |
| RC03 | **Tecnologías definidas** | El backend se desarrolla en Python con FastAPI, el frontend en Next.js 16 con React 19 y Tailwind 4 (con Bun), y la base de datos del sistema es PostgreSQL. |
| RC04 | **Protección de datos personales** | Se manejan datos de menores de edad (nombre, DNI o CNV, fecha de nacimiento, condición al nacer, atenciones) y de sus padres. Deben protegerse conforme a la Ley N.° 29733, Ley de Protección de Datos Personales del Perú. El sistema toma como referencia OWASP ASVS 5.0 nivel 2 (`srs-back/ASVS.md`). |
| RC05 | **HIS-MINSA de solo lectura** | SICNA solo tiene acceso de **lectura** a la base SQL Server de HIS-MINSA, con un usuario de solo lectura. No puede modificarla y debe adaptarse a su estructura (tablas `MAESTRO_*`, `PACIENTE_APODERADO`, `NOMINAL_TRAMA_NUEVO`, y sus códigos de prestación y de establecimiento). Las credenciales solo pueden estar en el servidor (`MSSQL_*` en el `.env`) y la conexión debe ir cifrada (`MSSQL_ENCRYPTION=require`). |
| RC06 | **Disponibilidad de HIS no garantizada** | HIS-MINSA pertenece a la red de salud y puede no responder. SICNA no puede depender de él para funcionar: las funciones que no son de HIS deben seguir operando. |
| RC07 | **Catálogo normativo** | Los paquetes y prestaciones deben seguir la norma CRED (rangos de edad en días, grupos de prestaciones y paquetes solo para recién nacidos en riesgo). |
| RC08 | **Evidencias limitadas** | Las evidencias de un reclamo solo pueden ser JPG, PNG o PDF, de hasta 10 MB cada una y como máximo 5 por reclamo. |
| RC09 | **Equipo y plazo académicos** | El equipo es pequeño y el plazo es un ciclo académico, por lo que se necesita una solución simple de desplegar y de mantener. |
| RC10 | **Control de versiones e integración continua** | El código fuente se gestiona con Git. Cada cambio debe pasar las pruebas automáticas y la auditoría de dependencias en GitHub Actions. |
| RC11 | **Despliegue en contenedores** | El backend y el frontend se despliegan como imágenes Docker (un `Dockerfile` en cada uno), en Linux. |
