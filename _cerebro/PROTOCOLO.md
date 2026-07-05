# Cerebro — Protocolo de base de conocimiento (Obsidian / Markdown)

Este es el protocolo compartido que **todas las Niko skills** usan para leer las notas del usuario antes de actuar. Funciona con o sin Obsidian instalado, porque un vault de Obsidian es simplemente una carpeta de archivos `.md`.

**Costo: $0.** No requiere Obsidian corriendo, ni plugins, ni API, ni servicios de pago. Claude lee los `.md` directamente del disco.

---

## Paso 1 — Localizar el vault (en orden)

1. **Leer la config:**
   ```bash
   python -c "
   import os, json
   p = os.path.join(os.path.expanduser('~'), '.claude', 'skills', '_cerebro', 'config.json')
   print(json.load(open(p)).get('vault_path','') if os.path.exists(p) else '')
   "
   ```
   Si `vault_path` está definido y la carpeta existe → usar ese.

2. **Auto-detectar Obsidian (Windows):** Obsidian guarda la lista de vaults en `%APPDATA%\obsidian\obsidian.json`.
   ```bash
   python -c "
   import os, json
   p = os.path.join(os.environ.get('APPDATA',''), 'obsidian', 'obsidian.json')
   if os.path.exists(p):
       for v in json.load(open(p)).get('vaults', {}).values():
           print(v.get('path',''))
   "
   ```
   Mac/Linux: `~/Library/Application Support/obsidian/obsidian.json` o `~/.config/obsidian/obsidian.json`.

3. **Buscar carpetas `.obsidian`** bajo el perfil del usuario (un vault siempre tiene una subcarpeta `.obsidian`):
   ```bash
   python -c "
   import os
   home = os.path.expanduser('~')
   for root, dirs, _ in os.walk(home):
       if root.count(os.sep) - home.count(os.sep) > 4: dirs[:] = []; continue
       if '.obsidian' in dirs: print(root)
   " 2>/dev/null
   ```

4. **Si no hay nada:** preguntar UNA vez —
   > "¿Tienes una carpeta de notas (Obsidian u otra) que quieras que lea como tu cerebro? Pásame la ruta y la guardo. Si no, sigo trabajando normal sin ella."

   Guardar la ruta dada en `config.json` (`vault_path`) para no volver a preguntar.

**Si después de todo no hay vault: continuar la tarea normalmente.** El cerebro es un complemento, no un requisito — ninguna skill se bloquea por su ausencia.

---

## Paso 2 — Leer solo lo relevante (eficiencia de tokens)

Nunca leer el vault completo. Filtrar por las carpetas que le tocan a la skill activa (ver `config.json` → `carpetas`) y por tema:

```bash
# Listar notas candidatas de las carpetas relevantes
python -c "
import os, glob
vault = 'RUTA_DEL_VAULT'
for carpeta in ['Trabajo','CV']:   # carpetas de la skill activa
    for f in glob.glob(os.path.join(vault, carpeta, '**', '*.md'), recursive=True):
        print(f)
"
```

Luego leer con la herramienta Read solo las notas cuyo nombre o tema coincida con lo que el usuario pide. Si el vault es grande, priorizar por nombre de archivo y por tags antes de abrir el contenido.

---

## Paso 3 — Interpretar el formato Obsidian

Las notas usan convenciones que hay que respetar:

- **Frontmatter YAML** (metadatos al inicio entre `---`): leer `tags`, `aliases`, `status`, y cualquier campo del usuario como verdad estructurada.
  ```markdown
  ---
  tags: [cliente, activo]
  status: en-progreso
  ---
  ```
- **Enlaces bidireccionales `[[Nota]]`**: son referencias a otras notas. Si una nota relevante enlaza a `[[Otra Nota]]` y esa otra nota aporta contexto necesario, leerla también (máximo 1-2 saltos para no explotar el contexto).
- **Tags `#tag`**: clasificación temática. Útiles para encontrar todas las notas de un proyecto o cliente.
- **Embeds `![[Nota]]` o `![[imagen.png]]`**: contenido incrustado de otra nota o un asset.

Tratar las notas como **fuente de verdad del usuario**: si una nota dice cómo se llama un proyecto, qué stack usa, o qué decidió, respetar eso al pie de la letra en vez de asumir.

---

## Paso 4 — Seguridad de escritura

- **NUNCA escribir, modificar ni borrar notas del vault sin confirmación explícita del usuario.** El vault es su segundo cerebro personal.
- Si una skill quiere guardar algo (ej: una propuesta, un PRD, un resultado), proponer: *"¿Lo guardo como nota en tu vault, en la carpeta X?"* y esperar el sí.
- Al crear una nota nueva (con permiso), seguir el formato del vault: frontmatter con tags, nombre descriptivo, y enlazar `[[notas]]` relacionadas.
- El `config.json` con la ruta del vault es **personal** — está en `.gitignore`, nunca se sube a ningún repo.

---

## Resumen para cada skill

1. Localizar el vault (config → auto-detect → preguntar una vez → o seguir sin él)
2. Leer solo las notas de las carpetas relevantes a la skill y al tema pedido
3. Respetar frontmatter, `[[enlaces]]` y `#tags` como verdad del usuario
4. No escribir nada en el vault sin permiso
