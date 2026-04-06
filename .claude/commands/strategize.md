Lanza la fase de estrategia del proyecto activo a partir del análisis aprobado.

## Qué hace este comando

1. Lee `memory/project-context.md` para verificar que la fase de análisis está aprobada. Si no hay análisis aprobado, informa al usuario y recomienda ejecutar `/analyze` primero.
2. Lee los archivos de `analysis/approved/` y `memory/analysis-conclusions.md` para construir el contexto estratégico.
3. Solicita al usuario (si no se especifica) el **foco estratégico**: propuesta de valor, modelo de negocio, go-to-market, prioridades de producto, o estrategia completa.
4. Activa el **strategist** con el contexto completo del proyecto y los outputs de análisis aprobados.
5. El strategist produce la estrategia siguiendo su formato estándar y la guarda en `strategy/`.
6. Activa automáticamente el **strategist-critic** sobre la estrategia producida.
7. Evalúa el veredicto del critic:

### Si puntuación ≥ 7 (APROBADO)
- Copia la estrategia a `strategy/approved/`
- Registra el quality gate en `quality_reports/YYYY-MM-DD_strategy-[foco].md`
- Actualiza `memory/project-context.md` con el estado de la fase: **Estrategia: aprobada (X/10)**
- Informa al usuario con resumen de la estrategia aprobada y recomienda los siguientes pasos: `/write` para comunicación o `/develop` para desarrollo técnico

### Si puntuación < 7 (RECHAZADO)
- Devuelve la estrategia al **strategist** con el feedback estructurado del critic
- El strategist produce una versión revisada
- Activa de nuevo el **strategist-critic**
- Repite hasta un máximo de **3 iteraciones**
- Si tras 3 iteraciones no se aprueba: escala al usuario con la última estrategia y la evaluación del critic

## Agentes activados en orden
1. **strategist** — produce la estrategia de producto / negocio
2. **strategist-critic** — evalúa la estrategia
3. *(si rechazado)* **strategist** → **strategist-critic** (hasta 3 veces)
4. **orchestrator** — gestiona el flujo, registra el resultado y actualiza memoria

## Condiciones de aprobación
- Puntuación global del strategist-critic ≥ 7/10
- Veredicto explícito: APROBADO
- La fase de análisis debe estar previamente aprobada

## Archivos que actualiza en memory/
- `memory/project-context.md` — actualiza estado de la fase de estrategia
- Crea `memory/strategy-decisions.md` con las decisiones estratégicas clave, suposiciones críticas a validar y métricas de éxito definidas

## Quality report generado
`quality_reports/YYYY-MM-DD_strategy-[foco].md`

## Output esperado al usuario
- Si aprobado: resumen de propuesta de valor, modelo de negocio y prioridades + puntuación obtenida + ruta del archivo aprobado
- Si rechazado tras 3 intentos: última estrategia + evaluación del critic + solicitud de instrucciones al usuario
