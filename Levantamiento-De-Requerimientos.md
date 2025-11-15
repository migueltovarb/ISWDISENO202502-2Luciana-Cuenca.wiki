>## Descripción
----------------------------------------------------------------------------------------------------------------------------------------------
1 | El Sistema de Gestión de Consultas Veterinarias (SGCV) permitirá administrar información de mascotas, dueños, citas, consultas y usuarios.

2 | Contará con un sistema de autenticación (login) que garantizará el acceso seguro según roles.

3 | Permitirá generar reportes y mantener un historial médico de cada mascota.

-----------------------------------------------------------------------------------------------------------------------------------------------

>## Actores del sistema

| ID | Actor | Descripción | Permisos |
|----|--------|--------------|-----------|
| A1 | Administrador | Gestiona usuarios y parámetros del sistema. | Crear, editar y eliminar usuarios, mascotas y consultas. |
| A2 | Veterinario | Atiende consultas, registra diagnósticos y tratamientos. | Crear y actualizar consultas, ver historial de pacientes. |
| A3 | Recepcionista | Gestiona citas, dueños y mascotas. | Crear y actualizar dueños, mascotas y citas. |
| A4 | Dueño (cliente) | Consulta información sobre sus mascotas. | Ver historial y próximas citas. |

-------------------------------------------------------------------------------------------------------------------------------------------------

>## Requerimientos funcionales

### Módulo de Autenticación (Login)

| Nº | Requerimiento funcional | Descripción |
|----|--------------------------|--------------|
| RF1 | Inicio de sesión | Permitir inicio de sesión con usuario y contraseña. |
| RF2 | Validación de credenciales | Verificar credenciales contra la base de datos. |
| RF3 | Cierre de sesión | Permitir cierre de sesión seguro. |
| RF4 | Control de acceso por rol | Restringir funcionalidades según rol. |

### Módulo de Gestión de Usuarios

| Nº | Requerimiento funcional | Descripción |
|----|--------------------------|--------------|
| RF5 | Creación de usuarios | El administrador puede registrar nuevos usuarios. |
| RF6 | Edición y eliminación de usuarios | El administrador puede editar o eliminar usuarios. |
| RF7 | Asignación de roles | Permitir asignar roles (Administrador, Veterinario, Recepcionista). |
| RF8 | Recuperación de contraseña | Permitir recuperación de contraseña por correo (opcional). |

### Módulo de Dueños y Mascotas

| Nº | Requerimiento funcional | Descripción |
|----|--------------------------|--------------|
| RF9 | Registro de dueños | El recepcionista podrá registrar nuevos dueños. |
| RF10 | Registro de mascotas | El recepcionista podrá registrar nuevas mascotas asociadas a un dueño. |
| RF11 | Datos del dueño | Guardar nombre, contacto y dirección del dueño. |
| RF12 | Datos de la mascota | Guardar nombre, especie, raza, edad, peso e historial médico. |
| RF13 | Búsqueda | Permitir buscar mascotas por nombre o por dueño. |

### Módulo de Citas y Consultas

| Nº | Requerimiento funcional | Descripción |
|----|--------------------------|--------------|
| RF14 | Registro de citas | Permitir registrar citas con fecha y hora. |
| RF15 | Registro de consultas | Permitir registrar consultas asociadas a una cita. |
| RF16 | Detalle de la consulta | Agregar diagnóstico, tratamiento y observaciones. |
| RF17 | Historial médico | Almacenar historial de consultas por mascota. |
| RF18 | Modificación de citas | Permitir cancelar o reprogramar citas. |

### Módulo de Reportes

| Nº | Requerimiento funcional | Descripción |
|----|--------------------------|--------------|
| RF19 | Reporte de consultas | Generar reportes de consultas por veterinario. |
| RF20 | Reporte de atención | Generar reportes de mascotas atendidas en un periodo. |
| RF21 | Reporte de citas | Listar citas pendientes o canceladas. |
| RF22 | Exportación de reportes | Permitir exportar reportes a PDF o Excel. |

-----------------------------------------------------------------------------------------------------------------------

>## Requerimientos no funcionales

| Nº | Categoría | Descripción |
|----|------------|-------------|
| RNF1 | Usabilidad | Interfaz intuitiva y fácil de usar. |
| RNF2 | Seguridad | Encriptar contraseñas y controlar roles de usuario. |
| RNF3 | Escalabilidad | Soportar múltiples usuarios simultáneamente. |
| RNF4 | Compatibilidad | Funcionar en navegadores modernos. |
| RNF5 | Rendimiento | Consultas a base de datos rápidas. |
| RNF6 | Mantenibilidad | Seguir patrón MVC y código documentado. |

-----------------------------------------------------------------------------------------------------------------------------

## Módulos principales

| Nº | Módulo | Descripción |
|----|--------|--------------|
| M1 | Login y Roles | Control de acceso y autenticación. |
| M2 | Gestión de Usuarios | Administración de cuentas y roles. |
| M3 | Dueños y Mascotas | Registro y consulta de información médica. |
| M4 | Citas y Consultas | Programación y seguimiento de consultas. |
| M5 | Reportes | Generación y exportación de estadísticas. |

---------------------------------------------------------------------------------------------------------------------------