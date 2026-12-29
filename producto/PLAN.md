# Plan del producto — utn-boost

> Sistema de estudio y planificación de carrera para estudiantes de UTN FRBA, open source.
> Hecho por un estudiante para estudiantes. No es un proyecto oficial de la universidad.

## 1. Qué es y para quién

**El problema:** preparar un parcial o un final en FRBA es juntar material disperso (aula
virtual, videos, PDFs, exámenes viejos en grupos de WhatsApp) y decidir a ojo qué estudiar.
Y decidir qué final rendir y cuándo se hace de memoria, con las correlativas en la cabeza.

**El producto resuelve dos cosas:**

1. **Cómo preparar un examen:** exámenes reales indexados por tema → estrategia con
   frecuencias reales → guías, plan de días, machete, simulacros.
2. **Qué rendir y cuándo:** planificador de carrera con correlativas, electivas, mesas y
   fecha estimada de graduación, en un tablero arrastrable.

**Tres tipos de usuario:**

| Usuario | Qué usa | Qué necesita |
|---|---|---|
| **Lector** | Sitio web: índices de exámenes, estrategias, tablero de carrera | Nada. Sin instalar, sin IA. |
| **Estudiante con IA** | Todo: skills para generar guías, planes, machetes y simulacros con su material | Claude Code (u otro agente compatible) |
| **Contribuidor** | Lo anterior + aporta índices, estrategias y paquetes de carrera al banco | Cuenta de GitHub |

**Principio:** generar contenido necesita IA; usarlo, no. Uno indexa los finales de una
materia una vez y lo aprovechan todos.

## 2. Decisiones tomadas

| Tema | Decisión |
|---|---|
| Alcance | Solo UTN FRBA. Se deja `regional: frba` en los datos para no cerrar la puerta a otras. |
| Modelo académico | Final unificado por materia; parciales por cátedra. |
| Carácter | No oficial. Comercializar es una posibilidad lejana, no un objetivo. |
| Licencias | Código: MIT. Banco: CC BY-SA 4.0. |
| Banco | Arranca solo con índices de exámenes y estrategias. |
| Apuntes, guías, transcripciones | Las skills van en el motor; lo que genera cada estudiante queda en su workspace privado. |
| Exámenes originales | En un archivo aparte, enlazados desde el índice. |
| Aula virtual | Integrada como conexión opcional vía `utn-mcp` (paquete de un tercero). |
| Origen | El producto nace en repos nuevos, con historial limpio. |
| Archivo de originales | Repo de GitHub. |
| Revisión del banco | La hace el mantenedor; más adelante, con ayuda automática. |
| Beta | Solo Sistemas. Las materias homogéneas son comunes a todas las carreras, así que su contenido ya sirve al resto. |

## 3. Arquitectura: cuatro piezas

```
utn-boost          (público)  MOTOR: skills, tools, planificador, plantillas, docs
utn-boost-banco    (público)  BANCO: índices, estrategias, paquetes de carrera
utn-boost-archivo  (público)  ARCHIVO: escaneos originales de exámenes
mi-utn-boost       (privado)  WORKSPACE de cada estudiante (sale de un template)
```

### 3.1 Motor (`utn-boost`)

- **Skills** (14 hoy): alta de materia, apuntes, guías, indexar exámenes, estrategia,
  prioridades, plan, simulacro, flashcards, hoja de repaso, registro, carrera. Se renombran
  `/machete` → `/repaso` y `/que-saltear` → `/priorizar`. Nuevas: `/aula`, `/agenda`,
  `/importar`, `/contribuir`.
- **Tools** como paquete de Python con un solo comando (`boost init`, `doctor`,
  `carrera`, `html`, `transcribir`).
- **Planificador** de carrera (138 tests) y tablero.
- **Distribución:** plugin de Claude Code (instala y actualiza con versiones) + las mismas
  skills en `.agents/skills/` para otros agentes.

### 3.2 Banco (`utn-boost-banco`)

```
materias/<materia>/
  MATERIA.md                      ← ficha: leyenda de tags, estructura del examen
  final/                          ← unificado
    INDICE.md
    estrategia.md
  catedras/<catedra>/<parcial>/   ← por cátedra
    INDICE.md
    estrategia.md
carreras/frba/<carrera-plan>/     ← p. ej. sistemas-k23
  plan.json                       ← materias, niveles, días por semana, promocionables
  correlativas.json
  electivas.json
  calendario-base.json
  reglas.json
```

