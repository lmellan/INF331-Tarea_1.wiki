
# Experiencia de uso, fallos y recomendaciones sobre **Greentest.ai**

Durante el uso de la plataforma **Greentest.ai** para la generación de pruebas automatizadas, se detectaron los siguientes problemas y oportunidades de mejora:

## Fallos o problemas operativos

1. ### **Problemas con el cursor al editar nombres de pruebas**  
   Al modificar el nombre de una prueba, el comportamiento del cursor es errático. Por ejemplo, si se edita el nombre *"Lista inventarios"* y se posiciona el cursor al final de la palabra *"Lista"*, al escribir una letra, el cursor salta automáticamente al final del texto completo, lo que dificulta la edición precisa del nombre.

2. ### **Selector de múltiples pruebas no funciona correctamente**  
   Al seleccionar múltiples pruebas utilizando el checkbox (selector), las acciones como eliminar o ejecutar solo se aplican a la prueba que se clickea directamente, y no a todas las seleccionadas. Esto puede llevar a errores o confusión en la gestión masiva de pruebas.

3. ### **Falta de respaldo para pruebas eliminadas**  
   Actualmente, una vez eliminada una prueba, no existe una forma de recuperarla. Sería recomendable contar con una papelera o sistema de respaldo para recuperar pruebas eliminadas accidentalmente.

4. ### **Roles de miembros poco claros y limitados**
   No es del todo claro cuáles son los roles que se pueden asignar a los miembros del equipo. Además, las opciones disponibles parecen ser muy limitadas (solo 2 roles). Sería útil contar con mayor flexibilidad y descripción de permisos por rol para facilitar el trabajo colaborativo.

5. ### **Tamaño del botón “Guardar nueva versión”**
   El botón “Guardar nueva versión” tiene un tamaño muy reducido, lo que provoca que el texto quede ajustado al borde del botón. Sería recomendable aumentar su tamaño o aplicar un padding más generoso para mejorar la legibilidad y la estética.

![image](https://github.com/user-attachments/assets/e84e6e02-d9a2-4a66-b428-30a035612fcf)


## Recomendaciones de mejora

1. ### **Guía para crear mejores prompts con IA**  
   Al generar pruebas mediante IA, sería muy útil incluir una guía o sugerencias para que el usuario sepa cómo redactar un buen prompt. Esto mejoraría significativamente la calidad y precisión de las pruebas generadas.

2. ### **Integración con Git**  
   Se recomienda integrar la plataforma con sistemas de control de versiones como Git. Esto permitiría vincular las pruebas generadas directamente con los repositorios de código, facilitando su seguimiento, versionamiento y automatización en flujos CI/CD.

3. ### **Reordenar las pruebas**
   Sería útil permitir al usuario reordenar las pruebas manualmente o mediante criterios como nombre, fecha de creación o tipo, estado. Esto facilitaría su organización, especialmente cuando se trabaja con un gran número de pruebas.

4. ### **Asignación de pruebas a miembros del equipo**
   Sería útil que al crear una prueba se pudiera asignar directamente a un miembro del equipo, es decir, que aparezca un selector con los miembros y que se les notificará una vez asignados a dicha prueba. Esto permitiría una mejor organización del trabajo y claridad en la distribución de responsabilidades.





