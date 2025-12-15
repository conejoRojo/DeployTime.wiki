# 04 — Gestión de Secretos

## Principios
- No hay secretos en el repositorio.
- Segregación por entorno (dev/qa/prod).
- Rotación y revocación cuando se sospecha exposición.

## Práctica recomendada
- Usar `detect-secrets` con baseline `.secrets.baseline`.
- Ejecutar el escaneo:
  - En pre-commit (ideal)
  - En CI (obligatorio)

## Respuesta ante un secreto detectado
1. **Revocar/rotar** el secreto (si es real).
2. Eliminarlo del historial (si corresponde) y regenerar credenciales.
3. Registrar incidente interno (mini postmortem).
4. Ajustar reglas para reducir falsos positivos/negativos.

## Nota sobre credenciales demo
Si el repositorio incluye credenciales de ejemplo para quick start:
- Marcar explícitamente como **DEMO ONLY**.
- Asegurar que **no** existan en producción.
