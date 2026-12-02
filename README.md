# ☁️ Azure Data Engineering — Hands-On Practicals

> **Important Notice:** This repository documents **individual, standalone hands-on practical demonstrations** completed while learning Microsoft Azure Data Engineering. These exercises are **not one consolidated production pipeline**; each folder represents an isolated experiment or focused lab demonstrating a specific Azure service, Azure Data Factory (ADF) activity, or Mapping Data Flow transformation.

---

## 1. 📌 Project Overview

This repository is a structured visual portfolio of **128 curated screenshots** captured across hands-on practical sessions in **Microsoft Azure Data Factory (ADF v2)**, **Azure SQL Database**, **Azure Blob Storage / ADLS Gen2**, **REST API ingestion**, and **Azure IAM / Resource Management**.

Every screenshot has been manually inspected, deduplicated, renamed with descriptive lowercase hyphenated filenames, ordered logically, and mapped to its exact technical implementation—covering configuration, pipeline authoring, execution, monitoring, data lineage, and troubleshooting.

---

## 2. 🎯 Learning Objectives

- Provision and organize Azure cloud infrastructure using Resource Groups, RBAC role assignments, Storage Accounts, Azure SQL Databases, and Data Factory V2 instances.
- Configure **Linked Services** and **parameterized Datasets** across Azure Blob Storage, ADLS Gen2, Azure SQL Database, and REST APIs.
- Implement **Data Movement pipelines** using the Copy Data activity (Blob-to-Blob, REST API-to-ADLS, and SQL incremental watermarking patterns).
- Schedule and automate pipelines using **Schedule**, **Tumbling Window**, and **Storage Event** triggers.
- Build dynamic **Control Flow orchestration** using Variables, Parameters, Expressions, Get Metadata, Lookup, ForEach, If Condition, Switch, Execute Pipeline, Wait, Fail, and Delete activities.
- Author visual ETL transformations in **ADF Mapping Data Flows** (Source, Derived Column, Filter, Sort, Select, Inner/Left Outer Joins, Conditional Split, Alter Row upserts, and Sink configurations).
- Monitor pipeline runs, verify row-level outputs in Blob Storage and Azure SQL, inspect column lineage, and troubleshoot SQL/pipeline errors.

---

## 3. 🛠️ Technologies & Azure Services Used

| Service / Tool | Purpose in Practicals |
|---|---|
| **Azure Resource Manager (ARM)** | Creating and managing Resource Groups (`Dataengineering` / `dataengineering`) |
| **Microsoft Entra ID / Azure RBAC** | Reviewing PIM roles, billing/subscription IAM, and assigning Contributor/Owner roles |
| **Azure Blob Storage & ADLS Gen2** | Storing CSV, JSON, and binary datasets (`source` and `destination` containers) |
| **Azure SQL Database** | Hosting relational tables (`EmployeeData`, `Employee`, `person`, `watermarktable`) & stored procedures |
| **Azure Data Factory (ADF v2)** | Visual pipeline orchestration, linked services, triggers, and Spark-backed Mapping Data Flows |
| **REST API Connector** | Ingesting external JSON API payloads into ADLS Gen2 |
| **Azure Portal Query Editor** | Creating tables, inserting test data, querying results, and debugging T-SQL errors |

**Environment:** Azure for Students Subscription | Primary Region: `(Asia Pacific) East Asia`

---

## 4. 📁 Repository Structure

