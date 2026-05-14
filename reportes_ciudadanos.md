# Sistema de Reportes Ciudadanos

## 📌 Descripción
Este sistema permite a los ciudadanos reportar problemas urbanos como huecos, basura, fallas en alumbrado público, entre otros, facilitando la gestión y solución por parte de las autoridades.

---

## ✅ Requerimientos Funcionales

### 👤 Gestión de Usuarios
- RF01: El sistema debe permitir el registro de nuevos usuarios.
- RF02: El sistema debe permitir el inicio de sesión mediante correo y contraseña.
- RF03: El sistema debe permitir cerrar sesión.
- RF04: El sistema debe permitir la recuperación de contraseña.
- RF05: El sistema debe permitir editar el perfil del usuario.

---

### 📍 Gestión de Reportes
- RF06: El usuario debe poder crear un reporte.
- RF07: El usuario debe seleccionar el tipo de problema (hueco, basura, alumbrado, etc.).
- RF08: El usuario debe ingresar una descripción del problema.
- RF09: El usuario debe adjuntar imágenes al reporte.
- RF10: El usuario debe seleccionar la ubicación del reporte en un mapa.
- RF11: El sistema debe registrar la fecha y hora del reporte.
- RF12: El usuario debe poder editar un reporte antes de ser atendido.
- RF13: El usuario debe poder eliminar su propio reporte.

---

### 🗺️ Visualización
- RF14: El sistema debe mostrar los reportes en un mapa.
- RF15: El sistema debe permitir ver detalles de cada reporte.
- RF16: El sistema debe permitir filtrar reportes por tipo.
- RF17: El sistema debe permitir filtrar reportes por estado.
- RF18: El sistema debe permitir buscar reportes por ubicación.

---

### 📋 Gestión de Estados
- RF19: El sistema debe manejar estados de reportes (pendiente, en proceso, resuelto).
- RF20: El usuario debe poder ver el estado de sus reportes.
- RF21: El sistema debe notificar al usuario cuando el estado cambie.

---

### 🛠️ Administración
- RF22: El administrador debe poder ver todos los reportes.
- RF23: El administrador debe poder cambiar el estado de un reporte.
- RF24: El administrador debe asignar reportes a personal encargado.
- RF25: El administrador debe eliminar reportes inapropiados.
- RF26: El administrador debe filtrar y buscar reportes.

---

### 🔔 Notificaciones
- RF27: El sistema debe enviar notificaciones al usuario sobre cambios en sus reportes.
- RF28: El sistema debe enviar confirmación al crear un reporte.

---

### 📊 Historial y Seguimiento
- RF29: El usuario debe poder ver el historial de sus reportes.
- RF30: El sistema debe almacenar el historial de cambios de estado.

---

### ⭐ Funcionalidades Adicionales
- RF31: El sistema debe permitir calificar la atención del reporte.
- RF32: El sistema debe permitir votar por reportes de otros usuarios.
- RF33: El sistema debe mostrar los reportes más relevantes.
- RF34: El sistema debe permitir compartir reportes.

---

## ⚙️ Requerimientos No Funcionales

### ⚡ Rendimiento
- RNF01: El sistema debe cargar las páginas principales en un tiempo máximo de 3 segundos.
- RNF02: El sistema debe soportar al menos 100 usuarios concurrentes sin degradación significativa.
- RNF03: Las consultas al mapa deben responder en menos de 2 segundos.
- RNF04: La carga de imágenes no debe superar los 5 segundos.

---

### 🔒 Seguridad
- RNF05: El sistema debe cifrar las contraseñas de los usuarios.
- RNF06: El sistema debe implementar autenticación mediante usuario y contraseña.
- RNF07: El sistema debe proteger contra ataques comunes (SQL Injection, XSS).
- RNF08: Solo los administradores pueden modificar el estado de los reportes.
- RNF09: El sistema debe manejar sesiones seguras.

---

### 📱 Usabilidad
- RNF10: La interfaz debe ser intuitiva y fácil de usar.
- RNF11: El sistema debe ser responsive (adaptable a celular, tablet y PC).
- RNF12: El usuario debe poder crear un reporte en máximo 5 pasos.
- RNF13: Los mensajes del sistema deben ser claros y comprensibles.

---

### 🌐 Disponibilidad
- RNF14: El sistema debe estar disponible el 99% del tiempo.
- RNF15: El sistema debe permitir acceso 24/7.

---

### 📊 Escalabilidad
- RNF16: El sistema debe permitir agregar más usuarios sin afectar el rendimiento.
- RNF17: La arquitectura debe permitir futuras integraciones (APIs externas, apps móviles).

---

### 🗄️ Mantenibilidad
- RNF18: El código debe estar organizado y documentado.
- RNF19: El sistema debe permitir actualizaciones sin afectar su funcionamiento.
- RNF20: Debe ser fácil corregir errores y agregar nuevas funcionalidades.

---

### 🔄 Fiabilidad
- RNF21: El sistema debe evitar la pérdida de datos.
- RNF22: Debe contar con copias de seguridad periódicas.
- RNF23: El sistema debe manejar errores sin colapsar.

---

### 📡 Compatibilidad
- RNF24: El sistema debe funcionar en navegadores modernos (Chrome, Edge, Firefox).
- RNF25: Debe ser compatible con sistemas operativos móviles y de escritorio.

---

### 📁 Almacenamiento
- RNF26: El sistema debe almacenar imágenes de reportes de forma eficiente.
- RNF27: Debe limitar el tamaño de archivos subidos (máximo 5MB por imagen).

---

### 🔔 Notificaciones
- RNF28: Las notificaciones deben enviarse en menos de 5 segundos tras un cambio.
- RNF29: El sistema debe garantizar la entrega de notificaciones.