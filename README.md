<div align="center">
  <h1>Karolina Karley Fans</h1>
  <p><strong>From millions of entries to answers people can check</strong></p>
  <p>Engineering case study · Batch ingestion · OCR · Search and reporting</p>
  <p><a href="#english">English</a> · <a href="#español">Español</a> · <a href="https://karolinakarley.fans/">Live product</a></p>
</div>

| Data volume | Audience | My role |
| --- | --- | --- |
| Millions of participation records per event | ~10,000 monthly site visitors | Independent full-stack developer |

*Project-reported figures. Audience refers to monthly site visitors. Event volume counts participation records, which can include multiple entries for one person.*

## English

I built an independent fan platform where people can look up their participation and published results across giveaway events. The hardest day to get right is publication day. New batches arrive, winner lists have to be read from images, and visitors want to know whether the result they see belongs to their event and to them.

### What I built

| Area | What the system does |
| --- | --- |
| **Batch ingestion** | Publishes participation records by event as batches become available. The site surfaces partial lists while more records are pending. |
| **OCR for winner lists** | Extracts winner information from published images so results can be matched against entries in the corresponding event before they are shown. |
| **Public search** | Lets visitors choose a current or historical event and search by part of a name. Results group related entries and show counts and dates. Similar names can produce several candidates. |
| **AI-assisted lookup** | Uses retrieval-augmented generation (RAG) to bring relevant records into the context of an answer. |
| **Reporting** | The reporting challenge is to define the event, the published batches, and what each count represents. Counting rows and counting people answer different questions. |

**Reporting design.** I would calculate totals with explicit SQL filters and give the language model the result to explain. To characterize peak load, I would measure query p95, requests per second and errors during a publication window.

## Español

Construí una plataforma independiente de fans para consultar participaciones y resultados publicados de distintos sorteos. El momento más exigente es el día que se publican ganadores. Llegan lotes nuevos, hay que leer imágenes con resultados y la gente entra a buscar coincidencias de su sorteo.

### Qué construí

| Área | Cómo funciona |
| --- | --- |
| **Cargas por lotes** | Los registros se publican por sorteo conforme llegan. La web indica cuando la lista es parcial, porque una búsqueda puede cambiar al incorporarse más lotes. |
| **OCR para ganadores** | El flujo extrae información de las imágenes publicadas para cotejarla con los registros del sorteo correspondiente antes de mostrar los resultados. |
| **Buscador público** | Se puede elegir un sorteo actual o anterior y buscar por parte del nombre. La vista muestra coincidencias agrupadas, fechas y cantidad de registros. Los nombres similares pueden devolver varias opciones. |
| **Consultas con IA** | Implementé recuperación aumentada por generación (RAG) para que las respuestas puedan apoyarse en registros recuperados. |
| **Reportes** | Para que un total sea interpretable, hace falta precisar el sorteo, los lotes incluidos y si se están contando registros o personas. |

**Diseño de reportes.** Calcularía los totales con filtros explícitos en SQL y usaría el modelo para explicar la respuesta. Para medir el pico de carga, registraría el p95 de búsqueda, las solicitudes por segundo y la tasa de errores durante una publicación.

## Data flow / Flujo de datos

```mermaid
flowchart LR
    Batch[Entry batches] --> Records[(Event records)]
    Images[Winner images] --> OCR[OCR extraction]
    OCR --> Match[Match winners to event]
    Records --> Match
    Records --> Search[Public search and RAG]
    Match --> Search
```

### Example / Ejemplo con datos ficticios

| Query / Consulta | Expected behavior / Resultado esperado |
| --- | --- |
| Find entry DEMO-042 in event A / Buscar DEMO-042 en el sorteo A | Return the matching record in event A / Devolver el registro del sorteo A. |
| Search for a name with two candidates / Buscar un nombre con dos coincidencias | Show both candidates and their available context / Mostrar ambas coincidencias con el contexto disponible. |
| Look up a winner from a partial list / Consultar un ganador en una lista parcial | Report the available evidence and the list status / Indicar qué figura en los registros disponibles y que la lista es parcial. |

This repository contains the public case study. The production source and participant datasets are private.
