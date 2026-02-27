1. Copy Illumina Data
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/SRR SRR29286067_1.fastq /scratch/kd74605/ROse_cherokee
```
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data/SRR SRR29286067_2.fastq /scratch/kd74605/ROse_cherokee

```
2. Run Jellyfish command in sbatch form. Make nano file and type the script.

```
#!/bin/bash
#SBATCH --job-name=j_Jellyfish+
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=kd74605@uga.edu
#SBATCH --nodes=4
#SBATCH --ntasks=5
#SBATCH --mem=10gb
#SBATCH --time=08:00:00
#SBATCH --output=Jellyfish+.%j.out
#SBATCH --error=Jellyfish+.%j.err

cd /scratch/kd74605/ROse_cherokee

ml Jellyfish/2.3.1-GCC-13.3.0
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads.jf
jellyfish histo reads.jf > reads.histo
```
3. Transfer the reads.histo file to local computer with scp command and than upload the file on Genomescope. The results I got are here
http://genomescope.org/analysis.php?code=akkrNM3jWhcG6otGi43h
