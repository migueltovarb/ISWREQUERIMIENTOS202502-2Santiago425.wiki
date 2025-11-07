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
    %% ====== ESTILOS ======
    classDef root fill:#F8FAFC,stroke:#1E293B,stroke-width:2px,color:#0F172A,font-weight:bold,font-size:16px;
    classDef modulo fill:#FFFFFF,stroke:#CBD5E1,stroke-width:1.5px,color:#1E293B,font-weight:600,padding:10px,font-size:14px;
    classDef detalle fill:#F1F5F9,stroke:#E2E8F0,stroke-width:1px,color:#475569,font-size:12px,padding:6px;

    %% ====== CABECERA ======
    ROOT["Plataforma de Registro y Control de Eventos"]:::root

    %% ====== MÓDULOS PRINCIPALES (alineados verticalmente para estilo dashboard) ======
    M1["Gestión de eventos"]:::modulo
    M2["Inscripciones"]:::modulo
    M3["Control de acceso con QR"]:::modulo
    M4["Monitoreo de aforo"]:::modulo
    M5["Comunicación"]:::modulo
    M6["Reportes y analítica"]:::modulo
    M7["Gestión de usuarios y roles"]:::modulo
    M8["Auditoría básica"]:::modulo

    %% ====== CONEXIÓN DESDE RAÍZ (sin flechas para estilo estático) ======
    ROOT --- M1
    ROOT --- M2
    ROOT --- M3
    ROOT --- M4
    ROOT --- M5
    ROOT --- M6
    ROOT --- M7
    ROOT --- M8

    %% ====== DETALLES (subfunciones) ======
    M1 --> D1["• Crear, editar, publicar, cancelar<br/>• Título, lugar, fechas, aforo, responsable"]:::detalle
    M2 --> D2["• Formulario con validación<br/>• Cupos limitados + lista de espera"]:::detalle
    M3 --> D3["• Código QR único por asistente<br/>• Validación de entrada/salida"]:::detalle
    M4 --> D4["• Conteo en tiempo real<br/>• Alertas por umbrales configurables"]:::detalle
    M5 --> D5["• Confirmaciones automáticas<br/>• Recordatorios y avisos de cambio"]:::detalle
    M6 --> D6["• Informes: inscripciones, asistencia<br/>• Exportar a CSV / PDF"]:::detalle
    M7 --> D7["• Roles: Administrador, Organizador<br/>• Validador, Asistente"]:::detalle
    M8 --> D8["• Registro de altas, bajas<br/>• Historial de cambios relevantes"]:::detalle

    %% ====== ESTILO VISUAL: sin flechas en detalles (solo conexión visual) ======
    linkStyle default stroke:#94A3B8,stroke-width:1px,fill:none;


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