```text
azure-data-engineering-practicals/
│
├── README.md
├── .gitignore
│
├── 01-azure-account-and-iam/
│   ├── account-overview/            # Subscriptions directory & PIM roles (2 screenshots)
│   ├── resource-groups/             # Resource group creation & resource lists (4 screenshots)
│   ├── role-assignments/            # Billing & subscription IAM, RBAC assignment (4 screenshots)
│   ├── storage-and-data-factory/    # Blob/ADLS, ADF v2 setup & Linked Services (10 screenshots)
│   └── azure-sql-database/          # Azure SQL creation, Query Editor & SQL error (6 screenshots)
│
├── 02-variables-and-parameters/     # Set/Append Variables, Parameters & dynamic expressions (7 screenshots)
│
├── 03-copy-data/
│   ├── blob-to-blob/                # Copy Data CSV Blob-to-Blob + metrics (9 screenshots)
│   ├── rest-api-to-adls/            # Copy Data REST API GET to JSON in ADLS (4 screenshots)
│   ├── sql-incremental-lookup/      # Watermark table & Lookup queries for incremental load (6 screenshots)
│   └── triggers/                    # Schedule, Tumbling Window & Storage Event triggers (4 screenshots)
│
├── 04-get-metadata/                 # Get Metadata (childItems, counts, Binary/CSV) + expression builder (8 screenshots)
│
├── 05-control-flow/
│   ├── foreach/                     # Parameterized ForEach loop executing Copy Data (7 screenshots)
│   ├── if-condition/                # Conditional branching (True: Adult / False: minor) (5 screenshots)
│   ├── switch/                      # Multi-case routing with Copy Data branches (5 screenshots)
│   ├── execute-pipeline/            # Parent pipeline invoking child pipeline2 (2 screenshots)
│   ├── fail-and-wait/               # Wait delay & Fail error-handling branch (2 screenshots)
│   └── delete-activity/             # Delete activity with logging & Get Metadata chaining (4 screenshots)
│
├── 06-mapping-data-flow/
│   ├── source-configuration/        # SQL & CSV source datasets and schema projections (6 screenshots)
│   ├── derived-column/              # Calculated column (`updated salary = Salary+500`) & preview (2 screenshots)
│   ├── filter/                      # Row filtering expression (`Age>=20`) (1 screenshot)
│   ├── sort/                        # Sorting rows (`FirstName` Ascending) (1 screenshot)
│   ├── select/                      # Column selection, renaming & duplicate column skipping (3 screenshots)
│   ├── joins/                       # Inner Join & Left Outer Join across SQL sources (3 screenshots)
│   ├── conditional-split/           # Routing rows into multiple streams + filter + sink (1 screenshot)
│   ├── alter-row/                   # Upsert policy (`1==1`) & source CSV evolution (5 → 8 rows) (3 screenshots)
│   └── sink-configuration/          # SQL & Blob (CSV/JSON) sinks, single-file output & upsert keys (8 screenshots)
│
└── 07-pipeline-execution-results/   # Monitor runs, column lineage, output blobs & SQL post-upsert state (11 screenshots)
```

---

## 5. 🚀 Practical Implementations

### 5.1 Azure Account, IAM, Storage, ADF & SQL Setup (`01-azure-account-and-iam/`)
- **Account & IAM:** Explored Azure Subscriptions, Privileged Identity Management (PIM) roles, Billing Account IAM (`Owner`), and Subscription-level RBAC (`Contributor` role assignment).
- **Resource Groups & Storage:** Created resource groups (`Dataengineering`), provisioned Azure Blob Storage accounts (`storagearif`, `arifstg1`), and configured private `source` and `destination` containers.
- **Azure Data Factory & Linked Services:** Provisioned ADF v2 (`arifflow`, `arifdataf`, `arifdfac`) and configured Linked Services for **REST API** (`RestService1` with Basic Auth) and **ADLS Gen2** (`AzureDataLakeStorage1`).
- **Azure SQL Database:** Configured General Purpose compute/storage tiers, deployed `arifdb` / `arifdbi`, created `EmployeeData` (30 rows) and `Employee` tables in Query Editor, and captured a **T-SQL stored procedure syntax error** during `watermarktable` setup for debugging reference.

### 5.2 Variables & Parameters (`02-variables-and-parameters/`)
- Configured pipeline **Parameters** (`input_length`, `input_bredth`), **Dataset Parameters** (`output_fname`), and **Variables** (`marks` Array, `Area` Integer, `output`).
- Practiced `Append variable` and `Set variable` activities, computing and returning dynamic runtime values (e.g., `{"name": "output", "value": 300}`).

