REQUISITO MCP:
Agregar prioridad alta, media o baja; por defecto media. Rechazar otra prioridad con ValueError. Crear filtrar_por_prioridad(tareas, prioridad). Conservar agregar(tareas, titulo) y pendientes(tareas). Agregar pruebas válidas, inválidas y de regresión.

CÓDIGO:
```python
def agregar(tareas, titulo, prioridad='media'):
    titulo = titulo.strip()
    if not titulo:
        raise ValueError("Título obligatorio")
    if prioridad not in ['alta', 'media', 'baja']:
        raise ValueError("Prioridad debe ser 'alta', 'media' o 'baja'")
    tarea = {"id": len(tareas) + 1, "titulo": titulo, "prioridad": prioridad}
    tareas.append(tarea)
    return tarea

def pendientes(tareas):
    return list(tareas)

def filtrar_por_prioridad(tareas, prioridad):
    return [tarea for tarea in tareas if tarea.get('prioridad') == prioridad]

# Pruebas válidas
def test_agregar_valido():
    tareas = []
    agregar(tareas, "Comprar leche", "media")
    assert tareas[0]["titulo"] == "Comprar leche"
    assert tareas[0]["prioridad"] == "media"

def test_agregar_prioridad_alta():
    tareas = []
    agregar(tareas, "Comprar leche", "alta")
    assert tareas[0]["prioridad"] == "alta"

def test_agregar_prioridad_media():
    tareas = []
    agregar(tareas, "Comprar leche", "media")
    assert tareas[0]["prioridad"] == "media"

def test_agregar_prioridad_baja():
    tareas = []
    agregar(tareas, "Comprar leche", "baja")
    assert tareas[0]["prioridad"] == "baja"

# Pruebas inválidas
def test_agregar_invalido_titulo_vacio():
    tareas = []
    with pytest.raises(ValueError) as e:
        agregar(tareas, "", "media")
    assert str(e.value) == "Título obligatorio"

def test_agregar_invalido_prioridad_invalida():
    tareas = []
    with pytest.raises(ValueError) as e:
        agregar(tareas, "Comprar leche", "alta")
    assert str(e.value) == "Prioridad debe ser 'alta', 'media' o 'baja'"

# Pruebas de regresión
def test_filtrar_por_prioridad():
    tareas = [
        {"id": 1, "titulo": "Comprar leche", "prioridad": "media"},
        {"id": 2, "titulo": "Estudiar programación", "prioridad": "alta"},
        {"id": 3, "titulo": "Ver película", "prioridad": "baja"}
    ]
    assert filtrar_por_prioridad(tareas, "media") == [
        {"id": 1, "titulo": "Comprar leche", "prioridad": "media"}
    ]
    assert filtrar_por_prioridad(tareas, "alta") == [
        {"id": 2, "titulo": "Estudiar programación", "prioridad": "alta"}
    ]
    assert filtrar_por_prioridad(tareas, "baja") == [
        {"id": 3, "titulo": "Ver película", "prioridad": "baja"}
    ]
```

NOTA: Las pruebas se realizan utilizando la biblioteca `pytest`, que debe estar instalada en tu entorno de desarrollo.