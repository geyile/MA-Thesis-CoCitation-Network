# MA-Thesis-Cocitation-Network

**Author:** Denggeyile Ao  
**Affiliation:** University of Zurich, MA in Digital Linguistics  
**Thesis:** *Mapping the Knowledge Structure of Renewable Energy and Biodiversity Research: A Multi-level Co-citation Network Analysis*  
**Status:** Work in Progress  

---

## 🧩 Overview

This repository contains the scripts used to build **author** and **institution co-citation networks** from scientific literature metadata.  
The project is part of a larger master's thesis that explores **knowledge diffusion**, **collaboration patterns**, and **thematic clusters** within research on **renewable energy and biodiversity trade-offs**.

The workflow extracts referenced works from OpenAlex metadata, retrieves first-author and institutional information via the OpenAlex API, and generates weighted edge lists suitable for network visualization and analysis.

---

## ⚙️ Pipeline

The network construction process includes two main steps:

### 1. `node.py` – Node Extraction  
This script creates the **author** and **institution node lists** by:
- Parsing local JSON metadata files (from OpenAlex exports)  
- Collecting all `referenced_works` IDs  
- Querying the OpenAlex API for each referenced work  
- Extracting representative author and affiliated institution  
- Normalizing names, deduplicating, and generating:
  - `author_nodes.csv`
  - `institution_nodes.csv`

**Example output fields**
| File | Columns |
|------|----------|
| `author_nodes.csv` | `ID`, `Author`, `ORCID`, `OpenAlexAuthorID`, `NormName` |
| `institution_nodes.csv` | `ID`, `Institution`, `OpenAlexInstitutionID`, `Country`, `Type`, `NormName` |

---

### 2. `edge.py` – Edge Construction  
This script builds **co-citation edges** between nodes by:
- Reading the node CSVs generated in Step 1  
- Iterating through each JSON metadata file  
- Mapping all referenced works to author and institution IDs  
- Creating weighted edges between every pair of co-cited authors or institutions  
- Exporting:
  - `author_edges.csv`
  - `institution_edges.csv`

**Example output fields**
| File | Columns |
|------|----------|
| `author_edges.csv` | `Source`, `Target`, `Weight` |
| `institution_edges.csv` | `Source`, `Target`, `Weight` |

---

## 🧠 Data Source

- **Metadata Source:** [OpenAlex API](https://api.openalex.org/)  
- **Input Folder:** `/Users/denggeyileao/Desktop/metadata_include` (replace with your own path)  
- **Field Used:** `referenced_works`

Each JSON file represents one work and its metadata, including citations and authorship information.

---

## 🪶 Usage

### 1. Prepare Environment
Install the required dependencies:
```bash
pip install pandas requests
```

### 2. Run the Node Extraction Script
This step retrieves all authors and institutions from the referenced works and saves them as node lists:
```bash
python src/node.py
```
**Output:**
```
author_nodes.csv
institution_nodes.csv
```

### 3. Run the Edge Construction Script
This step builds the co-citation edges between authors and institutions:
```bash
python src/edge.py
```
**Output:**
```
author_edges.csv
institution_edges.csv
```

## 📊 Visualization
> You can visualize the resulting networks in Gephi, Cytoscape, or Python NetworkX for further analysis.
