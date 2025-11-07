# 3. Requisitos de interfaz externa

Esta sección describe las interfaces necesarias para que la plataforma pueda interactuar con los usuarios, el hardware disponible, otros sistemas de software y los medios de comunicación utilizados para la transmisión de datos.

---

## 3.1 Interfaces de usuario

La Plataforma de Registro y Control de Eventos contará con una **interfaz web responsiva**, diseñada para funcionar correctamente en computadoras, tablets y dispositivos móviles.

### Elementos principales de la interfaz:
- Página de **inicio de sesión** con roles diferenciados (Administrador, Organizador, Validador, Asistente).
- Panel de **administrador**, donde se gestionan usuarios, roles y configuraciones globales.
- Panel de **organizador**, con funciones para crear eventos, editar información, gestionar aforos, revisar inscripciones y generar reportes.
- Vista para **asistentes**, donde pueden inscribirse, descargar su código QR y consultar información del evento.
- Interfaz para **validadores**, optimizada para escaneo rápido de códigos QR.
- Tablas dinámicas, formularios validados, barras de navegación y mensajes emergentes (alertas/confirmaciones).
- Diseño responsivo para uso fluido en dispositivos móviles durante escaneos o consultas rápidas.

---

## 3.2 Interfaces de hardware

El sistema se utilizará en diferentes tipos de dispositivos, todos con conexión a internet:

- **Computadores de escritorio y laptops**, utilizados principalmente por administradores y organizadores.
- **Tablets o celulares**, utilizados principalmente por validadores para escanear códigos QR en la entrada/salida del evento.
- **Dispositivos móviles de asistentes**, para mostrar el código QR al momento del registro.

### Requisitos de hardware:
- Cámara funcional (para validadores).
- Dispositivo capaz de ejecutar un navegador moderno.
- Conexión a internet estable durante los eventos.

---

## 3.3 Interfaces de software

El sistema requiere interacción con diferentes componentes de software:

- **Sistema operativo:** Windows, Linux, Android, iOS (dependiendo del dispositivo).
- **Navegadores compatibles:** Google Chrome, Microsoft Edge, Firefox (versiones actualizadas).
- **Backend:** Python con Django.
- **Base de datos:** SQL (MySQL / PostgreSQL / SQLite según despliegue).
- **API REST interna**, utilizada para:
  - Validación de QR.
  - Registro de accesos.
  - Consulta de aforo en tiempo real.
  - Obtención de listas de inscritos.
- **Servicios de correo / notificaciones** para enviar:
  - Confirmaciones de inscripción.
  - Recordatorios.
  - Cambios en el evento.

---

## 3.4 Interfaces de comunicación

La plataforma utiliza medios de comunicación seguros para intercambio de información:

- **Protocolo HTTPS** para garantizar seguridad en la transmisión de datos.
- **Cifrado TLS/SSL** entre cliente y servidor.
- **Validación en tiempo real** mediante peticiones API para control de acceso y aforo.
- **Notificaciones por correo electrónico**, enviadas a través de un servicio SMTP o API de terceros.
- **Logs del sistema** para registrar accesos, escaneos, inscripciones y actividades administrativas.
- **Comunicación interna** entre módulos mediante el framework Django (ORM, middleware, servicios).

---


