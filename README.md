# Taller Spring Boot - API de Tareas

## Objetivo

Construir una API REST con Spring Boot y Maven siguiendo una arquitectura por capas estrictas:

- `controller` para presentación
- `service` para aplicación
- `domain` para dominio
- `repository` para infraestructura

## Requisitos cubiertos

- Spring Web
- Spring Data JPA
- Validation
- H2 Database
- Consola H2 habilitada en `http://localhost:8080/h2-console`

## Estructura del proyecto

```text
com.example.tareas/
├── controller/
├── service/
├── domain/
│   └── model/
├── repository/
└── TareasApplication.java
```

## Endpoints

- `GET /api/tareas`
- `GET /api/tareas/{id}`
- `POST /api/tareas`
- `PATCH /api/tareas/{id}/estado?estado=EN_PROGRESO`
- `DELETE /api/tareas/{id}`

## Ejecución local

```bash
mvn clean compile
mvn spring-boot:run
```

## Pruebas manuales con curl

### Crear una tarea

```bash
curl -i -X POST http://localhost:8080/api/tareas ^
  -H "Content-Type: application/json" ^
  -d "{\"titulo\":\"Estudiar Spring\",\"descripcion\":\"Revisar capas y JPA\"}"
```

### Listar tareas

```bash
curl -i http://localhost:8080/api/tareas
```

### Cambiar estado

```bash
curl -i -X PATCH "http://localhost:8080/api/tareas/1/estado?estado=COMPLETADA"
```

### Eliminar tarea

```bash
curl -i -X DELETE http://localhost:8080/api/tareas/1
```

## Evidencias requeridas

Sube capturas PNG a una carpeta como `evidencias/` y enlázalas aquí.

### Capturas pendientes

- `evidencias/postman-o-curl-01.png`
- `evidencias/postman-o-curl-02.png`
- `evidencias/postman-o-curl-03.png`

## Paso a paso sugerido para el taller

1. Crear el proyecto Maven con Spring Initializr.
2. Crear los paquetes `controller`, `service`, `domain`, `domain/model` y `repository`.
3. Implementar la entidad `Tarea` y el enum `EstadoTarea`.
4. Crear el repositorio `TareaRepository`.
5. Implementar `TareaService` y `TareaNotFoundException`.
6. Crear `TareaController` y `GlobalExceptionHandler`.
7. Configurar `application.properties` para H2.
8. Ejecutar `mvn clean compile` y luego `mvn spring-boot:run`.
9. Tomar capturas PNG de las respuestas HTTP exitosas y de errores de validación.
10. Hacer mínimo 3 commits descriptivos.

## Commits sugeridos

- `chore: inicializar proyecto spring boot con dependencias base`
- `feat: implementar dominio, repositorio y servicio de tareas`
- `feat: agregar controlador rest y manejo global de errores`
- `docs: completar README con evidencias y pasos del taller`

## Subida al repositorio

```bash
git init
git add .
git commit -m "chore: inicializar proyecto spring boot con dependencias base"
git remote add origin <URL-del-repositorio>
git push -u origin main
```
