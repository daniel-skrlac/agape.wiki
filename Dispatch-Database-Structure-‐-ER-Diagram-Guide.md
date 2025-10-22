# Dispatch Database Structure — ER Diagram Guide

> This page explains the “dispatch” schema ER diagram and how the main tables connect.  
> Use it as a reference when reading/writing queries around documents, lines, stock cards, and reference data.

![Dispatch ER diagram](
<img width="2151" height="1015" alt="era-dispatch" src="https://github.com/user-attachments/assets/8cad7618-d72f-4b8d-9490-9869e587221d" />
)

---

## Scope

Tables included in the ER diagram:

`PARTNERI, SD_GLAVA, SD_STAVKE, SD_SIFREZ, SD_SIFREG, SIFREPDV, SIFRE_JMJ, SKLKARTICE, SKL_ANAZIVI, SKL_ANAZART, SKL_ARTIKLIG, SKL_ARTIKLIZ, SKL_EAN, SKL_APROMETI`

---

## Color legend

- **Blue** — Transactional documents (`SD_*`)
- **Green** — Reference / master data (`SIFRE_*`, `SKL_*`, `PARTNERI`)
- **Orange** — Movement / ledger (`SKLKARTICE`, `SKL_APROMETI`)

---

## High-level flow

1. **Document header** — `SD_GLAVA` (blue)  
   Holds one business document (date, number, totals).  
2. **Document lines** — `SD_STAVKE` (blue)  
   Line items that belong to a header; reference items, taxes, and units.  
3. **Stock/ledger** — `SKLKARTICE` (orange)  
   Per-document movement rows that impact inventory/values.  
4. **Reference/master** (green) supplies the descriptive and constraining data:
   - `PARTNERI` — business partner master
   - `SIFREPDV` — tax definitions
   - `SIFRE_JMJ` — units of measure
   - `SKL_*` — item dictionaries (names, items, barcodes, per-warehouse presence)
   - `SD_SIFREZ` / `SD_SIFREG` — system/warehouse document codes

**Typical lifecycle:** create `SD_GLAVA` → add `SD_STAVKE` → posting generates/updates `SKLKARTICE` (and aggregates in `SKL_APROMETI`).

---

## Entities (summary)

### PARTNERI (partner master)
- **PK:** `PARTNER_ID`
- Key columns: `KORISNIK_ID`, `STATUSID`, `PARTNERID`, `NAZIV`, `OIB`, `AKTIVAN`
- Used by: `SKLKARTICE.PARTNER_ID`, optionally referenced from document flows.

### SD_GLAVA (document header)
- **PK:** `ID`
- Important: `DOKUMENT_ID`, `DOKUMENTBR`, `PARTNER_ID`, `DATUM_DOKUMENTA`, totals (e.g., `IZNOSFAK`, `IZNOSPDV`)
- Parents one or more `SD_STAVKE`.

### SD_STAVKE (document lines)
- **PK:** `ID`
- **FKs:**  
  `SD_GLAVA_ID → SD_GLAVA.ID`  
  `ARTIKL_ID → SKL_ARTIKLIG.ARTIKL_ID`  
  `NAZIV_ID → SKL_ANAZIVI.NAZIV_ID`  
  `PDV_ID → SIFREPDV.PDV_ID`  
  `JMJ_ID → SIFRE_JMJ.JMJ_ID`
- Amounts/prices: `KOLICINA`, `CIJENAFAK`, `IZNOSPDV`, etc.

### SIFREPDV (tax)
- **PK:** `PDV_ID`
- Rate columns: `STOPAPDV`, `STOPATRO`
- Referenced by `SD_STAVKE`, `SKLKARTICE`.

### SIFRE_JMJ (units)
- **PK:** `JMJ_ID`
- Columns: `JEDINICAMJERE`, `OPIS`, `UNICODE`
- Referenced by `SD_STAVKE`, `SKLKARTICE`.

### SD_SIFREZ (system doc types)
- **PK:** `SD_SIFREZ_ID`
- Links to external/system doc codes: `SKL_SIFREZ_ID`, `DOKUMENTID`
- Referenced by `SKL_EAN` (`SKL_SIFREZ_ID`).

### SD_SIFREG (warehouse doc registry)
- **PK:** `DOKUMENT_ID`
- Pairing of warehouse (`SKLADISTE_ID`) and system doc (`SD_SIFREZ_ID`)
- Referenced by `SKLKARTICE.DOKUMENT_ID`.

### SKL_ANAZIVI (item names)
- **PK:** `NAZIV_ID`
- Column: `NAZIV`
- Referenced by `SD_STAVKE`, `SKLKARTICE`, `SKL_ANAZART`, `SKL_ARTIKLIG`.

### SKL_ARTIKLIZ (item master)
- **PK:** `ARTIKLIZ_ID`
- Identity/code columns: `ARTIKLID`, `DUGASIFRA`, `SKRACENINAZIV`
- Links: `NAZIV_ID` (name), `JMJ_ID`, `PARTNER_ID` (producer/vendor)

