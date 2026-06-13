# PROMPTS.md — Registro de interacciones con IA

Este documento registra de forma cronológica los prompts utilizados, las respuestas de la IA, las decisiones humanas y los cambios realizados durante el desarrollo del módulo CAG.

---

## Prompt 1

**Fecha:** 2026-06-12

**Objetivo:** Analizar la arquitectura existente del proyecto.

**Prompt:**
```
Actúa como Senior Software Architect. Analiza el repositorio monolítico existente en backend/,
frontend/, tests/, data/. Identifica:
1. Stack tecnológico
2. Flujo de datos (frontend → backend → respuesta)
3. Componentes existentes y sus responsabilidades
4. Puntos de extensión para integrar un módulo CAG
```

**Respuesta IA:**
Se identificó un sistema monolítico con:
- Backend HTTP en Python puro (stdlib) con servidor ThreadingHTTPServer
- Frontend estático HTML/CSS/JS
- Módulo RAG simple basado en coincidencia de términos (knowledge.py)
- Placeholders para CAG: context_store.py (con NotImplementedError) y cag.py (función apply_context que retorna base_answer sin modificar)
- Pruebas base (test_base_api.py) y pruebas de validación de contrato CAG (test_cag_contract.py)
- Base de conocimiento JSON en data/knowledge_base.json

Puntos de extensión identificados:
- backend/context_store.py → implementar save() y list_for_user()
- backend/cag.py → implementar apply_context()
- backend/assistant.py → modificar answer_question() para integrar CAG

**Decisión humana:**
Se aceptó el análisis. Se procederá a diseñar el módulo CAG como un paquete separado backend/cag/ con tres clases: ContextStore, ContextRetriever, ContextManager.

**Cambios realizados:**
- Ninguno (solo análisis).

**Verificación:**
- Las pruebas base existentes pasan correctamente.

---

## Prompt 2

**Fecha:** 2026-06-12

**Objetivo:** Diseñar e implementar el módulo CAG.

**Prompt:**
```
Diseña un módulo CAG con las siguientes clases:
1. ContextStore — Persiste contexto conversacional por usuario en JSON
2. ContextRetriever — Construye prompts estructurados a partir del contexto
3. ContextManager — Orquestador que coordina Store y Retriever

Requisitos:
- save_context(user_id, message) → guarda mensaje en historial
- retrieve_context(user_id) → recupera mensajes del usuario
- build_context_prompt(user_id) → genera prompt contextual
- Soporte dual: mensajes conversacionales + pares key/value
- Persistencia en archivo JSON con protección de hilos
- Compatibilidad hacia atrás con la API existente (save/key_value)
- Código con typing y docstrings
```

**Respuesta IA:**
Se propuso una arquitectura basada en:
- backend/cag/context_store.py con dos modos de almacenamiento (mensajes + key_values)
- backend/cag/context_retriever.py con build_context_prompt() y extract_key_facts()
- backend/cag/context_manager.py como orquestador que expone API unificada
- Archivo JSON data/cag_context.json como almacenamiento
- Threading.Lock para escrituras seguras en concurrencia

**Decisión humana:**
Se aceptó la arquitectura propuesta.

**Cambios realizados:**
- Creado backend/cag/__init__.py
- Creado backend/cag/context_store.py
- Creado backend/cag/context_retriever.py
- Creado backend/cag/context_manager.py

**Verificación:**
- Pendiente (se verifica con pruebas unitarias en Prompt 3).

---

## Prompt 3

**Fecha:** 2026-06-12

**Objetivo:** Actualizar los adaptadores existentes (context_store.py, cag.py, assistant.py) para usar el nuevo módulo CAG.

**Prompt:**
```
Actualiza los siguientes archivos para integrar el nuevo módulo CAG:
1. backend/context_store.py — debe delegar en backend.cag.context_store.ContextStore
2. backend/cag.py — debe re-exportar apply_context desde backend.cag.applier
3. backend/assistant.py — debe integrar RAG + CAG: recuperar snippets, recuperar contexto, aplicar contexto, retornar respuesta completa
```

**Respuesta IA:**
Se modificaron los archivos:
1. **context_store.py**: Ahora re-exporta ContextStore desde el nuevo módulo CAG.
2. **cag.py**: Re-exporta apply_context desde backend.cag.applier.
3. **assistant.py**: answer_question() ahora integra RAG + CAG + extracción de información de mensajes.

**Decisión humana:**
Se aceptaron los cambios.

**Cambios realizados:**
- Modificado backend/context_store.py
- Modificado backend/cag.py
- Modificado backend/assistant.py

**Verificación:**
- Pendiente (se verifica con pruebas en Prompt 4).

---

## Prompt 4

**Fecha:** 2026-06-12

**Objetivo:** Crear escenarios BDD y pruebas TDD.

**Prompt:**
```
Genera:
1. Archivo Gherkin con escenarios BDD para el módulo CAG
2. Pruebas unitarias TDD
3. Pruebas de integración
```

**Respuesta IA:**
Se generaron:
1. **docs/features/cag.feature**: 6 escenarios Gherkin.
2. **tests/test_cag_unit.py**: 15 pruebas unitarias en 4 clases.
3. **tests/test_cag_integration.py**: 8 pruebas de integración vía HTTP.

**Cambios realizados:**
- Creado docs/features/cag.feature
- Creado tests/test_cag_unit.py
- Creado tests/test_cag_integration.py

**Verificación:**
- Pendiente (ejecución de pruebas).

---

## Prompt 5

**Fecha:** 2026-06-12

**Objetivo:** Crear documentación y traducción a español.

**Prompt:**
```
Traduce todo el proyecto a español: documentación, docstrings, comentarios y mensajes.
```

**Respuesta IA:**
Se tradujeron todos los archivos a español:
- Documentación (SDD.md, README.md, PROMPTS.md)
- Código (docstrings y comentarios)
- Escenarios BDD (cag.feature)
- Tests (docstrings)

**Decisión humana:**
Se aceptó la traducción completa.

**Cambios realizados:**
- Traducidos todos los archivos del proyecto a español.

**Verificación:**
- Revisión manual de coherencia y completitud.
