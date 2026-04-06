Lanza la fase de análisis del proyecto activo a partir de la investigación aprobada.

## Qué hace este comando

1. Lee `memory/project-context.md` para verificar que la fase de investigación está aprobada. Si no hay investigación aprobada, informa al usuario y recomienda ejecutar `/research` primero.
2. Lee todos los archivos presentes en `research/approved/` para construir el contexto de análisis.
3. Solicita al usuario (si no se especifica) el **foco del análisis**: qué pregunta estratégica debe responder el análisis (oportunidades de mercado, viabilidad competitiva, segmentación de usuarios, evaluación de riesgos, etc.).
4. Activa el **analyst** con el contenido aprobado de `research/approved/` y el foco de análisis.
5. El analyst produce el análisis siguiendo su formato estándar y lo guarda en `analysis/`.
6. Activa automáticamente el **analyst-critic** sobre el análisis producido.
7. Evalúa el veredicto del critic:

### Si puntuación ≥ 7 (APROBADO)
- Copia el análisis a `analysis/approved/`
- Registra el quality gate en `quality_reports/YYYY-MM-DD_analysis-[foco].md`
- Actualiza `memory/project-context.md` con el estado de la fase: **Análisis: aprobado (X/10)**
- Informa al usuario con resumen del análisis aprobado y recomienda `/strategize` como siguiente paso

### Si puntuación < 7 (RECHAZADO)
- Devuelve el análisis al **analyst** con el feedback estructurado del critic
- El analyst produce una versión revisada
- Activa de nuevo el **analyst-critic**
- Repite hasta un máximo de **3 iteraciones**
- Si tras 3 iteraciones no se aprueba: escala al usuario con el último análisis y la evaluación del critic

## Agentes activados en orden
1. **analyst** — produce el análisis estratégico
2. **analyst-critic** — evalúa el análisis
3. *(si rechazado)* **analyst** → **analyst-critic** (hasta 3 veces)
4. **orchestrator** — gestiona el flujo, registra el resultado y actualiza memoria

## Condiciones de aprobación
- Puntuación global del analyst-critic ≥ 7/10
- Veredicto explícito: APROBADO
- La fase de investigación debe estar previamente aprobada

## Archivos que actualiza en memory/
- `memory/project-context.md` — actualiza estado de la fase de análisis
- Crea `memory/analysis-conclusions.md` con las recomendaciones priorizadas y preguntas abiertas relevantes para el strategist

## Quality report generado
`quality_reports/YYYY-MM-DD_analysis-[foco].md`

## Output esperado al usuario
- Si aprobado: resumen de las conclusiones y recomendaciones principales + puntuación obtenida + ruta del archivo aprobado
- Si rechazado tras 3 intentos: último análisis + evaluación del critic + solicitud de instrucciones al usuario
