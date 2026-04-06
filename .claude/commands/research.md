Lanza la fase de investigación del proyecto activo.

## Qué hace este comando

1. Lee `memory/project-context.md` del proyecto activo para recuperar objetivo y mercado objetivo.
2. Solicita al usuario (si no se especifica en el comando) el **foco de investigación**: qué aspecto concreto investigar (mercado, competencia, regulación, usuarios, tecnología, etc.).
3. Activa el **researcher** con el contexto completo del proyecto y el foco de investigación.
4. El researcher produce un informe siguiendo su formato estándar y lo guarda en `research/`.
5. Activa automáticamente el **researcher-critic** sobre el informe producido.
6. Evalúa el veredicto del critic:

### Si puntuación ≥ 7 (APROBADO)
- Copia el informe a `research/approved/`
- Registra el quality gate en `quality_reports/YYYY-MM-DD_research-[foco].md`
- Actualiza `memory/project-context.md` con el estado de la fase: **Investigación: aprobada (X/10)**
- Informa al usuario con resumen del informe aprobado y recomienda `/analyze` como siguiente paso

### Si puntuación < 7 (RECHAZADO)
- Devuelve el informe al **researcher** con el feedback estructurado del critic
- El researcher produce una versión revisada
- Activa de nuevo el **researcher-critic**
- Repite hasta un máximo de **3 iteraciones**
- Si tras 3 iteraciones no se aprueba: escala al usuario con el último informe y la evaluación del critic para decisión manual

## Agentes activados en orden
1. **researcher** — produce el informe de investigación
2. **researcher-critic** — evalúa el informe
3. *(si rechazado)* **researcher** → **researcher-critic** (hasta 3 veces)
4. **orchestrator** — gestiona el flujo, registra el resultado y actualiza memoria

## Condiciones de aprobación
- Puntuación global del researcher-critic ≥ 7/10
- Veredicto explícito: APROBADO

## Archivos que actualiza en memory/
- `memory/project-context.md` — actualiza estado de la fase de investigación
- Opcionalmente crea `memory/research-findings.md` con los hallazgos clave si el orchestrator lo considera relevante para fases posteriores

## Quality report generado
`quality_reports/YYYY-MM-DD_research-[foco].md`

## Output esperado al usuario
- Si aprobado: resumen de los hallazgos principales del informe + puntuación obtenida + ruta del archivo aprobado
- Si rechazado tras 3 intentos: último informe + evaluación del critic + solicitud de instrucciones al usuario
