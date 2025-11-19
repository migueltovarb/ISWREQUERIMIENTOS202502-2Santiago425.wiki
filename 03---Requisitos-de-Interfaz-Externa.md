# 3. Requisitos de Interfaz Externa

Este apartado describe todas las interacciones visuales, de hardware, software y comunicación que tendrá la **Plataforma de Registro y Control de Eventos**, asegurando que el sistema sea intuitivo, accesible y eficiente para organizadores, asistentes, validadores y administradores.

---

## 3.1 Interfaces de Usuario

La plataforma contará con una interfaz web moderna, responsiva y fácil de usar, centrada en la gestión clara de eventos y el acceso rápido a las funcionalidades principales.  
Las pantallas estarán diseñadas bajo un enfoque de simplicidad y organización, permitiendo a cada tipo de usuario realizar sus tareas sin confusiones.

Las principales vistas incluyen:

- **Panel principal (Dashboard):** muestra eventos próximos, métricas de aforo, notificaciones y accesos rápidos.
- **Gestión de eventos:** formularios para crear, editar, publicar o cancelar eventos; vista detallada de cada evento.
- **Módulo de inscripciones:** formularios de registro, validación de cupos y estados del participante.
- **Validación de acceso:** pantalla destinada al validador para escanear códigos QR.
- **Reportes y analítica:** gráficos y tablas descargables sobre asistencia, aforo y actividad.
- **Gestión de usuarios y roles:** administración de cuentas, permisos y perfiles.

### Diagrama de interfaz del usuario
~~~mermaid
flowchart LR
UsuarioGeneral -->|Interacción con UI web responsiva| UI[Interfaz Web]
UI -->|Gestión de eventos| Eventos
UI -->|Inscripciones y formularios| Inscripciones
UI -->|Escaneo y validación QR| ValidacionQR
UI -->|Reportes y métricas| Reportes
UI -->|Gestión de usuarios| Usuarios
~~~

---

## 3.2 Interfaces de Hardware

El sistema funcionará en cualquier dispositivo con acceso a un navegador moderno, sin requerir hardware especializado.  
Los dispositivos compatibles incluyen:

- **Computadores de escritorio y portátiles:** Windows, Linux, MacOS.
- **Tablets y dispositivos móviles:** Android, iOS (Google Chrome, Microsoft Edge, Safari).
- **Lectores de QR:** cámaras de smartphones o dispositivos externos compatibles con la lectura en navegador.

Se requiere conectividad estable a Internet y un dispositivo con cámara para la validación QR.

---

## 3.3 Interfaces de Software

El sistema interactuará con distintos componentes para garantizar estabilidad y rendimiento:

- **Navegadores compatibles:** Google Chrome, Microsoft Edge, Firefox, Safari (últimas versiones).
- **Base de datos SQL:** para almacenar eventos, usuarios, inscripciones y registros de auditoría.
- **Servicios de autenticación:** gestión de sesiones, usuarios y roles.
- **APIs internas:** comunicación segura entre frontend, backend y módulo de validación QR.
- **Formatos de exportación:** CSV y PDF para reportes.

La plataforma usará un stack basado en **Python + Django**, asegurando mantenibilidad y escalabilidad.

---

## 3.4 Interfaces de Comunicación

El sistema utilizará protocolos y mecanismos para mantener la interacción con los usuarios:

- **Protocolo HTTPS:** garantiza la comunicación cifrada y segura entre cliente y servidor.
- **Notificaciones internas:** avisos dentro del sistema sobre inscripciones, cambios y recordatorios.
- **Correos electrónicos automáticos:** confirmaciones, recordatorios de evento, cambios de horario o aforo.
- **Comunicación en tiempo real:** actualización del aforo, estado de registros y validaciones QR mediante WebSockets o procesos asincrónicos.

Estos canales aseguran que cada usuario reciba información precisa y oportuna sobre los eventos.

---

