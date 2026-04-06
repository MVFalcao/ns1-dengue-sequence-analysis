# Dengue NS1 Structure and Function

Bioinformatics project focused on the analysis of the Dengue virus NS1 protein, covering sequence retrieval, functional annotation, similarity search, and structural interpretation.

## Project Overview

NS1 is a non-structural protein of the Dengue virus with important roles in viral replication, immune modulation, and pathogenesis. This project aims to explore the NS1 protein using public biological databases and basic bioinformatics tools.

## Objectives

- Retrieve the NS1 protein sequence from a public database
- Process and analyze the sequence using Python and Biopython
- Perform similarity searches with BLASTp
- Investigate conserved domains and functional annotations
- Explore available 3D structures of NS1
- Organize the workflow in a clear and reproducible way

## Workflow

1. Retrieve the Dengue virus NS1 sequence in FASTA format
2. Extract and summarize sequence information
3. Run BLASTp to identify similar proteins
4. Analyze functional annotations in UniProt
5. Identify conserved domains in InterPro/Pfam
6. Explore NS1 3D structures in the Protein Data Bank
7. Summarize the biological interpretation of the results

## Data Sources

- UniProt
- NCBI Protein
- BLAST
- InterPro
- RCSB PDB
- AlphaFold DB

## Tools and Technologies

- Python
- Biopython
- BLASTp
- UniProt
- InterPro
- RCSB PDB

## Repository Structure

```text
dengue-ns1-structure-and-function/
├── data/
│   ├── raw/
│   └── processed/
├── results/
│   ├── blast/
│   ├── interpro/
│   ├── structure/
│   └── figures/
├── scripts/
├── README.md
└── requirements.txt
