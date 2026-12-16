<div align="center"><img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/main/karolina-cover.png" width="1200" alt="Karolina Karley Fans: batch ingestion, OCR reconciliation and indexed PostgreSQL search"></div>

<div align="center">
  <h1>Karolina Karley Fans</h1>
  <p><strong>1.1 million entries. 382,102 database rows. One searchable campaign.</strong></p>
  <p>Engineering case study · Data pipelines · OCR reconciliation · PostgreSQL search</p>
  <p><a href="#english">English</a> · <a href="#español">Español</a> · <a href="https://karolinakarley.fans/">Live product</a></p>
  <p>
    <img alt="Next.js" src="https://img.shields.io/badge/Next.js-111827?style=for-the-badge&logo=nextdotjs&logoColor=white">
    <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
    <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white">
    <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
    <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white">
    <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
  </p>
</div>

| Engineering evidence | Scope |
| --- | --- |
| **1,102,383 entries → 382,102 rows** | Validation targets for one November 2026 campaign, equivalent to **65.3% fewer rows** at those targets. |
| **500 consolidated records per request** | Batch size in the administrative import path. |
| **110,002 synthetic rows** | Historical search-volume test on an isolated Neon branch, documented on 15 November 2026. |

*Campaign figures are targets enforced by the import procedure. In the isolated test, the documented timings were 662 ms for a selective query, 401 ms for a frequent paginated query, and 402 ms for a no-match query. Each number is a scenario measurement.*

> [!TIP]
> **The engineering trick:** consolidate physical rows while preserving every entry, then use the timestamp as the first filter when reconciling OCR.

## English

I built an independent fan platform that makes giveaway participation and published winners searchable. The engineering challenge was to preserve the number of entries as payments were consolidated, reconcile imperfect OCR output against campaign records, and keep search results coherent as new batches went live.

### Three decisions behind the system

1. **Preserve participation counts when consolidating records.** A Web Worker parses Excel, CSV, and text-bearing PDFs. It validates campaign dates, converts payment amounts to integer cents, and consolidates rows that share a source identity and timestamp. Each consolidated row stores the total and entry count. Uploads resume from the server's accepted row count, and SHA-256 fingerprints track the file and column mapping. A campaign can show published batches while its list is marked partial.
2. **Narrow OCR candidates by timestamp.** A local Python workflow uses FFmpeg to sample and crop frames, then runs RapidOCR with ONNX Runtime. It extracts the displayed time, retrieves candidates for the same second, and scores normalized names. A second pass samples more frames in gaps. The workflow also supports manual corrections before results are validated against published records.
3. **Group results before paginating.** PostgreSQL uses a trigram GIN index on normalized names. The search groups matching entries across published batches, sums their counts, and retrieves details for the current page. Pagination checks a fingerprint of the published batches. When a new batch changes that fingerprint, the visitor restarts the search against the updated list. Reports calculate totals in SQL and TypeScript.

## Español

Construí una plataforma independiente para consultar participaciones y ganadores publicados. El reto fue conservar el número de entradas al consolidar pagos, cotejar texto imperfecto extraído por OCR y mantener resultados consistentes mientras se publicaban más lotes.

### Tres decisiones detrás del sistema

1. **Conservar las participaciones al consolidar registros.** Un Web Worker lee Excel, CSV y PDF con texto. Valida que las fechas pertenezcan al sorteo, convierte los importes a céntimos enteros y agrupa filas que comparten identidad de origen y marca temporal. Cada fila consolidada conserva el importe total y el número de participaciones. La carga se reanuda desde el último bloque aceptado y usa huellas SHA-256 para rastrear el archivo y su mapeo de columnas. Una lista parcial puede mostrar los lotes que ya se publicaron.
2. **Reducir los candidatos del OCR usando la hora.** Un flujo local en Python usa FFmpeg para extraer y recortar fotogramas, y RapidOCR con ONNX Runtime para reconocer el texto. Extrae la hora, busca registros del mismo segundo y puntúa la similitud entre nombres normalizados. Una segunda pasada busca más fotogramas en intervalos con huecos. El flujo admite correcciones manuales antes de validar resultados contra registros publicados.
3. **Agrupar los resultados antes de paginar.** PostgreSQL usa un índice GIN de trigramas sobre nombres normalizados. La búsqueda agrupa coincidencias de distintos lotes, suma las participaciones y trae el detalle de los grupos de la página actual. La paginación comprueba una huella de los lotes publicados. Si cambia al entrar un lote nuevo, el visitante reinicia la consulta con el listado actualizado. Los reportes calculan sus totales con SQL y TypeScript.

## Architecture / Arquitectura

```mermaid
flowchart TD
    Files[Excel, CSV and text PDFs] --> Worker[Web Worker: parse and consolidate]
    Worker --> Import[Resumable batch upload]
    Import --> PG[(PostgreSQL on Neon)]
    Video[Giveaway recordings] --> OCR[FFmpeg and local RapidOCR]
    OCR --> Match[Timestamp and name reconciliation]
    PG --> Match
    Match --> Winners[Validated winner results]
    Winners --> PG
    PG --> Search[Grouped search and cursor pagination]
    PG --> Reports[SQL and TypeScript reports]
    classDef intake fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef vision fill:#ede9fe,stroke:#7c3aed,color:#2e1065
    classDef output fill:#ccfbf1,stroke:#0f766e,color:#042f2e
    class Files,Worker,Import intake
    class Video,OCR,Match,Winners vision
    class PG,Search,Reports output
```

### Technology stack

| Layer | Technologies |
| --- | --- |
| Web and API | Next.js, React, Node.js, TypeScript |
| Files and validation | Web Workers, SheetJS, Zod |
| Storage and retrieval | PostgreSQL on Neon, Prisma, pg_trgm, GIN |
| Local OCR workflow | Python, FFmpeg, RapidOCR, ONNX Runtime, NumPy, OpenCV |
| Analytics, tests and deployment | Umami, Node Test Runner, Playwright, Docker, Dokploy |

### Walkthrough / Ejemplo con datos ficticios

A frame reads **ELENA RlVERA, 14:32:10**. The timestamp narrows the candidates to records from that second. The text score ranks the normalized version of **Elena Rivera** ahead of unrelated names. If the approximate scores are too close, the result can go through another pass or manual review. In public search, **elena riv** retrieves the matching name group within the selected campaign. Two source entries at the same instant can occupy one database row and still count as **two entries** in the report.

*This case study describes the public product and its engineering workflows. Production code and participant data are private.*
