## 1. Loaded blast and diamond module and created database for Zebra protein sequence separately for both Blast and Diamond programs using:

`module load DIAMOND`
`diamond makedb --in zebrafish.1.protein.faa --db protein_db
`

## 2. Ran shell script for Blast and Diamond program using: 

` #!/bin/bash`

`#SBATCH --job-name=blastzebra`

`#SBATCH --partition=batch`

`#SBATCH --mail-type=ALL`

`#SBATCH --mail-user=username@uga.edu`

`#SBATCH --ntasks=1`

`#SBATCH --cpus-per-task=8`

`#SBATCH --mem=10G`

`#SBATCH --time=08:00:00`

`#SBATCH --output=blastp.%j.out`

`#SBATCH --error=blastp.%j.err`

`cd /scratch/rk55955/workDir`

`module purge`

`module load BLAST+/2.14.1-gompi-2023a`

`DB=" /scratch/rk55955/workDir/protein_db"      # <- the DB prefix you cr>`

`QUERY="mgProteome.fasta"`

`OUT="results_blastp.txt"`

`blastp -query "$QUERY" -db "$DB" \`

`  -out "$OUT" \
  -evalue 1e-10 \
  -num_threads "$SLURM_CPUS_PER_TASK" \
  -outfmt 0`

## 3. Ran the job using sbatch and got results out.

## 4. I would have loaded the actual final result file but I was able to download the file to my local computer. I tried several times but I want to discuss that with you in class. But I am attaching some screenshots of the finals results that I got from BLAST and DIAMOND programs: 

### Result of BLAST:
<img width="1139" height="820" alt="Screenshot 2026-02-12 233446" src="https://github.com/user-attachments/assets/dca846eb-57e2-4996-a0f6-afae80c2209d" />
<img width="1191" height="1050" alt="Screenshot 2026-02-12 233459" src="https://github.com/user-attachments/assets/26b222ff-04ed-4b3a-
<img width="1244" height="1043" alt="Screenshot 2026-02-12 235405" src="https://github.com/user-attachments/assets/6f84825e-a24b-44e2-b90c-6fc42eb55fc3" />
<img width="887" height="343" alt="Screenshot 2026-02-12 235917" src="https://github.com/user-attachments/assets/92d37b30-c658-4d2c-b668-9dab9750e5b2" />

### Results of Diamond program: 

<img width="1318" height="1077" alt="Screenshot 2026-02-12 235335" src="https://github.com/user-attachments/assets/e80eefe8-612d-40ad-860a-2ad0ff612f20" />
<img width="1177" height="1056" alt="Screenshot 2026-02-12 233550" src="https://github.com/user-attachments/assets/c2f3d763-433c-4101-ba2b-dcacfc10decf" />
<img width="708" height="385" alt="Screenshot 2026-02-12 235604" src="https://github.com/user-attachments/assets/d5eabd50-457a-4874-80b3-5af79a9eefac" />

## 5. Key difference between BLAST and DIAMOND:
(a) BLAST gave the top hits for each protein sequence along with the list of all other hits whereas DIAMOND program just listed all the hits that it could get.

(b) The major difference between these program was the running time, CPU efficiency and memory used. Diamond was able to complete the same job a lot faster and with more CPU efficiency compared to BLAST program but used more memory.