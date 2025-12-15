# 05 — Respuesta a Incidentes (playbook)

## Alcance
Incidentes de seguridad **sin intrusión ofensiva**: detección por logs/alertas/hallazgos de CI.

## Fases
1. **Detección**
   - Alertas de login anómalo, errores 5xx, fallos de sync.
2. **Contención**
   - Rotación de secretos, revocación de tokens, aislamiento del entorno afectado.
3. **Erradicación**
   - Fix de configuración, parche o corrección de código.
4. **Recuperación**
   - Restauración del servicio y validación de integridad.
5. **Postmortem**
   - Línea de tiempo, acciones preventivas, actualización de checklist/políticas.

## Evidencia mínima
- Issue del incidente
- PR de corrección
- Captura de pipeline verde / reporte SARIF (si aplica)
