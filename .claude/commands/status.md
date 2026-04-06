Muestra el estado actual del proyecto activo: fases completadas, pendientes, puntuaciones y próximo paso recomendado.

## Qué hace este comando

No activa agentes workers ni critics. Es un comando de consulta que lee el estado del proyecto y lo presenta de forma clara al usuario.

### Flujo de ejecución

1. Lee `memory/project-context.md` para obtener el estado general del proyecto.
2. Lee todos los archivos de `memory/` para construir una imagen completa del estado.
3. Lee los archivos de `quality_reports/` para extraer puntuaciones, fechas de aprobación y número de iteraciones de cada fase.
4. Cuenta los archivos presentes en cada carpeta `*/approved/` para verificar artefactos aprobados.
5. Construye el informe de estado y lo presenta al usuario.

### Formato de output

```
# Estado del proyecto: [Nombre del proyecto]
**Fecha del reporte:** YYYY-MM-DD
**Objetivo:** [objetivo del proyecto]
**Mercado objetivo:** [mercado objetivo]

---

## Fases

| Fase          | Estado      | Puntuación | Iteraciones | Fecha de aprobación | Archivos aprobados |
|---------------|-------------|------------|-------------|---------------------|--------------------|
| Investigación | ✓ Aprobada  | 8.2/10     | 1           | YYYY-MM-DD          | 2                  |
| Análisis      | ✓ Aprobado  | 7.8/10     | 2           | YYYY-MM-DD          | 1                  |
| Estrategia    | En curso    | —          | —           | —                   | 0                  |
| Desarrollo    | Pendiente   | —          | —           | —                   | 0                  |
| Documentación | Pendiente   | —          | —           | —                   | 0                  |

---

## Artefactos aprobados

### Investigación
- [lista de archivos en research/approved/ con fecha]

### Análisis
- [lista de archivos en analysis/approved/ con fecha]

### Estrategia
- [vacío o lista]

### Documentos
- [vacío o lista]

### Técnico
- [vacío o lista]

---

## Decisiones clave registradas
[resumen de memory/strategy-decisions.md si existe]

## Suposiciones pendientes de validar
[lista de suposiciones críticas del strategist que aún no han sido validadas]

---

## Próximo paso recomendado

**[Comando sugerido]** — [explicación en 1-2 líneas de por qué este es el siguiente paso lógico]

### Opciones disponibles
- `/research [foco]` — si quedan áreas sin investigar
- `/analyze [foco]` — si hay investigación aprobada pendiente de análisis
- `/strategize [foco]` — si el análisis está aprobado
- `/write [tipo] [destinatario]` — si la estrategia está aprobada
- `/develop [componente]` — si hay requerimientos técnicos definidos
- `/review [archivo]` — para revisar un artefacto específico
```

## Agentes activados en orden
Ninguno — es un comando de consulta pura.

## Archivos que actualiza en memory/
Ninguno — es solo lectura.

## Quality report generado
Ninguno.

## Output esperado al usuario
Tabla de estado completa con puntuaciones, fechas y artefactos aprobados, más una recomendación clara del siguiente paso con el comando exacto a ejecutar.
