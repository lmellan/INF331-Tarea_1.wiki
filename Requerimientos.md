# Descripción General
Un emprendedor ha solicitado una aplicación sencilla para gestionar su inventario de productos en la bodega de su negocio. La aplicación será por consola, con almacenamiento en base de datos, registro de logs y un sistema básico de autenticación. El enfoque es práctico y funcional, buscando una solución sencilla sin complicaciones.


# Requerimientos Funcionales

### 1. **CRUD de Productos**
El sistema debe permitir a los usuarios agregar, consultar, actualizar y eliminar productos del inventario. Cada producto debe tener los siguientes atributos:

- **Nombre**
- **Descripción**
- **Cantidad disponible**
- **Precio unitario**
- **Categoría** (Ejemplo: Electrónica, Ropa, Alimentos, etc.)

### 2. **Gestión de Stock**
Permitir actualizar la cantidad de productos cuando se vendan o se reciban nuevas unidades.

### 3. **Filtrado y Búsqueda**
Permitir a los usuarios filtrar y buscar productos por nombre o categoría.

### 4. **Generación de Reportes**
Mostrar un resumen con:
- Total de productos en inventario.
- Valor total del inventario.
- Listado de productos agotados.

### 5. **Autenticación**
Proteger el acceso con un sistema de autenticación por nombre de usuario y contraseña.

# Requerimientos No Funcionales

- **Lenguaje:** Java 17.
- **Interfaz de Usuario:** Línea de comandos (CLI), con menús y mensajes intuitivos.
- **Estructura del Código:** Modularidad mediante separación en paquetes.
- **Manejo de Excepciones:** Implementación de control de errores para evitar fallos en la ejecución.
- **Registro de Logs:** Consola y/o archivo usando Log4J.
- **Escalabilidad:** Diseño flexible para futuras expansiones (ejemplo: migrar a interfaz gráfica).


# Validación

## ¿Cómo especificar mejor el requerimiento?
La validación verifica que los requisitos aborden correctamente el problema planteado. En este caso, se evalúa que los requerimientos funcionales (como el CRUD de productos, reportes, autenticación y persistencia) resuelvan correctamente la necesidad real del emprendedor: gestionar de forma simple y efectiva su inventario.

Para especificar mejor el requerimiento:

- Se detallan todas las funcionalidades esperadas, evitando ambigüedades.
- Se define con claridad el formato de almacenamiento (`base de datos` o `archivo local`) y la interfaz de uso (CLI).
- Se considera el perfil del usuario (un emprendedor que busca una solución simple y práctica).
- Se delimita el alcance del proyecto, considerando el tiempo y herramientas disponibles.

Nos preguntamos: **¿Estamos resolviendo el problema correcto?**

Para garantizar la validación:

- Se revisan los requisitos en función del problema planteado.
- Se evalúa si las funcionalidades solicitadas (CRUD, stock, autenticación, reportes) abordan correctamente las necesidades del usuario.
- Se comprueba que la interfaz CLI sea lo suficientemente intuitiva y accesible.
- Se comparan los requerimientos con escenarios de uso reales.


# Requerimientos Bien Definidos

## 1. **CRUD de Productos**

### **Descripción**
El sistema debe permitir la creación, consulta, actualización y eliminación de productos en el inventario.

### **Criterios de aceptación**
Un usuario autenticado debe poder:
1. **Crear** un producto ingresando nombre, descripción, cantidad inicial, precio unitario y categoría.
2. **Consultar** productos individuales o listarlos todos, mostrando sus atributos.
3. **Actualizar** cualquier atributo de un producto existente.
4. **Eliminar** un producto del inventario si ya no se necesita.

### **Restricciones y validaciones**
- No se deben permitir nombres de productos duplicados.
- La cantidad debe ser un número entero no negativo.
- El precio debe ser un número decimal positivo.
- Las categorías deben estar predefinidas y almacenadas en el sistema.

---

## 2. **Gestión de Stock**

### **Descripción**
El sistema debe permitir modificar la cantidad de productos cuando se vendan o se reciban nuevas unidades.

### **Criterios de aceptación**
Un usuario autenticado debe poder:
1. **Disminuir** la cantidad de productos cuando se vendan unidades.
2. **Aumentar** la cantidad de productos al recibir nuevas unidades.
3. No permitir que la cantidad de un producto sea negativa.

### **Restricciones y validaciones**
- No se pueden registrar ventas de productos con cantidad en `0`.
- Se debe mostrar un mensaje de advertencia si un producto queda con stock bajo (por ejemplo, menor a `5` unidades).

---

## 3. **Filtrado y Búsqueda**

### **Descripción**
El sistema debe permitir a los usuarios buscar productos por nombre y filtrar por categoría para facilitar la consulta de inventario.

### **Criterios de aceptación**
Un usuario autenticado debe poder:
1. Buscar un producto escribiendo su nombre.
2. Filtrar la lista de productos según una categoría específica.
3. La búsqueda debe ser insensible a mayúsculas y minúsculas.

### **Restricciones y validaciones**
- Si no hay coincidencias en la búsqueda, se debe mostrar un mensaje indicando que el producto no existe.

---

## 4. **Generación de Reportes**

### **Descripción**
El sistema debe generar reportes con información clave del inventario.

### **Criterios de aceptación**
Un usuario autenticado debe poder generar los siguientes reportes:
1. **Resumen general:** Total de productos registrados.
2. **Valor total del inventario:** Suma del precio unitario × cantidad de todos los productos.
3. **Listado de productos agotados:** Productos con stock igual a `0`.

### **Restricciones y validaciones**
- Los reportes deben actualizarse en tiempo real al consultar la información.

---

## 5. **Autenticación**

### **Descripción**
El sistema debe proteger el acceso mediante un mecanismo de autenticación por nombre de usuario y contraseña.

### **Criterios de aceptación**
Un usuario debe:
1. Iniciar sesión con nombre de usuario y contraseña.
2. Recibir un mensaje de error si las credenciales son incorrectas.
3. Ser bloqueado tras `3` intentos fallidos consecutivos durante `10` minutos.

### **Restricciones y validaciones**
- Solo los usuarios autenticados pueden acceder a las funciones del sistema.
- Los intentos de inicio de sesión deben registrarse en logs, tanto si son exitosos como si fallan.

---


