# RusTask

CLI para gestionar tareas desde la terminal, escrito en Rust con `clap` v4 y persistencia local en formato JSON.

## Características

- **Gestión CRUD completa**: crea, consulta, edita y elimina tareas desde línea de comandos.
- **Persistencia automática en JSON**: guarda y carga el estado en `tasks/tasks.json` utilizando `serde` y `serde_json`. Si la carpeta o el archivo no existen (o están vacíos), se inicializan automáticamente.
- **IDs autoincrementales y marcas de tiempo**: asigna identificadores únicos secuenciales y registra fechas de creación (`created_at`) y última modificación (`updated_at`) en formato `YYYY-MM-DD HH:MM:SS` usando `chrono`.
- **Validación de entrada**:
  - Los nombres de tarea no pueden estar vacíos ni contener solo espacios en blanco (se limpian espacios sobrantes en los extremos).
  - Los estados están restringidos al enum `TaskStatus`: `todo`, `doing` y `done`.

## Requisitos y compilación

Requiere tener instalado **Rust** y **Cargo** (edición 2024).

```bash
# Clonar el repositorio
git clone <URL_DEL_REPOSITORIO>
cd rustask-cli

# Compilar en modo release
cargo build --release
```

Puedes ejecutar la aplicación directamente con `cargo run -- <COMANDO>` o mediante el binario generado en `./target/release/rustask`.

## Comandos disponibles

### 1. Crear tarea (`create`)

```bash
cargo run -- create "<NOMBRE>" <ESTADO>
```

Estados válidos: `todo`, `doing`, `done`.

Ejemplo:
```bash
cargo run -- create "Implementar CLI" doing
```

### 2. Mostrar tareas (`show`)

```bash
# Mostrar todas las tareas
cargo run -- show

# Mostrar todas las tareas con fechas de creación y modificación
cargo run -- show -c
cargo run -- show --complete

# Mostrar una tarea específica por ID
cargo run -- show <ID>

# Filtrar tareas por estado
cargo run -- show todo
cargo run -- show doing
cargo run -- show done

# Mostrar resumen total y conteo por estado
cargo run -- show summary
```

### 3. Editar tarea (`edit`)

```bash
# Cambiar el nombre de una tarea
cargo run -- edit name <ID> "<NUEVO_NOMBRE>"

# Cambiar el estado de una tarea
cargo run -- edit status <ID> <ESTADO>
```

### 4. Eliminar tarea (`delete`)

```bash
cargo run -- delete <ID>
```

### 5. Ayuda y versión

```bash
cargo run -- --help
cargo run -- <SUBCOMANDO> --help
cargo run -- --version
```

## Almacenamiento

Las tareas se almacenan automáticamente en `tasks/tasks.json` (ignorado por Git en `.gitignore`) con la siguiente estructura:

```json
{
  "task_manager": [
    {
      "id": 1,
      "name": "Implementar CLI",
      "status": "doing",
      "created_at": "2026-11-26 16:58:02",
      "updated_at": "2026-11-26 16:58:02"
    }
  ],
  "size": 1,
  "next_id": 2
}
```

## Estructura del proyecto

```text
src/
├── main.rs                 # Punto de entrada e inicialización del gestor
├── cli/
│   ├── mod.rs
│   └── commands.rs         # Definición de comandos, subcomandos y validaciones con clap
├── enums/
│   ├── mod.rs
│   ├── task.rs             # Modelo Task y validaciones
│   └── task_manager.rs     # Lógica de gestión en memoria (CRUD, filtros y resumen)
├── helpers/
│   ├── mod.rs
│   └── helpers.rs          # Utilidades (fecha y hora local)
└── services/
    ├── mod.rs
    └── process.rs          # Inicialización del archivo JSON y ejecución de comandos
```

## Dependencias principales

- [`clap`](https://crates.io/crates/clap) `4.6.4` (`derive`) — Parseo de argumentos y subcomandos CLI.
- [`serde`](https://crates.io/crates/serde) `1.0` (`derive`) y [`serde_json`](https://crates.io/crates/serde_json) `1.0.154` — Serialización y deserialización JSON.
- [`chrono`](https://crates.io/crates/chrono) `0.4.45` — Obtención y formato de fecha y hora local.

## Licencia

Este proyecto está bajo la licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.
