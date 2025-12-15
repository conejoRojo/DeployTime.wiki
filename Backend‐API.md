# Backend API

## Autenticación
- POST /api/auth/login
- POST /api/auth/logout
- POST /api/auth/refresh
- GET  /api/auth/me

## Proyectos (Admin)
- GET    /api/projects
- POST   /api/projects
- GET    /api/projects/{id}
- PUT    /api/projects/{id}
- DELETE /api/projects/{id}
- POST   /api/projects/{id}/collaborators
- DELETE /api/projects/{id}/collaborators/{userId}

## Tareas
- GET    /api/projects/{id}/tasks
- POST   /api/tasks
- GET    /api/tasks/{id}
- PUT    /api/tasks/{id}
- DELETE /api/tasks/{id}

## Time Entries
- POST   /api/time-entries
- PUT    /api/time-entries/{id}/stop
- GET    /api/my/active-time-entry
- GET    /api/my/time-entries
- GET    /api/tasks/{id}/time-entries
- DELETE /api/time-entries/{id}

Nota: para pruebas detalladas, revisar el archivo docs/API_TESTING.md del repo.
