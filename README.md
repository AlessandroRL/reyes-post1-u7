# Taller Spring Boot - API de Tareas

## Resumen

API REST de tareas con Spring Boot, Maven, JPA, Validation y H2, organizada en capas estrictas: `controller`, `service`, `domain` y `repository`.

## Estructura

```text
com.example.tareas/
├── controller/
├── service/
├── domain/
│   └── model/
├── repository/
└── TareasApplication.java
```

## Ejecución

```bash
mvn clean compile
mvn spring-boot:run
```

## Endpoints

- `GET /api/tareas`
- `GET /api/tareas/{id}`
- `POST /api/tareas`
- `PATCH /api/tareas/{id}/estado?estado=COMPLETADA`
- `DELETE /api/tareas/{id}`

## Evidencias

### 1. Lista vacía

![Lista vacía](evidencias/01-lista-vacia.png)

### 2. Creación de tarea

![Creación de tarea](evidencias/02-creacion-tarea.png)

### 3. Consulta por ID

![Consulta por ID](evidencias/03-consulta-por-id.png)

### 4. Cambio de estado

![Cambio de estado](evidencias/04-cambio-estado.png)

### 5. Eliminación

![Eliminación](evidencias/05-eliminacion.png)

### 6. Validación 400

![Validación 400](evidencias/06-validacion-400.png)

### 7. No encontrada 404

![No encontrada 404](evidencias/07-no-encontrada-404.png)

## Commits

- `chore: inicializar proyecto spring boot con dependencias base`
- `feat: implementar dominio, repositorio y servicio de tareas`
- `feat: agregar controlador rest y manejo global de errores`
- `docs: completar README con evidencias y pasos del taller`
