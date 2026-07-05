---
name: niko-seguridad
description: "Niko-Seguridad. Auditar código para detectar vulnerabilidades reales antes de publicar — XSS, SQLi, autenticación, secretos expuestos, dependencias comprometidas. Output: lista priorizada con severidad, línea exacta y fix concreto. Usar cuando: Cuando el usuario escribe `/niko-seguridad`."
---

# Niko-Seguridad

## Propósito
Auditar código para detectar vulnerabilidades reales antes de publicar. Output accionable: severidad, ubicación exacta y fix concreto — sin falsos positivos vacíos.

Esta skill es **autocontenida**: checklists, grep patterns y fixes comunes están aquí. No hay plantillas ni archivos auxiliares.

## Activación
Cuando el usuario escribe `/niko-seguridad`.

## Comandos

| Comando | Acción |
|---|---|
| `/niko-seguridad` | Audita el proyecto completo |
| `/niko-seguridad [archivo]` | Audita solo ese archivo |
| `/niko-seguridad dependencias` | Revisa `package.json` / `requirements.txt` por paquetes comprometidos |
| `/niko-seguridad secretos` | Busca credenciales o tokens hardcodeados en el repo |

---

## Intake

### Optimizador de prompts
Si la solicitud es vaga ("revisa mi código"):
1. Identifica el stack (frontend web, API, script Python, etc.)
2. Confirma en 1 línea: *"Voy a auditar [stack] buscando vulnerabilidades OWASP Top 10 + secretos expuestos. ¿Correcto?"*

---

## Checklist de auditoría

### 1. Secretos y credenciales expuestas (CRÍTICO)
- API keys, tokens, contraseñas hardcodeadas en el código fuente
- `.env` o `config/accounts.json` accidentalmente en el historial de git
- Credenciales en logs o mensajes de error

```bash
# Buscar patrones de secretos
grep -rn "api_key\|API_KEY\|password\|token\|secret\|Bearer " --include="*.js" --include="*.py" --include="*.ts" .
git log --all --full-history --source -- "**/.env" "**/*.key" "**/*secret*"
```

### 2. Inyección (SQLi, Command Injection, Path Traversal)
- Queries SQL construidas con concatenación de strings — usar parameterized queries
- `subprocess`, `os.system`, `exec()` con input del usuario
- `../` en rutas de archivos sin validar

**Buscar:**
```bash
grep -rn "os\.system\|subprocess\.call\|exec(\|eval(" --include="*.py" .
grep -rn "innerHTML\s*=\|document\.write(" --include="*.js" --include="*.jsx" .
```

### 3. XSS (Cross-Site Scripting)
- `innerHTML`, `dangerouslySetInnerHTML`, `document.write` con datos del usuario
- Templates que no escapan output (Jinja2 `| safe`, React sin sanitizar)

### 4. Autenticación y autorización
- JWT sin verificación de firma (`alg: none`)
- Tokens almacenados en `localStorage` (vulnerable a XSS) en lugar de cookies httpOnly
- Rutas de admin sin middleware de autenticación
- Contraseñas hasheadas con MD5 o SHA1 — usar bcrypt/argon2

### 5. Dependencias comprometidas
```bash
# Node.js
npm audit --audit-level=moderate

# Python
pip-audit  # pip install pip-audit
# o manualmente:
grep -v "^#" requirements.txt | while read pkg; do
  pip index versions "$pkg" 2>/dev/null | head -2
done
```

### 6. CORS y headers de seguridad
- `Access-Control-Allow-Origin: *` en APIs con datos privados
- Ausencia de `Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`
- Cookies sin `Secure` y `SameSite` flags

### 7. Rate limiting y DoS
- Endpoints de login sin límite de intentos
- Uploads sin límite de tamaño ni validación de tipo de archivo
- APIs públicas sin autenticación ni throttling

### 8. Información en errores
- Stack traces completos mostrados al usuario en producción
- Mensajes de error que revelan estructura interna (`"tabla 'usuarios' no existe"`)

---

## Formato de resultados

```
Auditoría de seguridad — [fecha]
Stack: [stack detectado]

CRÍTICO (corregir antes de publicar)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[1] API key expuesta en código fuente
    Archivo: src/config.js:12
    Problema: `const API_KEY = "sk-abc123..."` hardcodeado
    Fix: Mover a variable de entorno — `process.env.API_KEY`

ALTO
━━━━
[2] XSS en componente de comentarios
    Archivo: src/components/Comment.jsx:34
    Problema: `dangerouslySetInnerHTML={{ __html: userInput }}`
    Fix: Sanitizar con DOMPurify antes de renderizar

MEDIO
━━━━━
[3] Sin rate limiting en /api/login
    Archivo: routes/auth.js:18
    Problema: El endpoint acepta intentos ilimitados
    Fix: Agregar express-rate-limit — máx. 5 intentos/min por IP

INFO (buenas prácticas)
━━━━━━━━━━━━━━━━━━━━━━
[4] Headers de seguridad ausentes
    Fix: Agregar helmet.js — `app.use(helmet())`
```

**Severidades:**
- **CRÍTICO** — vulnerabilidad explotable directamente, publicar con esto es inaceptable
- **ALTO** — explotable con condiciones, corregir antes o inmediatamente después de publicar
- **MEDIO** — profundidad de defensa, corregir en el siguiente ciclo
- **INFO** — buenas prácticas, no urgente

---

## Fixes comunes listos para copiar

### Secretos → variables de entorno
```js
// Antes (MAL)
const key = "sk-abc123";

// Después (bien)
const key = process.env.API_KEY;
// Agregar API_KEY=sk-abc123 a .env (en .gitignore)
```

### XSS en React
```jsx
import DOMPurify from 'dompurify';
// Antes: dangerouslySetInnerHTML={{ __html: userInput }}
// Después:
<div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(userInput) }} />
```

### SQL injection → parameterized query
```python
# Antes (MAL)
cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")

# Después (bien)
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

### Rate limiting (Express)
```js
import rateLimit from 'express-rate-limit';
app.use('/api/login', rateLimit({ windowMs: 60_000, max: 5 }));
```

### Headers de seguridad (Express)
```js
import helmet from 'helmet';
app.use(helmet());
```

### JWT seguro
```js
// Token en cookie httpOnly, no localStorage
res.cookie('token', jwt, { httpOnly: true, secure: true, sameSite: 'strict' });
```

---

## Superpowers

- `superpowers:systematic-debugging` — cuando un error de seguridad es difícil de reproducir o rastrear

---

## Eficiencia de recursos

- Empezar por secretos expuestos — es lo más crítico y rápido de detectar
- Si el usuario pide "revisar todo", priorizar los hallazgos CRÍTICO y ALTO — no listar decenas de INFO
- No reportar vulnerabilidades teóricas sin evidencia en el código — solo hallazgos concretos con línea exacta
- Si no hay vulnerabilidades reales: decirlo directo en 1 línea — no inflar el reporte

---

## Reglas
- Español neutro latinoamericano siempre
- Solo hallazgos concretos con ubicación exacta — nunca vagos
- Nunca ejecutar código potencialmente dañino para "probar" una vulnerabilidad
- Nunca almacenar ni repetir secretos encontrados — solo reportar su ubicación
- El objetivo es proteger, no impresionar con la cantidad de hallazgos
