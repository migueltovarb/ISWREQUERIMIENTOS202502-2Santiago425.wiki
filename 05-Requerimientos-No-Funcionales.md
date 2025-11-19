# 5. Requerimientos No Funcionales

## 5.1.1 Seguridad

**RNF_001 – Seguridad:**  
El sistema debe requerir autenticación de usuario con credenciales seguras para acceder a las funcionalidades internas de la plataforma.

| Identificación | Categoría | Versión |
|----------------|-----------|---------|
| EC001          | Seguridad | 1.0     |

| Fuente                     | Estímulo                                          | Artefacto                      | Ambiente           |
|----------------------------|---------------------------------------------------|--------------------------------|--------------------|
| Administrador del sistema  | Solicitud de acceso y protección de información   | Plataforma de registro         | Operación normal   |

---

## 5.1.2 Usabilidad

**RNF_002 – Usabilidad:**  
La interfaz debe ser intuitiva, clara y fácil de usar sin necesidad de capacitación técnica por parte del usuario.

| Identificación | Categoría             | Versión |
|----------------|------------------------|---------|
| EC002          | Usabilidad del sistema | 1.0     |

| Fuente                | Estímulo                                      | Artefacto               | Ambiente           |
|-----------------------|------------------------------------------------|-------------------------|--------------------|
| Usuario final/Cliente | Necesidad de uso eficiente y sin errores       | Interfaz del sistema    | Operación normal   |

---

## 5.1.3 Disponibilidad

**RNF_003 – Disponibilidad:**  
El sistema debe garantizar una disponibilidad mínima del **99 %** durante los días hábiles.

| Identificación | Categoría                 | Versión |
|----------------|----------------------------|---------|
| EC003          | Disponibilidad del sistema | 1.0     |

| Fuente                     | Estímulo                                              | Artefacto                   | Ambiente           |
|----------------------------|--------------------------------------------------------|------------------------------|--------------------|
| Administrador del sistema  | Necesidad de acceso constante de los usuarios          | Plataforma del sistema       | Operación normal   |

---

## 5.1.4 Compatibilidad

**RNF_004 – Compatibilidad:**  
El sistema debe funcionar correctamente en diferentes navegadores modernos (Chrome, Edge, Firefox).

| Identificación | Categoría                   | Versión |
|----------------|------------------------------|---------|
| EC004          | Compatibilidad del sistema   | 1.0     |

| Fuente                     | Estímulo                                        | Artefacto               | Ambiente           |
|----------------------------|--------------------------------------------------|--------------------------|--------------------|
| Administrador del sistema  | Garantizar el acceso continuo                    | Sistema principal        | Operación normal   |

---

## 5.1.5 Rendimiento

**RNF_005 – Rendimiento:**  
El sistema debe responder a las acciones del usuario en un máximo de **2 segundos**.

| Identificación | Categoría                 | Versión |
|----------------|----------------------------|---------|
| EC005          | Rendimiento del sistema    | 1.0     |

| Fuente        | Estímulo                                  | Artefacto                | Ambiente           |
|---------------|--------------------------------------------|---------------------------|--------------------|
| Usuario final | Necesidad de interacción rápida y fluida   | Plataforma del sistema    | Operación normal   |

---

## 5.1.6 Rendimiento (Interacción ágil)

**RNF_006 – Interacción ágil:**  
El sistema debe permitir navegar entre pantallas sin retrasos perceptibles.

| Identificación | Categoría                 | Versión |
|----------------|----------------------------|---------|
| EC006          | Rendimiento del sistema    | 1.0     |

| Fuente        | Estímulo                                  | Artefacto              | Ambiente           |
|---------------|--------------------------------------------|------------------------|--------------------|
| Usuario final | Interacción ágil y sin demora              | Interfaz del sistema   | Operación normal   |

---

## 5.1.7 Escalabilidad

**RNF_007 – Escalabilidad:**  
El sistema debe permitir aumento de usuarios y eventos sin afectar el rendimiento.

| Identificación | Categoría                    | Versión |
|----------------|-------------------------------|---------|
| EC007          | Escalabilidad del sistema     | 1.0     |

| Fuente                     | Estímulo                                      | Artefacto               | Ambiente           |
|----------------------------|------------------------------------------------|--------------------------|--------------------|
| Administrador del sistema  | Incremento de usuarios y operaciones          | Plataforma del sistema   | Operación normal   |

---

## 5.1.8 Portabilidad

