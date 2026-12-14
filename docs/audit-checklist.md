# Checklist de auditoría web

## UX y arquitectura de información
- Objetivo y navegación claros; etiquetas comprensibles.
- Jerarquía, búsqueda, formularios, feedback y estados vacíos.
- Flujos críticos completos y sin pasos innecesarios.

## Accesibilidad (WCAG 2.2 AA)
- Teclado completo, orden lógico y foco visible.
- Contraste, texto alternativo, labels y mensajes de error.
- Semántica, encabezados, landmarks y diálogos accesibles.
- Reflow a 320 CSS px y zoom 200%; objetivos táctiles.
- Pruebas automáticas con axe más revisión manual.

## Rendimiento
- Medir LCP, INP y CLS con contexto de dispositivo/red.
- Revisar imágenes, fuentes, scripts y cargas innecesarias.
- Distinguir datos de laboratorio de datos de usuarios reales.

## Calidad y seguridad
- Pruebas funcionales, responsive, validación de entradas.
- Dependencias actualizadas, secretos fuera del repositorio.
- Encabezados de seguridad, permisos y errores sin datos sensibles.

## Plantilla de hallazgo
ID | Página/flujo | Evidencia | Severidad | Impacto | Referencia | Corrección | Esfuerzo | Estado de verificación

No asignar puntuaciones sin una metodología explícita y mediciones verificables.
