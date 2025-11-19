# 2. Descripción general

## 2.1 Perspectiva del producto

La **Plataforma de Registro y Control de Eventos** se concibe como un sistema web centralizado que permite gestionar de forma integral todas las actividades asociadas a un evento. El sistema está orientado tanto a organizadores como asistentes y validadores, brindando herramientas para registrar eventos, controlar accesos mediante códigos QR, administrar inscripciones, monitorear el aforo en tiempo real y generar reportes de seguimiento.

El producto se integra como una solución digital que mejora los procesos tradicionales de control manual, optimizando tiempos, reduciendo errores y permitiendo una supervisión más clara mediante tableros e indicadores. La plataforma facilita la comunicación entre organizadores y asistentes, asegura la validación correcta de entrada/salida y ofrece trazabilidad completa mediante auditoría básica.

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

El sistema ofrece las siguientes funciones principales, orientadas a gestionar eventos de manera eficiente:

- **Gestión de eventos:** crear, editar, publicar y cancelar eventos (título, descripción, fechas, horarios, lugar, aforo y responsable).
- **Inscripciones:** formularios de registro con validación de datos, cupos limitados y listas de espera automáticas.
- **Control de acceso con QR:** generación de códigos QR únicos por asistente, validación de entrada/salida mediante escáner.
- **Monitoreo de aforo:** conteo en tiempo real, métricas visuales y alertas configurables por umbrales.
- **Comunicación:** envío automático de confirmaciones, recordatorios, avisos de cambio y notificaciones internas.
- **Reportes y analítica:** reportes de inscripciones, asistencia, cumplimiento, métricas y exportación a formatos CSV/PDF.
- **Gestión de usuarios y roles:** administración de perfiles como administrador, organizador, validador y asistente.
- **Auditoría básica:** registro de acciones importantes (altas, bajas, cambios relevantes).

### Diagrama de flujo – Funciones del producto
~~~mermaid
flowchart TD

A[Inicio] --> B[Gestión de eventos]
B --> B1[Crear evento]
B --> B2[Editar evento]
B --> B3[Publicar evento]
B --> B4[Cancelar evento]

A --> C[Inscripciones]
C --> C1[Formulario de registro]
C --> C2[Validaciones]
C --> C3[Cupos y lista de espera]

A --> D[Control de acceso con QR]
D --> D1[Generar código QR único]
D --> D2[Validar entrada]
D --> D3[Validar salida]

A --> E[Monitoreo de aforo]
E --> E1[Conteo en tiempo real]
E --> E2[Alertas por umbrales]

A --> F[Comunicación]
F --> F1[Confirmaciones]
F --> F2[Recordatorios]
F --> F3[Avisos de cambios]

A --> G[Reportes y analítica]
G --> G1[Reporte de inscripciones]
G --> G2[Reporte de asistencia]
G --> G3[Exportar CSV/PDF]

A --> H[Gestión de usuarios y roles]
H --> H1[Administrador]
H --> H2[Organizador]
H --> H3[Validador]
H --> H4[Asistente]

A --> I[Auditoría]
I --> I1[Registro de altas]
I --> I2[Registro de bajas]
I --> I3[Registro de cambios]

I --> Z[Fin]
~~~

---

## 2.3 Clases de usuarios y características

| Tipo de usuario      | Descripción / Funciones principales |
|----------------------|-------------------------------------|
| **Administrador**    | Gestiona usuarios, roles, permisos; supervisa reportes y auditorías. |
| **Organizador**      | Crea, edita y administra eventos; consulta inscripciones y reportes. |
| **Validador**        | Escanea códigos QR, valida entrada/salida y supervisa aforo. |
| **Asistente**        | Se inscribe a eventos, recibe su código QR y consulta información. |

---

## 2.4 Entorno operativo

El sistema funciona como aplicación web y requiere:
- Navegadores modernos (Chrome, Edge, Firefox).
- Dispositivos compatibles: computadoras, tablets y móviles.
- Sistemas operativos: Windows, Linux, Android, iOS.
- Conexión a internet estable para sincronización.
- Lector QR o cámara disponible para validación de accesos.

---

## 2.5 Restricciones de diseño

- La plataforma debe desarrollarse en **Python** utilizando **Django**.
- La base de datos debe ser **SQL** (MySQL, PostgreSQL o SQLite).
- Debe ser **responsive**, adaptable a dispositivos móviles.
- Integración obligatoria con módulos de códigos QR.
- Uso de HTTPS para garantizar seguridad en transmisión de datos.

---

## 2.6 Documentación para el usuario

La plataforma contará con:
- **Manual de usuario** detallado sobre funciones principales.
- **Guía rápida** para organizadores, validadores y asistentes.
- **Tutoriales** en video para inscripción, validación y panel de control.
- Sección de **preguntas frecuentes (FAQ)** dentro del sistema.

---

## 2.7 Supuestos y dependencias

- Los usuarios cuentan con acceso a internet y dispositivos compatibles.
- Los lectores QR o cámaras funcionarán correctamente.
- Las actualizaciones del navegador serán compatibles con la plataforma.
- La integración del módulo de autenticación funcionará sin conflictos.
- El servidor y la base de datos se mantendrán activos y operativos.


