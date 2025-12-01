# Neoantigene Analysis Workflow

```mermaid
graph TD
    %% Define Styles
    classDef input fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef process fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
    classDef hub fill:#fff9c4,stroke:#fbc02d,stroke-width:4px;
    classDef ms fill:#ffe0b2,stroke:#e65100,stroke-width:2px;
    classDef output fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px;

    %% --- Inputs ---
    FASTQ(Sequencing FASTQ):::input
    MSRaw(Mass Spec Raw Data):::input
    RefDB[(Reference Genome and Databases)]:::input

    %% --- Module 1 & 2: Core Processing ---
    subgraph Core_Processing
        Kallisto[Mod 1: Gene Expression Kallisto]:::process
        STAR[Mod 2: Alignment STAR 2-Pass]:::process
    end

    %% --- Modules 3-7: Discovery ---
    subgraph Neoantigen_Discovery_Modules
        Splice[Mod 3: Splicing and Introns StringTie]:::process
        Pathogen[Mod 4: Pathogen Detection Kraken2]:::process
        TE[Mod 5: Transposable Elements TElocal]:::process
        Fusion[Mod 6: Gene Fusion STAR-Fusion]:::process
        Variant[Mod 7: Variant Calling Opossum Platypus VEP]:::process
    end

    %% --- Module 8: Integration Hub ---
    Summary{{Mod 8: Summary.py Integration and FASTA Generation}}:::hub

    %% --- Module 9: Proteomics ---
    subgraph Immunopeptidomics_Module_9
        Sage[Sage Search Mass Spec FASTA Matching]:::ms
        Filter[FDR Filtering and Merging]:::ms
    end

    %% --- Prioritization ---
    subgraph Prioritization_and_Visualization
        NetMHC[NetMHCpan Binding Affinity]:::process
        ExtData[External Data DepMap GTEx Disease]:::process
        Plots[Visualization Heatmaps Dotplots]:::output
    end

    %% --- Connections ---
    FASTQ --> Kallisto
    FASTQ --> STAR
    FASTQ --> Fusion
    
    Kallisto -->|TPM and Gene FASTA| Summary
    STAR -->|BAM| Splice
    STAR -->|Unmapped Reads| Pathogen
    STAR -->|BAM| TE
    STAR -->|BAM| Variant

    Splice -->|Junctions Introns| Summary
    Pathogen -->|Viral Contigs| Summary
    TE -->|TE Counts| Summary
    Fusion -->|Fusion Sequences| Summary
    Variant -->|Somatic VCF| Summary

    Summary -->|Sample FASTAs| Sage
    MSRaw --> Sage
    Sage --> Filter
    Filter --> NetMHC
    Filter --> ExtData
    NetMHC --> Plots
    ExtData --> Plots
