# Welcome to the FragNFlow wiki!

On this page he users can find a minimal working example of a dataset analysed by the Frag'n'Flow pipeline.\

_For installation and full documentation, see the README file of this repository!_

## 1. Data Access
**Data**: Label-free quantification (LFQ) based DDA proteomics data of Fragile X Syndrome (FXS) patients ([Utami _et al._ 2020](https://doi.org/10.1016/j.biopsych.2020.05.005)).\
**PRIDE access**: [PXD011630](https://www.ebi.ac.uk/pride/archive/projects/PXD011630) 

Download and save the raw files into a project folder (4 FXS - 4 Control samples)

## 2. Analysis
After data download users can start Frag'n'Flow in multiple ways:\
**A. **
Run Without Config File
```nextflow run ronalabrcns/FragNFlow \
--input_folder "./data" \
--workflow "LFQ-MBR" \
--mode "DDA" \
--fasta_file "UP000005640" \
--ram 8 \
--threads 4```

B.
Run with config file:



Standalone MS Conversion
nextflow run ronalabrcns/FragNFlow \
    --input_folder "./data" \
    --disable_fragpipe true \
    --disable_fp_analyst true

