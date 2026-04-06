Lanza la fase de desarrollo técnico del proyecto activo.

## Qué hace este comando

### Parámetros requeridos
- **Componente o tarea técnica**: qué hay que diseñar o implementar (arquitectura general, componente específico, API, integración con modelo local, base de datos, frontend, etc.)

Si no se especifica, el orchestrator consulta `memory/strategy-decisions.md` para identificar las prioridades de producto definidas por el strategist y pregunta al usuario cuál abordar primero.

### Flujo de ejecución

1. Lee `memory/project-context.md` para verificar que existe contexto suficiente para el desarrollo. Idealmente la fase de estrategia está aprobada, pero el comando puede ejecutarse de forma independiente si el usuario lo indica explícitamente.
2. Lee `strategy/approved/` y `memory/strategy-decisions.md` si existen, para extraer requerimientos funcionales y decisiones de producto ya tomadas.
3. Lee `technical/approved/` para evitar duplicar trabajo técnico ya realizado.
4. Activa el **developer** con:
   - Componente o tarea a desarrollar
   - Requerimientos funcionales disponibles
   - Contexto de stack: React, Express.js, Ollama, modelos locales, SQLite/PostgreSQL, privacidad por diseño
   - Arquitecturas o decisiones técnicas previas aprobadas
5. El developer produce el artefacto técnico (diseño de arquitectura, código, o ambos) en `technical/`.
6. Activa automáticamente el **developer-critic** sobre el artefacto producido.
7. Evalúa el veredicto del critic:

### Si puntuación ≥ 7 (APROBADO)
- Copia el artefacto a `technical/approved/`
- Registra el quality gate en `quality_reports/YYYY-MM-DD_technical-[componente].md`
- Actualiza `memory/project-context.md` con el estado de la fase: **Desarrollo [componente]: aprobado (X/10)**
- Actualiza `memory/technical-decisions.md` con las decisiones de arquitectura y trade-offs documentados
- Informa al usuario con resumen del trabajo aprobado

### Si puntuación < 7 (RECHAZADO)
- Si hay vulnerabilidades CRÍTICAS o ALTAS: informa al usuario inmediatamente antes de continuar
- Devuelve el artefacto al **developer** con el feedback del critic
- El developer produce una versión revisada
- Activa de nuevo el **developer-critic**
- Repite hasta un máximo de **3 iteraciones**
- Si tras 3 iteraciones no se aprueba: escala al usuario con el último artefacto y la evaluación del critic

### Gestión de vulnerabilidades críticas
Si el developer-critic detecta vulnerabilidades de seguridad CRÍTICAS o ALTAS:
- El orchestrator informa al usuario de inmediato con descripción de la vulnerabilidad
- No avanza a la siguiente iteración sin confirmación del usuario
- Registra la vulnerabilidad en el quality report independientemente del veredicto final

## Agentes activados en orden
1. **developer** — produce el diseño técnico o código
2. **developer-critic** — evalúa calidad, seguridad y arquitectura
3. *(si rechazado)* **developer** → **developer-critic** (hasta 3 veces)
4. **orchestrator** — gestiona el flujo, registra el resultado y actualiza memoria

## Condiciones de aprobación
- Puntuación global del developer-critic ≥ 7/10
- Veredicto explícito: APROBADO
- Sin vulnerabilidades de seguridad CRÍTICAS o ALTAS (condición bloqueante independiente de la puntuación)

## Archivos que actualiza en memory/
- `memory/project-context.md` — actualiza estado de la fase de desarrollo
- Crea o actualiza `memory/technical-decisions.md` con decisiones de arquitectura, stack elegido, trade-offs documentados y componentes aprobados

## Quality report generado
`quality_reports/YYYY-MM-DD_technical-[componente].md`

El quality report incluye una sección adicional de seguridad si el developer-critic detectó vulnerabilidades:

```markdown
## Vulnerabilidades detectadas y resueltas
| Vulnerabilidad | Severidad | Estado en versión aprobada |
|----------------|-----------|---------------------------|
```

## Output esperado al usuario
- Si aprobado: resumen de la arquitectura o código producido + decisiones técnicas clave + puntuación obtenida + ruta del archivo aprobado
- Si rechazado tras 3 intentos: último artefacto + evaluación del critic + lista de problemas pendientes + solicitud de instrucciones al usuario
