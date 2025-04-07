# Descripción General
Un emprendedor ha solicitado una aplicación sencilla para gestionar su inventario de productos en la bodega de su negocio. La aplicación será por consola, con almacenamiento en base de datos, registro de logs y un sistema básico de autenticación. El enfoque es práctico y funcional, buscando una solución simple sin complicaciones.

# Requerimientos Funcionales

## 1. **CRUD de Productos**
### **Descripción**
El sistema debe permitir la creación, consulta, actualización y eliminación de productos en el inventario.

### **Criterios de aceptación**
- Un usuario autenticado debe poder:
  1. **Crear** un producto ingresando nombre, descripción, cantidad inicial, precio unitario y categoría.
  2. **Consultar** productos individuales o listarlos todos, mostrando sus atributos.
  3. **Actualizar** cualquier atributo de un producto existente.
  4. **Eliminar** un producto del inventario si ya no se necesita.

### **Restricciones y validaciones**
- No se deben permitir nombres de productos duplicados.
- La cantidad debe ser un número entero no negativo.
- El precio debe ser un número decimal positivo.
- Las categorías deben estar predefinidas y almacenadas en el sistema *(consultar)

---

## 2. **Gestión de Stock**
### **Descripción**
El sistema debe permitir modificar la cantidad de productos cuando se vendan o se reciban nuevas unidades.

### **Criterios de aceptación**
- Un usuario autenticado debe poder:
  1. **Disminuir** la cantidad de productos cuando se vendan unidades.
  2. **Aumentar** la cantidad de productos al recibir nuevas unidades.
  3. No permitir que la cantidad de un producto sea negativa.

### **Restricciones y validaciones**
- Validación de cantidad: El nuevo valor de stock debe ser mayor o igual a cero.

- Solo valores numéricos enteros positivos deben aceptarse como entrada de cantidad.

- Solo usuarios autenticados pueden realizar operaciones de modificación de stock.

- Validar existencia del producto antes de modificar su cantidad.


## 3. **Filtrado y Búsqueda**
### **Descripción**
El sistema debe permitir a los usuarios buscar productos por nombre y filtrar por categoría para facilitar la consulta de inventario.

### **Criterios de aceptación**
- Un usuario autenticado debe poder:
  1. Buscar un producto escribiendo su nombre.
  2. Filtrar la lista de productos según una categoría específica.
  3. La búsqueda debe ser insensible a mayúsculas y minúsculas.

### **Restricciones y validaciones**
- Si no hay coincidencias en la búsqueda, se debe mostrar un mensaje indicando que el producto no existe.
- Normalización del texto para garantizar consistencia con los datos almacenados.
- No se deben permitir búsquedas vacías (ej. input en blanco).
- Solo usuarios que hayan iniciado sesión pueden acceder al menú de búsqueda.

## 4. **Generación de Reportes**
### **Descripción**
El sistema debe generar reportes con información clave del inventario.

### **Criterios de aceptación**
- Un usuario autenticado debe poder generar los siguientes reportes:
  1. **Resumen general:** Total de productos registrados.
  2. **Valor total del inventario:** Suma del precio unitario × cantidad de todos los productos.
  3. **Listado de productos agotados:** Productos con stock igual a `0`.

### **Restricciones y validaciones**
- Los reportes deben actualizarse en tiempo real al consultar la información dada cualquier actualización de los productos.
-Los reportes deben imprimirse por consola en formato claro, con separación visual por producto.

## 5. **Autenticación**
### **Descripción**
El sistema debe proteger el acceso mediante un mecanismo de autenticación por nombre de usuario y contraseña.

### **Criterios de aceptación**
- Un usuario debe:
  1. Iniciar sesión con nombre de usuario y contraseña.
  2. Recibir un mensaje de error si las credenciales son incorrectas.

### **Restricciones y validaciones**
- Solo los usuarios autenticados pueden acceder a las funciones del sistema.
- Los intentos de inicio de sesión deben registrarse en logs, tanto si son exitosos como si fallan.
- No se debe permitir el acceso si el nombre de usuario no existe o si la contraseña no coincide, aunque el nombre de usuario sea válido.
- No se permite el registro de usuarios duplicados (nombre de usuario ya existente).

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

###  **Pasos para especificar mejor el requerimiento**

1. **Claridad en los requisitos**: Definir detalladamente cada funcionalidad del sistema.
2. **Definir restricciones y criterios de aceptación**: Especificar valores permitidos y reglas de negocio.
3. **Revisión con el equipo y cliente (profesor quizá)**: Consultar para validar que los requisitos cubren la necesidad real.
4. **Documentar supuestos asumidos**: Explicar cualquier decisión tomada (ejemplo: filtrado avanzado, creación de categorías).

Nos preguntamos: **¿Estamos resolviendo el problema correcto?**

Para responder esto:

- Revisamos si las funcionalidades (CRUD, stock, autenticación, reportes) abordan correctamente las necesidades del usuario.
- Validamos que la interfaz CLI sea intuitiva y accesible.
- Comparamos los requerimientos con escenarios de uso reales.
- Realizamos las preguntas necesarias a nuestro cliente (profesor en este caso).


# Verificación

## ¿Cómo asegurarías que el programa cumpla el requerimiento? (Verificación)

La verificación consiste en confirmar que el producto corresponde a sus especificaciones. Para asegurarnos de que el programa cumple con lo definido, se diseñan pruebas funcionales que permiten verificar, paso a paso, cada uno de los requerimientos establecidos.

###  **Métodos de verificación**

1. **Pruebas unitarias e integración**: Evaluar cada operación del CRUD, gestión de stock, búsqueda y reportes.
2. **Validación manual**: Probar escenarios de uso reales con datos extremos (ejemplo: stock en `0`).
3. **Registro de logs y manejo de errores**: Implementar Log4J para registrar eventos importantes.
4. **Revisión de código y retroalimentación**: Realizar revisiones dentro del equipo y validar los resultados con el profesor.

Nos preguntamos: **¿Estamos resolviendo correctamente el problema?**

Para asegurar que el software cumple con los requerimientos:

- Se ejecutarán pruebas funcionales en la consola.
- Se contrastarán los resultados esperados con los obtenidos.
- Se validará el almacenamiento correcto de datos (BD).
- Se revisarán los logs generados.

