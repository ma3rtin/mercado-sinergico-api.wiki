# Guía de Agentes de IA - Mercado Sinérgico

Este documento explica cómo están organizadas las reglas de desarrollo y las habilidades (skills) para asistentes de programación basados en Inteligencia Artificial en el proyecto, y cómo agregar nuevas habilidades.

## Organización de los repositorios

Para permitir la colaboración y el control de versiones, cada repositorio cuenta con su propia configuración independiente en la carpeta `.agents/` controlada por Git:

- **mercado-sinergico-app (Frontend)**: Contiene las reglas específicas del frontend (`AGENTS.md`) y sus correspondientes habilidades en `.agents/skills/` (por ejemplo, generación de tests de componentes y lógica de vistas).
- **mercado-sinergico-api (Backend)**: Contiene las reglas del backend (`AGENTS.md`) y sus habilidades en `.agents/skills/` (por ejemplo, validaciones de esquemas o consultas complejas).

Si trabajas abriendo el directorio común que agrupa a ambos proyectos:
- Se utiliza un archivo local no versionado `.agents/skills.json` en la raíz común que une dinámicamente los directorios de skills de ambos repositorios, permitiendo al asistente de IA utilizarlos simultáneamente.

---

## Procedimiento para crear nuevas skills

Para crear una nueva habilidad compartida que pueda usar cualquier compañero y su respectivo asistente de IA, sigue estos pasos:

1. **Crear la estructura de archivos**:
   Crea una subcarpeta dentro del directorio `.agents/skills/` del repositorio correspondiente:
   ```
   .agents/skills/nombre-de-tu-skill/
   └── SKILL.md
   ```

2. **Definir el archivo SKILL.md**:
   El archivo principal de la skill debe comenzar obligatoriamente con un bloque de metadatos YAML delimitado por `---`, seguido del contenido detallado en formato Markdown:
   ```yaml
   ---
   name: nombre-de-la-skill
   description: Descripción breve y concisa de cuándo y para qué debe activarse esta skill.
   ---

   # Instrucciones de la Skill

   Aquí se detallan las reglas, pautas, contexto del negocio o formato de salida que el asistente debe respetar al ejecutar esta tarea.
   ```

3. **Consideraciones importantes al diseñar una skill**:
   - **Formato estándar**: Escribe las instrucciones usando Markdown estándar. Esto asegura que la habilidad sea compatible con cualquier LLM (Antigravity, Cursor, Claude Code, etc.) que tenga lectura de archivos.
   - **Evitar nombres locales hardcodeados**: Si la skill interactúa con la estructura de archivos del proyecto, diséñala para que detecte las rutas dinámicamente en lugar de asumir nombres de carpetas específicos (por ejemplo, detectar la existencia de un `.git` o un `package.json` para saber en qué parte del proyecto se encuentra).
   - **Control de versiones**: Commitea la carpeta de la skill dentro del repositorio correspondiente para que esté disponible para todo el equipo al realizar un pull.

---

## Cómo utilizarlas con tu asistente de IA

- **Antigravity**: Al abrir el repositorio, detectará automáticamente la carpeta `.agents/` y las skills configuradas.
- **Otros asistentes (Cursor, Claude Code, etc.)**: Puedes referenciar a tu asistente que lea el archivo de reglas generales en `.agents/AGENTS.md` o que consulte las instrucciones detalladas de una skill específica en su archivo `.agents/skills/<nombre_de_skill>/SKILL.md` para ejecutar la tarea correspondiente de forma automática.
