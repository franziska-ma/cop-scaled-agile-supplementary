# cop-scaled-agile-supplementary

Supplementary data for the dissertation **"Investigating and Supporting the Establishment and Cultivation of Communities of Practice in Large-Scale Agile Software Development"** (Franziska Tobisch, Technical University of Munich, 2026).

The repository contains the data underlying the empirically based chapters of the dissertation, ordered like the chapters:

1. **Empirical analysis** of how CoPs are adopted in large-scale agile settings (Chapter 4),
2. **Taxonomy development** (Chapter 5),
3. **Taxonomy analysis** (Chapter 6), and
4. the **collection of 126 recurring CoP practices** (Chapter 8).

Parts 1–3 are based on one coded dataset of Communities of Practice (CoPs). All files contain values only (no formulas). The data are pseudonymized: organizations are referred to by the pseudonyms used in the dissertation (e.g., *InsureCo1*, *PharmaCo*), and literature sources by the study IDs *S1–S56* of the structured literature review.

---

## Repository structure

```
data/
├── cop_dataset/
│   └── CoP_dataset.xlsx              # tables 1-1 to 3-1, one sheet per table
└── practices/
    ├── CoP_Practice_Collection.xlsx / .csv           # the 126 practices (CSV, e.g., for use with AI notebooks)
    ├── CoP_Practice_Collection.pdf                   # practice cards as presented in the dissertation
    ├── Practice_Contexts.xlsx                        # contexts and papers per practice
    └── Practice_Factor_Concern_Mapping.xlsx          # practice -> success factor -> variable -> concern
LICENSE                               # CC BY 4.0
```

---

## CoP dataset (`data/cop_dataset/`): common structure

### Data sources

| Column `Source` | Description |
|---|---|
| `Interview study` | CoPs described by the interviewees of the cross-organizational interview study |
| `PharmaCo`, `SoftwareCo2` | CoPs studied in the two in-depth case studies |
| `Literature` | CoPs described in the primary studies of the structured literature review (column `Context` = study ID S1–S56) |

### Units of analysis and IDs

Each row describes one **unit of analysis**, identified by its `CoP ID`. IDs consist of a source prefix and a running number:

| ID prefix | Source |
|---|---|
| `INT-…` | interview study |
| `PH-…` | case study PharmaCo |
| `SW-…` | case study SoftwareCo2 |
| `LIT-…` | literature (structured literature review) |

A unit is either an individual CoP or a *group* of CoPs that was described together (e.g., "all CoPs of an organization"), see column `Type`. If a unit is a variant of another unit (e.g., an earlier state of the same community or a unit split from a group), the column `Related unit` contains the ID of that main unit. The same `CoP ID` refers to the same unit in all tables.

### Master columns (in all CoP tables)

| Column | Description |
|---|---|
| `Context` | organizational context (pseudonymized organization or literature study ID) |
| `Type` | `Individual CoP` or `Category / Group of CoP(s)` |
| `Relevant for taxonomy` | whether the unit was used for the taxonomy analysis (Chapter 6) |
| `Relevant for empirical analysis` | `Yes` = community-level unit in Chapters 4 and 6.<br>`No (not enumerable) / only on context-level` = used only for context-level statements.<br>`No (within-community evolution)` = an earlier state of a community that is counted elsewhere.<br>`No (planned)` = community planned but not yet established (used for statements on planned CoPs). |
| `CoP Name` | (pseudonymized) name of the community |
| `Sub-CoP` | whether the unit is a sub-community of another CoP |
| `State` | `Existing`, `Closed`, or `Existing / Closed` at the time of data collection |

Missing information is coded as `N/A` or left empty.

---

## 1. Empirical analysis (Chapter 4)

| Table | Content |
|---|---|
| `1-1` Empirical Analysis CoP Overview | characteristics of all units (scope, governance, archetype, …). For *steering* and *organizational support*, co-occurring levels are listed together, separated by a semicolon (e.g., reporting and actively steered) |
| `1-2` CoP Establishment | initiation, set-up, communication channels, management involvement, and preparation |
| `1-3` CoP Themes | target group and theme category (a unit can have several rows) |
| `1-4` CoP Gov. & Structure | decision-making, goals and strategy, multi-layered structures, internal rules, agenda, planning, topic selection, leads, feedback collection |
| `1-5` CoP Activities | session types and activity content, frequency, duration, and location |
| `1-6` CoP Com. & Doc. | communication and documentation practices: scope (CoP-internal or beyond), practice type, detail, tool type, and tool (a unit can have several rows) |
| `1-7` CoP Changes | changes over time per aspect (leadership, governance and structure, organization, participation, management support, perception, communication and tooling) |
| `1-8` Empirical Analysis CoP Context | context-level findings per organization (support and requirements for establishment and organization, central coordination, organizational changes, organization-wide documentation) |

---

## 2. Taxonomy development (Chapter 5)

Table names follow the development cycles of the dissertation (TDC = *taxonomy development cycle*, numbered `phase.cycle`, E2C = empirical-to-conceptual, C2E = conceptual-to-empirical):

| Table | Content |
|---|---|
| `2-1` TDC1.1-E2C | CoPs of the interview study, classified with the dimensions of the first development cycle |
| `2-2` TDC1.2-C2E | the same CoPs, additionally classified with the dimensions *lifespan* and *maturity*, which were added from the literature in the subsequent conceptual-to-empirical cycle |
| `2-3` TDC2.1-E2C | CoPs of the two case studies (second development phase) |
| `2-4` TDC2.2-E2C | CoPs from the literature (second development phase) |

---

