# RescueSync

Plataforma distribuida para coordinar la respuesta ante emergencias y desastres naturales.

Proyecto integrador grupal de **Desarrollo de Software en Sistemas Distribuidos (DSSD)**, Facultad de Informática, Universidad Nacional de La Plata (UNLP) — 2026.

## ¿Qué problema resuelve?

RescueSync conecta a municipios, centros coordinadores regionales y organizaciones no gubernamentales (ONG). El sistema permite registrar emergencias, definir necesidades, recibir ofertas de ayuda y adjudicar los recursos disponibles.

El proyecto separa la gestión de los datos, la interfaz de usuario, la orquestación de procesos y el inventario nacional en componentes con responsabilidades independientes.

## Arquitectura

```mermaid
flowchart TB
    U["Municipios · Coordinadores · ONG · Auditores"] --> W["Aplicación web · React / Vite"]
    W --> B["Backend · Node.js / Express"]
    B <--> P[("PostgreSQL local")]
    B <-->|"API REST"| BPM["Bonita BPM · Orquestador"]
    BPM <-->|"Servicios REST"| SN["Sistema Nacional · Node.js / Express"]
    SN <--> N[("PostgreSQL nacional")]
    B -.->|"Consulta de inventario"| SN
```

- **Aplicación web:** pantallas y operaciones según el perfil del usuario.
- **Backend:** lógica de negocio, sesiones, persistencia y comunicación con Bonita.
- **Bonita BPM:** modelado del proceso, tareas humanas, decisiones, temporizadores y conexiones con servicios.
- **Sistema Nacional:** catálogo e inventario de recursos, validación de ofertas, compromiso y liberación de stock.

## Funcionalidades

- Registro de emergencias y publicación de convocatorias.
- Gestión de lotes de necesidades y ofertas de ayuda.
- Validación de recursos y competencias de las organizaciones.
- Adjudicación de ofertas, reserva transaccional de recursos y cierre de operaciones.
- Seguimiento de estados y notificaciones.

Uno de los desafíos técnicos del proyecto fue evitar la sobreasignación de recursos ante operaciones concurrentes, utilizando transacciones y mecanismos de idempotencia en el Sistema Nacional.

## Tecnologías

| Componente | Stack |
|---|---|
| Frontend | React, Vite |
| Backend | Node.js, Express |
| Persistencia | PostgreSQL |
| Orquestación | Bonita BPM, BPMN |
| Integración | APIs REST |
| Entorno | Docker, Docker Compose |

## Repositorios y estructura

- [Aplicación web y backend](./rescuesync/web-app)
- [Sistema Nacional](./rescuesync/sistema-nacional)
- [Documentación técnica](./rescuesync/docs)
- [Repositorio del proceso en Bonita BPM](https://github.com/aguszappia/TrabajoIntegradorDSSDBonita)

## Alcance

RescueSync es un proyecto académico colaborativo; no es un sistema oficial de respuesta a emergencias ni una plataforma de producción. Para una ejecución local, consultar la documentación técnica de cada componente y configurar las credenciales mediante variables de entorno, sin compartirlas en el repositorio.
