# Taller Polimorfismo y Diseño - Notificaciones Universidad

Este repositorio contiene el desarrollo del taller sobre polimorfismo y diseño para un sistema de **Notificaciones Universitarias**. El proyecto implementa una arquitectura desacoplada basada en la abstracción de notificaciones y canales de envío, permitiendo una fácil extensión y mantenimiento del software.

## 📋 Descripción del Proyecto

El sistema está diseñado para gestionar distintos tipos de notificaciones universitarias (calificaciones, pagos, inscripciones a eventos, etc.) y enviarlas a través de múltiples canales de comunicación (Correo Electrónico, SMS, Notificaciones Móviles), aplicando principios de diseño orientado a objetos y polimorfismo para desacoplar el tipo de mensaje del medio por el cual se transmite.

---

## 📐 Diagrama de Clases (UML)

A continuación se presenta el diagrama de clases diseñado para el taller.

### Imagen del Diagrama de Clases (Manuscrito)
![Diagrama de Clases](diagrama_clases.jpg)

### Representación Interactiva en Mermaid
Para una mejor visualización y lectura de la estructura del sistema, se incluye la representación interactiva del diagrama de clases en Mermaid:

```mermaid
classDiagram
    direction TB

    %% Relaciones de Notificación y Estado
    Notificacion --> Estado : tiene
    
    %% Herencia de Notificaciones
    Notificacion <|-- NotifCalificaciones
    Notificacion <|-- NotifPago
    Notificacion <|-- NotifBecados
    Notificacion <|-- NotifSuspencionEvento

    %% Interfaz CanalEnvio y sus Implementaciones
    CanalEnvio <|.. CanalEmail : implementa
    CanalEnvio <|.. CanalSMS : implementa
    CanalEnvio <|.. CanalMovil : implementa

    %% Relación del Servicio con los Canales
    NotificacionService --> CanalEnvio : utiliza

    class Estado {
        <<enumeration>>
        PENDIENTE
        ENVIADO
        FALLIDO
    }

    class Notificacion {
        <<abstract>>
        #codigo: String
        #destinatario: String
        #mensaje: String
        #fechaEnvio: LocalDateTime
        #estado: Estado
        +Notificacion(codigo, destinatario, mensaje)
        +getCodigo() String
        +getDestinatario() String
        +getMensaje() String
        +getFechaEnvio() LocalDateTime
        +getEstado() Estado
        +setEstado(estado: Estado) void
        +setFechaEnvio(fechaEnvio: LocalDateTime) void
        +setMensaje(mensaje: String) void
        +agregarCanal(c: CanalEnvio) void
        +prepararContenido()* String
        +enviar()* void
    }

    class NotifCalificaciones {
        -materia: String
        -promedio: double
        +getMateria() String
        +getPromedio() double
        +setMateria(materia: String) void
        +setPromedio(promedio: double) void
        +prepararContenido() String
        +enviar() void
    }

    class NotifPago {
        -montoPago: double
        -fechaLimite: LocalDate
        +NotifPago(codigo, destinatario, mensaje)
        +getMontoPago() double
        +getFechaLimite() LocalDate
        +setMontoPago(monto: double) void
        +setFechaLimite(fecha: LocalDate) void
        +prepararContenido() String
        +enviar() void
    }

    class NotifBecados {
        -asignacion: String
        -monto: double
        +NotifBecados()
        +getAsignacion() String
        +getMonto() double
        +setAsignacion(asignacion: String) void
        +setMonto(monto: double) void
        +prepararContenido() String
        +enviar() void
    }

    class NotifSuspencionEvento {
        -nombreEvento: String
        -lugar: String
        +getNombreEvento() String
        +getLugar() String
        +setNombreEvento(nombre: String) void
        +setLugar(lugar: String) void
    }

    class CanalEnvio {
        <<interface>>
        +enviar(n: Notificacion) boolean
    }

    class CanalEmail {
        -smtpHost: String
        -remitente: String
        +CanalEmail(smtpHost, remitente)
        +getSmtpHost() String
        +getRemitente() String
        +setSmtpHost(host: String) void
        +setRemitente(remitente: String) void
        +enviar(n: Notificacion) boolean
    }

    class CanalSMS {
        -apiKey: String
        -maxCaracteres: int
        +getApiKey() String
        +getMaxCaracteres() int
        +setApiKey(key: String) void
        +setMaxCaracteres(max: int) void
        +enviar(n: Notificacion) boolean
    }

    class CanalMovil {
        -pemToken: String
        -plataforma: String
        +getPemToken() String
        +getPlataforma() String
        +setPemToken(token: String) void
        +setPlataforma(plataforma: String) void
        +enviar(n: Notificacion) boolean
    }

    class NotificacionService {
        -canalesGlobales: List~CanalEnvio~
        +NotificacionService()
        +getCanalesGlobales() List~CanalEnvio~
        +registrarCanal(c: CanalEnvio) void
        +enviar(n: Notificacion) void
        +enviar(n: Notificacion, canal: CanalEnvio) void
    }
```

---

## 🛠️ Estructura del Código Java

El código fuente (distribuido en el archivo comprimido `NotificacionesUniversidad.zip`) está estructurado de la siguiente manera:

- **`modelo`**: Contiene la clase abstracta `Notificacion` y el enumerado `Estado`.
- **`notificaciones`**: Implementaciones específicas de los diferentes tipos de alertas universitarias:
  - `NotifCalificaciones`
  - `NotifCancelacionClase`
  - `NotifInscripcionEvento`
  - `NotifPagoMatricula`
- **`servicio`**: Contiene `NotificacionService.java`, el cual gestiona los canales globales y orquestación del envío.
- **`canales`**: Canales de envío disponibles (Email, SMS, Notificaciones Push Móviles).

---

## 🚀 Tecnologías y Principios de Diseño
- **Lenguaje**: Java
- **Polimorfismo**: Sobrecarga y sobreescritura de métodos para el procesamiento flexible de notificaciones en diversos canales de envío.
- **Abstracción**: Definición clara de interfaces y clases abstractas para desacoplar el dominio del negocio.
