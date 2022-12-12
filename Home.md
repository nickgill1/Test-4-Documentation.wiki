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

`ln -s ../lab_RNA_seq/Trimmed_reads/`

`cd Trimmed_reads/`

`ls *.fq > filenames.txt`

`cd ../`

`cp Trimmed_reads/filenames.txt .`

`ln -s /lustre/isaac/scratch/ngill1/lab_RNA_seq/Trimmed_reads/*.fq .`

`sbatch star_script.qsh`


