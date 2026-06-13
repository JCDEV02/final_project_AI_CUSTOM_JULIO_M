# Proyecto de Integración CAG con ChatGPT

Sistema monolítico con integración de **Context Augmented Generation (CAG)** y **ChatGPT real**.

El asistente combina:
1. **RAG** — Recuperación de fragmentos de la base de conocimiento del curso (`data/knowledge_base.json`)
2. **CAG** — Contexto conversacional persistente por usuario (preferencias, historial, nombre, tecnología)
3. **LLM** — ChatGPT (`gpt-4o-mini`) para generar respuestas naturales combinando RAG + CAG

---

## Requisitos

- **Python 3.12+** (probado con 3.12)
- **Conexión a internet** (para llamar a la API de OpenAI)
- **API Key de OpenAI** (configurada en `.env`)

## Instalación

```bash
git clone <repo-url>
cd <directorio-del-repo>
```

## Configuración

1. Copie `.env.example` a `.env`:
   ```bash
   cp .env.example .env
   ```
2. Edite `.env` y coloque su API Key de OpenAI:
   ```
   OPENAI_API_KEY=sk-proj-su-clave-aqui
   OPENAI_MODEL=gpt-4o-mini
   ```

## Ejecución

### 1. Backend (API)

```bash
cd <directorio-del-repo>
python -m backend.server
```

El backend queda disponible en `http://127.0.0.1:8000`.

**Endpoints:**
- `GET /health` — Estado del servidor
- `POST /api/ask` — Preguntar al asistente (body: `{"user_id": "...", "question": "..."}`)
- `POST /api/context` — Guardar contexto key-value (body: `{"user_id": "...", "key": "...", "value": "..."}`)
- `GET /api/context?user_id=...` — Recuperar contexto del usuario

### 2. Frontend

Abra `frontend/index.html` en un navegador o sirva el directorio:

```bash
python -m http.server 8080 --directory frontend
```

Luego abra `http://127.0.0.1:8080` en el navegador.

## Pruebas

### Todas las pruebas (32 tests)

```bash
python -m unittest discover -s tests
```

### Por grupo

| Grupo | Comando |
|-------|---------|
| Base (API) | `python -m unittest discover -s tests/base` |
| Unitarias (CAG) | `python -m unittest tests.test_cag_unit` |
| Integración (CAG) | `python -m unittest tests.test_cag_integration` |
| Validación (contrato) | `python -m unittest discover -s tests/validation` |

## Funcionalidades

### Contexto del usuario (CAG)
- El asistente recuerda información personal del usuario (nombre, tecnología)
- Detecta patrones como _"My name is X"_ o _"I work with Y"_
- El contexto persiste en `data/cag_context.json`

### Respuestas con RAG
- Recupera fragmentos relevantes de la base de conocimiento del curso
- Los fragmentos se inyectan en el prompt de ChatGPT

### Respuestas con ChatGPT real
- Prompt del sistema con: instrucción + RAG snippets + CAG contexto + pregunta
- Respuestas naturales en el mismo idioma de la pregunta
- Fallback automático sin LLM si la API no está disponible

## Estructura del Proyecto

```
backend/
├── assistant.py              # Orquestación RAG + CAG + LLM
├── llm.py                    # Cliente OpenAI (ChatGPT)
├── knowledge.py              # RAG: recuperación de base de conocimiento
├── server.py                 # Servidor HTTP
├── cag/
│   ├── context_store.py      # Persistencia JSON thread-safe
│   ├── context_retriever.py  # Constructor de prompts
│   ├── context_manager.py    # Orquestador CAG
│   └── applier.py            # Aplicador de contexto
├── cag.py                    # apply_context (legacy)
└── context_store.py          # Adaptador CAG (re-exporta)

tests/
├── base/test_base_api.py     # Pruebas base de API (3 tests)
├── validation/test_cag_contract.py  # Pruebas de contrato CAG (3 tests)
├── test_cag_unit.py          # Pruebas unitarias TDD (15 tests)
└── test_cag_integration.py   # Pruebas de integración (7 tests)

docs/
├── SDD.md                    # Documento de diseño
├── features/cag.feature      # Escenarios BDD Gherkin
└── evidencias/               # Capturas de pantalla

data/
├── knowledge_base.json       # Base de conocimiento del curso
└── cag_context.json          # Contexto persistente (generado)

.env                         # API Key (NO subir a GitHub)
.env.example                 # Template de configuración
```

## BDD y TDD

- **BDD:** Escenarios Gherkin en `docs/features/cag.feature`
- **TDD:** Pruebas escritas primero en `tests/test_cag_unit.py`

## Proceso Scrum (4 Sprints)

| Sprint | Objetivo | Entregables |
|--------|----------|-------------|
| **Sprint 1** | Análisis y diseño | SDD, backlog, análisis de arquitectura |
| **Sprint 2** | Desarrollo del módulo CAG | backend/cag/, persistencia JSON |
| **Sprint 3** | BDD + TDD | Escenarios Gherkin, pruebas |
| **Sprint 4** | Integración ChatGPT + documentación | llm.py, assistant.py actualizado, README, PROMPTS.md |

## Uso de IA

Todo el desarrollo fue asistido por IA. Ver `PROMPTS.md` para el registro cronológico completo de prompts, respuestas, decisiones humanas y cambios realizados.
