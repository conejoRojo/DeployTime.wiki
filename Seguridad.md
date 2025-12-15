# Seguridad

## Secret scanning / prevención de filtrado de credenciales
En el repo existen artefactos para soporte de control de secretos:
- .secrets.baseline
- instalar_detect_secrets_windows.ps1
- revisar_secretos.sh

Objetivo:
- Evitar que secretos entren al repositorio y/o detectar exposición temprana.

Recomendación operativa:
- Ejecutar el control de secretos antes de commitear y en CI.
- Nunca hardcodear tokens/keys en código o archivos versionados.

## Verificación de CI/CD
- verificar_workflow.ps1 (utilidad orientada a validación del pipeline)

## Buenas prácticas mínimas
- Principio de mínimo privilegio para credenciales
- Rotación de secretos y revocación al salir alguien del equipo
- Logs sin secretos (masking) y revisión de accesos
