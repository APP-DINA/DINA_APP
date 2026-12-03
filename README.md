# DINA: Gestión y Reserva Dinámica de Salas e Infraestructura de Capacitación

## Integrantes del equipo

**1. Exequiel Guzmán**

**2. Víctor Godoy**


## Explicación del caso planteado
Hoy las salas y laboratorios de la sede se piden de palabra: presencialmente, por llamadas o por mensajes informales. Las reservas se anotan en cuadernos o planillas, y no hay un lugar único donde ver qué sala está libre.

Esto provoca dos actividades en la misma sala, salas reservadas de más y docentes recorriendo la sede buscando un espacio libre.


## Explicación de la solución propuesta
**DINA** es una aplicación Android que permite ver la disponibilidad y reservar salas por bloques de 1 hora. El administrador aprueba o rechaza cada solicitud. La app se conecta a un microservicio propio (Spring Boot) en AWS, que evita que dos personas reserven el mismo bloque.

### Diagrama
```mermaid
flowchart LR
    APP["App DINA<br/>(Android)"] -- "Reservas, chat y avisos" --> API["Microservicio<br/>Spring Boot · AWS"]
    API --> DB[("Base de datos")]
    APP -- "Feriados de Chile" --> EXT["API Nager.Date"]
```

### Flujo de navegación
```mermaid
flowchart TB
    L["Login"] --> TAB

    subgraph TAB["Barra inferior"]
        direction LR
        I["Inicio"]
        R["Reservar"]
        C["Chat"]
        A["Avisos"]
        M["Menú"]
    end

    I --> S["Detalle de la solicitud"]
    R --> R2["Solicitar espacio"]
    C --> CV["Conversación"]
    M --> AE["Agregar espacio (admin)"]
```

### Flujo de una reserva
```mermaid
flowchart LR
    A["Elegir espacio,<br/>día y bloques"] --> B["Solicitar"]
    B --> C{"Administrador<br/>revisa"}
    C -->|Aprueba| D["Reserva confirmada<br/>+ chat + recordatorio"]
    C -->|Rechaza| E["Solicitud rechazada"]
```

### Capturas de pantalla
| Login | Inicio | Reservar |
|:---:|:---:|:---:|
| <img src="capturas/app/login.png" width="220"> | <img src="capturas/app/inicio.png" width="220"> | <img src="capturas/app/reservar.png" width="220"> |

| Solicitar espacio | Detalle de la solicitud | Conversacion |
|:---:|:---:|:---:|
| <img src="capturas/app/solicitar-espacio.png" width="220"> | <img src="capturas/app/detalle-solicitud.png" width="220"> | <img src="capturas/app/conversacion.png" width="220"> |

| Avisos | Menú | Agregar espacio |
|:---:|:---:|:---:|
| <img src="capturas/app/avisos.png" width="220"> | <img src="capturas/app/menu.png" width="220"> | <img src="capturas/app/agregar-espacio.png" width="220"> |
