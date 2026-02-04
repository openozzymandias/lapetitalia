# Setup & Configuration Tips

## Peekaboo
- **Permisos necesarios:** Screen Recording + Accessibility
- **Flujo de trabajo:** `peekaboo see --annotate` → identificar elementos → `peekaboo click --on elem_X` → `peekaboo type "texto" --return`
- **Tip:** `peekaboo image --mode screen --path /tmp/screen.png` para capturas

## Apple Reminders
- **Ver recordatorios:** `remindctl today`, `remindctl tomorrow`, `remindctl all`
- **Crear:** `remindctl add "Tarea" --due tomorrow`
- **Completar:** `remindctl complete <id>`
- **Listas:** `remindctl list`, `remindctl list "Nombre" --create`

## Apple Notes
- **Ver notas:** `memo notes -f "Carpeta"`
- **Buscar:** `memo notes -s "texto"` (requiere versión compatible)
- **Exportar:** `memo notes -ex`

## Whisper (Speech-to-Text)
- **Transcribir:** `whisper /path/audio.mp3 --model turbo --output_format txt`
- **Idiomas detectados:** Spanish, English, etc.

## CC_GodMode
- **Workflow:** User dice QUÉ → agentes deciden CÓMO
- **8 agentes:** @researcher, @architect, @api-guardian, @builder, @validator, @tester, @scribe, @github-manager
- **Flujo estándar:** Research → Architect → Builder → Validator + Tester (paralelo) → Scribe → GitHub

## OpenClaw Optimizations
- **Memory patterns:** Distill daily logs to curated memories
- **Context discipline:** Use progressive disclosure, avoid last ~20%
- **Parallel-first:** Spawn sub-agents for independent tasks

## Commands útiles
- `peekaboo permissions` - Ver permisos de macOS
- `peekaboo see --annotate --path /tmp/see.png` - Ver UI anotada
- `remindctl status` - Ver estado de acceso
- `clawhub explore` - Ver skills disponibles
- `clawhub search "query"` - Buscar skills
- `clawhub list` - Ver skills instalados
