The assembly was performed on the paired-end HiSeq reads.

# Running ALLPATHS-LG
where -N is number of read pairs, calculated as: (25*$est_genome_size/76)/2

## Generate a jumping library of 1000 bp

`/geomicro/data4/duhaimem/bin/lh3-wgsim-a12da33/wgsim -e 0 -d 1000 -s 100 -N 650000 -1 76 -2 76 -r 0 -R 0 -X 0 13-15.pairs.clip3.33.fa 1000.read1.fastq  1000.read2.fastq`

### Interleave reads of jumping library
`/geomicro/data4/duhaimem/src/velvet_1.2.05/shuffleSequences_fastq.pl 1000.read1.fastq  1000.read2.fastq 1000.fastq`

### Prepare input files for AllPaths-LG
Create a file 'in_groups.csv' for each assembly in the directory the assembly is done in.
> group_name, library_name, file_name
std,STD_1,/geomicro/data4/duhaimem/Helgoland_phg/host_gnm/assemble/shuff_orph/APLG/13-15/13-15.pairs.clip3.fastq
pe,FAKE,/geomicro/data4/duhaimem/Helgoland_phg/host_gnm/assemble/shuff_orph/APLG/13-15/1000.fastq

Create a file 'in_libs.csv' for each assembly in the directory the assembly is done in.
> library_name, project_name, organism_name, type, paired, frag_size, frag_stddev, insert_size, insert_stddev, read_orientation, genomic_start, genomic_end
STD_1,awesome,13-15,fragment,1,260,50,,,inward,0,0
FAKE,awesome,13-15,jumping,1,,,1000,100,inward,0,0

Run '[PrepareAllPathsInputs.pl](https://github.com/ecogenomix/PSAHostGnms/blob/master/PrepareAllPathsInputs.pl)' (copyright [Broad Institute](https://www.broadinstitute.org)).

`perl /geomicro/data1/COMMON/src/install/allpathslg/42179/bin/PrepareAllPathsInputs.pl  DATA_DIR=/geomicro/data4/duhaimem/Helgoland_phg/host_gnm/assemble/shuff_orph/APLG/13-15/DATA PICARD_TOOLS_DIR=/geomicro/data4/duhaimem/bin/picard-tools-1.72 PHRED_64=1 PLOIDY=1 JUMP_COVERAGE=25 FRAG_COVERAGE=125 GENOME_SIZE=4000000`

### Run AllPaths-LG
`RunAllPathsLG PRE=/geomicro/data4/duhaimem/Helgoland_phg/host_gnm/assemble/shuff_orph/APLG REFERENCE_NAME=13-15 DATA_SUBDIR=DATA RUN=RUN1 TARGETS=standard VAPI_WARN_ONLY=True OVERWRITE=True`


A larger insert jumping library of 3 kb was also tested, but performed less well.

`/geomicro/data4/duhaimem/bin/lh3-wgsim-a12da33/wgsim -e 0 -d 3000 -s 600 -N 650000 -1 76 -2 76 -r 0 -R 0 -X 0 13-15.pairs.clip3.33.fa 3000.read1.fastq  3000.read2.fastq`

`/geomicro/data4/duhaimem/src/velvet_1.2.05/shuffleSequences_fastq.pl 3000.read1.fastq  3000.read2.fastq 3000.fastq`

`perl /geomicro/data1/COMMON/src/install/allpathslg/42179/bin/PrepareAllPathsInputs.pl  DATA_DIR=/geomicro/data4/duhaimem/Helgoland_phg/host_gnm/assemble/shuff_orph/APLG/13-15_3kb/DATA PICARD_TOOLS_DIR=/geomicro/data4/duhaimem/bin/picard-tools-1.72 PHRED_64=1 PLOIDY=1 JUMP_COVERAGE=25 FRAG_COVERAGE=125 GENOME_SIZE=4000000`

`RunAllPathsLG PRE=/geomicro/data4/duhaimem/Helgoland_phg/host_gnm/assemble/shuff_orph/APLG REFERENCE_NAME=13-15_3kb DATA_SUBDIR=DATA RUN=RUN1 TARGETS=standard VAPI_WARN_ONLY=True OVERWRITE=True`