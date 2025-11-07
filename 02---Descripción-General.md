
# 2. Descripción General

---

## 2.1 Perspectiva del Producto

La *Plataforma de Registro y Control de Eventos* es una herramienta diseñada para facilitar la organización y administración de eventos, permitiendo que tanto organizadores como asistentes puedan interactuar de forma clara, rápida y segura.

El sistema funcionará como una solución centralizada donde los organizadores podrán crear eventos, gestionar inscripciones, controlar el acceso mediante códigos QR y visualizar reportes en tiempo real. Los asistentes podrán registrarse fácilmente y recibir su comprobante digital de ingreso.

El producto busca eliminar procesos manuales, reducir errores, mejorar la logística y proporcionar una experiencia más ordenada en la gestión de eventos.

---

## 2.2 Funciones del Producto

- Crear y gestionar eventos con su información completa.
- Registrar e inscribir a los asistentes.
- Generar automáticamente un código QR único para cada asistente.
- Validar la entrada y salida mediante escaneo del QR.
- Monitorear el aforo disponible en tiempo real.
- Enviar notificaciones importantes a los asistentes.
- Generar reportes de inscripciones, accesos y asistencia final.
- Proporcionar un panel administrativo fácil de usar.

Estas funciones permiten un manejo más organizado y un control preciso antes, durante y después del evento.

---

## 2.3 Clases de Usuario y Características

| **Tipo de Usuario**        | **Descripción** |
|----------------------------|------------------|
| **Organizador**           | Crea y administra eventos, revisa inscripciones, controla el aforo y descarga reportes. |
| **Asistente**             | Se registra a los eventos, recibe su código QR y accede al evento. |
| **Validador**             | Escanea los códigos QR para registrar entrada y salida de los asistentes. |
| **Administrador del Sistema** | Supervisa la plataforma, gestiona usuarios y da soporte técnico. |

Cada usuario tiene permisos y accesos específicos según sus responsabilidades.

---

## 2.4 Entorno Operativo

- **Computadores / Portátiles:** Windows 10/11, Linux, navegadores modernos como Chrome y Edge.
- **Dispositivos Móviles:** Android y iOS mediante navegador web, con cámara funcional para escaneo de QR.
- **Tabletas:** Soporte en pantallas responsivas a través de navegador web.

El sistema funciona mediante conexión segura usando HTTPS.

---

## 2.5 Restricciones de Diseño

- El sistema debe desarrollarse con **Python**, **Django**, **HTML**, **CSS** y **SQL**.
- Debe operar completamente desde un navegador, sin necesidad de instalar aplicaciones.
- La interfaz debe ser responsiva y funcional en diferentes tamaños de pantalla.
- Debe cumplir buenas prácticas de seguridad y protección de datos.

---

## 2.6 Documentación para el Usuario

- **Manual de usuario básico** con explicaciones claras.
- **Guía rápida** para inscripción y generación de QR.
- **Instrucciones para validadores** sobre el uso del módulo de escaneo.
- Material visual de apoyo (imágenes o videos cortos).

---

## 2.7 Supuestos y Dependencias

- Los usuarios disponen de conexión estable a internet.
- Los dispositivos móviles cuentan con cámara funcional para escanear QR.
- Los organizadores actualizarán la información de los eventos.
- El servidor web tendrá disponibilidad adecuada.
- Los navegadores utilizados estarán actualizados.

