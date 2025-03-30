
## Organización del Proyecto  

- **Lenguaje:** Java  
- **Framework:** Spring Boot  
- **IDE:** Visual Studio Code e IntelliJ IDEA  
- **Control de versiones:** GitHub  
- **Estructura del Backend:** Separación en **entidades**, **repositorios**, **controladores** y **servicios**  
- **Estructura de carpetas:** Estándar para proyectos Spring Boot  

## Gestión del Código Fuente  

### Estrategia de Administración  
El proyecto utiliza **Git Flow**, un modelo de ramificación estructurado que facilita la colaboración y la estabilidad del código.  

#### Justificación:  
1. **Claridad y organización:** Define ramas específicas para cada etapa del desarrollo.  
2. **Colaboración eficiente:** Permite que cada desarrollador trabaje en su propia funcionalidad sin afectar la versión estable.  
3. **Pruebas e integración progresiva:** La rama `develop` funciona como entorno de pruebas antes de pasar a producción.  
4. **Adecuado para proyectos escalables:** Es un estándar en la industria para equipos de desarrollo.  

### Estructura de Ramas  
- **`main`** → Versión estable y lista para producción.  
- **`develop`** → Rama de integración donde se consolidan nuevas funcionalidades antes de ser liberadas.  
- **`feature/<nombre>`** → Ramas para el desarrollo de nuevas funcionalidades (ejemplo: `feature/CRUD-productos`).  
- **`hotfix/<nombre>`** → Ramas dedicadas a la corrección de errores críticos en producción.  

## Normas de Desarrollo  

### Protección de Ramas  
Para garantizar la estabilidad del código, se aplican las siguientes reglas en GitHub:  
- **Prohibido el push directo** en `main` y `develop`.  
- **Pull Requests obligatorios** para fusionar cambios en `develop` o `main`.  
- **Revisión obligatoria** por al menos un integrante del equipo antes de aprobar cambios.  
- **Pruebas automatizadas** previas a la aprobación de cualquier Pull Request.  

### Convenciones para Commits y Ramas  
- Los commits deben ser descriptivos y seguir el formato:  
  ```
  tipo: descripción breve
  ```
  Ejemplo:  
  ```
  fix: corregir validación de stock
  feat: agregar módulo de reportes
  ```
- Los nombres de ramas deben seguir la estructura:  
  ```
  tipo/nombre-funcionalidad
  ```
  Ejemplo:  
  ```
  feature/agregar-reportes
  fix/corregir-bug-pagos
  ```

### Proceso de Integración  
1. Cada nueva funcionalidad se desarrolla en una rama `feature/<nombre>`.  
2. Una vez completada, se crea un **Pull Request** para fusionarla en `develop`.  
3. El código se revisa, prueba y, tras ser aprobado, se integra en `develop`.  
4. Cuando la versión está lista, `develop` se fusiona en `main` para su despliegue.  

## Manejo de Logs  

Para la correcta gestión de logs en el proyecto, se siguen las siguientes reglas:  
- **Niveles de logs:** Se usan `INFO`, `WARN`, `ERROR`, entre otros.  
- **Salida en consola:** Solo se muestran los logs de nivel `WARN` y `ERROR` para evitar ruido en el entorno de desarrollo.  
- **Archivo de logs:** Todos los logs, incluidos los de nivel `INFO`, se almacenan en un archivo llamado `app.log` dentro de la carpeta de logs del proyecto.  
- **Librería utilizada:** Se emplea **Log4j2** como sistema de logging.  
- **Formato de logs:** Se sigue un formato estructurado con fecha, nivel y mensaje para facilitar el monitoreo y debugging.  





## Comunicación y Seguimiento  

Para mejorar la coordinación del equipo, se utilizan las siguientes herramientas:  
- **GitHub:** Gestión de versiones y control de cambios.  
- **Slack:** Canal del equipo con integración a GitHub para visualizar commits, pull requests y merges.  


## Evidencia del Flujo de Trabajo  

El desarrollo del proyecto se documentará con las siguientes evidencias:  

1. **Estructura del Proyecto en VS Code** (una vez esté en GitHub).  
2. **Historial de commits y ramas en GitHub** (evidencia de uso de Git Flow).  


   <img src="https://github.com/user-attachments/assets/d4d23341-f2a6-4a2e-b18c-a58cefc1a171" width="700">  

3. **Integración de GitHub con Slack** (capturas de notificaciones y actividades).  


   <img src="https://github.com/user-attachments/assets/65a663f8-bc08-4a61-9d4d-a8da9c1bc0f0" width="700">  


   <img src="https://github.com/user-attachments/assets/d750ef6d-a6f4-43fe-ba08-21313b971475" width="700">  
