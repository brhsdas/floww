Activa manualmente el critic correspondiente sobre cualquier documento existente del proyecto.

## Qué hace este comando

### Parámetros requeridos
- **Ruta del archivo a revisar**: path completo o relativo desde la raíz del proyecto
- *(opcional)* **Critic específico**: si no se especifica, el orchestrator infiere el critic correcto según el tipo de archivo

### Inferencia del critic

El orchestrator determina qué critic activar según el contenido y ubicación del archivo:

| Ubicación / contenido del archivo           | Critic activado      |
|---------------------------------------------|----------------------|
| Archivos en `research/`                     | researcher-critic    |
| Archivos en `analysis/`                     | analyst-critic       |
| Archivos en `strategy/`                     | strategist-critic    |
| Archivos en `documents/`                    | writer-critic        |
| Archivos en `technical/`                    | developer-critic     |
| No determinable por ubicación               | Solicita al usuario  |

### Flujo de ejecución

1. Lee el archivo especificado.
2. Lee `memory/project-context.md` para proporcionar contexto al critic.
3. Si el archivo está en una carpeta de fase (research, analysis, etc.), lee también el archivo fuente correspondiente (el informe de investigación que dio origen a un análisis, por ejemplo) para que el critic pueda verificar el respaldo de las conclusiones.
4. Activa el **critic correspondiente** con el archivo y su contexto.
5. El critic emite su evaluación completa con puntuación y veredicto.
6. Registra la evaluación en `quality_reports/YYYY-MM-DD_review-[nombre-archivo].md`.
7. Presenta la evaluación al usuario con el veredicto y las acciones recomendadas.

### Casos de uso típicos
- Revisar un documento antes de enviarlo a un destinatario externo
- Re-evaluar un artefacto que fue aprobado en una iteración anterior pero que ha sido actualizado manualmente
- Obtener una evaluación crítica sin lanzar el flujo completo de la fase correspondiente
- Validar trabajo producido fuera del flujo estándar de Floww

## Agentes activados en orden
1. **orchestrator** — lee el archivo, determina el critic correcto y proporciona contexto
2. **[critic correspondiente]** — emite la evaluación

## Condiciones de aprobación
- Puntuación global ≥ 7/10 para que el veredicto sea APROBADO
- El comando `/review` no realiza iteraciones automáticas — entrega la evaluación y deja la decisión al usuario

## Archivos que actualiza en memory/
- No actualiza `memory/project-context.md` automáticamente
- Si el veredicto es APROBADO y el archivo no estaba previamente marcado como aprobado, el orchestrator ofrece al usuario actualizar el estado de la fase correspondiente

## Quality report generado
`quality_reports/YYYY-MM-DD_review-[nombre-archivo].md`

## Output esperado al usuario
Evaluación completa del critic (puntuación desglosada, problemas identificados, veredicto) + recomendación de acción (aprobar, revisar, o escalar).
