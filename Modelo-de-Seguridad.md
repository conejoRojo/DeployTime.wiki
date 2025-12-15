# 01 — Modelo de Seguridad (amenazas y supuestos)

## Contexto del producto
DeployTime combina:
- Backend API (Laravel) expuesto por HTTPS.
- App de escritorio (Electron) con modo offline (SQLite) y sincronización.

## Activos principales
- Identidades y credenciales.
- Tokens (JWT u otros).
- Datos de proyectos/tareas/time entries.
- Configuración de despliegue y secretos (CI/infra).

## Amenazas prioritarias (mínimo viable)
- Credential stuffing / robo de credenciales.
- Autorización insuficiente a nivel de objeto (IDOR).
- Inyección y validación deficiente.
- Exposición de tokens en cliente desktop (almacenamiento inseguro).
- Supply chain (dependencias NPM/PHP y acciones de CI).

## Supuestos de seguridad
- **Nunca** se confía en el cliente: la autorización ocurre en backend.
- Los entornos de demo/QA están separados de producción.
- Los secretos no viven en el repositorio: solo en el gestor de secretos de CI o variables del entorno.

## Decisiones (recomendadas)
- En Electron: `nodeIntegration=false`, `contextIsolation=true`, preload seguro, CSP estricta.
- En backend: autorización por objeto en endpoints; rate limiting en login; logs estructurados.

## Evidencia
- Riesgos y mitigaciones se registran como issues (o en un `risk-register.md` versionado).
