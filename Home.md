# Test 4 Documentation

## Set Up 

I ssh into ISAAC and move into my directory
```
cd /lustre/isaac/scratch/ngill1
```
In my directory `ngill1/`, I created a directory to hold the RNAseq data files and moved into the directory
```
mkdir lab_RNA_seq
cd lab_RNA_seq/
```
I then copied the RNAseq files from my lab mate's directory in ISAAC into the `lab_RNA_seq/` directory
```
cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads .
```
```
cd ../`
```
Moving back into `ngill1/`, I made a directory to hold the mouse genome that I will be mapping to
```
mkdir mouse_genome
cd mouse_genome/
```
Again from my lab mate's directory in ISAAC, I copied the original mouse genome directory and the genome indexed for Star directory
```
cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/GCF_000001635.27_GRCm39/ .
cp -r /lustre/isaac/scratch/aelshaar/RNA_seq_DrB_novogene/analysis/2_trimmomatic/Trimmed_reads/STAR_idx/ .
```
```
cd ../
```
Back in `ngill1/` directory, I went ahead and created a directory for each mapping
```
mkdir star
mkdir salmon
```
## Converting Genome from GFF to GTF and Mapping with Star
```
cd star/
```
In `star/` directory, I symbolically linked the 20 fastq files and listed the 20 names into `filenames.txt`
```
ln -s /lustre/isaac/scratch/ngill1/lab_RNA_seq/Trimmed_reads/*.fq .
ls *.fq > filenames.txt
```
Since I needed to provide the number of reads mapped to each gene in the results, I converted the genome from a GFF to a GTF file so that I could use the `--sjdbGTFfile` parameter when mapping to output a file containing the reads per gene
```
/lustre/isaac/proj/UTK0208/rnaseq/software/gffread-0.12.7.Linux_x86_64/gffread -E ../mouse_genome/GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.gff -T -o GCF_000001635.27_GRCm39_genomic.gtf
```
With everything in place, I wrote a script for Star mapping in nano as a .qsh file
```
nano star_script.qsh
```
The script below is for paired-end read mapping and counting because we have 20 reads total and 10 pairs
```
#!/bin/bash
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
`sbatch` was used to submit the job and execute the script

```
sbatch star_script.qsh
```
Mapping results listed in the Excel file came from `*Log.final.out` (* denoting the sample i.e., B_AI56, B_C12, SQ_AI1, etc.) file according to the sample. The file was opened using nano
```
nano *Log.final.out
```
To find the reads per gene results for STAR, I used `egrep` to pull out all columns at once from the `*ReadsPerGene.out.tab` (* denoting the sample i.e., B_AI56, B_C12, SQ_AI1, etc.) file according to each sample. The column after the gene name (i.e., second column) provided the number of reads mapped to each gene
```
egrep 'Wnt4|Ctnnb1|Pkm|Fasn' *ReadsPerGene.out.tab
```

## Indexing genome for Salmon and mapping with Salmon
```
cd ../mouse_genome/
```
I downloaded the transcriptome file from NCBI to my own computer, then secure copied the file into the `mouse_genome/` directory. This step is necessary because I needed to index the genome for Salmon. The genome I used for Star had already been indexed for Star.
```
scp GCF_000001635.27_GRCm39_rna.fna ngill1@dtn1.isaac.utk.edu:/lustre/isaac/scratch/ngill1/mouse_genome
```
I then concatenated the genome to the end of the transcriptome
```
cat GCF_000001635.27_GRCm39_rna.fna GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.fna > GCF_000001635.27_GRCm39.DECOY.fna
```
I moved all the chromosome names into `name.DECOY.txt`
```
grep "^>" GCF_000001635.27_GRCm39/GCF_000001635.27_GRCm39_genomic.fna | cut -d " " -f 1 > name.DECOY.txt
sed -i.bak -e 's/>//g' name.DECOY.txt
```
To index the genome for Salmon, I wrote `salmon_index.qsh`
```
nano salmon_index.qsh
```
```
#!/bin/bash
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
I used sbatch to submit the job and execute the script
```
sbatch salmon_index.qsh`
```
I moved back to my `salmon/` directory to map the indexed genome with Salmon
```
cd ../salmon/
```
To map with Salmon, I needed the `filenames.txt` and the RNAseq reads, so I copied over the `filenames.txt` file and created a symbolic link to the reads
```
cp ../star/filenames.txt .
ln -s /lustre/isaac/scratch/ngill1/lab_RNA_seq/Trimmed_reads/*.fq .
```
I wrote a script to map the reads to the genome using Salmon
```
nano salmon_script.qsh
```
```
#!/bin/bash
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
I used sbatch to submit the job and execute the script
```
sbatch salmon_script.qsh
```
Mapping results came from the `salmon_quant.log` file within each sample's `*_quant` (* denoting the sample i.e., B_AI56, B_C12, SQ_AI1, etc.) directory and were recorded in the results Excel spreadsheet.
```
cd *_quant/logs/
nano salmon_quant.log
```
To pull out the number of reads per transcript, `egrep` was used with the specific gene identifier (i.e. NM_009523.2, NM_007614.3, etc.) with the `quant.sf` file also within the `logs/` directory. The last column returned from `egrep` was used as the number of reads per transcript and recorded in my results Excel spreadsheet. 
```
egrep 'NM_009523.2|NM_007614.3|NM_001253883.2|NM_011099.4|NM_007988.3|XM_030245556.1' quant.sf
```