# 2. Descripción

La siguiente sección describe el sistema desde un punto de vista general, explicando su contexto, sus funciones principales, los tipos de usuarios involucrados, el entorno en el cual opera y las restricciones que influyen en su diseño. El objetivo es ofrecer una comprensión global del software antes de entrar en detalles técnicos.

---

## 2.1 Perspectiva del producto

El sistema de gestión de tareas se concibe como una herramienta diseñada para facilitar el registro, seguimiento y control de las actividades realizadas por los empleados dentro de la organización. Su propósito principal es mejorar la organización personal, optimizar la gestión del tiempo y permitir que cada usuario mantenga un control claro sobre sus responsabilidades y fechas límite.

El sistema centraliza toda la información de las tareas, permitiendo que los usuarios puedan registrar nuevas actividades, consultar pendientes, actualizar estados y recibir recordatorios oportunos. Además, sirve como un apoyo para los administradores y la gerencia, ya que facilita el seguimiento del progreso y la generación de reportes generales.

*Diagrama de contexto del sistema (para colocarlo en la wiki usa un bloque Mermaid separado):*
- Empleados registran tareas.
- El sistema almacena y actualiza información.
- Administradores supervisan funcionamiento y asignan tareas.
- Gerencia consulta reportes.
- El módulo de reportes genera información del progreso.

---

## 2.2 Funciones del producto

El sistema ofrece un conjunto de funciones orientadas a facilitar la gestión y el control de tareas por parte de empleados, administradores y supervisores. Entre las funciones principales se encuentran:

- Registro de tareas con su respectiva descripción, fecha límite y usuario responsable.
- Actualización del estado de las tareas (pendiente, en progreso, finalizada).
- Modificación de tareas previamente registradas.
- Eliminación o archivado de tareas según sea necesario.
- Visualización clara del listado de tareas asignadas según cada usuario.
- Visualización del progreso individual y general.
- Generación de reportes con actividades completadas, en progreso o pendientes.
- Organización de tareas según prioridad, usuario o fecha límite.
- Acceso rápido a las tareas más urgentes o atrasadas.
- Consulta del historial de tareas realizadas.
- Notificaciones sobre próximas fechas límite.

Estas funciones permiten un manejo eficiente del flujo de trabajo y una mayor productividad dentro del entorno laboral.

---

## 2.3 Clases de Usuarios y Características

El sistema contempla diferentes tipos de usuarios, cada uno con roles y funciones específicas dentro de la plataforma:

| Actor              | Características / Funciones                                                                 |
|-------------------|----------------------------------------------------------------------------------------------|
| Empleados         | Crear nuevas tareas, visualizarlas, modificarlas y actualizar su estado.                    |
| Sistema           | Genera, almacena y organiza la información de tareas; actualiza estados automáticamente.    |
| Administradores   | Supervisan el funcionamiento de la plataforma, asignan tareas y verifican su cumplimiento.  |
| Gerencia          | Solicita reportes, consulta indicadores de progreso y evalúa desempeño general.             |

Estos usuarios interactúan con el sistema para mantener la información actualizada y facilitar la administración del trabajo diario.

---

## 2.4 Entorno Operativo

El sistema está diseñado para funcionar en diferentes tipos de dispositivos y sistemas operativos, garantizando accesibilidad y facilidad de uso:

| Hardware              | Sistema                                                                                       |
|-----------------------|-----------------------------------------------------------------------------------------------|
| Ordenador personal    | Windows 10/11 (Google Chrome o Microsoft Edge actualizados) y Linux                          |
| Portátiles            | Windows 10/11 (Google Chrome o Microsoft Edge actualizados) y Linux                          |
| Móviles               | Navegador Web Google Chrome o Microsoft Edge (últimas versiones)                              |

El sistema funciona completamente desde el navegador, sin necesidad de instalar aplicaciones adicionales.

---

## 2.5 Restricciones de diseño

El diseño del sistema debe cumplir con las siguientes restricciones técnicas:

- Utilizar Python como lenguaje principal de programación.
- Utilizar el framework Django para el backend.
- Utilizar SQL como base de datos para almacenar las tareas, usuarios y reportes.
- Implementar diseño responsivo para funcionamiento adecuado en dispositivos móviles.
- El acceso debe realizarse exclusivamente desde navegadores actualizados.
- Se deben cumplir estándares básicos de usabilidad, accesibilidad y seguridad.

---

## 2.6 Documentación para el usuario

El sistema contará con documentos y guías de apoyo para facilitar su uso:

- Manual de usuario básico, con instrucciones para registrar, editar y consultar tareas.
- Guía rápida de referencia, orientada a nuevos usuarios.
- Tutoriales en video para aprendizaje inicial.
- Preguntas frecuentes (FAQ) con resolución de dudas comunes.

Estos documentos permiten que cualquier usuario pueda adaptarse fácilmente a la plataforma.

---

## 2.7 Supuestos y dependencias

Para garantizar el buen funcionamiento del sistema, se establecen los siguientes supuestos:

- Los usuarios cuentan con dispositivos compatibles con la plataforma.
- Las actualizaciones del sistema serán compatibles con navegadores modernos.
- El sistema de inicio de sesión se integrará correctamente.
- Los usuarios disponen de conexión estable a internet.
- El servidor y la base de datos operan de forma continua.
- La organización ofrece soporte técnico en caso de fallas críticas.

---
