Welcome to the Test-4-Documentation wiki!

### Test 4 Documentation

`cd /lustre/isaac/scratch/ngill1`

`mkdir lab_RNA_seq`

`cd lab_RNA_seq/`

`cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads .`

`cd ../`

`mkdir mouse_genome`

`cd mouse_genome/`

`cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/GCF_000001635.27_GRCm39/ .`

`cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/STAR_idx/ .`

`cd ../`

`mkdir star`

`mkdir salmon`

`cd star/`

`nano star_script.qsh`

`cd ../salmon/`

`nano salmon_script.qsh`

`cd ../star/`

`ln -s /lustre/isaac/scratch/ngill1/lab_RNA_seq/Trimmed_reads/*.fq .`

`ls *.fq > filenames.txt`

`/lustre/isaac/proj/UTK0208/rnaseq/software/gffread-0.12.7.Linux_x86_64/gffread -E ../mouse_genome/GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.gff -T -o GCF_000001635.27_GRCm39_genomic.gtf
`

`sbatch star_script.qsh`

```#!/bin/bash
#SBATCH -J star-mapTA
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=8G
#SBATCH --array=1-20
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=ngill1@vols.utk.edu

module load star

readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
echo "readonefile is $readonefile"

readtwofile=$(echo $readonefile | sed 's/_1.trimmed.paired.fq/_2.trimmed.paired.fq/')
echo "readtwofile is $readtwofile"

outprefix=$(echo $readonefile | sed 's/_1.trimmed.paired.fq//')
echo "outprefix is $outprefix"

time \
STAR \
--genomeDir /lustre/isaac/scratch/ngill1/mouse_genome/STAR_idx \
--runThreadN 8 \
--readFilesIn $readonefile $readtwofile \
--outFileNamePrefix $outprefix \
--outSAMtype BAM SortedByCoordinate \
--quantMode TranscriptomeSAM GeneCounts \
--sjdbGTFfile /lustre/isaac/scratch/ngill1/star/GCF_000001635.27_GRCm39_genomic.gtf
```




`cd ../mouse_genome/`

#from my computer to ISAAC#
`scp GCF_000001635.27_GRCm39_rna.fna ngill1@dtn1.isaac.utk.edu:/lustre/isaac/scratch/ngill1/mouse_genome`

`cat GCF_000001635.27_GRCm39_rna.fna GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.fna > GCF_000001635.27_GRCm39.DECOY.fna`

`grep "^>" GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.fna | cut -d " " -f 1 > name.DECOY.txt`

`sed -i.bak -e 's/>//g' name.DECOY.txt`

`nano salmon_index.qsh`

```#!/bin/bash
#SBATCH -J index
#SBATCH --nodes=1
#SBATCH --ntasks=2
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 01:00:00
#SBATCH --mem-per-cpu=32G

time /lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
        index \
        -t GCF_000001635.27_GRCm39.DECOY.fna \
        -i salmon_transcripts_index \
        --decoys name.DECOY.txt \
        -k 31
```
`sbatch salmon_index.qsh`

`cd ../salmon/`

`cp ../star/filenames.txt .`

`ln -s /lustre/isaac/scratch/ngill1/lab_RNA_seq/Trimmed_reads/*.fq .`

`nano salmon_script.qsh`

```#!/bin/bash
#SBATCH -J salmonTA
#SBATCH --nodes=1
#SBATCH --ntasks=8
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 02:00:00
#SBATCH --mem-per-cpu=16G
#SBATCH --array=1-20

readonefile=$(sed -n -e "${SLURM_ARRAY_TASK_ID} p" filenames.txt)
echo "readonefile is $readonefile"
readtwofile=$(echo $readonefile | sed 's/_1.trimmed.paired.fq/_2.trimmed.paired.fq/')
echo "readtwofile is $readtwofile"
quantdir=$(echo $readonefile | sed 's/_1.trimmed.paired.fq/_quant/')
echo "quantdir is $quantdir"

time \
/lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
quant \
-i /lustre/isaac/scratch/ngill1/mouse_genome/salmon_transcripts_index \
-l IU \
-1 $readonefile \
-2 $readtwofile \
--validateMappings \
-o $quantdir \
--threads 8
```

   
