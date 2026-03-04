## 1. Load module SRAToolkit using:

## 2. Ran FastQC for first file using nano script: 

` #!/bin/bash
#SBATCH --job-name=FastQC1
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=username@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=FastQC1.%j.out
#SBATCH --error=BLAST+.%j.err ` 

``cd /scratch/rk55955/workDir/SRR7774156``

``module load FastQC/0.12.1-Java-11
fastqc –o results SRR7774156_1.fastq``


## 3.Run FastQC on seconf SRR fastaq file as well using the same code.

## 4. Downloaded the files to the local computer using:
``scp rk55955@txfer.gacrc.uga.edu:/scratch/rk55955/workDir/SRR7774156/SRR7774156_2_fastqc.html .``

Downloaded files: 
[SRR7774156_1_fastqc.html](https://github.com/user-attachments/files/25746790/SRR7774156_1_fastqc.html)   [SRR7774156_2_fastqc.html](https://github.com/user-attachments/files/25746795/SRR7774156_2_fastqc.html)
