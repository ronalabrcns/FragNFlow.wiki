<img width="200" alt="2025-09-14 22_04_01-FragFlow-subway-02_PNG" src="https://github.com/user-attachments/assets/6f7c9270-a433-4177-855e-742fb15a6004" />

# Welcome to the FragNFlow wiki! 

On this page he users can find a minimal working example of a dataset analysed by the Frag'n'Flow pipeline.

> _For installation and full documentation, see the [README](https://github.com/ronalabrcns/FragNFlow) file of this repository!_



## 1. Data Access
**Data**: Label-free quantification (LFQ) based DDA proteomics data of Fragile X Syndrome (FXS) patients ([Utami _et al._ 2020](https://doi.org/10.1016/j.biopsych.2020.05.005)).\
**PRIDE access**: [PXD011630](https://www.ebi.ac.uk/pride/archive/projects/PXD011630) 

For the analysis of the differential protein expression changes between FXS and Healthy samples, we will use the following files:
```
20180129_QE9_nLC14_NHS_SA_50cm_Neuro_FXS_1.raw
20180129_QE9_nLC14_NHS_SA_50cm_Neuro_FXS_2.raw
20180129_QE9_nLC14_NHS_SA_50cm_Neuro_FXS_3.raw
20180129_QE9_nLC14_NHS_SA_50cm_Neuro_FXS_4.raw
20180129_QE9_nLC14_NHS_SA_50cm_Neuron_Con_1.raw
20180129_QE9_nLC14_NHS_SA_50cm_Neuron_Con_2.raw
20180129_QE9_nLC14_NHS_SA_50cm_Neuron_Con_3.raw
20180129_QE9_nLC14_NHS_SA_50cm_Neuron_Con_4.raw
```

Download and save the raw files into a project folder (4 FXS - 4 Control samples). 
> Please always follow the [naming convensions](https://github.com/ronalabrcns/FragNFlow?tab=readme-ov-file#1-preparing-input-files) for each project.

## 3. Reference proteome
In Frag'n'Flow, users can provide reference path to the downloaded *fasta* files OR provide the UniProt accession number for automatic download. After that the pipeline recongizes if decoy sequences and common contaminants are added or not and adds to the database if necessary. Here we are using the human reference proteome [UP000005640](https://www.uniprot.org/proteomes/UP000005640).

## 3. Generate *config* file
Before starting the analysis, a custom config file has to be prepared. Generate a *.config extension file and provide the minimal required parameters, as so:
*my_config_file.config*
```
params.config_tools = true                                             # this is used to download licensed tools (MSFragger, IonQuant, diaTracer)
params.disable_msconvert = true                                        # In FragPipe we can use .raw files, so ignore data conversion to mzML
params.disable_fragpipe = false                                        # Use FragPipe to analyse raw files
params.disable_fp_analyst = false                                      # Generate automatic statistical report of the differential expressions

params.input_folder = '/path/to/my/input/folder'                      
params.workflow = 'LFQ-MBR'                                            # The FragPipe workflow name used
params.mode = 'DDA'                                                    # Analysis mode (DDA, DIA, or TMT)
params.fasta_file = '/path/to/my/fasta/human.fasta'                    # Path to .fasta OR UniProt id
params.ram = 16                                                        # RAM for FragPipe
params.threads = 16                                                    # Parallel jobs for FragPipe

#SLURM settings
process {
  withName:FRAGPIPE {
    executor = 'slurm'
    memory = 32.GB
    cpus = 16
  }
}
```
## 4. Run Frag'n'Flow pipeline
```
run ronalabrcns/FragNFlow -c my_config_file.config
```

## 5. Licensed tool download authentication
At first run, the Licensed Tools are downloaded from FragPipe's official server. For the users must provide their details and explicitly accept the LICENSE terms used by FragPipe.\
<img width="500" alt="2025-09-14 20_56_44-response_to_reviewers_03_BLURRED" src="https://github.com/user-attachments/assets/20c1fb22-e4b4-416f-881e-0d5d9d06e111" />

This will send a 2FA code to the provided email address. Copy and paste it into the terminal (blind typing).\
<img width="275" alt="2025-09-14 21_04_03-Email - Szepesi-Nagy Istvan - Outlook_code" src="https://github.com/user-attachments/assets/7e79a193-434e-48f9-adab-60d7135a0d81" />

## 6. Pipeline running
During the analysis, Frag'n'Flow will generate all necessary input files for FragPipe to start. During the analysis, or upon failiure, users can check the corresponding log files for each of the processes.

<img width="500"  alt="2025-09-14 20_55_51-response_to_reviewers_03 - Word" src="https://github.com/user-attachments/assets/6b281c81-625b-4729-a098-e7636dc92b4b" />

E.g. To follow the processes, meta files and logs, enter the folder _work/25/88d1e6*_ for the FragPipe analysis.

Folder structure of a typical Nextflow project:
```
my_project/
├── my_config_file.config
├── input_data/
│ └── *.raw files
├── work/
│ ├── 24/
│ ├── ea/
│ ├── 12/
│ └── 39/
│ └── 123456hexafeab/
│ └── .command.log 🟢
├── data/
│ ├── database/
│ ├── manifest/
│ └── workflow/
└── output/
├── fragpipe/
└── fp_analyst/
```

## 7. Examine results

<img width="450" alt="2025-09-14 21_34_52-response_to_reviewers_03 - Worddone" src="https://github.com/user-attachments/assets/c9e6d2c1-81a3-4172-bdec-59b2aae98b7f" />

If all processes finished sucessfully, we can look at the output folder to see: (A) The analysed result files from FragPipe and (B) The differential expression data and report

<img width="500" alt="2025-09-14 22_22_19-FragPipe-Analyst Report" src="https://github.com/user-attachments/assets/0fbab3d1-799b-4a4e-8f46-37dccae9db30" />\

<img width="500" alt="2025-09-14 22_22_38-FragPipe-Analyst Report" src="https://github.com/user-attachments/assets/5aad20d5-4ef6-4600-96c6-9354a32b29d1" />

The fp_analyst output folder contains a generated _pdf_ report with the results and plots from FragPipe-Analyst, and an _output.csv_ file containing the resulting table of the differential protein expression analysis. These can be further analysed and visualized with the users favourite statistical package.

> For further details, please follow the Frag'n'Flow documentation page. Also, the [Nextflow](https://www.nextflow.io/docs/latest/index.html) tutorial site and [FragPipe](https://fragpipe.nesvilab.org/docs/tutorial_fragpipe.html)'s detailed documentation can greatly help with any upcomming issues.