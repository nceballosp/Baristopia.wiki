## 1. Control de Versiones
- Utilizar la siguiente estructura para los commits (Todos los commits deben estar en inglés)
  - `feature/feature-name`: Para cada nueva funcionalidad.
  - `fix/bug-name`: Para correcciones de errores.
  - `docs/document-name`: Para cambios en la documentación.
  - `refactor/module-name`: Para mejorar código sin cambiar funcionalidad.

- Todo código nuevo debe pasar por **revisión de código (PR obligatorio)**.


## 2. Estándares de Código
### Controladores
- En las funciones que retornan vistas hacer un diccionario "`viewData`" que contiene la información que se va a mandar a las vistas.
- No tener textos quemados, usar lang.
- Usar los modelos para hacer consultas a la base de datos.

### Modelos 
- Cada modelo debe tener un comentario indicando sus atributos.
- Cada modelo debe tener `getters` y `setters` para sus atributos (Los atributos "id", "created_at" y "updated_at" no se les debe hacer setter).
- Se crean los modelos con el nombre de la clase en singular y las tablas (migraciones) en plural.
- Crear un modelo por cada clase. 
- Usar "`fillable`" o "`guarded`" para definir los campos que se pueden asignar.
- Hacer una función "`validate()`" para los atributos que tienen alguna restricción.

### Migraciones
- Se crean los modelos con el nombre de la clase en singular y las tablas (migraciones) en plural.
- Crear una migración por cada clase. 

### Vistas
- Toda vista debe extender del layout app (`app.blade.php`).
- Todas las vistas deben ser archivos `.blade.php`.
- No usar tags php.
- Evitar escribir consultas a la base de datos.
- No tener textos quemados, usar lang.

### Rutas
- Crear todas las rutas de la forma `string-based`.
- Toda ruta debe estar asociada a un controlador.
- No definir la lógica de la tienda en este archivo.

### Variables y Clases
- Usar nombres claros para las variables.
- Las variables deben estar en ingles.
- Usar `PascalCase` para las clases.
- Usar `camelCase` para las variables.


## 3. Estructura del Proyecto
- Seguir la estructura recomendada de Laravel