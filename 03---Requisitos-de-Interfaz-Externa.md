# 3. Requisitos de interfaz externa

Esta sección describe las interfaces externas necesarias para la interacción del sistema con los usuarios, el hardware disponible, otros sistemas de software y los medios de comunicación.

---

## 3.1 Interfaces de usuario

El sistema contará con una interfaz web intuitiva diseñada para facilitar la visualización y administración de tareas.  
Las características principales de la interfaz incluyen:

- Pantalla de inicio con el listado de tareas pendientes y completadas.
- Botones para agregar, modificar y eliminar tareas.
- Sección de informes generados automáticamente.
- Interfaz adaptable a dispositivos móviles y de escritorio.

### Ejemplo de interfaz

*(Captura proporcionada en el documento original)*  
![Interfaz de usuario](inserte_aqui_la_ruta_de_la_imagen_si_es_necesario)

---

## 3.2 Interfaces de hardware

El software debería funcionar en:

- Computadoras de escritorio y portátiles con conexión a Internet.
- Dispositivos móviles como celulares con sistema operativo Android o iOS.
- No se requiere hardware especializado adicional.  
  El único requisito es que los dispositivos dispongan de navegadores web modernos.

---

## 3.3 Interfaces de software

El sistema interactuará con:

- Base de datos SQL.
- Servicios REST (APIs) para la comunicación entre el frontend y el backend.
- Módulos internos de Django para manejo de autenticación y administración.
- Servicios de generación de reportes en el servidor.

---

## 3.4 Interfaces de comunicación

Las comunicaciones del sistema deben realizarse de forma segura mediante:

- **HTTPS** para garantizar la protección de datos durante el envío y recepción de información.
- Cifrado TLS/SSL para evitar accesos no autorizados.
- Conexión estable al servidor para el uso adecuado de las funciones del sistema.

---
