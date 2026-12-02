# Título de la Aplicación

Este README.md documenta la funcionalidad y la estructura de la aplicación que está siendo desarrollada. La aplicación tiene la capacidad de gestionar tareas con prioridades y permite filtrarlas por prioridad.

## Propósito

La aplicación está diseñada para facilitar la gestión de tareas, permitiendo agregar nuevas tareas con una prioridad específica y filtrar las tareas existentes por prioridad.

## API

### Agregar Tarea

- **Ruta**: `POST /agregar`
- **Descripción**: Agrega una nueva tarea a la lista de tareas.
- **Parámetros**:
  - `titulo`: El título de la tarea (requerido).
  - `prioridad`: La prioridad de la tarea ('alta', 'media' o 'baja', por defecto 'media').
- **Respuesta**:
  - `status`: 201 (Creado) si la tarea se agrega correctamente.
  - `data`: La tarea agregada.

### Pendientes

- **Ruta**: `GET /pendientes`
- **Descripción**: Devuelve todas las tareas que se encuentran en la lista pendientes.
- **Respuesta**:
  - `status`: 200 (OK) si se devuelve la lista de pendientes.
  - `data`: Lista de tareas pendientes.

### Filtrar por Prioridad

- **Ruta**: `GET /filtrar_por_prioridad`
- **Descripción**: Filtra las tareas por una prioridad específica.
- **Parámetros**:
  - `prioridad`: La prioridad de las tareas ('alta', 'media' o 'baja').
- **Respuesta**:
  - `status`: 200 (OK) si se devuelve la lista filtrada.
  - `data`: Lista de tareas con la prioridad especificada.

## Prioridades Válidas

Las prioridades válidas para las tareas son:
- `alta`
- `media`
- `baja`

##Cómo Ejecutar Pruebas

Para ejecutar las pruebas, sigue estos pasos:

1. **Instalar pytest**: Asegúrate de que `pytest` esté instalado en tu entorno de desarrollo. Puedes instalarlo utilizando pip:
   ```bash
   pip install pytest
   ```

2. **Ejecutar las pruebas**: Ejecuta el siguiente comando en tu terminal:
   ```bash
   pytest
   ```

3. **Resultados de las Pruebas**: pytest se ejecutará y te mostrará los resultados de las pruebas válidas, inválidas y de regresión.

## Código Aprobado

El código aprobado se muestra en el código proporcionado. Los cambios incluyen:
- La eliminación de la variable `PRIORIDAD` y el uso de una lista `PRIORIDADES` para validar las prioridades.
- La adición de la función `_validar_prioridad` para manejar la validación de la prioridad.
- Mejoras en la documentación y estructura del código para mejorar la legibilidad y mantenibilidad.

---

Este que este README.md es una versión generalizada y puede ajustarse según la implementación específica de la aplicación.