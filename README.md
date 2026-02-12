# Proyecto Gestor de Tareas

Aplicación de consola en Java para gestionar tareas personales. Proyecto orientado a objetos desarrollado con NetBeans.

## Estructura del Proyecto

```
ProyectoGestorTareas/
├── src/
│   └── Dependencias/
│       ├── Main.java          # Punto de entrada y menú interactivo
│       ├── Tarea.java         # Clase que representa una tarea
│       └── ListaDeTareas.java # Clase que gestiona la colección de tareas
├── build/                     # Clases compiladas
├── nbproject/                 # Configuración de NetBeans
├── build.xml                  # Script de compilación Ant
├── manifest.mf                # Manifest para JAR
└── README.md
```

## Diseño POO

### Clases

| Clase | Descripción | Responsabilidad |
|-------|-------------|-----------------|
| **Tarea** | Modelo de datos | Representa una tarea individual con título, descripción y estado (completada/pendiente) |
| **ListaDeTareas** | Lógica de negocio | Gestiona la colección de tareas (agregar, mostrar, marcar completadas, eliminar) |
| **Main** | Interfaz de usuario | Menú de consola e interacción con el usuario |

### Relaciones

- `ListaDeTareas` contiene un `ArrayList<Tarea>` para almacenar las tareas
- `Main` utiliza `ListaDeTareas` para todas las operaciones
- Encapsulamiento: `Tarea` expone sus atributos mediante getters y métodos como `marcarCompletada()`

## Requisitos

- **Java 14** o superior
- IDE compatible (NetBeans recomendado por la estructura del proyecto)

## Cómo ejecutar

### Desde NetBeans

1. Abrir el proyecto en Apache NetBeans
2. Clic derecho en el proyecto → **Run** (o F6)

## Funcionalidades del menú

1. **Mostrar tareas** — Lista todas las tareas registradas
2. **Agregar tareas** — Crea una nueva tarea con título y descripción
3. **Marcar tareas como completadas** — Marca una tarea existente como completada
4. **Eliminar tareas** — Elimina una tarea de la lista
5. **Salir** — Cierra la aplicación

## Notas

- Las tareas se almacenan en memoria; al cerrar la aplicación se pierden
- No hay persistencia en base de datos ni archivos