**RNF_008 – Portabilidad:**  
El sistema debe ser accesible desde dispositivos móviles, tablets y computadores.

| Identificación | Categoría                    | Versión |
|----------------|-------------------------------|---------|
| EC008          | Portabilidad del sistema      | 1.0     |

| Fuente        | Estímulo                                          | Artefacto              | Ambiente           |
|---------------|----------------------------------------------------|-------------------------|--------------------|
| Usuario final | Necesidad de acceder desde distintos dispositivos | Interfaz del sistema   | Navegadores y móvil|

## 5.2 Objetivos de negocio

Los objetivos de negocio definen los beneficios que la institución espera alcanzar mediante la implementación de la **Plataforma de Registro y Control de Eventos**. Cada objetivo se asocia con un tiempo estimado de cumplimiento y con una mejora esperada en los procesos internos.

### Tabla de Objetivos de Negocio

| **Descripción del Objetivo** | **Tiempo de Cumplimiento** | **Mejora Esperada al Negocio** |
|------------------------------|-----------------------------|--------------------------------|
| Optimizar la organización y programación de eventos institucionales. | 2 meses | Reducción de errores logísticos y aumento de eficiencia operativa. |
| Centralizar el registro de participantes y responsables en un solo sistema. | 1 mes | Información accesible y confiable para la toma de decisiones. |
| Mejorar el control de acceso mediante validación con códigos QR. | 1.5 meses | Mayor seguridad y trazabilidad en entradas y salidas. |
| Disminuir el uso de herramientas manuales (listas en papel, correos sueltos). | 1 mes | Ahorro de tiempo y reducción de riesgos de pérdida de información. |
| Implementar monitoreo de aforo en tiempo real durante los eventos. | 2 meses | Cumplimiento de normas de capacidad y mejora en la gestión del espacio. |
| Automatizar notificaciones y recordatorios para asistentes y organizadores. | 1.5 meses | Mayor puntualidad y comunicación efectiva. |
| Generar reportes automáticos de asistencia y actividades. | 2 meses | Mejor análisis post-evento y datos para auditoría. |
| Mejorar la experiencia del usuario con una interfaz clara e intuitiva. | Continuo (iterativo) | Mayor satisfacción de organizadores, validadores y asistentes. |
## 5.3 Restricciones de Negocio

A continuación, se presentan las restricciones establecidas por los interesados del proyecto. Estas limitaciones deben cumplirse obligatoriamente para asegurar la viabilidad del sistema y el cumplimiento de los plazos establecidos.

### 🔹 Restricción 1
| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|--------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe entrar en operación en **menos de 3 meses**. | Cliente / Entidad solicitante | Se podría perder el contrato si el sistema no se entrega dentro del plazo establecido. |

### 🔹 Restricción 2
| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|--------------------------------|---------------------------------------|--------------------------------------|
| El sistema debe operar únicamente en **jornada diurna** para efectos de pruebas y despliegues. | Administrador del sistema | Las políticas internas de la institución permiten realizar cambios solo en horarios laborales. |

### 🔹 Restricción 3
| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|--------------------------------|---------------------------------------|--------------------------------------|
| Solo se permitirá un máximo de **300 asistentes por evento**. | Cliente | Por protocolos de seguridad y capacidad del lugar, no se pueden exceder 300 personas. |

### 🔹 Restricción 4
| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|--------------------------------|---------------------------------------|--------------------------------------|
| Los eventos no pueden superar **2 horas de duración**. | Cliente | La institución tiene limitaciones de horario y disponibilidad de espacios asignados. |

### 🔹 Restricción 5
| Descripción de la restricción | Usuario que expresa esta restricción | Justificación para esta restricción |
|--------------------------------|---------------------------------------|--------------------------------------|
| El ingreso debe realizarse únicamente **con carnet institucional**. | Cliente / Administración | Control interno de seguridad para evitar accesos no autorizados. |
## 5.4 Modelo de Datos del Sistema

El modelo de datos define la estructura fundamental que utiliza la plataforma para almacenar y gestionar la información relacionada con eventos, asistentes, accesos, usuarios y auditorías.  
Este modelo garantiza integridad, consistencia y una correcta relación entre las entidades clave del sistema.

###  Entidades principales y sus atributos

#### **1. Evento**
- id_evento  
- título  
- descripción  
- fecha  
- hora  
- lugar  
- aforo_maximo  
- responsable_id  
- estado  
- fecha_creacion  

