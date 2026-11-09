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

# Step 1 Minimap2 
```
