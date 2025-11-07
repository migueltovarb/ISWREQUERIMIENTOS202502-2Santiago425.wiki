# 2. Descripción

Esta sección presenta una visión integral de la **Plataforma de Registro y Control de Eventos**, definiendo su contexto, funciones, actores, entorno de operación, restricciones, documentación prevista y supuestos de funcionamiento.

---

## 2.1 Perspectiva del producto

La plataforma se concibe como un sistema web centralizado que permite a los **organizadores** crear y administrar eventos, a los **asistentes** inscribirse y acceder mediante **códigos QR**, y a los **validadores** controlar entradas/salidas y **aforo en tiempo real**. Provee tableros de seguimiento y **reportes** para la **administración**.

### Diagrama de contexto del sistema
~~~mermaid
flowchart LR
Organizador -->|Crea/edita eventos; consulta reportes| Sistema((Plataforma de Registro y Control de Eventos))
Asistente -->|Inscripción; recibe QR; consulta info| Sistema
Validador -->|Escanea QR; registra entrada/salida| Sistema
Administración -->|Supervisa; gestiona usuarios/roles| Sistema
Sistema -->|Notificaciones; reportes; métricas| Organizador
Sistema -->|Confirmaciones; recordatorios| Asistente
~~~

---

## 2.2 Funciones del producto

- **Gestión de eventos:** crear, editar, publicar y cancelar eventos (título, descripción, fechas/horarios, lugar, aforo, responsable).
- **Inscripciones:** formularios de registro con validaciones, cupos limitados y listas de espera.
- **Control de acceso con QR:** generación de código único por asistente; validación de entrada/salida.
- **Monitoreo de aforo:** conteo en tiempo real y **alertas por umbrales** configurables.
- **Comunicación:** confirmaciones, recordatorios y avisos de cambio por correo/notificación interna.
- **Reportes y analítica:** inscripciones, asistencia, cumplimiento, exportación **CSV/PDF**.
- **Gestión de usuarios y roles:** administrador, organizador, validador, asistente.
- **Auditoría básica:** registro de altas/bajas/cambios relevantes.
flowchart TD

%% ===== ESTILOS =====
classDef categoria fill:#CCE5FF,stroke:#005BBB,color:#002B4C,font-weight:bold;
classDef proceso fill:#F5F5F5,stroke:#555,color:#000;
classDef inicio fill:#D6F5FF,stroke:#0099CC,color:#003344,font-weight:bold;
classDef final fill:#D4F8D4,stroke:#2E8B57,color:#1B4D3E,font-weight:bold;

%% ===== NODO INICIAL =====
A([Inicio]):::inicio

%% ===== GESTIÓN DE EVENTOS =====
A --> B[Gestión de eventos]:::categoria
B --> B1[Crear/editar eventos]:::proceso
B --> B2[Publicar/cancelar]:::proceso
B --> B3[Configurar aforo y responsable]:::proceso

%% ===== INSCRIPCIONES =====
A --> C[Inscripciones]:::categoria
C --> C1[Formulario de registro]:::proceso
C --> C2[Validaciones obligatorias]:::proceso
C --> C3[Cupos limitados y lista de espera]:::proceso

%% ===== CONTROL QR =====
A --> D[Control de acceso con QR]:::categoria
D --> D1[Generar código QR único]:::proceso
D --> D2[Validar entrada]:::proceso
D --> D3[Validar salida]:::proceso

%% ===== MONITOREO DE AFORO =====
A --> E[Monitoreo de aforo]:::categoria
E --> E1[Conteo en tiempo real]:::proceso
E --> E2[Alertas por umbral]:::proceso

%% ===== COMUNICACIÓN =====
A --> F[Comunicación]:::categoria
F --> F1[Confirmaciones]:::proceso
F --> F2[Recordatorios]:::proceso
F --> F3[Avisos de cambios]:::proceso

