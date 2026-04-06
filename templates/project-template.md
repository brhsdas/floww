# [NOMBRE_PROYECTO]

> [DESCRIPCIÓN_BREVE: una o dos frases que explican qué es el proyecto y para quién es]

**Fecha de inicio:** [YYYY-MM-DD]
**Responsable:** [NOMBRE_RESPONSABLE]
**Estado:** [Exploración inicial / Investigación / Análisis / Estrategia / Desarrollo / Lanzamiento]
**Metodología:** Floww

---

## 1. Problema que resuelve

> Describe el problema real que existe hoy. Sin soluciones todavía.

**Problema principal:**
[Describe en 2-4 líneas el problema concreto que experimenta el usuario o la organización. Sé específico: quién lo sufre, cuándo, con qué consecuencias.]

**Por qué no está resuelto hoy:**
[Qué fallos tienen las alternativas actuales: demasiado caro, demasiado técnico, no respeta la privacidad, no funciona offline, no está en el idioma correcto, etc.]

**Evidencia del problema:**
- [Fuente o dato que confirma que el problema existe]
- [Observación directa, entrevista, estadística, informe]
- [PENDIENTE: buscar más evidencia si no hay datos disponibles]

---

## 2. Mercado objetivo

### Geografía
**Mercado primario:** [País / región / ciudad — ej: País Vasco, Francia sur, Cataluña]
**Mercado secundario (si aplica):** [Expansión prevista a medio plazo]
**Excluido explícitamente:** [Mercados que no se van a abordar y por qué]

### Segmento de usuarios

**Usuario principal:**
- Perfil: [descripción demográfica y de rol — ej: trabajador/a social en entidad del tercer sector]
- Contexto de uso: [cuándo y dónde usa el producto]
- Nivel técnico: [bajo / medio / alto]
- Idioma(s): [lenguas en las que opera]

**Usuario secundario (si aplica):**
- Perfil: [descripción]
- Relación con el usuario principal: [ej: supervisor, beneficiario, financiador]

**Cliente (quién paga, si es distinto del usuario):**
- Perfil: [ej: dirección de la entidad, administración pública, fundación financiadora]
- Criterio de compra o adopción: [qué necesitan ver para decir que sí]

### Tamaño estimado del mercado
| Nivel | Descripción | Estimación | Fuente |
|-------|-------------|------------|--------|
| TAM   | Mercado total disponible | [X entidades / X personas / X€] | [FUENTE O PENDIENTE] |
| SAM   | Segmento al que podemos llegar con este modelo | [X entidades / X personas / X€] | [FUENTE O PENDIENTE] |
| SOM   | Objetivo realista a 3 años | [X entidades / X personas / X€] | Estimación interna |

---

## 3. Propuesta de valor

**Declaración de valor:**
> Para [SEGMENTO_USUARIO] que [PROBLEMA_O_NECESIDAD], [NOMBRE_PROYECTO] es [CATEGORÍA_DE_PRODUCTO] que [BENEFICIO_CLAVE]. A diferencia de [ALTERNATIVA_PRINCIPAL], [NOMBRE_PROYECTO] [DIFERENCIADOR].

**Beneficios principales (ordenados por importancia para el usuario):**
1. [Beneficio 1 — el más importante]
2. [Beneficio 2]
3. [Beneficio 3]

**Diferenciadores no copiables a corto plazo:**
- [Qué hace que sea difícil de replicar: datos propios, red de relaciones, tecnología local, idioma minoritario, confianza institucional, etc.]

---

## 4. Productos o servicios de la misma línea

> Lista de productos, módulos o servicios relacionados que forman parte de la misma visión de producto. Pueden ser futuros o ya existentes.

| Nombre | Descripción breve | Estado | Relación con [NOMBRE_PROYECTO] |
|--------|-------------------|--------|-------------------------------|
| [PRODUCTO_1] | [descripción] | [idea / en desarrollo / lanzado] | [complementario / dependiente / independiente] |
| [PRODUCTO_2] | [descripción] | [idea / en desarrollo / lanzado] | [complementario / dependiente / independiente] |
| [PRODUCTO_3] | [descripción] | [idea / en desarrollo / lanzado] | [complementario / dependiente / independiente] |