### 5.3 Copy Data & Triggers (`03-copy-data/`)
- **Blob-to-Blob Copy:** Copied `order_items(in).csv` from `source` to `destination` container using `DelimitedText1` and `DelimitedText2`, verifying throughput (`20.364 KB/s`, `40.727 KB`, `4 DIUs`) in Copy Data execution metrics.
- **REST API to ADLS:** Configured `RestResource1` (`GET`) copying external JSON responses into `Json1` in storage (`data_7d66c683...json`).
- **SQL Incremental Load Pattern (Lookup):** Built `lookup lastload` (`select * from watermarktable;`) and `Lookup current` (`select max(LastModifytime) as NewWatermarkvalue from person;`) with data previews.
- **Triggers:** Configured **Schedule** (`trigger1`, every 15 mins UTC+5:30), **Tumbling Window** (`trigger2`), and **Storage Event** (`trigger3`, Blob Created on `destination`).

### 5.4 Get Metadata (`04-get-metadata/`)
- Configured `Get Metadata` on `DS_blob`, `DelimitedText1`, and `Binary1` datasets with `Child items` field list.
- Used the Pipeline Expression Builder (`@activity('Get Metadata1').output.childItems`) and `Set variable` to inspect returned file lists (`order_items(in).csv`, `sales_orders.xlsx`) and item counts (`6`).

---

## 6. ⚙️ Azure Data Factory Activities Covered

| Activity | Implementation Summary | Folder |
|---|---|---|
| **Copy data** | Blob-to-Blob CSV, REST API-to-JSON, and parameterized loop copies | [`03-copy-data/`](03-copy-data/) |
| **Get Metadata** | Listing container `childItems` and passing output to Set Variable / Delete | [`04-get-metadata/`](04-get-metadata/) |
| **Set / Append Variable** | Assigning scalar, array, and expression-computed values | [`02-variables-and-parameters/`](02-variables-and-parameters/) |
| **Lookup** | Querying `watermarktable` and `max(LastModifytime)` from Azure SQL | [`03-copy-data/sql-incremental-lookup/`](03-copy-data/sql-incremental-lookup/) |
| **ForEach** | Iterating over `filetest` array (`@item()`) into parameterized `DelimitedText1` | [`05-control-flow/foreach/`](05-control-flow/foreach/) |
| **If Condition** | Evaluating `@greater(variables('age'), 18)` → `"Adult"` vs `"minor"` | [`05-control-flow/if-condition/`](05-control-flow/if-condition/) |
| **Switch** | Routing `@pipeline().parameters.whichcase` across `Default`, `Case1`, `Case2` | [`05-control-flow/switch/`](05-control-flow/switch/) |
| **Execute Pipeline** | Invoking `pipeline2` synchronously (`Wait on completion` enabled) | [`05-control-flow/execute-pipeline/`](05-control-flow/execute-pipeline/) |
| **Wait** | Adding a controlled 1-second delay on completion | [`05-control-flow/fail-and-wait/`](05-control-flow/fail-and-wait/) |
| **Fail** | Handling failure paths with custom Fail message (`404`) and Error code (`not found`) | [`05-control-flow/fail-and-wait/`](05-control-flow/fail-and-wait/) |
| **Delete** | Deleting files in `DelimitedText2` with logging enabled, chained after Get Metadata | [`05-control-flow/delete-activity/`](05-control-flow/delete-activity/) |

---

## 7. 🔄 Mapping Data Flow Transformations

