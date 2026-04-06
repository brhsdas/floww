Genera un documento o pitch a partir del contexto aprobado del proyecto activo.

## Qué hace este comando

### Parámetros requeridos
Este comando requiere que el usuario especifique:
- **Tipo de documento**: executive summary, one-pager, pitch deck, propuesta de financiación, informe de resultados, ficha de producto, landing copy, documentación técnica simplificada u otro
- **Destinatario**: institución pública, inversor, usuario final, equipo interno, medio de comunicación, convocatoria de subvención (especificar cuál si es posible)
- **Idioma**: español (por defecto), euskera o francés

Si alguno de estos parámetros no se especifica, el orchestrator los solicita al usuario antes de continuar.

### Flujo de ejecución

1. Lee `memory/project-context.md` y los archivos relevantes de `memory/` (strategy-decisions, analysis-conclusions, research-findings) para construir el contexto del documento.
2. Lee los archivos aprobados correspondientes según el tipo de documento:
   - Para pitch o executive summary: `strategy/approved/`
   - Para propuesta de financiación: `strategy/approved/` + `analysis/approved/`
   - Para ficha de producto o landing copy: `strategy/approved/`
   - Para documentación técnica: `technical/approved/`
3. Activa el **writer** con: tipo de documento, destinatario, idioma y contexto del proyecto.
4. El writer produce el documento en `documents/` con su nota técnica adjunta.
5. Activa automáticamente el **writer-critic** sobre el documento producido.
6. Evalúa el veredicto del critic:

### Si puntuación ≥ 7 (APROBADO)
- Copia el documento a `documents/approved/`
- Registra el quality gate en `quality_reports/YYYY-MM-DD_doc-[tipo]-[destinatario].md`
- Actualiza `memory/project-context.md` marcando el documento como producido y aprobado
- Presenta el documento final al usuario

### Si puntuación < 7 (RECHAZADO)
- Devuelve el documento al **writer** con el feedback del critic
- El writer produce una versión revisada
- Activa de nuevo el **writer-critic**
- Repite hasta un máximo de **3 iteraciones**
- Si tras 3 iteraciones no se aprueba: escala al usuario con el último documento y la evaluación del critic

## Agentes activados en orden
1. **writer** — redacta el documento
2. **writer-critic** — evalúa claridad, tono y persuasión
3. *(si rechazado)* **writer** → **writer-critic** (hasta 3 veces)
4. **orchestrator** — gestiona el flujo, registra el resultado y actualiza memoria

## Condiciones de aprobación
- Puntuación global del writer-critic ≥ 7/10
- Veredicto explícito: APROBADO
- Debe existir contexto aprobado relevante para el tipo de documento solicitado

## Archivos que actualiza en memory/
- `memory/project-context.md` — registra el documento producido (tipo, destinatario, fecha, puntuación)

## Quality report generado
`quality_reports/YYYY-MM-DD_doc-[tipo]-[destinatario].md`

## Output esperado al usuario
- Si aprobado: el documento completo en el idioma solicitado + puntuación obtenida + ruta del archivo
- Si rechazado tras 3 intentos: último documento + evaluación del critic + solicitud de instrucciones
