# 2. Descripción

La siguiente sección describe el sistema a un nivel general, explicando su contexto, sus funciones principales, los usuarios involucrados, el entorno en el cual operará y las restricciones que influyen en su diseño. Esta información permite comprender la estructura general del software antes de profundizar en los detalles técnicos.

---

## 2.1 Perspectiva del producto

El sistema de gestión de tareas surge como una solución para organizar y optimizar las actividades que los empleados deben realizar dentro de la empresa. El objetivo es permitir que cada usuario pueda registrar sus tareas, organizar su trabajo, verificar su progreso y mantener un control claro sobre sus responsabilidades.

Este sistema funciona como un módulo independiente que centraliza toda la información relacionada con las tareas, facilitando la comunicación entre empleados, administradores y la gerencia.

### Diagrama de contexto del sistema

```mermaid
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

## 2.2 Funciones del producto

El sistema ofrece un conjunto de funciones orientadas a facilitar la gestión y el control de tareas por parte de los empleados, administradores y supervisores. Estas funciones permiten mantener una organización adecuada del trabajo y mejorar la eficiencia en el cumplimiento de actividades.

Entre las funciones principales se encuentran:

- Registro de tareas con su respectiva descripción, fecha límite y usuario responsable.
- Actualización del estado de las tareas (pendiente, en progreso, finalizada).
- Modificación de tareas previamente registradas.
- Eliminación o archivado de tareas según sea necesario.
- Visualización clara del listado de tareas asignadas de acuerdo con cada usuario.
- Visualización del progreso individual y general.
- Generación de reportes con actividades completadas, en progreso o pendientes.
- Organización de tareas según prioridad, usuario o fecha límite.
- Acceso rápido a las tareas más urgentes o atrasadas.
- Consulta del historial de tareas realizadas.

Estas funciones permiten un manejo eficiente del flujo de trabajo y una mayor productividad dentro del entorno laboral.

---

## 2.3 Clases de Usuarios y Características

El sistema contempla diferentes tipos de usuarios, cada uno con funciones específicas dentro de la plataforma. A continuación se describen los actores principales y sus características:

| **Actor**            | **Características / Funciones**                                                                 |
|----------------------|------------------------------------------------------------------------------------------------|
| **Empleados**        | Crear nuevas tareas, visualizarlas, modificarlas y actualizar su estado.                        |
| **Sistema**          | Genera, almacena y organiza la información de tareas; mantiene actualizado el estado de cada actividad. |
| **Administradores**  | Supervisan el correcto funcionamiento de la página, revisan posibles errores, asignan tareas y verifican el cumplimiento. |
| **Gerencia**         | Solicita reportes generales, consulta el progreso global y evalúa el desempeño.                |

Estos usuarios interactúan con el sistema para mantener actualizada la información y facilitar la administración del trabajo.

---

## 2.4 Entorno Operativo

El sistema está diseñado para funcionar correctamente en diferentes dispositivos, garantizando accesibilidad desde múltiples plataformas.

| **Hardware**         | **Sistema**                                                                                     |
|----------------------|--------------------------------------------------------------------------------------------------|
| **Ordenador personal**   | WINDOWS 10/11 (Google Chrome o Microsoft Edge en versiones recientes) y LINUX                 |
| **Portátiles**           | WINDOWS 10/11 (Google Chrome o Microsoft Edge en versiones recientes) y LINUX                 |
| **Móviles**              | Navegador Web Google Chrome, Microsoft Edge (últimas versiones)                               |

El sistema funciona completamente desde un navegador moderno, sin necesidad de instalaciones adicionales, lo que garantiza un fácil acceso para todos los usuarios.

---

## 2.5 Restricciones de diseño

Para garantizar la estabilidad, el rendimiento y la compatibilidad del sistema, se establecen las siguientes restricciones:

- Utilizar **Python** como lenguaje principal de programación.
- Utilizar el framework **Django** para la construcción del backend.
- Utilizar **SQL** como base de datos para gestionar tareas, usuarios y reportes.
- Implementar diseño responsivo para funcionamiento adecuado en móviles.
- El acceso deberá realizarse exclusivamente desde navegadores actualizados.
- Cumplir estándares básicos de seguridad, usabilidad y accesibilidad.

Estas restricciones aseguran que el sistema mantenga un comportamiento óptimo y fácil mantenimiento.

---

## 2.6 Documentación para el Usuario

Para facilitar el uso del sistema, se contará con diversos documentos de apoyo:

- **Manual de usuario básico:** instrucciones detalladas para registrar, editar y visualizar tareas.
- **Guía rápida de referencia:** orientada a la comprensión rápida de las funciones principales.
- **Tutoriales de uso inicial en video:** material visual que facilita el aprendizaje.
- **Sección de preguntas frecuentes (FAQ):** resolución de dudas comunes.

La documentación permitirá que cualquier usuario pueda adaptarse fácilmente a la plataforma.

---

## 2.7 Supuestos y dependencias

Para el correcto funcionamiento del sistema, se plantean los siguientes supuestos:

- Se supone que los usuarios cuentan con dispositivos compatibles con la plataforma.
- Se supone que las actualizaciones del sistema serán compatibles con los navegadores utilizados.
- Se supone que el sistema de inicio de sesión se integrará correctamente y estará siempre disponible.
- Se supone que los usuarios tienen acceso estable a internet.
- Se depende del correcto funcionamiento del servidor que aloja la plataforma.
- Se depende de la disponibilidad continua de la base de datos para el almacenamiento de la información.

Estos supuestos son necesarios para garantizar que el sistema funcione adecuadamente en su entorno operativo real.

---