### SKL_ANAZART (name ↔ item link)
- **PK (composite):** `ARTIKLIZ_ID`, `NAZIV_ID`
- Joins a name (`SKL_ANAZIVI`) to an item (`SKL_ARTIKLIZ`).

### SKL_EAN (barcodes)
- **PK (composite):** `ARTIKLIZ_ID`, `EAN`
- **FKs:** `ARTIKLIZ_ID → SKL_ARTIKLIZ`, `SKL_SIFREZ_ID → SD_SIFREZ`
- Optional `ARTIKLID` shadow.

### SKL_ARTIKLIG (item in warehouse)
- **PK:** `ARTIKL_ID` (warehouse-specific item key)
- **FKs:** `ARTIKLIZ_ID → SKL_ARTIKLIZ`, `NAZIV_ID → SKL_ANAZIVI`
- Used by `SD_STAVKE.ARTIKL_ID`, `SKLKARTICE.ARTIKL_ID`.

### SKLKARTICE (stock/ledger movement)
- **PK:** `ID`
- **FKs:**  
  `PARTNER_ID → PARTNERI`  
  `ARTIKL_ID → SKL_ARTIKLIG`  
  `NAZIV_ID → SKL_ANAZIVI`  
  `PDV_ID → SIFREPDV`  
  `JMJ_ID → SIFRE_JMJ`  
  `DOKUMENT_ID → SD_SIFREG`
- Carries `DATUM_DOKUMENTA`, quantities/amounts, and optional links to other operational tables.

### SKL_APROMETI (stock aggregates)
- **PK:** `ARTIKL_ID`
- Summaries like `ZALIHATRENUTNA`, `INPKOLICINA`, `OUTKOLICINA`.
- Analytical link to `SKL_ARTIKLIG.ARTIKL_ID`.

---

## Relationships (FKs inside this scope)

- `SD_STAVKE.SD_GLAVA_ID → SD_GLAVA.ID` (Header 1 — N Lines)  
- `SIFREPDV.PDV_ID → SD_STAVKE.PDV_ID`, `SKLKARTICE.PDV_ID`  
- `SIFRE_JMJ.JMJ_ID → SD_STAVKE.JMJ_ID`, `SKLKARTICE.JMJ_ID`  
- `SKL_ANAZIVI.NAZIV_ID → SD_STAVKE.NAZIV_ID`, `SKLKARTICE.NAZIV_ID`, `SKL_ANAZART.NAZIV_ID`, `SKL_ARTIKLIG.NAZIV_ID`  
- `SKL_ARTIKLIZ.ARTIKLIZ_ID → SKL_ANAZART.ARTIKLIZ_ID`, `SKL_ARTIKLIG.ARTIKLIZ_ID`, `SKL_EAN.ARTIKLIZ_ID`  
- `SKL_ARTIKLIG.ARTIKL_ID → SD_STAVKE.ARTIKL_ID`, `SKLKARTICE.ARTIKL_ID`  
- `SD_SIFREZ.SD_SIFREZ_ID → SKL_EAN.SKL_SIFREZ_ID`  
- `SD_SIFREG.DOKUMENT_ID → SKLKARTICE.DOKUMENT_ID`  
- (Logical) `SD_GLAVA.DOKUMENT_ID ↔ SKLKARTICE.DOKUMENT_ID`  
- (Analytical) `SKL_APROMETI.ARTIKL_ID ↔ SKL_ARTIKLIG.ARTIKL_ID`

---

## Cardinalities (informal)

- **SD_GLAVA** 1 — *N* **SD_STAVKE**  
- **SKL_ARTIKLIG** 1 — *N* **SD_STAVKE** / **SKLKARTICE**  
- **SIFREPDV** 1 — *N* **SD_STAVKE** / **SKLKARTICE**  
- **SIFRE_JMJ** 1 — *N* **SD_STAVKE** / **SKLKARTICE**  
- **SKL_ANAZIVI** 1 — *N* **SD_STAVKE**, **SKLKARTICE**, **SKL_ANAZART**, **SKL_ARTIKLIG**  
- **SKL_ARTIKLIZ** 1 — *N* **SKL_ANAZART**, **SKL_EAN**, **SKL_ARTIKLIG**  
- **SD_SIFREG** 1 — *N* **SKLKARTICE**

---

## Typical query snippets

**Get a document with lines and item names**
```sql
SELECT g.id, g.dokumentbr, g.datum_dokumenta,
       s.stavkabr, s.kolicina, s.cijenafak,
       n.naziv, j.jedinicamjere, p.stopapdv
FROM   sd_glava g
JOIN   sd_stavke s     ON s.sd_glava_id = g.id
JOIN   skl_artiklig a  ON a.artikl_id = s.artikl_id
LEFT   JOIN skl_anazivi n ON n.naziv_id = s.naziv_id
LEFT   JOIN sifre_jmj j   ON j.jmj_id = s.jmj_id
LEFT   JOIN sifrepdv p     ON p.pdv_id = s.pdv_id
WHERE  g.id = :id;
