# FAIR EVA for EUCAIM

**FAIR EVA: Evaluator, Validator & Advisor** ([GitHub](https://github.com/IFCA-Advanced-Computing/FAIR_eva)) has been developed to check the **FAIRness** level of digital objects from different repositories or data portals. It requires the object identifier (preferably a persistent and unique identifier) and the repository to check. It also provides a generic and agnostic way to check digital objects. FAIRness scores depend on the completeness and correctness of metadata.

**FAIR EVA for EUCAIM** ([bio.tools](https://bio.tools/fair_eva_4_eucaim)) implements a customized version of FAIR EVA, minimizing changes to the main code to avoid future compatibility issues. As EUCAIM’s metadata evolved, the plugin was updated to meet requirements while keeping track of upstream FAIR EVA changes.

---

## Goals
- **Evaluate** the FAIRness of EUCAIM datasets in the catalogue based on the RDA indicators.
- **Provide feedback** to Data Holders to improve the FAIRness of their datasets.

---

## Integration with EUCAIM
FAIR EVA for EUCAIM:
- Implements a dedicated FAIR EVA plugin with tailored configuration for EUCAIM’s catalogue.
- Includes minor changes to the main FAIR EVA program for EUCAIM-specific requirements (reported upstream to avoid divergence).
- Tracks upstream development to ensure maintainability and provides feedback for future versions.

The plugin:
- Evaluates RDA indicators customized for EUCAIM.
- Provides feedback per indicator and a simplified evaluation stating the **top EUCAIM tier** the dataset reaches (see deliverable D5.6).
- Supports the current EUCAIM catalogue and previews planned schema changes.

Evaluation uses **RDF graphs** and **SHACL shapes**:
- Existing SHACLs for DCAT-AP and HealthDCAT-AP.
- Custom SHACLs for EUCAIM schema (available for both catalogue versions).

---

## Components
FAIR EVA is a web service deployable as:
- **Standalone application** or
- **Docker container** (preferred).

Available components for EUCAIM:
- **Web Service**: Core FAIR EVA evaluator, adapted for EUCAIM.
- **Web Client**: User-friendly interface for individual dataset queries.
- **CLI Client**: Supports single dataset and batch evaluation. Batch mode outputs files and checks only new or modified datasets.

### Docker Images:
- `fair_eva_service` – Web service
- `fair_eva_web` – Web client
- `fair_eva_cli` – Command-line client

---

## Getting Started

### Configuration
`config.ini` contains all configuration parameters. Users typically **do not need to modify** these values—they are pre-customized for EUCAIM.

---

### Docker Deployment

#### **Run the Web Service**
```bash
docker run --name=FAIR_EVA -dit --network host fair_eva_service
```
- Exposes services on ports `9090` and `5000` by default.
- To change ports, use:
```bash
-p HOST_PORT:CONTAINER_PORT
```

---

#### **Check FAIRness for a Single Dataset**
```bash
docker run --network host fair_eva_cli -i DATASET_ID
```

---

#### **Run Batch Mode**
```bash
docker run --network host -v OUTDIR:/FAIR_eva/faireva_out fair_eva_cli -b
```

**Example Output:**
```text
[INFO] Starting batch evaluation for EUCAIM catalogue...
[INFO] Found 150 datasets. Checking only new or modified entries.
[INFO] Writing results to /FAIR_eva/faireva_out/batch_results.json
[SUMMARY]
- Total datasets evaluated: 45
- Tier distribution:
    Tier 3: 10 datasets
    Tier 2: 25 datasets
    Tier 1: 10 datasets
Batch completed in 12m 34s.
```

---

#### **Run the Web Client**
```bash
docker run fair_eva_web
```

Access the web interface at `http://localhost:5000`.

---

## Limitations and Future Changes
- **Scope**: Limited to EUCAIM catalogue datasets.
- **Schema Divergence**: If Data Holders use their own FDPs, results may be invalid.
- **Performance**: Batch evaluation may require significant resources for large catalogues.
- **Caching**: Previous batch results should be kept to avoid redundant checks.
- **Future Changes**: Adaptation needed for major schema updates or upstream FAIR EVA changes.