## 3. Taxonomy analysis (Chapter 6)

| Table | Content |
|---|---|
| `3-1` TAXONOMY SPSS INPUT | final classification of all 630 analytical units with the taxonomy, including the derived primary purpose, purpose category, archetype, and the numeric codes (`… (NUMBER)`) used for the statistical analyses |

### Numeric coding

Ordinal dimensions are coded in ascending order (higher code = higher level). Codes of nominal dimensions are labels only.

| Dimension | Codes |
|---|---|
| Purpose category | 1 = non-output-focused, 2 = output-focused |
| Primary purpose (nominal) | 1 = knowledge and information sharing, 2 = competence-building and culture-shaping, 3 = support, 4 = coordination, 5 = definition of best practices and standards, 6 = improvement and creation |
| Overall organizational culture & mindset | 1 = hindering, 2 = neutral/mixed, 3 = supporting |
| Organizational support | 1 = no awareness but implicit approval, 2 = awareness and approval, 3 = active support, 4 = sponsorship, 5 = dedicated budget |
| Formation (nominal) | 1 = bottom-up initiation, 2 = top-down initiation |
| Lifespan | 1 = short term, 2 = long term |
| Target group (nominal) | 1 = role-based, 2 = topic-based |
| Location (geographic scope) | 1 = local, 2 = single time zone, 3 = multiple time zones |
| Organization (organizational scope) | 1 = single area/project/unit/department, 2 = multiple areas/projects/units/departments, 3 = whole (development) organization, 4 = cross-organizational |
| Size | 1 = 10 or fewer, 2 = more than 10 but fewer than 50, 3 = 50 or more but fewer than 100, 4 = 100 or more members |
| Enrollment | 1 = voluntary, 2 = expected, 3 = mandatory |
| Selection | 1 = open, 2 = closed |
| Steering | 1 = self-organizing, 2 = reporting, 3 = actively steered, 4 = management-led |
| Authority | 1 = no authority, 2 = influence, 3 = informal authority, 4 = formal authority |
| Maturity | 1 = initiating, 2 = maturing, 3 = established, 4 = transforming |

The sheet can be imported directly into SPSS (*File → Import Data → Excel*, sheet `TAXONOMY SPSS INPUT` (table 3-1), variable names from the first row): all `(NUMBER)` columns are numeric, and empty cells are read as missing values. Each `(NUMBER)` column is accompanied by a text column with the corresponding characteristic.

Coding rules (see Chapter 6): For non-exclusive dimensions (organizational support, enrollment, steering), the highest observed level was coded. For lower-bounded evidence (values prefixed with `Min:`), the lowest confirmed level was coded. Ambiguous cases were coded as missing.

---

## 4. CoP practice collection (Chapter 8, `data/practices/`)

126 recurring practices for establishing and cultivating CoPs in large-scale agile software development, documented in a pattern-inspired format (Chapter 8). The PDF presents each practice as a card. The Excel and CSV files contain the same information in tabular form:

| Column | Description |
|---|---|
| `PRACTICE_ID` | identifier (e.g., `A12`, `GOV17`, `DC26`) |
| `PRACTICE_NAME` | name of the practice |
| `Practice category`, `Sub-category` | category and sub-category of the practice |
| `Involved role(s)` | roles responsible for applying the practice |
| `Description`, `Example` | description and an example observed in practice |
| `Particularly suitable for: …` | CoP characteristics for which the practice was observed particularly often (archetype, size, geographic scope, organizational scope, formation, target group, maturity), `-` = no particular suitability |
| concern columns (e.g., `Ensure CoPs provide visible value`) | `✔` = the practice can help to address this concern |

### Contexts per practice (`Practice_Contexts`)

For each practice, the organizational contexts (interview study and case studies) and the literature studies (S-IDs) in which the practice was observed, together with the number of contexts, papers, and community-level units (`# relevant CoPs`, i.e., units with `Relevant for empirical analysis = Yes`). `Evidence basis` indicates whether the practice was observed for individual CoPs (`CoP-level data`) or only described at the context level (`Context-level data only`).

### Practice-factor-concern mapping (`Practice_Factor_Concern_Mapping`)

Documents how the concerns addressed by each practice were derived (Chapter 8): Each practice was mapped to one or more success factors of CoPs. Via the relationships among the influencing variables identified in the empirical analysis (Chapter 4), the success factor affects further variables, which were reformulated into practitioner-oriented concerns. Each row is one such path:

| Column | Description |
|---|---|
| `PRACTICE_ID`, `PRACTICE_NAME` | the practice |
| `Success factor` | success factor the practice corresponds to |
| `Influence on variable` | `+` = increasing effect, `-` = decreasing effect, `x` = addressing/reacting to (as in the relationship matrix of Chapter 4) |
| `Variable ID`, `Influenced variable` | influencing variable (V1–V31) as named in the relationship matrix of Chapter 4 |
| `Concern` | resulting concern the practice can help to address |

---

## Data quality

Before publication, the data were checked automatically for formulas and errors, for consistent IDs, contexts, and names across all tables, against key numbers reported in the dissertation (e.g., 630 analytical units, 498 community-level units, coverage per taxonomy dimension, 126 practices), and for consistency of contexts, success factors, and concerns per practice.

## How to cite

If you use these data, please cite the dissertation:

> Tobisch, F. (2026). *Investigating and Supporting the Establishment and Cultivation of Communities of Practice in Large-Scale Agile Software Development* [Doctoral dissertation, Technical University of Munich]. Supplementary data: https://github.com/franziska-ma/cop-scaled-agile-supplementary

## License

The data and documents in this repository are licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE).
