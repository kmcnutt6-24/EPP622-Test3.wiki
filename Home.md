# Welcome to the EPP622-Test3 wiki!
# Set Up 
```
# Make new directories for test3, analyses, and raw data 
cd /lustre/isaac24/proj/UTK0505/kmcnutt6
mkdir mytest3 
cd mytest3 
mkdir analyses
mkdir raw 

# Copy raw data to the new raw directory 
cd raw 
cp -r /lustre/isaac24/proj/UTK0505/test3_option1/raw_hifi_reads/CherBrave3.fq.gz /lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/raw 

cp -r /lustre/isaac24/proj/UTK0505/test3_option1/genome_assembly/AppSpring* /lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/raw 

# Create conda environment and activate 
conda create -n svs fastplong minimap2 cutesv samtools
conda activate svs
```
Raw data has already been trimmed using fastplong 

# Step 1: Minimap2 and Generate Mapping Statistics using BAM
```
# Make minimap2 directory in mytest3/analyses
mkdir 01_minimap2
cd 01_minimap2

# Create slurm script 
nano minimap2.qsh

# Loop in minimap2.sh to run 
#!/bin/bash
#SBATCH --job-name=minimap2_WG
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=08:00:00
#SBATCH --mem=60G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=kmcnutt6@utk.edu

# Activate conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Set directories
WORK=/lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3
RAW=$WORK/raw
REF=$RAW/AppSpring_1.0.0_Hap1.Chr.fasta

# Move into Minimap2 output directory
cd $WORK/analyses/01_minimap2

# Input FASTQ file
FASTQ=$RAW/CherBrave3.fq.gz
SAMPLE="CherBrave3"

# Run Minimap2 against the whole-genome reference
minimap2 \
-a -x map-hifi \
-t 7 \
"$REF" \
"$FASTQ" \
| samtools sort -@ 7 -m 4G -O BAM \
-o "${SAMPLE}.bam"

# Index BAM file
samtools index "${SAMPLE}.bam"

# Generate alignment statistics
samtools stats "${SAMPLE}.bam" > "${SAMPLE}.stats.txt"

# Generate coverage statistics
samtools coverage "${SAMPLE}.bam" > "${SAMPLE}.coverage.txt"

# Run loop 
sbatch minimap2.qsh
```
Full Path to Bam File: /lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/01_minimap2
/lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/01_minimap2/CherBrave3.coverage.txt
/lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/01_minimap2/CherBrave3.stats.txt

# Step 2: Call Structural Variants on BAM Files with cuteSV 
```
# Improve conda environment 
conda activate svs
conda install bcftools survivor

# Make new directory for cutesv in /lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses
mkdir 02_cutesv
cd 02_cutesv 

# Create slurm script 
nano cutesv.qsh 

# In cutesv to run 
#!/bin/bash
#SBATCH --job-name=cutesv
#SBATCH --nodes=1
#SBATCH --cpus-per-task=8
#SBATCH -A ISAAC-UTK0505
#SBATCH --partition=campus
#SBATCH --qos=campus
#SBATCH --time=12:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=kmcnutt6@utk.edu

# Activate the conda environment
eval "$(conda shell.bash hook)"
conda activate svs

# Define input and output directories
BAM_DIR=/lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/01_minimap2
REF=/lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/raw/AppSpring_1.0.0_Hap1.Chr.fasta
OUT_DIR=/lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/02_cutesv

# Create output directory
mkdir -p "$OUT_DIR"

# Run cuteSV on each BAM file
for BAM in "$BAM_DIR"/*.bam
do
    SAMPLE="${BAM##*/}"
    SAMPLE="${SAMPLE%.bam}"

    # Create a separate working directory for each sample
    mkdir -p "$OUT_DIR/${SAMPLE}_workdir"

    cuteSV \
        "$BAM" \
        "$REF" \
        "$OUT_DIR/${SAMPLE}.vcf" \
        "$OUT_DIR/${SAMPLE}_workdir" \
        --max_cluster_bias_INS 1000 \
        --diff_ratio_merging_INS 0.9 \
        --max_cluster_bias_DEL 1000 \
        --diff_ratio_merging_DEL 0.5 \
        --genotype \
        --threads 8

done

# Run 
sbatch cutesv.qsh
```
Full Path to Files: /lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/02_cutesv

# Step 3: Generate Statistics on the VCP 
```
SURVIVOR stats CherBrave3.vcf -1 -1 -1 CherBrave3.vcf.stats.txt
```
Full Path to Files: /lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/02_cutesv/CherBrave3.vcf.stats.txt 

# Analysis/Reflection
Stats from bam file path: /lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/01_minimap2/CherBrave3.stats.txt 

Stats from vcf file path: /lustre/isaac24/proj/UTK0505/kmcnutt6/mytest3/analyses/02_cutesv/CherBrave3.vcf.stats.txt

Table chromosome 9 results to whole genome:
 
| Len | Del 9 | Del whole | Dup 9 | Dup whole | Inv 9 | Inv whole | INS 9 | INS whole | TRA 9 | TRA whole |UNK 9 | UNK whole |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0-50bp | 3892 | 14986 | 0 | 0 | 3 | 0 | 3836 | 12933 | 0 | 2828 | 0 | 0 |
| 50-100bp | / | / | 3110 | 9232 | 0 | 0 | 4 | 0 | 3030 | 8181 | 0 | 0 |
| 100-1000bp | / | / | 5529 | 9570 | 104 | 8 | 57 | 103 | 4115 | 8405 | 0 | 0 |
| 1000-10000bp | / | / | 2411 | 5589 | 338 | 79 | 73 | 97 | 2712 | 3731 | 0 | 0 |
| 10000+bp | / | / | 666 | 1779 | 87 | 87 | 67 | 134 | 61 | 144 | 0 | 0 |

Comparing the chromosome 9 and whole-genome results, the number of total SV calls increased from 30,095 in just chromosome 9 to 77,886 in the whole-genome. On chromosome 9 there were 3,892 deletions, 11,716 duplications, 532 inversions, 4,037 insertions, and 9,918 translocations. In the whole-genome there were 14,986 deletions, 26,170 duplications, 174 inversions, 13,267 insertions, and 23,289 translocations. One red flag I would is that there are more inversions on chromosome 9 then the whole-genome (532 vs 174), since the whole-genome is much larger it would make sense that there are more inversions, but I am observing the opposite. Reads from other chromosomes may incorrectly align to chromosome 9 when using a partial reference, resulting in more false-positive SV calls. A situation where only a partial reference might be available is when studying a new species that still has an incomplete genome. This could lead to incorrectly identified variants and drawing inaccurate conclusions. 
