## 1. Control de Versiones
- Usar la convención **GitHub Flow**:
https://docs.github.com/en/get-started/using-github/github-flow
  - `main`: Solo código estable en producción.
-Utilizar la siguiente estructura para los commits
  - `feature/nombre-feature`: Para cada nueva funcionalidad.
  - `fix/nombre-bug`: Para correcciones de errores.
  - `docs/nombre-documento`: Para cambios en la documentación.
  - `refactor/nombre-modulo`: Para mejorar código sin cambiar funcionalidad.

- Todo código nuevo debe pasar por **revisión de código (PR obligatorio)**.


## 2. Estándares de Código
### Controladores
- En las funciones hacer un diccionario "viewData" que contiene la información que se va a mandar a las vistas.
- Crear un controlador por cada clase.

### Modelos y Migraciones
- Cada modelo debe tener un comentario indicando sus atributos.
- Cada modelo debe tener getters y setters para sus atributos.
- Se crean los modelos con el nombre de la clase en singular y las tablas (migraciones) en plural.
- Crear una migración y un modelo por cada clase. 

### Vistas
- 

### Rutas
- Crear todas las rutas de la forma string-based.

### Variables y Clases
- Usar nombres claros para las variables.
- Las variables deben estar en ingles.
- Usar PascalCase para las clases.
- Usar camelCase para las variables.



## 3. Estructura del Proyecto
- Seguir la estructura recomendada de Laravel