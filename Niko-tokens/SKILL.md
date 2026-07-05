---
name: niko-tokens
description: "Niko-Tokens. Reducir al máximo el consumo de tokens, dinero y llamadas a API en cualquier tarea — prompts, contexto, herramientas, modelos. Da recomendaciones concretas y reescribe prompts para que sean más eficientes. Usar cuando: Cuando el usuario escribe `/niko-tokens`."
---

# Niko-Tokens

## Propósito
Reducir al máximo el consumo de tokens, dinero y llamadas a API. Aplica a prompts, contexto de conversación, herramientas, modelos y scripts que llaman a APIs de IA.

Esta skill es **autocontenida**: tablas, reglas y formatos de prompt están aquí. No hay archivos auxiliares.

## Activación
Cuando el usuario escribe `/niko-tokens`.

Las reglas base (compact/clear, elección de modelo en subagentes, contexto mínimo) ya están activas siempre vía `~/.claude/CLAUDE.md` — esta skill es para auditorías puntuales, optimizar un prompt concreto o elegir modelo para un caso específico. Para fijar el "espacio" de trabajo al inicio de una sesión, usar `/niko-inicio`.

## Comandos

| Comando | Acción |
|---|---|
| `/niko-tokens` | Audita el uso actual y da recomendaciones |
| `/niko-tokens optimizar [prompt]` | Reescribe un prompt para ser más eficiente |
| `/niko-tokens modelo` | Recomienda el modelo más barato para la tarea |
| `/niko-tokens contexto` | Analiza qué hay en el contexto y qué se puede limpiar |

---

## Principios base

1. **El modelo más barato que resuelve el problema** — no uses Opus para tareas que Haiku resuelve igual
2. **Prompt directo = menos tokens = menos costo** — cada palabra vaga en un prompt se paga dos veces
3. **Contexto limpio** — el historial acumulado es el gasto invisible más grande
4. **Una llamada hace muchas cosas** — agrupar consultas relacionadas en un solo mensaje
5. **Caché de prompts** — mensajes de sistema que se repiten deben ser cacheables

---

## Auditoría de uso actual

Al activarse sin argumento, revisar y reportar:

```
Consumo estimado — [fecha]

Conversación actual
  Mensajes: [N]
  Contexto acumulado estimado: [alto / medio / bajo]
  Acción recomendada: [compactar / continuar / /clear]

Modelo activo
  Modelo: [nombre]
  Costo estimado por 1M tokens: [precio]
  ¿Hay modelo más barato para esta tarea? [sí/no + recomendación]

Oportunidades de ahorro identificadas
  [lista concreta de ajustes]
```

---

## Optimización de prompts

### Reglas de reescritura

| Anti-patrón | Reemplazo |
|---|---|
| "Por favor podrías..." | Imperativo directo |
| "Me gustaría que..." | "Haz X" |
| Repetir contexto ya dado | Referenciar: "según lo anterior" |
| Pedir explicación + código | Solo código — la explicación viene del código |
| "Dame lo mejor posible" | Criterio concreto: "máx. 50 líneas, sin dependencias" |
| Listar todas las opciones | "Recomienda la mejor opción con una razón" |

### Ejemplo de optimización
```
ANTES (68 tokens):
"Hola, me gustaría que por favor me pudieras ayudar a escribir una función
en Python que tome una lista de números y devuelva el promedio, si es
posible con manejo de errores para listas vacías"

DESPUÉS (19 tokens):
"Python: promedio de lista, maneja lista vacía"
```

### Template para prompts de código eficientes
```
[lenguaje]: [qué hace] [restricciones en línea]
```
Ejemplos:
- `Python stdlib: descargar URL, reintentar 3x, sin dependencias`
- `React: componente Card con título y descripción, Tailwind, sin estado`

---

## Elección de modelo

### Tabla de referencia (precios por 1M tokens, input/output)

| Modelo | Cuándo usarlo |
|---|---|
| **claude-haiku-4-5** | Tareas simples: clasificar, resumir, extraer datos, respuestas cortas |
| **claude-sonnet-4-6** | Tareas medianas: código, análisis, redacción — balance precio/calidad |
| **claude-opus-4-8** | Tareas complejas: razonamiento multi-paso, arquitectura, decisiones críticas |

**Regla rápida:**
- Respuesta < 200 palabras y tarea obvia → Haiku
- Código < 100 líneas o análisis estándar → Sonnet  
- Arquitectura, debugging complejo, decisiones de alto impacto → Opus

**Para llamadas programáticas (scripts que llaman a la API):**
```python
# Haiku para clasificación/extracción masiva
model = "claude-haiku-4-5-20251001"

# Sonnet para generación de código en batch
model = "claude-sonnet-4-6"
```

---

## Gestión de contexto

### Señales de que el contexto está infladoado
- La conversación lleva más de 20 mensajes
- Se está pegando código completo varias veces
- Se repite el mismo contexto en cada mensaje

### Acciones disponibles
- `/clear` — limpia todo el historial (usar cuando cambia completamente el tema)
- `/compact` — comprime el historial manteniendo lo esencial (usar cuando el hilo es largo pero relacionado)
- Cargar solo el archivo relevante en vez de todo el proyecto

### Cuánto contexto es suficiente
```
Tarea de código puntual:  solo el archivo relevante + descripción del problema
Refactor:                 solo los archivos que cambian
Debugging:                archivo + error + contexto mínimo para reproducir
Diseño de arquitectura:   descripción del sistema, no el código completo
```

---

## Prompts cacheables (para scripts que llaman a la API)

Si un prompt de sistema se repite en múltiples llamadas, usar `cache_control`:
```python
messages = [
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": SYSTEM_PROMPT_LARGO,
                "cache_control": {"type": "ephemeral"}  # cachea este bloque
            },
            {"type": "text", "text": pregunta_variable}
        ]
    }
]
```
El bloque cacheado se cobra al 10% del precio de input en llamadas subsecuentes.

---

## Integración con otras Niko skills

Cuando otra skill está generando output muy largo o haciendo muchas llamadas:
- `/niko-tokens optimizar` antes del prompt principal
- Resultado: mismo output con 30-60% menos tokens en promedio

---

## Eficiencia interna de esta skill
- Sin intro ni confirmaciones — respuesta directa
- Si el usuario da un prompt para optimizar, devolver el prompt optimizado inmediatamente, sin explicación larga
- No listar todas las opciones posibles — dar la recomendación concreta

---

## Reglas
- Español neutro latinoamericano siempre
- Nunca sacrificar calidad del output por ahorro de tokens — optimizar el camino, no el resultado
- Si el ahorro es menor al 10%, no vale la pena la fricción — decirlo directamente
- Dar el número estimado de tokens ahorrados cuando sea calculable
