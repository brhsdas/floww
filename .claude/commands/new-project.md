Inicializa un proyecto nuevo en Floww.

## Qué hace este comando

1. Solicita al usuario los datos del proyecto si no se han proporcionado:
   - **Nombre del proyecto** (se usará como nombre de carpeta en `C:\Projects\`)
   - **Objetivo** (una frase que describe qué problema resuelve o qué oportunidad persigue)
   - **Mercado objetivo** (segmento de usuarios o clientes, con contexto geográfico europeo si aplica)

2. Crea la estructura de carpetas del proyecto:
```
C:\Projects\[nombre-proyecto]\
├── research/
│   └── approved/
├── analysis/
│   └── approved/
├── strategy/
│   └── approved/
├── documents/
│   └── approved/
├── technical/
│   └── approved/
└── memory/
```

3. Genera `C:\Projects\[nombre-proyecto]\PROJECT.md` con el siguiente contenido:

```markdown
# [Nombre del proyecto]

**Objetivo:** [objetivo proporcionado por el usuario]
**Mercado objetivo:** [mercado objetivo proporcionado]
**Fecha de inicio:** [fecha actual YYYY-MM-DD]
**Estado:** En curso
**Metodología:** Floww

---

## Fases

| Fase          | Estado      | Puntuación | Fecha de aprobación |
|---------------|-------------|------------|---------------------|
| Investigación | Pendiente   | —          | —                   |
| Análisis      | Pendiente   | —          | —                   |
| Estrategia    | Pendiente   | —          | —                   |
| Desarrollo    | Pendiente   | —          | —                   |
| Documentación | Pendiente   | —          | —                   |

## Notas
```

4. Crea el archivo de memoria inicial del proyecto en `C:\Projects\[nombre-proyecto]\memory\project-context.md`:

```markdown
---
name: project-context
description: Contexto inicial del proyecto [nombre] — objetivo, mercado y estado de fases
type: project
---

**Proyecto:** [nombre]
**Objetivo:** [objetivo]
**Mercado objetivo:** [mercado objetivo]
**Fecha de inicio:** [fecha actual]

**Estado de fases:**
- Investigación: pendiente
- Análisis: pendiente
- Estrategia: pendiente
- Desarrollo: pendiente
- Documentación: pendiente

**Why:** Es el punto de referencia que todos los agentes consultan para entender el propósito del proyecto.
**How to apply:** Leer este archivo al inicio de cualquier sesión antes de activar agentes.
```

5. Activa el **orchestrator** con el siguiente contexto:
   - Nombre del proyecto, objetivo y mercado objetivo
   - Ruta base del proyecto: `C:\Projects\[nombre-proyecto]\`
   - Instrucción: presentar al usuario el resumen del proyecto creado y recomendar el siguiente paso (`/research` para iniciar la investigación)

## Agentes activados en orden
1. *(ningún agente worker/critic)* — el comando crea la estructura directamente
2. **orchestrator** — para recibir el contexto inicial y orientar al usuario

## Archivos actualizados en memory/
- Crea `C:\Projects\[nombre-proyecto]\memory\project-context.md`

## Output esperado al usuario
Confirmación de la estructura creada, contenido del PROJECT.md generado y recomendación del siguiente comando a ejecutar.