| Transformation | What Was Implemented | Folder |
|---|---|---|
| **Source** | Configured Azure SQL (`dbo.EmployeeData`, `dbo.Employees`) & CSV (`employee (1).csv`) sources with schema projection | [`06-mapping-data-flow/source-configuration/`](06-mapping-data-flow/source-configuration/) |
| **Derived Column** | Created `updated salary` using `Salary+500` and verified 30 rows in Data Preview | [`06-mapping-data-flow/derived-column/`](06-mapping-data-flow/derived-column/) |
| **Filter** | Filtered employee rows using `Age>=20` in the Dataflow Expression Builder | [`06-mapping-data-flow/filter/`](06-mapping-data-flow/filter/) |
| **Sort** | Sorted filtered rows by `FirstName` in Ascending order | [`06-mapping-data-flow/sort/`](06-mapping-data-flow/sort/) |
| **Select** | Mapped/renamed columns, left unused columns unmapped, and enabled `Skip duplicate output columns` | [`06-mapping-data-flow/select/`](06-mapping-data-flow/select/) |
| **Join** | Configured both **Inner Join** (`source1` & `source2`) and **Left Outer Join** (24 combined columns) | [`06-mapping-data-flow/joins/`](06-mapping-data-flow/joins/) |
| **Conditional Split** | Distributed stream data across conditional branches feeding downstream filter and sink | [`06-mapping-data-flow/conditional-split/`](06-mapping-data-flow/conditional-split/) |
| **Alter Row** | Configured `Upsert if 1==1` policy to insert/update CSV employee records (5 → 8 rows) into SQL | [`06-mapping-data-flow/alter-row/`](06-mapping-data-flow/alter-row/) |
| **Sink** | Exported to Azure SQL (`Allow upsert` on key `id`) and Blob Storage (CSV & single-file `company.json`) | [`06-mapping-data-flow/sink-configuration/`](06-mapping-data-flow/sink-configuration/) |

---

## 8. 📸 Selected Screenshots & Previews

### Infrastructure & SQL Setup
| Resource Group Creation | Storage Account Deployment | Azure SQL Query Editor |
|---|---|---|
| ![Resource Group Creation](01-azure-account-and-iam/resource-groups/02-resource-group-creation-form.png) | ![Storage Deployment](01-azure-account-and-iam/storage-and-data-factory/03-storage-account-deployment-success.png) | ![SQL Query Editor](01-azure-account-and-iam/azure-sql-database/04-sql-query-editor-employeedata-select.png) |

### Variables, Parameters & Copy Data
| Dynamic Area Output (`300`) | Blob-to-Blob Copy Success | Copy Data Metrics (`40.727 KB`) |
|---|---|---|
| ![Area Output](02-variables-and-parameters/07-set-variable-calculated-area-output.png) | ![Copy Data Success](03-copy-data/blob-to-blob/08-copy-data-debug-run-success.png) | ![Copy Metrics](03-copy-data/blob-to-blob/09-copy-data-transfer-details-metrics.png) |

| REST API to ADLS Gen2 | Watermark Lookup Preview | Storage Event Trigger |
|---|---|---|
| ![REST API to ADLS](03-copy-data/rest-api-to-adls/03-copy-data-api-to-adls-success.png) | ![Lookup Preview](03-copy-data/sql-incremental-lookup/03-lookup-watermark-preview-data.png) | ![Storage Trigger](03-copy-data/triggers/04-storage-event-trigger-configuration.png) |

### Get Metadata & Control Flow Activities
| Get Metadata Expression | ForEach Iterations Succeeded | If Condition (`Adult` / `minor`) |
|---|---|---|
| ![Get Metadata Expression](04-get-metadata/05-expression-builder-child-items-output.png) | ![ForEach Success](05-control-flow/foreach/07-foreach-iteration-results-success.png) | ![If Condition Output](05-control-flow/if-condition/05-if-condition-true-branch-output.png) |

| Switch Case Execution | Execute Pipeline + Fail/Wait | Get Metadata → Delete Pipeline |
|---|---|---|
| ![Switch Execution](05-control-flow/switch/05-switch-case-execution-success.png) | ![Fail Activity](05-control-flow/fail-and-wait/02-fail-activity-error-code-configuration.png) | ![Metadata to Delete](05-control-flow/delete-activity/04-get-metadata-to-delete-pipeline-success.png) |

### Mapping Data Flows & Execution Results
| Derived Column Preview | Left Outer Join Config | End-to-End Data Flow Canvas |
|---|---|---|
| ![Derived Column Preview](06-mapping-data-flow/derived-column/02-derived-column-data-preview.png) | ![Left Outer Join](06-mapping-data-flow/joins/03-left-outer-join-configuration.png) | ![End to End Dataflow](06-mapping-data-flow/sink-configuration/05-end-to-end-dataflow-canvas.png) |

