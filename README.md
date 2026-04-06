# Floww

**Metodología agentic reutilizable para investigación y desarrollo de productos.**

---

## ¿Qué es?

Floww es un sistema de trabajo que organiza cómo un equipo —humano y agentic— investiga, diseña y desarrolla productos en el sector de tecnología social europea. No es un framework de código: es una metodología operativa que define roles, flujos de calidad y memoria compartida.

Está construido sobre Claude Code y se adapta a proyectos donde la complejidad no está en el código sino en la toma de decisiones: qué investigar, cómo sintetizar, qué construir primero y por qué.

---

## Cómo funciona

Floww organiza el trabajo en torno a tres elementos:

**Agentes en pares**
Cada tarea la ejecuta un agente worker y la revisa un agente critic. El worker produce, el critic evalúa. Nada avanza sin aprobación explícita.

**Quality gates**
En cada fase clave del trabajo existe un punto de control documentado. Los criterios de aceptación se definen antes de empezar, no después. Los resultados de cada gate quedan registrados en `quality_reports/`.

**Memoria persistente**
Las decisiones, aprendizajes y estado del proyecto se almacenan en `memory/` y son accesibles en cualquier conversación futura. La memoria es el hilo conductor entre sesiones.

---

## Estructura

```
.claude/agents/       Agentes especializados por tipo de tarea
.claude/commands/     Comandos slash para flujos reutilizables
templates/            Plantillas de artefactos (informes, briefs, specs)
memory/               Estado persistente del proyecto
quality_reports/      Registros de evaluación y aprobación
```

---

## Para quién

Equipos pequeños que trabajan en productos de impacto social en Europa: organizaciones del tercer sector, startups de impacto, laboratorios de innovación pública. El idioma de trabajo es el español.

---

## Estado

En construcción. La estructura base está definida. Los agentes y comandos se añaden según las necesidades de cada proyecto.
