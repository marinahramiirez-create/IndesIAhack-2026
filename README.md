# IndesIAhack-2026 - Airbus Challenge
Hackathon IndesIAhack 2026, Madrid 

# NIMBUS · Reto Airbus Defence and Space — IndesIAhack 2026

## Demo en línea

https://animated-cod-jr97rxqgjgwg2p69q-8765.app.github.dev/

| Usuario | Contraseña |
|---|---|
| marina@airbus.es | Nebrija2026 |

---

Auditoría automática de cumplimiento normativo de documentos técnicos con IA agéntica,
frente a la normativa de ciberseguridad aeronáutica **EASA Part-IS**
(Reglamentos (UE) 2022/1645 y 2023/203).

> Entra una carpeta de PDF, sale un `respuestas.csv` con cada defecto localizado,
> su cláusula y una justificación con evidencia literal.

## El reto

Un auditor contrasta a mano cada requisito de un documento técnico con cientos de cláusulas: es lento, caro
y deja poca trazabilidad. Había que automatizarlo con un veredicto por requisito, cada hallazgo enlazado a su
cláusula concreta y un informe visual que reduzca el trabajo de revisión.

## Lo que conseguimos

| Hallazgos | Aciertos | Precisión | Cobertura | **F1** | Cláusula correcta |
|---|---|---|---|---|---|
| 646 | 588 | 0,910 | 0,907 | **0,909** | 85 % de los aciertos |

Encontramos **9 de cada 10 defectos con la misma fiabilidad** (precisión y cobertura equilibradas) y cubrimos
todas las familias del corpus, incluida la **matriz de cumplimiento contrastada con Part-IS (13/15)**,
una de las partes más difíciles del reto.

Evolución del F1: detectores deterministas **0,37** → registros operativos, LLM, visión y verificador
**0,93** (corpus de desarrollo) → evaluación final **0,909**.

## Lo que hicimos

### 1. Convertimos la normativa en datos
Partimos del XML oficial de las *Easy Access Rules for Information Security* de EASA y lo troceamos en
**332 cláusulas** (41 IR, 90 AMC, 169 GM) con su identificador y apartados. Añadimos el **texto oficial en
español** de las reglas IS.I.OR (Reglamento de Ejecución (UE) 2023/203) y redactamos **24 obligaciones
atómicas**: cada regla dividida en piezas verificables, con su cita literal, los elementos que exige y sus
límites numéricos (72 h, 3 años, 5 años…).

### 2. Montamos un grafo de agentes con LangGraph
**Supervisor → Extractor → Auditor → Reflexión → Trazabilidad → Crítico → revisión humana.**
El Extractor lee `.docx`, `.pdf` o `.md` y saca los requisitos con su ID y ubicación. El Auditor recupera las
obligaciones aplicables (RAG con BM25, o híbrido con embeddings) y emite un veredicto: *Cumple*, *No cumple*,
*Revisar* o *No aplica*. Si la confianza es baja, la Reflexión reformula la búsqueda y vuelve a juzgar. La
Trazabilidad comprueba que la cláusula citada existe, y el Crítico detecta contradicciones entre requisitos
(por ejemplo, retención de 5 años frente a 2 años) sin marcar falsas alarmas. Con `interrupt` de LangGraph,
un revisor humano aprueba o corrige antes de cerrar el informe.

### 3. Medimos con honestidad
Con un documento sintético de 38 requisitos y un *gold set* el F1 era 1,00, pero estaba inflado porque
escribimos normativa y documento a la vez. Creamos una **prueba ciega** (14 requisitos redactados con otras
palabras) y el F1 bajó a **0,77**: las reglas fallaban con sinónimos como "audit trails" o "every six months".
Eso justificó incorporar el LLM.

### 4. Incorporamos el LLM con una regla: *el LLM interpreta, el código decide*
El modelo elige entre 6 obligaciones candidatas la que aplica, indica qué elementos exigidos cubre el
requisito **copiando la frase literal** que lo demuestra (si la frase no está, no cuenta) y se consulta
**3 veces**: si los juicios no coinciden, el caso pasa a *Revisar*. Los plazos, fechas y límites numéricos los
calcula siempre el código, nunca el modelo. Lo validamos sin claves con un LLM simulado (5/5 salvaguardas).

### 5. Construimos la aplicación de revisión
App en **Streamlit en español e inglés** con contadores por veredicto, tabla filtrable por estado y regla,
**texto incumplido resaltado**, enlace directo a la cláusula citada, matriz requisitos × reglas y vista del
grafo de agentes. Las decisiones del revisor se guardan en base de datos (SQLite o PostgreSQL en Azure),
firmadas por usuario y rol (`revisor`, `auditor`, `admin`), y el informe se exporta a HTML y CSV.

### 6. Escalamos al reto real con NIMBUS
El reto pasó a ser una **carpeta de PDF** (75 documentos, 571 páginas, 13 escaneados) y un `respuestas.csv`
sin intervención manual, evaluado sobre un corpus oculto. Diseñamos NIMBUS en cuatro etapas:

- **Ingesta** paralela con caché por huella del PDF: secciones, requisitos, tablas por coordenadas y figuras.
  Los escaneados se transcriben con un modelo de visión.
- **Conocimiento normativo** leído del propio corpus (vigencias, parámetros del estándar vigente y plazos de
  Part-IS), de modo que si cambia un valor se usa el nuevo.
- **Propuestas** de cuatro fuentes: reglas deterministas, reglas de registros operativos (tablas leídas columna
  a columna), agente LLM sobre el texto y visión sobre las figuras.
- **Verificador por código**, que descarta toda propuesta cuya ubicación no exista (V2), cuya cita no aparezca
  literalmente en el PDF (V3), cuyo plazo no incumpla al recalcularlo (V4) o con confianza baja (V5).

La salida se escribe progresivamente junto a una traza JSON que explica por qué se aceptó o descartó cada
propuesta, y si un PDF falla se registra y se continúa.

## Cómo ejecutarlo

```bash
cd AIworkspaces/airbus/auditor
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt    # Mac: source .venv/bin/activate
copy .env.example .env                                     # Mac: cp .env.example .env
python auditar.py              # genera salidas/respuestas.csv
python generar_revision.py     # pantalla de revisión
```

La app con LangGraph está en `AIworkspaces/airbus/` (`python -m streamlit run app.py`).
El corpus de PDF no está en git: indica su ruta en `CORPUS_NIMBUS` dentro de `.env`.

## Estructura

| Carpeta | Contenido |
|---|---|
| `airbus/auditor/` | Sistema NIMBUS: ingesta, reglas, agente, verificador y tests |
| `airbus/nimbus/` | Detectores genéricos |
| `airbus/src/` | Grafo LangGraph, RAG, auditor, crítico y base de datos |
| `airbus/normativa/` | Part-IS por cláusula y obligaciones |
| `retos/` | Enunciado original |

Más detalle en `ARQUITECTURA_NIMBUS.md` y `AUTENTICACION.md`.

## Pendiente

Entra ID y MFA (programados, sin activar), Azure AI Search (hoy BM25 local) y el despliegue a gran escala.

## Equipo

• Marina Herrera Ramírez
• Luis Sergio Diaz Purizaga
• Valentina Pereira Sanabria 
• Nelson Enrique Prieto Romero
• Daniela Valentina Camacho Moreno 

*Datos sintéticos y normativa pública de EASA. Hecho en IndesIAhack 2026, Madrid.*
