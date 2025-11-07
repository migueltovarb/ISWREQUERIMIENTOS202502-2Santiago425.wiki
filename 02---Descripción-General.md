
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
