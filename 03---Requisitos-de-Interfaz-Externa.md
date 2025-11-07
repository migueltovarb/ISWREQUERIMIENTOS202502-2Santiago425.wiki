# 3. Requisitos de interfaz externa

---

## 3.1 Interfaces de usuario

La interfaz de usuario está diseñada para que cualquier persona pueda utilizar la plataforma sin necesidad de conocimientos avanzados.  
El sistema debe permitir a los usuarios registrar eventos, consultar información, ver notificaciones y acceder a todos los módulos de manera clara.

La plataforma mostrará una vista principal donde se puedan visualizar los eventos creados, sus fechas, responsables y estado actual.  
También incluirá botones y paneles que faciliten la navegación entre las diferentes funciones.

**Vista principal del sistema:**
<img width="1237" height="687" alt="image" src="https://github.com/user-attachments/assets/bd6234d7-51d6-4915-a63e-870e01cad65d" />


---

## 3.2 Interfaces de hardware

Para asegurar el acceso desde diferentes tipos de dispositivos, el sistema deberá funcionar correctamente en:

- **Computadores de escritorio y portátiles** conectados a Internet.
- **Dispositivos móviles** como celulares y tabletas.
- Sistemas operativos modernos como **Windows 10/11**, **Linux**, **Android** o **iOS**.
- No se requiere hardware especializado; basta con que el usuario tenga un **navegador actualizado** (Chrome, Edge o Firefox).

Este enfoque garantiza que la plataforma esté disponible para cualquier usuario, ya sea en el trabajo, desde casa o desde un dispositivo móvil.

---

## 3.3 Interfaces de software

El sistema debe interactuar con distintos componentes de software para funcionar de manera adecuada.  
Entre las interfaces necesarias se encuentran:

- **Base de datos SQL**, donde se almacenará la información de los eventos, usuarios y registros.
- **APIs REST**, utilizadas para comunicar el frontend con el backend de forma rápida y segura.
- Compatibilidad con navegadores modernos para asegurar una correcta visualización.
- Integración con herramientas de autenticación que garanticen seguridad en la sesión.

Estas interfaces permiten que el sistema mantenga un buen rendimiento y una comunicación estable entre sus módulos.

---

## 3.4 Interfaces de comunicación

Para garantizar la protección de los datos y una comunicación confiable, la plataforma utilizará:

- **Protocolo HTTPS**, que cifra la información enviada entre el servidor y el usuario.
- Envío de **notificaciones por correo electrónico** o por el sistema interno cuando se cree un evento, se modifique o esté próximo a vencer.
- Mensajes internos dentro de la plataforma que permitan una comunicación clara entre administradores y usuarios.

Estas interfaces aseguran que la información se transmita de forma segura y que los usuarios estén siempre informados de los cambios importantes en sus eventos.

