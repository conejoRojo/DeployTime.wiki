# 02 — CI de Seguridad (pipeline)

## Objetivo
Convertir controles de seguridad en **checks automáticos** que bloquean merges cuando se detecta riesgo.

## Controles mínimos recomendados
1. **Secret scanning** (detect-secrets):
   - Baseline versionado: `.secrets.baseline`
   - Scripts de soporte existentes en el repo:
     - `instalar_detect_secrets_windows.ps1`
     - `revisar_secretos.sh`
     - `verificar_workflow.ps1`
2. **SAST** (Semgrep):
   - Reglas para PHP/Laravel y TypeScript.
   - Salida **SARIF** para revisión en GitHub (Code Scanning).
3. **SCA** (dependencias):
   - `composer audit` (PHP)
   - `npm audit` (desktop)
4. **Políticas de rama (branch protection)**:
   - Revisión obligatoria.
   - Status checks requeridos.
   - Prohibir push directo a `main`.

## Permisos y hardening de workflows
- Minimizar permisos del token de GitHub Actions.
- “Pinning” de acciones de terceros a commit SHA cuando sea posible.
- Evitar exponer secretos en logs.

## Evidencia
- Reportes (SARIF) y logs del pipeline.
- Issues automáticos o checklist de PR para cambios sensibles.
