# 06 — Checklist de Release (Go/No-Go)

## Requisitos técnicos
- Pipeline verde en `main` (SAST/SCA/secret scan).
- Debug desactivado en producción.
- CORS y headers de seguridad validados.
- Backups ejecutados y prueba de restauración reciente.
- Plan de rollback documentado.

## Revisión de cambios sensibles
Marcar “requiere revisión extra” si el PR toca:
- Autenticación / tokens / sesiones
- Autorización por objeto (IDOR)
- Criptografía / hashing / cifrado
- Manejo de archivos / cargas
- Electron IPC / preload / CSP
- Configuración de despliegue

## Evidencia
- Link al PR
- Logs del pipeline y artefactos
- Registro de versión (tag/release notes)
