# 03 — Gestión de Vulnerabilidades (triage y SLAs)

## Fuentes
- SAST (Semgrep)
- SCA (composer/npm audit)
- Secret scan (detect-secrets)
- Reportes internos del equipo

## Priorización (regla práctica)
1. **CISA KEV** primero (explotación confirmada en el mundo real).
2. CVSS alto + exposición real (internet-facing, auth, datos sensibles).
3. Resto por ventana de mantenimiento.

## SLAs sugeridos (ajustables)
- KEV: ≤ 72 h
- Crítica: ≤ 7 días
- Alta: ≤ 14 días
- Media: ≤ 30 días
- Baja: backlog

## Flujo operativo
1. Crear issue con: componente, versión, evidencia, severidad, KEV sí/no.
2. Asignar responsable y fecha objetivo.
3. Corregir + agregar test/regla para evitar regresión.
4. Verificar pipeline verde.
5. Cerrar issue con evidencia (link al PR, artefactos del pipeline).

## Métricas
- MTTR por severidad
- % de issues en SLA
- Tendencia trimestral