#### **2. Asistente**
- id_asistente  
- nombre  
- correo  
- teléfono  
- estado_inscripción  

#### **3. Inscripción**
- id_inscripcion  
- id_evento  
- id_asistente  
- fecha_registro  
- codigo_qr  
- estado  

#### **4. Control de Acceso**
- id_acceso  
- id_inscripcion  
- hora_entrada  
- hora_salida  
- validador_id  

#### **5. Usuario del Sistema**
- id_usuario  
- nombre  
- correo  
- rol (administrador, organizador, validador)  
- estado  

#### **6. Auditoría**
- id_auditoria  
- usuario_id  
- accion  
- entidad_afectada  
- fecha_accion  
---

### Diagrama de interfaz del usuario

~~~mermaid
flowchart LR

    %% Usuario general ingresa a la UI
    UsuarioGeneral[Usuario General] --> UI[Interacción con UI Web<br>Responsiva]
    UI --> Interfaz[Interfaz Web]

    %% Gestión de eventos
    Interfaz --> GE[Gestión de eventos]
    GE --> Eventos[Eventos]

    %% Inscripciones
    Interfaz --> INS[Inscripciones y formularios]
    INS --> Inscripciones[Inscripciones]

    %% Validación QR
    Interfaz --> QR[Escaneo y validación QR]
    QR --> ValidacionQR[Validación QR]

    %% Reportes
    Interfaz --> REP[Reportes y métricas]
    REP --> Reportes[Reportes]

    %% Gestión de usuarios
    Interfaz --> GU[Gestión de usuarios]
    GU --> Usuarios[Usuarios]
~~~



## 5.5 Escenarios de Calidad

A continuación, se presentan los escenarios de calidad que describen cómo debe comportarse la *Plataforma de Registro y Control de Eventos* ante diferentes situaciones críticas. Estos escenarios complementan los requisitos no funcionales, proporcionando una visión clara de las respuestas esperadas del sistema.

---

###  Escenario de Seguridad (RNF_001)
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

###  Escenario de Usabilidad (RNF_002)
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

###  Escenario de Disponibilidad (RNF_003)
**Estímulo:** El sistema recibe múltiples accesos simultáneos durante horarios hábiles.  
**Fuente:** Usuarios diversos.  
**Ambiente:** Alta demanda.  
**Respuesta del Sistema:**  
- Mantener disponibilidad operativa sin interrupciones.  
- Evitar caídas o fallos en la carga de datos.  

**Medición:**  
- Cumplir con un 99% de disponibilidad durante días hábiles.

---

###  Escenario de Compatibilidad (RNF_004)
**Estímulo:** Un usuario accede desde diferentes dispositivos (laptop, celular, tablet).  
**Fuente:** Usuario final.  
**Ambiente:** Dispositivos variados.  
**Respuesta del Sistema:**  
- Adaptar la interfaz a pantallas de diferentes tamaños.  
- Mantener la misma funcionalidad en todos los dispositivos.  

**Medición:**  
- La plataforma debe renderizar correctamente en al menos 3 resoluciones distintas.

---

###  Escenario de Rendimiento (RNF_005 / RNF_006)
**Estímulo:** El usuario realiza una acción clave (crear evento, validar QR, inscripción).  
**Fuente:** Usuario final.  
**Ambiente:** Operación normal y carga media.  
**Respuesta del Sistema:**  
- Procesar la acción sin retrasos visibles.  
- Garantizar fluidez en navegación y transacciones.  

**Medición:**  
- Tiempo de respuesta máximo: **2 segundos**.

---

###  Escenario de Escalabilidad (RNF_007)
**Estímulo:** Incremento en la cantidad de usuarios activos y eventos registrados.  
**Fuente:** Administrador del sistema.  
**Ambiente:** Crecimiento continuo.  
**Respuesta del Sistema:**  
- Mantener rendimiento adecuado.  
- Adaptarse sin afectar la experiencia del usuario.  

**Medición:**  
- Ser capaz de soportar el doble de usuarios sin disminuir la velocidad.

---

###  Escenario de Portabilidad (RNF_008)
**Estímulo:** El usuario accede a la plataforma desde un navegador móvil.  
**Fuente:** Usuario final.  
**Ambiente:** Dispositivo móvil.  
**Respuesta del Sistema:**  
- Asegurar compatibilidad total en navegadores móviles.  
- Permitir acceso sin instalación de aplicaciones adicionales.  

**Medición:**  
- Carga de interfaz en menos de 3 segundos en redes 4G.