| Alter Row Upsert Policy | Data Flow Monitor & Lineage | Post-Upsert SQL Table (8 Rows) |
|---|---|---|
| ![Alter Row Upsert](06-mapping-data-flow/alter-row/01-alter-row-upsert-condition.png) | ![Data Flow Monitor](07-pipeline-execution-results/06-dataflow-join-monitor-5-transforms-success.png) | ![Post Upsert SQL](07-pipeline-execution-results/11-sql-employee-table-post-upsert-8-rows.png) |

### 🐛 Debugging & Error Documentation (Preserved Separately)
- **T-SQL Stored Procedure Syntax Error:** [`01-azure-account-and-iam/azure-sql-database/06-error-sql-stored-procedure-syntax.png`](01-azure-account-and-iam/azure-sql-database/06-error-sql-stored-procedure-syntax.png) — Captures `Incorrect syntax near 'LookupOldWatermark'` while authoring the `write_watermarktable` stored procedure for incremental loading.

---

## 9. ✅ Learning Outcomes

- Hands-on fluency navigating Azure Portal and Azure Data Factory Studio (`Author`, `Monitor`, and `Manage` hubs).
- Practical understanding of **dynamic parameterization** across pipelines, activities, and datasets (`@item()`, `@dataset().filename`, `@activity().output.childItems`, `@pipeline().parameters.*`).
- Ability to design and debug **control-flow patterns** (branching, looping, parent-child orchestration, failure handling, and file cleanup).
- Practical experience implementing **Spark-based Mapping Data Flows**, including schema projection, joins, derived columns, row filtering, sorting, upserts with Alter Row, and column-level lineage verification.
- Understanding of **event-driven and scheduled automation** using Schedule, Tumbling Window, and Storage Event triggers.

---

## 10. ⚠️ Limitations, Quality Control & Future Learning Objectives

### Limitations & Quality Control Notes
- **Standalone Demonstrations:** These practicals are independent learning labs, not a single unified production pipeline.
- **Excluded Files:** Duplicate copies (`- Copy.png`, cross-folder duplicates), blank/empty portal captures, non-Azure browser tabs (`jsonviewer.stack.hu`), study note slides (CSV vs. Avro comparisons), and large `.mp4` screen recordings were excluded from this repository.
- **⚠️ Sensitive Information Review (Action Recommended Before Public Push):**
  - **No passwords, access keys, SAS tokens, or connection strings** are exposed in any included screenshot.
  - However, **Azure Subscription IDs**, **Directory/Tenant IDs**, **Billing Account IDs**, and **email addresses** (`arifazeez819@gmail.com` and two guest emails in IAM role assignment screens) appear in portal headers, URLs, and IAM blades—especially in:
    - [`01-azure-account-and-iam/account-overview/`](01-azure-account-and-iam/account-overview/)
    - [`01-azure-account-and-iam/role-assignments/`](01-azure-account-and-iam/role-assignments/) (shows guest user emails and object IDs)
    - [`01-azure-account-and-iam/storage-and-data-factory/08-adf-overview-launch-studio.png`](01-azure-account-and-iam/storage-and-data-factory/08-adf-overview-launch-studio.png)
  - Review and blur email addresses/GUIDs in those IAM/overview screenshots if publishing to a public repository.

### Future Learning Objectives
- [ ] Complete end-to-end **SQL-to-Blob incremental Copy pipeline** integrating `Lookup` → `Copy Data` → `Stored Procedure` (`write_watermarktable`).
- [ ] Practice **Validation** activity (`Validation` before Copy/Data Flow) and **Until** loop activity.
- [ ] Integrate **Azure Key Vault** for secret and connection string management in ADF Linked Services.
- [ ] Export ADF pipelines as **ARM Templates / Git-integrated CI/CD** JSON artifacts alongside screenshots.
- [ ] Expand into **Azure Databricks / PySpark** and **Microsoft Fabric / Synapse Analytics** lakehouse architectures.
