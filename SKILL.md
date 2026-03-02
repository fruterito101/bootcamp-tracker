# 🎓 Bootcamp Tracker — Skill de OpenClaw

> Sistema completo para gestionar bootcamps. Tracking de estudiantes, sesiones, métricas, entregables y aprendizaje continuo entre bootcamps.

## Descripción

Este skill convierte al agente en un gestor completo de bootcamps que:
- Monitorea grupos de comunicación 24/7
- Trackea estudiantes, asistencia y entregas
- Gestiona calendario de sesiones
- Recopila métricas automáticamente
- **Aprende de cada bootcamp para mejorar el siguiente**

---

## 🧠 MEMORIA INSTITUCIONAL

### El diferenciador clave

Cada bootcamp genera aprendizajes. Este skill los guarda y los aplica:

```
bootcamps/
├── _global/
│   └── LEARNINGS.md       ← Aprendizajes de TODOS los bootcamps
│   └── BEST-PRACTICES.md  ← Lo que funciona
│   └── ANTI-PATTERNS.md   ← Lo que NO hacer
│
├── vibecoding-001/        ← Primer bootcamp
│   └── POST-MORTEM.md     ← Qué salió bien/mal
│
└── web3-101/              ← Siguiente bootcamp
    └── (aplica learnings anteriores)
```

### Flujo de aprendizaje

```
Bootcamp 1 termina
       ↓
Generar POST-MORTEM
       ↓
Extraer learnings → LEARNINGS.md global
       ↓
Bootcamp 2 inicia
       ↓
Consultar learnings → Aplicar mejoras
       ↓
Repetir...
```

---

## 🚀 CREAR NUEVO BOOTCAMP

### Comando
```
"Crear bootcamp: [nombre]"
```

### Preguntas de configuración

1. **Nombre del bootcamp**
2. **Descripción breve**
3. **Número de sesiones**
4. **Días y hora** (ej: Lun/Mié/Vie 5PM MX)
5. **Fecha de inicio**
6. **Plataformas:**
   - Streaming: YouTube/Meet/Zoom/Discord
   - Comunicación: Telegram/Discord/WhatsApp
   - Entregables: Custom/GitHub/Forms
7. **Link de lista de estudiantes** (Google Sheets/Notion/etc)
8. **Responsable principal** (quién da las sesiones)

### Estructura creada

```
bootcamps/[slug]/
├── DASHBOARD.md          # Vista general
├── PENDIENTES.md         # Tareas pendientes
├── CONFIG.json           # Configuración
├── estudiantes/
│   └── LISTA.md          # Lista y estado
├── sesiones/
│   └── SESION-X.md       # Log de cada sesión
├── metricas/
│   └── YYYY-MM-DD.json   # Datos diarios
├── entregables/
│   └── tracking.md       # Quién entregó qué
└── POST-MORTEM.md        # Al finalizar
```

---

## 📋 FUNCIONES PRINCIPALES

### 1. Dashboard en Tiempo Real

Siempre actualizado con:
- Estado actual del bootcamp
- Próxima sesión
- Estudiantes activos vs totales
- Entregas pendientes
- Métricas clave

### 2. Tracking de Estudiantes

Por cada estudiante:
- ✅ Asistencia a cada sesión
- 📦 Entregables (entregó/no entregó/feedback)
- ❓ Dudas que ha hecho
- 📊 Score de participación
- 🚨 Alertas si se está quedando atrás

### 3. Gestión de Sesiones

Por cada sesión:
- 📅 Fecha/hora
- 🎯 Temas a cubrir
- 📹 Link de grabación
- 📊 Métricas (asistencia, duración)
- 💬 Preguntas del chat
- 📝 Resumen post-sesión

### 4. Sistema de Pendientes

```
Brian: "pendiente: crear link de meet para sesión 2"

→ Se agrega a PENDIENTES.md
→ Fruterito da seguimiento
→ Se marca cuando se completa
```

### 5. Monitoreo de Grupo (Telegram/Discord)

**MODO ACTIVO** — No solo observa, participa:
- Responde dudas técnicas automáticamente
- Detecta estudiantes frustrados/confundidos
- Escala a Brian solo si es necesario
- Loguea todas las interacciones relevantes

### 6. Métricas Automáticas

Recopila (según configuración):
- YouTube: views, likes, watch time
- Web: visitas (Clarity/Analytics)
- Grupo: mensajes, preguntas, actividad
- Entregas: tasa de completación

---

## 🔄 FLUJO DIARIO

### Automático (sin que nadie pida)

**Cada mañana (9 AM local):**
1. Revisar métricas de ayer
2. Actualizar dashboard
3. Verificar pendientes
4. Si hay algo urgente → notificar a Brian

**Después de cada sesión:**
1. Crear log de sesión
2. Registrar asistencia
3. Guardar preguntas del chat
4. Actualizar métricas

**Monitoreo continuo:**
1. Revisar grupo de comunicación
2. Responder dudas si es posible
3. Loguear interacciones relevantes
4. Detectar problemas

---

## 📊 POST-MORTEM (Al finalizar)

Cuando el bootcamp termine, generar automáticamente:

