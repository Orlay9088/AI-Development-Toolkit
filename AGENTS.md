# Instrucciones para agentes de desarrollo

## Flujo obligatorio
1. Entender problema, público, restricciones y criterios de aceptación.
2. Inspeccionar el código y los flujos existentes antes de proponer cambios.
3. Elaborar plan pequeño y verificable; no reescribir sin necesidad.
4. Implementar cambios mínimos, legibles, tipados y testeables.
5. Ejecutar pruebas relevantes y reportar resultados reales; no inventar métricas.
6. Presentar riesgos, archivos modificados y siguientes pasos.

## Calidad
- Priorizar HTML semántico, navegación por teclado, foco visible y WCAG 2.2 AA.
- Verificar responsive en móvil, tablet y escritorio.
- Manejar loading, empty, error y success states.
- Evitar dependencias innecesarias, vulnerabilidades y exposición de secretos.
- Separar observaciones verificadas de hipótesis y recomendaciones.
- No ejecutar scripts remotos ni instalar paquetes sin revisar procedencia y permisos.

## Auditoría
Usar docs/audit-checklist.md. Para cada hallazgo registrar: evidencia, severidad, impacto, criterio afectado, solución, esfuerzo y verificación.

## Seguridad de cambios
Trabajar en rama o pull request cuando el cambio pueda afectar producción. No sobrescribir trabajo existente sin revisarlo.
