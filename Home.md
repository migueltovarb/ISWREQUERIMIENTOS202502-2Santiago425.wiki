# Plataforma de Registro y Control de Eventos

## Descripción del proyecto

La **Plataforma de Registro y Control de Eventos** es un sistema web que busca optimizar la organización y el seguimiento de las actividades dentro de la institución.  
Permite registrar eventos, gestionar participantes, controlar el acceso mediante identificación (carnet y/o código QR) y llevar un historial de uso de los espacios.

El sistema está pensado para trabajar principalmente con eventos de **hasta 300 asistentes**, realizados en **jornada diurna** y con una **duración máxima de 2 horas** por actividad. Cada reserva y cada uso del espacio queda registrado, lo que facilita el control interno y la toma de decisiones sobre horarios, demanda y disponibilidad.

Su diseño prioriza la **facilidad de uso** y la **accesibilidad**: cualquier organizador autorizado puede crear eventos, asignar responsables y consultar el estado de las actividades en tiempo real, mientras que los participantes pueden inscribirse y verificar su asistencia de forma rápida y segura.

---

## Objetivo general

Desarrollar una plataforma digital que permita **planear, registrar y controlar eventos** de manera centralizada, garantizando:

- Acceso rápido a la información de cada evento.  
- Control de aforo (hasta 300 personas por evento).  
- Registro confiable de entradas y salidas de los participantes.  
- Trazabilidad de cada reserva y cada uso de los espacios institucionales.

Con esto se busca ofrecer una solución confiable y eficiente que mejore la gestión del tiempo, los recursos físicos y la comunicación entre los diferentes actores de la institución.

---

## Funcionalidades principales

- Registrar nuevos eventos con **nombre, descripción, fecha, hora, lugar, aforo máximo y responsable**.
- Modificar o actualizar la información de los eventos ya registrados.
- Limitar el aforo de cada evento (hasta 300 asistentes) y controlar la **duración máxima de 2 horas**.
- Gestionar inscripciones de participantes y validar su ingreso mediante **carnet institucional y/o código QR**.
- Registrar entradas y salidas para llevar control de asistencia y uso de los espacios en cada reserva.
- Visualizar los eventos en una **lista general** o en un calendario.
- Consultar en tiempo real el **estado del evento** (pendiente, en progreso o finalizado) y el aforo ocupado.
- Adjuntar información o archivos de soporte asociados a un evento (por ejemplo: material de la actividad).
- Generar comentarios y observaciones para mejorar la comunicación entre organizadores y participantes.
- Filtrar y buscar eventos por fecha, estado, responsable o tipo de actividad.
- Gestionar usuarios, roles y permisos del sistema (administrador, organizador, participante).

---



## Autor
*Santiago Alejandro Campoverde Obando*  
**Email:** santiago.campoverde@campusucc.edu.co

---

## Información del curso
**Materia:** Ingeniería de Requisitos  
**Proyecto:** Plataforma de Registro y Control de Eventos  
**Institución:** Universidad Cooperativa de Colombia  
## 5.5 Escenarios de Calidad

A continuación, se presentan los escenarios de calidad que describen cómo debe comportarse la *Plataforma de Registro y Control de Eventos* ante diferentes situaciones críticas. Estos escenarios complementan los requisitos no funcionales, proporcionando una visión clara de las respuestas esperadas del sistema.

---

### 🔒 Escenario de Seguridad (RNF_001)
**Estímulo:** Un usuario intenta iniciar sesión en el sistema.  
**Fuente:** Usuario registrado.  
**Ambiente:** Operación normal.  
**Respuesta del Sistema:**  
- Validar credenciales con cifrado seguro.  
- Rechazar intentos incorrectos y mostrar mensaje de error.  
- Permitir acceso únicamente si la autenticación es válida.  

**Medición:**  
- Máximo 2 segundos para validar credenciales.  
- Después de 5 intentos fallidos, bloquear temporalmente la cuenta.

---

### 🧭 Escenario de Usabilidad (RNF_002)
**Estímulo:** El usuario navega por la plataforma para registrar un evento.  
**Fuente:** Usuario final.  
**Ambiente:** Operación normal.  
**Respuesta del Sistema:**  
- Mostrar formularios claros, intuitivos y organizados.  
- Ofrecer retroalimentación inmediata en caso de datos incompletos.  
- Permitir completar el registro sin necesidad de capacitación técnica.  

**Medición:**  
- El usuario debe ser capaz de completar el registro del evento en menos de 2 minutos.

---

### 📡 Escenario de Disponibilidad (RNF_003)
**Estímulo:** El sistema recibe múltiples accesos simultáneos durante horarios hábiles.  
**Fuente:** Usuarios diversos.  
**Ambiente:** Alta demanda.  
**Respuesta del Sistema:**  
- Mantener disponibilidad operativa sin interrupciones.  
- Evitar caídas o fallos en la carga de datos.  

**Medición:**  
- Cumplir con un 99% de disponibilidad durante días hábiles.

---

### 🔁 Escenario de Compatibilidad (RNF_004)
**Estímulo:** Un usuario accede desde diferentes dispositivos (laptop, celular, tablet).  
**Fuente:** Usuario final.  
**Ambiente:** Dispositivos variados.  
**Respuesta del Sistema:**  
- Adaptar la interfaz a pantallas de diferentes tamaños.  
- Mantener la misma funcionalidad en todos los dispositivos.  

**Medición:**  
- La plataforma debe renderizar correctamente en al menos 3 resoluciones distintas.

---

### ⚡ Escenario de Rendimiento (RNF_005 / RNF_006)
**Estímulo:** El usuario realiza una acción clave (crear evento, validar QR, inscripción).  
**Fuente:** Usuario final.  
**Ambiente:** Operación normal y carga media.  
**Respuesta del Sistema:**  
- Procesar la acción sin retrasos visibles.  
- Garantizar fluidez en navegación y transacciones.  

**Medición:**  
- Tiempo de respuesta máximo: **2 segundos**.

---

### 📈 Escenario de Escalabilidad (RNF_007)
**Estímulo:** Incremento en la cantidad de usuarios activos y eventos registrados.  
**Fuente:** Administrador del sistema.  
**Ambiente:** Crecimiento continuo.  
**Respuesta del Sistema:**  
- Mantener rendimiento adecuado.  
- Adaptarse sin afectar la experiencia del usuario.  

**Medición:**  
- Ser capaz de soportar el doble de usuarios sin disminuir la velocidad.

---

### 📱 Escenario de Portabilidad (RNF_008)
**Estímulo:** El usuario accede a la plataforma desde un navegador móvil.  
**Fuente:** Usuario final.  
**Ambiente:** Dispositivo móvil.  
**Respuesta del Sistema:**  
- Asegurar compatibilidad total en navegadores móviles.  
- Permitir acceso sin instalación de aplicaciones adicionales.  

**Medición:**  
- Carga de interfaz en menos de 3 segundos en redes 4G.