**Visión de línea de producto a 3 años:**
[Descripción de cómo encajan estos productos en una oferta coherente. Qué problema de conjunto resuelven.]

---

## 5. Stack tecnológico previsto

> Completa solo lo que ya está decidido. Marca como [POR DEFINIR] lo que aún no está claro.

### Frontend
- Framework: [React / otro / POR DEFINIR]
- Estilo: [Tailwind / CSS modules / otro / POR DEFINIR]
- Consideraciones de accesibilidad: [WCAG nivel objetivo — ej: AA]

### Backend
- Runtime / framework: [Express.js / otro / POR DEFINIR]
- Autenticación: [método previsto / POR DEFINIR]
- API: [REST / GraphQL / otro / POR DEFINIR]

### Base de datos
- Offline / local: [SQLite / otro / POR DEFINIR]
- Producción / nube: [PostgreSQL / otro / POR DEFINIR]
- ORM: [Prisma / otro / POR DEFINIR]

### IA y modelos
- Inferencia local: [Ollama / otro / POR DEFINIR]
- Modelos previstos: [Llama 3 / Mistral / otro / POR DEFINIR]
- Uso previsto de IA: [descripción breve de para qué se usa el modelo]

### Infraestructura
- Despliegue: [self-hosted / nube europea / híbrido / POR DEFINIR]
- Proveedor (si aplica): [ej: Hetzner, OVH, on-premise — preferencia por infraestructura europea]
- Estrategia offline: [descripción de cómo funciona sin conexión / no aplica]

### Idiomas del sistema
- Interfaz disponible en: [español / euskera / francés / otro]
- Idioma principal del código y comentarios: [español]

---

## 6. Restricciones no negociables

> Estas restricciones no pueden sacrificarse por velocidad, coste o conveniencia. Son parte de la identidad del producto.

### Privacidad y datos
- [ ] **Privacidad por diseño**: no se recopilan datos que no sean estrictamente necesarios
- [ ] **Sin telemetría**: el producto no envía datos de uso a servidores externos sin consentimiento explícito
- [ ] **GDPR compliant**: toda recopilación y tratamiento de datos cumple el Reglamento General de Protección de Datos
- [ ] **Datos en Europa**: si hay almacenamiento en nube, los servidores están en la UE
- [ ] [RESTRICCIÓN ADICIONAL ESPECÍFICA DEL PROYECTO]

### Funcionamiento y acceso
- [ ] **Offline-first**: [sí / no / parcial — especificar qué funciona sin conexión]
- [ ] **Dispositivos de gama media**: funciona correctamente en hardware de 5+ años de antigüedad
- [ ] **Sin dependencias de terceros críticas**: las funciones principales no dependen de APIs externas de pago o que puedan desaparecer
- [ ] [RESTRICCIÓN ADICIONAL ESPECÍFICA DEL PROYECTO]

### Idioma y accesibilidad
- [ ] **Idiomas requeridos**: [lista de idiomas que deben estar disponibles en el lanzamiento]
- [ ] **Accesibilidad mínima**: WCAG [AA / A] en la interfaz principal
- [ ] [RESTRICCIÓN ADICIONAL ESPECÍFICA DEL PROYECTO]

### Modelo de negocio y valores
- [ ] **Código abierto**: [sí / no / parcial — especificar licencia si aplica]
- [ ] **Sin lock-in**: los datos del usuario son exportables en formato estándar
- [ ] **Impacto social medible**: el proyecto define y mide su impacto social desde el inicio
- [ ] [RESTRICCIÓN ADICIONAL ESPECÍFICA DEL PROYECTO]

---

## 7. Métricas de éxito

> Define antes de empezar cómo sabrás que el proyecto está funcionando. Separa métricas de negocio, de impacto y de producto.

