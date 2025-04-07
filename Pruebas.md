# Estrategia de Pruebas

El objetivo del proceso de pruebas es garantizar el correcto funcionamiento de la aplicación sobre un inventario de productos, validando cada funcionalidad de manera aislada y en conjunto. Para asegurar la calidad del sistema, se implementará una estrategia de pruebas estructurada en tres ciclos. El proceso se basa en **pruebas unitarias** automatizadas, con el registro y gestión de pruebas en **GreentestIA**.

### ¿Cómo vamos a probar?
1. **Pruebas unitarias**: Validación individual de cada método del servicio de productos.
2. **Pruebas funcionales**: Verificación de flujos completos de uso de la aplicación.
3. **Pruebas cruzadas**: Revisión del código y ejecución de pruebas entre los miembros del equipo.

### ¿Quién prueba qué?
- **Cada desarrollador (integrante del equipo)** es responsable de escribir y ejecutar pruebas unitarias para las funciones que implementa.
- **Las pruebas funcionales** se revisarán en equipo para validar la integración de componentes.
- **El registro de pruebas** se realizará en **GreentestIA** para documentar los resultados y asegurar la trazabilidad.

# Implementación de Pruebas

Para las pruebas se utilizan las siguientes herramientas:

- **JUnit 5**: Framework para pruebas unitarias.
- **Mockito**: Simulación de dependencias para pruebas sin acceder a la base de datos real.

### ProductoServicesTest

La clase `ProductoServicesTest` ha sido desarrollada para validar el correcto funcionamiento de los métodos principales del servicio de productos. 

Cada método de prueba sigue la siguiente estructura:
1. **Escenario de prueba**: Se establece el contexto inicial.
2. **Definición del comportamiento esperado**: Se utiliza `when()` para definir la respuesta simulada.
3. **Ejecución del método del servicio**: Se ejecuta la funcionalidad a probar.
4. **Validación del resultado**: Se utilizan aserciones como `assertEquals()` y `assertTrue()` para verificar el comportamiento esperado.

Se utiliza una convención para nombrar las pruebas, denominada **MDE**:
- `Method_DO?_Expect` (Ejemplo: `createProduct_ValidInput_Success`)

Para ejecutar las pruebas, se utiliza el siguiente comando en la raíz del proyecto:
```sh
mvn test
```

# Registro de Pruebas en GreentestIA
Todas las pruebas se registrarán en **GreentestIA** para mantener un historial detallado y facilitar el análisis de resultados. Cada prueba incluirá los siguientes datos:

- **Id_Test**: Identificador único de la prueba.
- **Entrada al sistema**: Datos de entrada o escenario a evaluar.
- **Resultado esperado**: Comportamiento esperado del sistema.
- **Resultado obtenido**: Resultado real tras la ejecución.
- **Fallo o éxito**: Comparación entre el resultado esperado y el obtenido.
- **Comentario adicional**: Observaciones relevantes.

# Ciclo de Pruebas

### Ciclo 1: Primera ejecución de pruebas
1. Preparación individual de los casos de prueba.
2. Ejecución de pruebas en entornos locales.
3. Registro de resultados en **GreentestIA**.

### Ciclo 2: Consolidación y ejecución conjunta
1. Integración de los casos de prueba en un conjunto unificado.
2. Ejecución de pruebas en conjunto sobre el programa.

### Ciclo 3 (Opcional): Pruebas adicionales
Si se detectan errores o inconsistencias, se realizará un tercer ciclo con:
1. Ajustes en las pruebas.
2. Nueva ejecución y validación de resultados.
3. Registro final en **GreentestIA**.

## Resultado de pruebas:
Luego de analizar las pruebas registradas en **GreenTestIA** y los ciclos de testeo, se identificaron casos asociados a requerimientos no funcionales que no eran necesarios para este contexto. Por ejemplo, ingresar el precio de un objeto con valor negativo. Se optó por asumir ciertas buenas prácticas en el uso del software, más que implementarlas y validarlas directamente en el código.

Por esta razón, algunas pruebas que no pasaron en el primer ciclo no fueron abordadas en el segundo, ya que no se consideraron prioritarias para el funcionamiento general del sistema.

![image](https://github.com/user-attachments/assets/480bc105-2d2c-4f35-92e5-c13fb3959139)

En la imagen se puede ver el porcentaje de éxito de las pruebas en el C1 y en el C2.



