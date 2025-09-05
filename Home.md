Welcome to the FragNFlow wiki!
Frag'N'Flow Wiki



For detailed features, see the README

Installation

Install Nextflow

curl -s https://get.nextflow.io | bash
mkdir -p $HOME/.local/bin/
mv nextflow $HOME/.local/bin/
export PATH="$PATH:$HOME/.local/bin"


Verify installation

nextflow -version


 Run Without Config File
nextflow run ronalabrcns/FragNFlow \
    --input_folder "./data" \
    --workflow "LFQ-MBR" \
    --mode "DDA" \
    --fasta_file "UP000005640" \
    --ram 8 \
    --threads 4

 Standalone MS Conversion
nextflow run ronalabrcns/FragNFlow \
    --input_folder "./data" \
    --disable_fragpipe true \
    --disable_fp_analyst true