- **Navegación por carrera:** las materias viven una sola vez (las homogéneas son comunes
  a todas las carreras) y cada paquete de carrera lista las suyas por nivel. El sitio y
  `/importar` permiten entrar por carrera → nivel → materia.
- Cada examen del índice enlaza a su original en el archivo y avisa que la transcripción
  se hizo con IA y puede tener errores.
- Sin opiniones ni citas de docentes: el apellido solo identifica a la cátedra.
- Un chequeo automático en cada PR valida formato, tags contra la leyenda y ausencia de
  datos personales.
- El sitio web (GitHub Pages) se genera desde este repo.

### 3.3 Archivo (`utn-boost-archivo`)

- Entran enunciados. Resueltos, solo sin nombre o con el nombre tapado.
- Nombre de archivo normalizado: `AAAA-MM-DD_<tipo>.<ext>`.
- Política de baja a pedido escrita en el README: si una cátedra o un autor lo pide, se
  saca del archivo y el banco sigue intacto.

### 3.4 Workspace (`mi-utn-boost`, privado)

- `materias/` con el material propio, guías, planes y registro.
- `carrera/mi-estado.json`: solo el avance personal (estado, notas, intentos, pins del
  tablero). El plan de la carrera se lee del banco.
- No contiene skills ni tools: los pone el motor.

## 4. Trabajo técnico pendiente (lo que hoy no está)

1. **Separar plan de carrera y avance personal.** Hoy `estado.json` mezcla los dos.
2. **Concepto de cátedra** en `MATERIA.md` y en las skills (evaluación compartida vs.
   propia de la cátedra).
3. **Sacar referencias personales** de las skills: nombre, materias usadas como "modelo de
   referencia", reglas de git propias.
4. **Rutas configurables:** las skills asumen `venv/bin/python` y `tools/…` en la raíz.
5. **Multiplataforma:** la transcripción local solo anda en Mac con Apple Silicon; hace
   falta una alternativa para Windows y Linux. El export a PDF necesita Chrome.
6. **Dependencias al día** (`requirements.txt` está desactualizado) y limpieza de legacy
   (`extract_notes.py`, `fetch_transcripts.py`).
7. **Tests** para las tools que no los tienen (`md_to_html`, `ajuste_mc`).
8. **Skills nuevas:** `/aula`, `/agenda`, `/importar`, `/contribuir`.
9. **Chequeo de datos personales** reutilizable (motor, banco y archivo).

## 5. Fases

Cada fase termina en algo que se puede probar. Las duraciones son estimadas y se pausan
en época de exámenes.

### Fase 0 — Preparación (2 a 3 días)
- Liberar el nombre `utn-boost` en GitHub: el repo de origen se renombra antes de crear
  el del producto.
- Crear los repos vacíos con licencia y README mínimo.
- **Listo cuando:** existen los repos con licencia y README.

### Fase 1 — Motor limpio (2 a 3 semanas)
- Copia por lista blanca desde el repo de origen: `tools/`, skills, `plantillas/`, docs.
- Puntos 3, 4, 6 y 9 de la sección 4.
- Estudiante ficticio y materia de demo.
- `boost init` y `boost doctor`.
- Empaquetado como plugin.
- **Listo cuando:** una persona ajena al desarrollo lo instala en una compu limpia en 15
  minutos, sin ayuda, y corre la demo completa.

### Fase 2 — Modelo FRBA (1 a 2 semanas)
- Puntos 1 y 2 de la sección 4.
- Paquete `sistemas-k23` como primer paquete de carrera.
- Guía para armar el paquete de otra carrera.
- **Listo cuando:** el planificador corre con el paquete público + un `mi-estado.json` de
  20 líneas, y los 138 tests siguen pasando.

### Fase 3 — Banco y archivo (2 semanas)
- Estructura, chequeo automático en PRs, guía de contribución.
- `/importar` y `/contribuir`.
- Semilla con las primeras materias ya indexadas (finales y parciales), pasadas por el
  filtro.
- Originales al archivo, revisados uno por uno.
- **Listo cuando:** un estudiante importa el final de una materia a su workspace y genera su plan sin
  indexar nada.

### Fase 4 — Sin IA (1 a 2 semanas)
- Sitio web del banco: buscar por materia, filtrar exámenes por tema, leer estrategias.
- Tablero de carrera en la web: elegís carrera, marcás aprobadas, arrastrás.
- **Listo cuando:** alguien sin GitHub ni IA arma su plan de carrera y lee la estrategia de
  un final desde el celular.

