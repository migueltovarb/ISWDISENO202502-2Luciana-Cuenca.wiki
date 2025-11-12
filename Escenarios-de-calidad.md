ID: RNF1 | Calidad: Usabilidad | Versión: 1.0
-- | -- | --
Fuente | Usuario final | 
Estímulo | Necesidad de completar tareas sin capacitación previa | 
Artefacto | Interfaz de usuario (web/app) | 
Ambiente | Uso diario en escritorio y móvil | 
Respuesta | Interfaz clara, navegación coherente y retroalimentación visual | 
Medida de Respuesta | 90% de usuarios completan tareas sin asistencia en la primera interacción |

ID: RNF2 | Calidad: Seguridad | Versión: 1.0
-- | -- | --
Fuente | Administrador del sistema / auditoría | 
Estímulo | Intentos de acceso o gestión de credenciales | 
Artefacto | Módulo de autenticación y gestión de usuarios | 
Ambiente | Operación normal y escenarios de acceso externo | 
Respuesta | Contraseñas encriptadas, control de roles y registro de intentos | 
Medida de Respuesta | 100% de contraseñas hashed (bcrypt o similar) y auditoría activa |

ID: RNF3 | Calidad: Escalabilidad | Versión: 1.0
-- | -- | --
Fuente | Administrador / infraestructura | 
Estímulo | Aumento de usuarios concurrentes o carga pico | 
Artefacto | Servidor de aplicación y base de datos | 
Ambiente | Operación normal con alta demanda | 
Respuesta | Escalado horizontal/vertical sin degradación notable del servicio | 
Medida de Respuesta | Mantener < 2s de latencia con hasta 500 usuarios concurrentes |

ID: RNF4 | Calidad: Compatibilidad | Versión: 1.0
-- | -- | --
Fuente | Usuario final con distintos navegadores | 
Estímulo | Acceso desde navegadores modernos (desktop/móvil) | 
Artefacto | Interfaz web (HTML/CSS/JS) | 
Ambiente | Chrome, Firefox, Edge, Safari (últimas 2 versiones) | 
Respuesta | Visualización y funcionamiento correctos en navegadores soportados | 
Medida de Respuesta | 100% de funcionalidades principales operativas en navegadores soportados |

ID: RNF5 | Calidad: Rendimiento | Versión: 1.0
-- | -- | --
Fuente | Usuario / monitoreo del sistema | 
Estímulo | Ejecución de consultas y operaciones frecuentes | 
Artefacto | Base de datos y API del servidor | 
Ambiente | Operación normal y picos de uso | 
Respuesta | Respuestas rápidas, optimización de consultas e índices | 
Medida de Respuesta | Latencia promedio de consulta < 1s; carga inicial < 3s |

ID: RNF6 | Calidad: Mantenibilidad | Versión: 1.0
-- | -- | --
Fuente | Equipo de desarrollo | 
Estímulo | Necesidad de corregir o extender funcionalidades | 
Artefacto | Código fuente y estructura del proyecto | 
Ambiente | Desarrollo y mantenimiento continuo | 
Respuesta | Código modular siguiendo MVC, documentado y testeable | 
Medida de Respuesta | Tiempo promedio de modificación < 2 horas por módulo (estimado) |
