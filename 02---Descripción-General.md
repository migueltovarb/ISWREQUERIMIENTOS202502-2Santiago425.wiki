
# 2. Descripción

En esta sección se presenta una visión general del sistema, su contexto, funciones principales, los tipos de usuarios involucrados, el entorno donde operará y las restricciones que influyen en su diseño. El objetivo es ofrecer una comprensión global del sistema antes de entrar en detalles técnicos.

---

## 2.1 Perspectiva del producto

El sistema de gestión de tareas se concibe como una herramienta diseñada para facilitar el registro, seguimiento y control de las actividades que los empleados deben realizar dentro de la organización. La plataforma busca mejorar la organización personal y la eficiencia del trabajo, permitiendo que los usuarios registren sus tareas, consulten sus pendientes y reciban recordatorios útiles.

El software actúa como un asistente digital que centraliza la información de cada tarea, incluye fecha límite, estado y responsable. Esto reduce el riesgo de olvidar actividades, evita desorden y proporciona una mejor administración del tiempo y de las responsabilidades asignadas.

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

El sistema ofrece un conjunto de funciones orientadas a facilitar la gestión y el control de tareas por parte de los empleados, administradores y supervisores. Entre las funciones principales se encuentran:

- Registro de tareas con su respectiva descripción, fecha límite y usuario responsable.
- Actualización del estado de las tareas (pendiente, en progreso, finalizada).
- Modificación de tareas previamente registradas.
- Visualización clara del listado de tareas asignadas según usuario.
- Visualización del progreso individual y general.
- Generación de reportes con actividades completadas, en progreso o pendientes.
- Organización de tareas según prioridad o fecha límite.
- Acceso rápido a las tareas más urgentes o atrasadas.

Estas funciones permiten un manejo eficiente del flujo de trabajo y una mayor productividad dentro del entorno laboral.

---

## 2.3 Clases de Usuarios y Características

El sistema contempla diferentes tipos de usuarios, cada uno con funciones específicas dentro de la plataforma. A continuación, se describen los actores principales y sus responsabilidades:

| **Actor**        | **Características / Funciones** |
|------------------|--------------------------------|
| **Empleados**        | Crear nuevas tareas, visualizarlas, modificarlas y actualizar su estado. |
| **Sistema**          | Genera, almacena y organiza la información de tareas; mantiene actualizado el estado de cada actividad. |
| **Administradores**  | Supervisan el correcto funcionamiento de la página, revisan posibles errores, asignan tareas y verifican el cumplimiento. |

Estos usuarios interactúan constantemente con la plataforma, garantizando que la información esté actualizada y disponible para consulta.

---

## 2.4 Entorno Operativo

El sistema está diseñado para operar en diferentes dispositivos, garantizando accesibilidad desde múltiples plataformas. A continuación se muestran los entornos donde funcionará:

| **Hardware**         | **Sistema**                                                                                     |
|----------------------|--------------------------------------------------------------------------------------------------|
| **Ordenador personal**   | WINDOWS 10/11 (Navegador Web Google Chrome o Microsoft Edge en sus versiones más recientes) y LINUX |
| **Portátiles**           | WINDOWS 10/11 (Navegador Web Google Chrome o Microsoft Edge en sus versiones más recientes) y LINUX |
| **Móviles**              | Navegador Web Google Chrome, Microsoft Edge (últimas versiones)                              |

El sistema funciona completamente desde un navegador web moderno, sin necesidad de instalaciones adicionales.

---

## 2.5 Restricciones de diseño

Para garantizar estabilidad, facilidad de mantenimiento y compatibilidad, el sistema debe cumplir con las siguientes restricciones:

- Utilizar **Python** como lenguaje principal de programación.
- Utilizar el framework **Django** para la construcción del backend.
- Utilizar **SQL** como base de datos para gestionar las tareas, usuarios y reportes.
- Cumplir estándares de diseño responsivo para una adecuada visualización en dispositivos móviles.
- El sistema debe ser accesible únicamente desde navegadores actualizados para asegurar compatibilidad completa.

---

## 2.6 Documentación para el Usuario

El sistema contará con diferentes documentos y guías que facilitan el uso por parte del usuario final:

- **Manual de usuario básico:** contiene instrucciones claras sobre cómo registrar, modificar y visualizar tareas.
- **Guía rápida de referencia:** diseñada para aprender de forma rápida las funciones centrales del sistema.
- **Tutoriales de uso inicial en vídeo:** material audiovisual para apoyar el proceso de aprendizaje del sistema.

Estos documentos garantizan que cualquier usuario pueda adaptarse fácilmente a la plataforma.

---

## 2.7 Supuestos y dependencias

Para un correcto funcionamiento del sistema, se establecen los siguientes supuestos:

- Se supone que los usuarios tienen acceso a dispositivos compatibles con la página.
- Se supone que las actualizaciones del sistema seguirán siendo compatibles con los navegadores y sistemas operativos usados.
- Se supone que el sistema de inicio de sesión podrá integrarse correctamente con el software.
- Se supone que los usuarios tienen acceso a una conexión estable a internet.
- Se depende del correcto funcionamiento del servidor que aloja la plataforma y la base de datos.

---

