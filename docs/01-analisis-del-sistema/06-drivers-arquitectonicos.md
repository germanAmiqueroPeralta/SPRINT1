# Drivers arquitectónicos

Los **drivers arquitectónicos** son los requisitos que más influyen en la forma del sistema.

| ID | Driver arquitectónico | Origen | ¿Por qué influye en la arquitectura? |
|---|---|---|---|
| DA01 | Proteger los datos de menores y controlar quién accede a qué, con tres roles (administrador general, coordinador y padre). | AC01, AC02 – Seguridad; RC04 | Obliga a tener autenticación con MFA, sesiones revocables guardadas en la base de datos, permisos por operación (no solo por rol) y aislamiento de datos en el portal familiar por vínculo verificado. |
| DA02 | Registrar quién hizo cada cambio y poder demostrar que la auditoría no fue alterada. | AC06 – Trazabilidad | El contexto (usuario, IP, dispositivo) debe llegar hasta la base de datos para que los triggers lo registren, y los registros deben encadenarse con HMAC. |
| DA03 | Evitar controles CRED inválidos o duplicados y evidencias no permitidas. | AC05 – Integridad; RF17; RC08 | Exige validar las reglas en el servicio del módulo y reforzarlas en la base de datos (restricciones y triggers). |
| DA04 | Integrarse con HIS-MINSA en modo de solo lectura y traducir sus atenciones a prestaciones CRED. | RC05; RF05 | El acceso a SQL Server debe concentrarse en un solo punto que solo permita `SELECT`, y las consultas deben quedar en repositorios del módulo `his` para que la estructura de HIS no se filtre al resto del negocio. |
| DA05 | Seguir funcionando si HIS-MINSA no responde. | AC04 – Disponibilidad; RC06 | La conexión a HIS necesita tiempo límite y un *circuit breaker*; lo que se consulta con frecuencia (estadísticas, cobertura) no debe leerse en vivo de HIS, sino de datos precalculados en PostgreSQL. |
| DA06 | Atender a muchos usuarios a la vez sin que las consultas pesadas a HIS los bloqueen. | AC03 – Rendimiento y escalabilidad | Lleva a ejecutar varios procesos del backend, a un pool de conexiones configurable, a cachear los permisos, a precalcular la cobertura en segundo plano y a limitar cuántas veces el portal consulta HIS. Con varios procesos, las tareas de fondo deben correr en uno solo. |
| DA07 | Poder cambiar reglas o tecnologías sin romper otros módulos. | AC07 – Mantenibilidad | Influye en la separación por módulos y por capas, y en la regla de que `domain/` y `services/` no dependan de frameworks ni de drivers. |
| DA08 | Usar una API REST entre frontend y backend. | RC02 – API REST | Limita la forma de comunicación entre las partes del sistema. |
| DA09 | Ser simple de desplegar y de verificar con un equipo pequeño. | RC09, RC10, RC11 | Favorece un único backend desplegable en una imagen Docker, en lugar de muchos servicios separados, y pruebas automáticas en cada cambio (GitHub Actions). |
