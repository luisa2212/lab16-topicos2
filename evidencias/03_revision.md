El código proporcionado cumple con los requisitos especificados:

1. **Adición de prioridad**: El código permite agregar tareas con prioridades definidas como "alta", "media" o "baja". Las prioridades válidas son validadas y rechazadas con `ValueError` si una prioridad no válida se proporciona.

2. **Prioridad por defecto**: La prioridad por defecto es "media" si no se proporciona una prioridad específica.

3. **Pruebas**:
   - **`test_agregar`**: Verifica que se agrega una tarea correctamente.
   - **`test_titulo_vacio`**: Verifica que se lanza una excepción si el título está vacío.
   - **`test_prioridad_por_defecto`**: Verifica que la prioridad por defecto se establece correctamente.
   - **`test_prioridades_validas`**: Verifica que todas las prioridades válidas se aceptan correctamente.
   - **`test_prioridad_invalida`**: Verifica que se lanza una excepción si se proporciona una prioridad no válida.
   - **`test_filtrar_por_prioridad`**: Verifica que la función `filtrar_por_prioridad` funciona correctamente para diferentes prioridades.
   - **`test_filtrar_prioridad_invalida`**: Verifica que se lanza una excepción si se proporciona una prioridad no válida.
   - **`test_pendientes_conserva_api`**: Verifica que la función `pendientes` devuelve una copia de la lista de tareas y no la misma lista.

El resultado de las pruebas indica que todos los tests pasan, lo que confirma que el código cumple con los requisitos establecidos.