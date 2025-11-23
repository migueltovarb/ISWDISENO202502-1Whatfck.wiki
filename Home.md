# ISWDISENO202502-1Whatfck Wiki

Bienvenido a la documentación del proyecto "Sistema de Reclamos - Aplicación de Consola".

## Descripción del Proyecto
Una empresa de servicios públicos necesita un sistema de tickets donde los clientes puedan registrar reclamos, y el soporte técnico pueda responder con soluciones y gestionar los estados de los reclamos. El sistema incluye cierre automático de tickets si no hay respuesta del cliente en 3 días.

**IMPORTANTE:** Este proyecto está implementado como aplicación de consola Java pura. Las referencias al frontend (React/Vite) en la documentación son para futuras expansiones, pero actualmente el sistema opera únicamente por línea de comandos.

## Arquitectura Actual
- **Backend:** Java puro con arquitectura MVC
- **Base de Datos:** MongoDB (dockerizada)
- **Interfaz:** Consola de comandos
- **API REST:** Disponible para testing con Postman
- **Frontend:** No implementado (referencias para futuro desarrollo)

## Contenido de la Documentación

- [1. Tabla de Requerimientos](1.-Tabla-de-Requerimientos.md) - Requerimientos funcionales y no funcionales para clientes, soporte y administradores.
- [2. Escenario de Calidad](2.-Esenario-de-Calidad.md) - Escenarios para atributos de calidad.
- [3. User Story Map](3.-User-Story-Map.md) - Historias de usuario organizadas por epics para diferentes roles.
- [4. Diagrama de Contexto](4.-Diagrama-de-Contexto.md) - Interacciones del sistema con actores externos (cliente, soporte, administrador, empresa, email).
- [5. Diagrama de Clases](5.-Diagrama-de-Clases.md) - Modelo de clases del dominio con herencia (Usuario, Cliente, Soporte, Administrador, Reclamo, Respuesta, Notificacion).
- [6. Diagrama de Vista de Desarrollo](6.-Diagrama-de-vista-de-desarrollo.md) - Arquitectura en capas.
- [7. Diagrama de Componentes](7.-Diagrama-de-Componentes.md) - Componentes principales del sistema, incluyendo módulos de soporte y administración.

Esta documentación representa el avance inicial para el curso de Diseño de Software, con un modelo de tickets completo y ajustado a los roles actuales del sistema, permitiendo registrar, gestionar y notificar reclamos de manera organizada y eficiente.