%% ===== REPORTES =====
A --> G[Reportes y analítica]:::categoria
G --> G1[Reporte de inscripciones]:::proceso
G --> G2[Reporte de asistencia]:::proceso
G --> G3[Exportar CSV/PDF]:::proceso

%% ===== USUARIOS =====
A --> H[Gestión de usuarios y roles]:::categoria
H --> H1[Administrador]:::proceso
H --> H2[Organizador]:::proceso
H --> H3[Validador]:::proceso
H --> H4[Asistente]:::proceso

%% ===== AUDITORÍA =====
A --> I[Auditoría básica]:::categoria
I --> I1[Registro de altas]:::proceso
I --> I2[Registro de bajas]:::proceso
I --> I3[Registro de cambios]:::proceso

%% ===== FIN =====
I --> Z([Fin]):::final



## 2.3 Clases de usuarios y características

| **Actor**          | **Características / Funciones principales**                                                                 |
|--------------------|-------------------------------------------------------------------------------------------------------------|
| **Administrador**  | Gestiona usuarios/roles, configura parámetros globales, atiende incidencias y revisa auditoría.            |
| **Organizador**    | Crea/edita eventos, define aforo y horarios, consulta inscripciones, descarga reportes, envía avisos.      |
| **Validador**      | Escanea QR, registra **entrada/salida**, observa aforo en tiempo real, reporta incidencias en acceso.      |
| **Asistente**      | Se inscribe al evento, recibe su **QR**, consulta detalles y notificaciones, gestiona su asistencia.       |
| **Sistema**        | Genera QR, valida accesos, envía notificaciones, calcula métricas y produce reportes.                      |

---

## 2.4 Entorno operativo

| **Hardware**            | **Sistema / Software**                                                                                         |
|-------------------------|-----------------------------------------------------------------------------------------------------------------|
| **PC / Portátil**       | Windows 10/11 o Linux; navegador actualizado (**Chrome/Edge/Firefox**).                                        |
| **Dispositivo móvil**   | Android/iOS con navegador moderno y **cámara** funcional para lectura de QR.                                   |
| **Tablet**              | Acceso web responsivo con las mismas capacidades de validación e interfaz.                                     |
| **Servidor (backend)**  | Entorno Linux o equivalente con soporte para **Python/Django**, **Base de datos SQL** y **TLS (HTTPS)**.       |

---

## 2.5 Restricciones de diseño

- **Tecnologías objetivo:** Python (**Django**) para backend; HTML/CSS/JS para frontend; **SQL** como base de datos.
- **Web-first:** operación 100% vía navegador; **UI responsiva** (móvil/desktop).
- **Seguridad:** transporte **HTTPS**, gestión de sesiones, roles/permisos; registro de eventos críticos (auditoría básica).
- **Compatibilidad:** navegadores modernos (últimas dos versiones).
- **Exportación:** reportes descargables en **CSV** y **PDF**.
- **Escalabilidad razonable:** soporte para picos de consulta y validación de accesos en tiempo real durante eventos.

---

## 2.6 Documentación para el usuario

- **Manual de usuario (organizadores/validadores/asistentes)** con flujos paso a paso.
- **Guía rápida** de creación de eventos, inscripción y validación de QR.
- **Tutoriales breves** (capturas o video) para tareas frecuentes.
- **FAQ** con resolución de incidencias comunes (QR inválido, recuperación de confirmación, cambio de horario, etc.).

---

## 2.7 Supuestos y dependencias

- Los usuarios disponen de **conexión a Internet** estable durante inscripciones y validaciones.
- Los validadores cuentan con **cámara** funcional (móvil o webcam) para escanear QR.
- La organización provee un **servidor** con certificado TLS válido y **base de datos** operativa.
- Los organizadores mantienen actualizada la información (cupos, horarios, ubicaciones).
- Los navegadores de los usuarios están **actualizados** para garantizar compatibilidad y seguridad.
- Dependencias externas: servicio de **correo**/notificaciones y librería de **códigos QR** integradas correctamente.

---