### Fase 5 — Aula virtual y multiplataforma (1 a 2 semanas)
- `/aula` con `utn-mcp` opcional, versión fija y escritura bloqueada por defecto.
- Transcripción en Windows y Linux.
- Prueba en otros agentes (Gemini CLI, Copilot) y documentar qué anda y qué no.
- **Listo cuando:** el flujo aula → guía funciona en una compu que no es Mac.

### Fase 6 — Beta y lanzamiento (3 a 4 semanas)
- Beta cerrada: 5 a 10 estudiantes de Sistemas.
- Migrar el repo de origen a workspace privado (sin `tools/` ni skills: instala el plugin).
- Ajustes, documentación final, video corto de demo.
- Lanzamiento en grupos de FRBA al inicio del 1C 2027.
- **Listo cuando:** 5 personas ajenas al proyecto lo instalaron y hay al menos 3
  contribuciones externas al banco.

## 6. Riesgos

| Riesgo | Cómo se maneja |
|---|---|
| Una cátedra pide bajar exámenes | Archivo separado + política de baja. El banco (transcripciones propias) sigue. |
| Datos personales en lo contribuido | Chequeo automático + confirmación en `/contribuir` + revisión humana de cada PR. |
| Dependencia de `utn-mcp` (tercero, versión 0.9) | Opcional, versión fija, todo funciona sin él. Se lo nombra con créditos y link. |
| El aula cambia o la facultad bloquea el acceso | Ídem: lo del aula es un atajo, no un requisito. |
| Costo de la IA para estudiantes | Modo lector sin IA; compatibilidad con agentes con nivel gratis. |
| Mantener dos copias del motor | Fase 6: el repo de origen pasa a consumir el plugin. Hasta entonces, cambios al motor solo en el repo nuevo. |
| Uso del nombre "UTN" en un proyecto no oficial | Aclaración "no oficial, sin relación con la universidad" en README, sitio y plugin; sin logos ni identidad visual de la UTN. |
| Banco vacío al lanzar | Semilla inicial; la beta suma más antes del lanzamiento. |
| Lo mantiene un estudiante | Las fases se pausan en época de exámenes; cada una deja algo usable. |

## 7. Qué queda fuera de la primera versión

- Otras regionales y otras universidades.
- Apuntes y guías en el banco (por el copyright del material de cátedra).
- Cuentas de usuario, servidor propio o app móvil.
- Cualquier forma de cobro.

## 8. Nombres, mensajes y uso responsable

**Lema:** "Aprobar con el menor desperdicio de tiempo."

**Cómo se comunica la estrategia.** El gancho es "lo que más se toma", siempre con el
dato al lado: "este tema cayó en 9 de las últimas 12 mesas". La vista se llama así,
**Lo que más se toma**. No se usa "predecir" ni "el final que te van a tomar": el sistema
muestra frecuencias históricas, no adivina exámenes.

**Qué queda en el workspace privado y no se comparte:**

- Guías y apuntes hechos con material de la cátedra.
- Grabaciones de clase y sus transcripciones. Bajarlas con la cuenta propia es decisión
  de cada estudiante; el sistema las usa para uso personal y no las redistribuye.
- Lo que el docente dijo en clase (qué toma, cómo corrige). Se genera cuando el estudiante
  carga el material de su cátedra y enriquece su propia estrategia.

**Qué no entra al producto:**

- Herramientas para llevar resúmenes a un reloj u otro dispositivo.
- Herramientas que arman el desarrollo completo de un trabajo práctico.
- Las funciones del aula que escriben (entregar tareas, postear en foros, enviar
  mensajes) quedan bloqueadas.

**Reglas de contenido del banco y el archivo:**

- Solo exámenes que la cátedra ya devolvió o publicó; nunca fotos sacadas durante un examen.
- Sin datos personales de estudiantes ni opiniones sobre docentes.
- Baja a pedido.

**Página de uso responsable** en el motor: para qué es (estudiar y planificar) y para qué
no (rendir o entregar trabajos), más la aclaración de que no es oficial.

**Créditos:** la conexión con el aula virtual usa `utn-mcp`, de Joaquín Peñalva (licencia
ISC), con link a su repositorio.

## 9. Decisiones abiertas

Ninguna por ahora.

---

Generado el 2026-12-29. Fuentes: relevamientos del repo del 2026-11-10 y del 2026-12-26, y
las decisiones tomadas en esas conversaciones.
