# Floww — Contexto para Claude Code

## ¿Qué es Floww?

Floww es una metodología de trabajo agentic reutilizable diseñada para investigación y desarrollo de productos en el sector de tecnología social europea. Define cómo organizar, ejecutar y auditar tareas complejas usando agentes especializados, memoria persistente y control de calidad estructurado.

---

## Principios fundamentales

### 1. Agentes en pares worker-critic
Cada tarea significativa involucra dos roles complementarios:
- **Worker**: ejecuta la tarea, produce el artefacto.
- **Critic**: revisa el artefacto contra criterios de calidad definidos, devuelve feedback estructurado.

El worker integra el feedback y el critic aprueba o rechaza. No se avanza sin aprobación del critic.

### 2. Quality gates
Antes de cerrar cualquier fase de trabajo existe un gate de calidad explícito. Los gates se documentan en `quality_reports/`. Un gate incluye:
- Criterios de aceptación definidos de antemano.
- Evaluación binaria (aprobado / rechazado) con justificación.
- Registro de la iteración (cuántas veces se rechazó antes de aprobar).

### 3. Memoria persistente
El estado del proyecto, decisiones clave y aprendizajes se almacenan en `memory/`. La memoria no es ephemeral — sobrevive entre conversaciones y agentes. Los archivos de memoria siguen el formato estándar del sistema de memoria de Claude Code.

### 4. Comandos slash
Las operaciones repetibles de Floww se exponen como comandos slash en `.claude/commands/`. Esto permite invocar flujos completos (investigación, síntesis, revisión, etc.) con una sola instrucción.

---

## Estructura del proyecto

```
C:\floww\
├── .claude/
│   ├── agents/       # Definiciones de agentes especializados
│   └── commands/     # Comandos slash reutilizables
├── templates/        # Plantillas para artefactos (informes, briefs, specs)
├── memory/           # Memoria persistente del proyecto
├── quality_reports/  # Registros de quality gates
├── CLAUDE.md         # Este archivo — contexto para Claude Code
└── README.md         # Descripción general del proyecto
```

---

## Contexto de dominio

- **Sector**: tecnología social europea
- **Foco**: investigación aplicada y desarrollo de productos con impacto social
- **Idioma de trabajo**: español
- **Audiencia**: equipos pequeños, investigadores, product managers en organizaciones del tercer sector o startups de impacto

---

## Convenciones de trabajo

- Toda comunicación entre agentes y con el usuario es en **español**.
- Los artefactos producidos (documentos, informes, specs) se escriben en español salvo que el contexto lo requiera en otro idioma.
- Los nombres de archivos y carpetas usan `snake_case` o `kebab-case`, en minúsculas.
- Las decisiones de diseño relevantes se documentan en `memory/` antes de cerrar una sesión.
- Los quality reports se nombran `YYYY-MM-DD_nombre-tarea.md`.
