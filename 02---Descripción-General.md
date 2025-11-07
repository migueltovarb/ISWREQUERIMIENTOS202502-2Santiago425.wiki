# 2. Descripción

La siguiente sección describe el sistema desde un punto de vista general, explicando su contexto, sus funciones principales, los tipos de usuarios involucrados, el entorno en el cual opera y las restricciones que influyen en su diseño. Su propósito es ofrecer una comprensión global del software antes de entrar en detalles técnicos.

---

## 2.1 Perspectiva del producto

El sistema de gestión de tareas se concibe como una herramienta diseñada para facilitar el registro, seguimiento y control de las actividades realizadas en la organización. Su objetivo principal es mejorar la organización personal, optimizar la gestión del tiempo y permitir que cada usuario mantenga un control claro sobre sus responsabilidades y fechas límite.

El sistema centraliza toda la información de las tareas, permitiendo registrar nuevas actividades, consultar pendientes, actualizar estados y recibir recordatorios. También proporciona a administradores y gerencia una visión clara del progreso general del trabajo.

### Diagrama de contexto del sistema

~~~mermaid
flowchart TB

A[Empleados] -->|Registra tareas y las modifica| S((Software Gestión de Tareas))
S -->|Entrega información de tareas| A

R[Reportes] -->|Envío de reportes periódicos| S
R -->|Entrega fechas límite y estados| S

G[Gerencia] -->|Solicita reportes de tareas| S
S -->|Envía informes consolidados| G

AD[Administrador] -->|Asigna tareas / Establece fechas| S
AD -->|Solicita datos / Verifica registros| S
S -->|Entrega información actualizada| AD
~~~

---

## 2.2 Funciones del producto

El sistema ofrece un conjunto de funciones orientadas a facilitar la gestión y el control de tareas por parte de empleados, administradores y supervisores:

- Registro de tareas con su descripción, fecha límite y usuario responsable.
- Actualización del estado de las tareas (pendiente, en progreso, finalizada).
- Modificación de tareas previamente registradas.
- Eliminación o archivado de tareas.
- Visualización clara del listado de tareas asignadas a cada usuario.
- Visualización del progreso individual y general.
- Generación de reportes de actividades completadas, en progreso o pendientes.
- Organización de tareas por prioridad, usuario o fecha límite.
- Acceso rápido a las tareas urgentes o atrasadas.
- Consulta del historial de tareas realizadas.
- Notificaciones de próximas fechas límite.

---

## 2.3 Clases de Usuarios y Características

El sistema contempla diferentes tipos de usuarios, cada uno con funciones específicas dentro de la plataforma:

| Actor            | Características / Funciones                                                                 |
|------------------|----------------------------------------------------------------------------------------------|
| Empleados        | Crear nuevas tareas, modificarlas y actualizar su estado.                                    |
| Sistema          | Genera, almacena y organiza información de tareas; actualiza estados automáticamente.        |
| Administradores  | Supervisan la plataforma, asignan tareas y verifican el cumplimiento.                         |
| Gerencia         | Solicita reportes y consulta indicadores de progreso general.                                 |

---

## 2.4 Entorno Operativo

El sistema está diseñado para operar en múltiples dispositivos, garantizando su accesibilidad:

| Hardware            | Sistema                                                                                       |
|---------------------|-----------------------------------------------------------------------------------------------|
| Ordenador personal  | Windows 10/11 (Google Chrome o Microsoft Edge actualizados), Linux                           |
| Portátiles          | Windows 10/11 (Google Chrome o Microsoft Edge actualizados), Linux                           |
| Móviles             | Navegador Web Google Chrome o Microsoft Edge (últimas versiones)                              |

El sistema funciona completamente desde un navegador moderno, sin instalaciones adicionales.

---

## 2.5 Restricciones de diseño

El diseño del sistema debe cumplir con las siguientes restricciones técnicas:

- Utilizar Python como lenguaje principal.
- Utilizar Django como framework principal del backend.
- Utilizar SQL como base de datos.
- Implementar diseño responsivo para móviles.
- El acceso debe realizarse desde navegadores actualizados.
- Cumplir estándares básicos de seguridad y accesibilidad.

---

## 2.6 Documentación para el Usuario

El sistema contará con documentación de apoyo:

- Manual de usuario básico.
- Guía rápida de referencia.
- Tutoriales de uso inicial en video.
- Sección de preguntas frecuentes (FAQ).

---

## 2.7 Supuestos y dependencias

Para garantizar el buen funcionamiento del sistema, se establecen los siguientes supuestos:

- Los usuarios cuentan con dispositivos compatibles con el sistema.
- Las actualizaciones del sistema serán compatibles con navegadores modernos.
- El sistema de inicio de sesión funcionará correctamente.
- Los usuarios disponen de conexión estable a internet.
- El servidor que aloja la plataforma estará disponible permanentemente.
- La base de datos operará sin interrupciones críticas.

---

