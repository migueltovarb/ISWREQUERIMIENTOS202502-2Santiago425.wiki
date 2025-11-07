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