### Métricas de negocio
| Métrica | Línea base actual | Objetivo a 6 meses | Objetivo a 12 meses |
|---------|-------------------|-------------------|---------------------|
| [Métrica 1 — ej: entidades adoptantes] | [valor actual o 0] | [objetivo] | [objetivo] |
| [Métrica 2 — ej: ingresos o financiación asegurada] | [valor actual o 0] | [objetivo] | [objetivo] |
| [Métrica 3] | [valor actual o 0] | [objetivo] | [objetivo] |

### Métricas de impacto social
| Métrica | Línea base actual | Objetivo a 12 meses | Cómo se mide |
|---------|-------------------|---------------------|--------------|
| [Métrica 1 — ej: personas beneficiarias atendidas] | [valor] | [objetivo] | [método de medición] |
| [Métrica 2 — ej: horas de trabajo manual eliminadas] | [valor] | [objetivo] | [método de medición] |

### Métricas de producto
| Métrica | Definición | Objetivo |
|---------|-----------|---------|
| [Métrica 1 — ej: retención a 30 días] | [cómo se calcula] | [valor objetivo] |
| [Métrica 2 — ej: tiempo hasta primer valor] | [cómo se calcula] | [valor objetivo] |
| [Métrica 3 — ej: NPS o CSAT] | [cómo se calcula] | [valor objetivo] |

### Señales de alerta temprana
- [Señal que indicaría que algo no funciona — ej: menos del 20% de usuarios activos tras 2 semanas]
- [Señal de riesgo estratégico — ej: competidor lanza producto equivalente con financiación institucional]

---

## 8. Estado actual y próximo paso

**Estado de fases Floww:**

| Fase          | Estado      | Puntuación | Fecha       | Archivo aprobado |
|---------------|-------------|------------|-------------|------------------|
| Investigación | [Pendiente / En curso / Aprobada] | [—] | [—] | [—] |
| Análisis      | [Pendiente / En curso / Aprobado] | [—] | [—] | [—] |
| Estrategia    | [Pendiente / En curso / Aprobada] | [—] | [—] | [—] |
| Desarrollo    | [Pendiente / En curso / Aprobado] | [—] | [—] | [—] |
| Documentación | [Pendiente / En curso / Aprobada] | [—] | [—] | [—] |

**Situación actual:**
[Describe en 2-4 líneas dónde está el proyecto hoy: qué se sabe, qué está validado, qué está en duda.]

**Bloqueos o incertidumbres críticas:**
- [Qué impide avanzar o qué podría invalidar la dirección actual]
- [Suposición sin validar más importante]

**Próximo paso concreto:**
> [Descripción del siguiente paso — ej: ejecutar `/research` con foco en regulación GDPR para el sector educativo en el País Vasco]

**Comando Floww a ejecutar:**
```
/[comando] [parámetros]
```

---

## 9. Historial de decisiones importantes

> Registra aquí las decisiones que cambiaron la dirección del proyecto o que costó tomar. No el día a día — solo lo que un nuevo miembro del equipo necesitaría saber para entender por qué el proyecto es como es.

---

### [YYYY-MM-DD] — [Título de la decisión]

**Decisión:** [Qué se decidió]
**Alternativas consideradas:** [Qué otras opciones se evaluaron]
**Motivo:** [Por qué se tomó esta decisión y no otra]
**Implicaciones:** [Qué queda cerrado por esta decisión, qué se abre]
**Decidido por:** [Quién / en qué contexto]

---

### [YYYY-MM-DD] — [Título de la decisión]

**Decisión:** [Qué se decidió]
**Alternativas consideradas:** [Qué otras opciones se evaluaron]
**Motivo:** [Por qué se tomó esta decisión y no otra]
**Implicaciones:** [Qué queda cerrado por esta decisión, qué se abre]
**Decidido por:** [Quién / en qué contexto]

---

*[Añadir nuevas decisiones al principio de la lista, no al final]*
