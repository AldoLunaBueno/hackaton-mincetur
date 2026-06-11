# hackaton-mincetur
Proyecto grupal para la hackaton del Mincetur de apoyo al turismo orientado a personas con discapacidad

## Diagrama de secuencia

```mermaid
sequenceDiagram
    autonumber
    actor U as Turista
    participant F as Tótem Físico (NFC/QR)
    participant PWA as Aplicación Web (PWA)
    participant B as Servidor Backend
    participant D as Dashboard Administrador

    Note over U, F: Fase 1: Conexión Inicial (Sin Barreras)
    U->>F: Escanea QR o acerca dispositivo (NFC)
    F-->>U: Redirige a la URL segura de la estación
    U->>PWA: Inicia sesión anónima en navegador
    
    Note over PWA, B: Fase 2: Consumo de Patrimonio
    PWA->>B: Solicita paquete de datos del nodo actual
    B-->>PWA: Retorna audio espacial y metadatos de accesibilidad
    PWA->>U: Reproduce guía descriptiva 
    U->>F: Explora texturas/réplicas hápticas del tótem

    Note over U, B: Fase 3: Telemetría y Co-creación
    U->>PWA: Registra reacción (feedback gestual/botón simple)
    PWA->>B: Envía evento asíncrono (ID estación, timestamp, tipo de interacción)
    
    Note over B, D: Fase 4: Analítica y Grafo de Experiencia
    B->>B: Pondera el evento como peso en la arista del recorrido
    B->>B: Actualiza métricas de fricción cognitiva
    B-)D: Emite actualización de estado (mediante WebSockets)
    D->>D: Renderiza mapas de calor y métricas de accesibilidad en tiempo real
```