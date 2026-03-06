## 1. Made a seperate folder for Genome assembly analysis using H-C data with this command:
` mkdir 02_Hifiasm   `

## 2. Soft linked all the datasets in the folder using: 
` ln -s /scratch/rk55955/Rose_Genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_1.fastq .
  ln -s /scratch/rk55955/Rose_Genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_2.fastq .
  ln -s /scratch/rk55955/Rose_Genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq  `

## 3. Created a nano script for running Hifiasm with Hi-C dataset using this script:
`#!/bin/bash`

`#SBATCH --job-name=With_Hi-C_data.sh`

`#SBATCH --partition=batch`

`#SBATCH --mail-type=ALL`

`#SBATCH --mail-user=username@uga.edu`

`#SBATCH --ntasks=1`

`#SBATCH --cpus-per-task=8`

`#SBATCH --mem=32G`

`#SBATCH --time=08:00:00`

`#SBATCH --output=With_Hi-C_data.%j.out`

`#SBATCH --error=blastp.%j.err`

`cd /scratch/rk55955/Rose_Genome_assembly/Analysis/02_Hifiasm`

`ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_Hi-C --hg-size 50m --h1 subset_SRR29288224_1.fastq --h2 subset_SRR29288224_2.fastq subset_SRR29286022.fastq
`


## 4. Converted .gfa files to .fasta files using : 
`awk '/^S/{print ">"$2;print $3}' Hifiasm_output_Hi-C.hic.p_ctg.gfa > Hifiasm_output_Hi-C.hic.p_ctg.fasta
`

## 5. Created a nano script for running genome assemble statistics using script:

`#!/bin/bash`

`#SBATCH --job-name=With_Hi-C_data.sh`

`#SBATCH --partition=batch`

`#SBATCH --mail-type=ALL`

`#SBATCH --mail-user=username@uga.edu`

`#SBATCH --ntasks=1`

`#SBATCH --cpus-per-task=8`

`#SBATCH --mem=32G`

`#SBATCH --time=08:00:00`

`#SBATCH --output=With_Hi-C_data.%j.out`

`#SBATCH --error=blastp.%j.err`

`cd /scratch/rk55955/Rose_Genome_assembly/Analysis/02_Hifiasm`

`ml BBMap/39.19-GCC-13.3.0`

`stats.sh Hifiasm_output_Hi-C.hic.p_ctg.fasta > Hifiasm_output_Hi-C.hic.p_ctg.stats.txt`

## 6.Got the results out for both With Hi-C data and Without Hi-C data: 

### Results for Assembly statistics without using Hi-C data:
<img width="945" height="500" alt="Screenshot 2026-03-04 220407" src="https://github.com/user-attachments/assets/01832a1b-d40b-4dfa-9eb1-8ee0256a0eec" />

### Results for Assembly statistics using Hi-C data:
<img width="905" height="557" alt="Screenshot 2026-03-06 120448" src="https://github.com/user-attachments/assets/25af9e4c-356d-4917-8cd7-f57084974d6d" />