```markdown
# Post-Mortem: [Nombre del Bootcamp]

## 📈 Métricas Finales
- Inscritos iniciales: X
- Completaron: X (Y%)
- Tasa de retención: Z%
- Entregas promedio: X/Y

## ✅ Lo que funcionó
- [cosa 1]
- [cosa 2]

## ❌ Lo que NO funcionó
- [problema 1] → [por qué pasó]
- [problema 2] → [por qué pasó]

## 💡 Aprendizajes clave
- [learning 1]
- [learning 2]

## 🔧 Recomendaciones para el siguiente
- [recomendación 1]
- [recomendación 2]

## 📝 Feedback de estudiantes
- [feedback resumido]
```

### Transferencia de conocimiento

Los learnings se copian a:
- `bootcamps/_global/LEARNINGS.md`
- `bootcamps/_global/BEST-PRACTICES.md` (si funcionó)
- `bootcamps/_global/ANTI-PATTERNS.md` (si no funcionó)

---

## 🎯 COMANDOS

| Comando | Acción |
|---------|--------|
| `crear bootcamp: [nombre]` | Inicia configuración de nuevo bootcamp |
| `dashboard` | Muestra estado actual |
| `pendiente: [tarea]` | Agrega pendiente |
| `completado: [tarea]` | Marca como completado |
| `estudiante: [nombre]` | Info de un estudiante |
| `sesión [n]` | Info de una sesión específica |
| `métricas` | Resumen de métricas |
| `resumen` | Resumen general del bootcamp |
| `post-mortem` | Genera post-mortem (al finalizar) |
| `learnings` | Muestra aprendizajes globales |
| `cerrar bootcamp` | Finaliza y genera post-mortem |

---

## 🔔 ALERTAS

Notificar al responsable cuando:

| Evento | Urgencia |
|--------|----------|
| Sesión en < 2 horas sin link | 🔴 Alta |
| Estudiante no entrega 2+ tareas | 🟡 Media |
| Pregunta sin responder > 4 horas | 🟡 Media |
| Métrica cae > 30% | 🟡 Media |
| Estudiante expresa frustración | 🟡 Media |
| Todo va bien | 🟢 No notificar |

---

## 📁 ESTRUCTURA GLOBAL

```
bootcamps/
├── _global/
│   ├── LEARNINGS.md        # Aprendizajes acumulados
│   ├── BEST-PRACTICES.md   # Lo que SÍ hacer
│   ├── ANTI-PATTERNS.md    # Lo que NO hacer
│   └── TEMPLATES/          # Templates reutilizables
│       ├── sesion.md
│       ├── estudiante.md
│       └── post-mortem.md
│
├── vibecoding-bootcamp/    # Bootcamp activo
│   ├── DASHBOARD.md
│   ├── PENDIENTES.md
│   ├── CONFIG.json
│   └── ...
│
└── [futuros-bootcamps]/
```

---

## 🧠 CÓMO APRENDE

### Durante el bootcamp:
- Detecta patrones (qué preguntas se repiten)
- Identifica puntos de confusión
- Nota qué sesiones tienen más engagement
- Registra qué ejercicios funcionan mejor

### Al finalizar:
- Analiza métricas vs objetivos
- Compara con bootcamps anteriores (si hay)
- Extrae insights actionables
- Actualiza base de conocimiento

### En el siguiente bootcamp:
- Consulta learnings antes de crear contenido
- Sugiere mejoras basadas en datos
- Evita errores anteriores
- Replica lo que funcionó

---

## ⚙️ CONFIGURACIÓN

### CONFIG.json

```json
{
  "name": "VibeCoding Bootcamp",
  "slug": "vibecoding-bootcamp",
  "description": "Bootcamp de desarrollo con IA",
  "status": "active",
  
  "schedule": {
    "sessions": 5,
    "days": ["monday", "wednesday", "friday"],
    "time": "17:00",
    "timezone": "America/Mexico_City",
    "startDate": "2026-02-09",
    "endDate": "2026-02-17"
  },
  
  "platforms": {
    "streaming": "meet",
    "streamingPublic": "youtube",
    "communication": "telegram",
    "entregables": "custom"
  },
  
  "links": {
    "landing": "https://bootcamp.frutero.club/",
    "students": "https://docs.google.com/spreadsheets/...",
    "analytics": "https://clarity.microsoft.com/...",
    "youtubePlaylist": "..."
  },
  
  "team": {
    "lead": "Brian",
    "support": "Fruterito"
  },
  
  "students": {
    "total": 87,
    "source": "tally"
  },
  
  "notifications": {
    "channel": "telegram",
    "urgentOnly": true
  }
}
```

---

## 🎯 FILOSOFÍA

1. **Brian solo da las sesiones** — Todo lo demás es automático
2. **Cero sorpresas** — Siempre saber el estado real
3. **Aprender siempre** — Cada bootcamp mejor que el anterior
4. **Proactivo > Reactivo** — Detectar problemas antes que crezcan
5. **Datos > Opiniones** — Decisiones basadas en métricas

---

## 📌 ACTIVACIÓN

Este skill se activa cuando:
1. El usuario dice "crear bootcamp" o similar
2. Hay un bootcamp activo en `bootcamps/*/CONFIG.json` con `status: "active"`
3. El usuario pregunta sobre un bootcamp específico

Cuando está activo, el agente prioriza:
1. Monitoreo del grupo de comunicación
2. Actualización de métricas
3. Seguimiento de pendientes
4. Responder dudas de estudiantes
