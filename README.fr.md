[🇬🇧 English](README.md) · [🇫🇷 Français](README.fr.md)

# PRISM-Flow Demo

**Démonstrateur de workflow reproductible, prêt pour l’intégration multi-omique, destiné à la bioinformatique translationnelle.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![R](https://img.shields.io/badge/R-DESeq2-276DC3?logo=r&logoColor=white)](https://www.r-project.org/) [![Snakemake](https://img.shields.io/badge/Snakemake-8%2B-2E8B57)](https://snakemake.readthedocs.io/) [![Conda](https://img.shields.io/badge/Conda-environments-44A833?logo=anaconda&logoColor=white)](https://conda.io/) [![SLURM](https://img.shields.io/badge/HPC-SLURM-444444)](https://slurm.schedmd.com/) [![CI](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/mahdibiotech/prism-flow-demo/actions)

**Positionnement :** ingénierie de workflow, portes QC, contrats de métadonnées et traçabilité pour le RNA-seq bulk. Les extensions multi-omiques restent des objectifs d’architecture, pas des pipelines déjà implémentés.

> **Projet indépendant de portfolio.** Ce dépôt n’est pas un logiciel officiel de Gustave Roussy ou de l’IHU PRISM et ne contient aucune donnée patient. Il a été développé comme démonstrateur technique dans le cadre d’une candidature de bioinformaticien junior.

## Pourquoi ce projet ?

Une plateforme de bioinformatique clinique doit aller au-delà de l’exécution d’outils : elle doit valider les métadonnées, automatiser les traitements, appliquer des règles de contrôle qualité, tracer la provenance, prendre en charge le calcul HPC, versionner les environnements et produire des résultats interprétables et reproductibles.

PRISM-Flow illustre cette couche d’ingénierie avec une implémentation RNA-seq bulk et une architecture extensible à d’autres modalités (single-cell, transcriptomique spatiale et variants).

## Fonctionnalités démontrées

- Orchestration du workflow avec Snakemake.
- Parcours RNA-seq bulk : FastQC → Trim Galore → Salmon → tximport → DESeq2.
- Démonstration légère exécutable : matrice de comptages synthétique → contrôle qualité → DESeq2.
- Validation des métadonnées avant traitement.
- Porte de contrôle qualité avec statuts PASS / WARN / FAIL.
- Traçabilité par événements JSON et fichier agrégé provenance/execution_trace.tsv.
- Reproductibilité : environnements Conda épinglés, capture du commit Git et exécution pilotée par configuration.
- Rapport HTML Quarto, modèle de profil SLURM, tests, CI et journaux structurés.

## Architecture

```mermaid
flowchart TD
  A[Métadonnées échantillons / patients] --> B[Validation]
  B --> C{Mode d'entrée}
  C -->|Démo| D[Données synthétiques]
  C -->|FASTQ| E[FastQC → Trim Galore → Salmon → tximport]
  D --> F[Métriques QC]
  E --> F
  F --> G[Décision QC PASS / WARN / FAIL]
  G --> H[DESeq2]
  H --> I[Rapport Quarto]
  B --> J[Événements de provenance]
  F --> J
  G --> J
  H --> J
  I --> J
  J --> K[execution_trace.tsv]
```

Le flux suit les étapes suivantes : métadonnées d’échantillons et de patients → validation → choix du mode de données → génération synthétique ou FastQC / Trim Galore / Salmon / tximport → métriques QC → décision QC → DESeq2 → rapport Quarto. Les étapes produisent également des événements de provenance agrégés dans execution_trace.tsv.

## Démarrage rapide — mode démo

Prérequis : Conda ou Mamba et Snakemake version 8 ou supérieure.

    conda env create -f environment.yml
    conda activate prism-flow
    snakemake --snakefile workflow/Snakefile --cores 2 --use-conda

La démonstration utilise uniquement des données synthétiques, avec une petite cohorte équilibrée et un signal d’expression simulé connu. Elle permet de tester le workflow de bout en bout sans données protégées ni gros fichiers FASTQ.

Les principaux résultats sont écrits dans results/ : validation des métadonnées, comptages géniques, métriques et décision QC, résultats DESeq2, graphiques PCA et volcano, rapport HTML ; la trace d’exécution est écrite dans provenance/execution_trace.tsv.

## Mode FASTQ

1. Copier le modèle : cp config/samples_fastq.template.tsv config/samples_fastq.tsv.
2. Renseigner les chemins FASTQ et adapter config/config.yaml, notamment le mode fastq, l’index Salmon et le fichier tx2gene.
3. Lancer :

    snakemake --snakefile workflow/Snakefile --cores 8 --use-conda

Pour un cluster, adapter workflow/profiles/slurm/config.yaml à l’ordonnanceur HPC local.

## Contrat de métadonnées

Les colonnes attendues comprennent sample_id, patient_id, condition, modality, sample_type, fastq_r1 et, en paired-end, fastq_r2. La validation rejette notamment les identifiants dupliqués, modalités inconnues, conditions manquantes, références patient invalides et chemins FASTQ absents en mode FASTQ.

## Contrôle qualité et provenance

Les métriques de démonstration incluent la taille totale de la librairie, le nombre de gènes détectés et la fraction de comptages nuls. Chaque échantillon reçoit un statut PASS, WARN ou FAIL selon des seuils configurables. Les événements de provenance enregistrent la règle, l’échantillon, l’étape, le statut, les horodatages, la durée, les entrées, les sorties, la commande, l’environnement logiciel et le commit Git.

## Tests

    python -m unittest discover -s tests -v

## Limites et bonnes pratiques

Le dépôt implémente complètement le parcours RNA-seq bulk ; les modalités single-cell, spatiales et variants sont des extensions envisagées, pas des fonctionnalités déjà implémentées. Ne jamais versionner d’identifiants patients ou de données cliniques protégées. Utiliser des identifiants pseudonymisés, des stockages approuvés, des versions de références figées et conserver le commit Git et la configuration de chaque exécution. Ce démonstrateur ne revendique ni validation clinique ni statut de logiciel d’aide à la décision médicale.

## Auteur

**Mahdi Attabi** · [GitHub](https://github.com/mahdibiotech)