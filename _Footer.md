To navigate to the desired directory, after I logged to my sphinx, I used this command:
```
/pickett_sphinx/teaching/EPP622_2024/test2/analysis/
```


To create my directory 
```
mkdir smenezes
cd smenezes
```

To create a link to my directory
```
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/
```

The first goal of this analysis is evaluate the quality control of the raw sequencing data, by trimming low-quality bases or adapter sequences from the reads. For this, were performed the following steps:

Create a subdirectory called 1_fastqc
```
mkdir 1_fastqc
cd 1_fastqc
```

Create a link to the 1_fastqc subdirectory

```
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/1_fastqc
```

For trimming:

First, was created a new directory:
```
mkdir 2_skewer
cd 2_skewer
```

Then, to trim all the files and evaluate the % of the retained reads was used Skewer, with the following command for a loop:

```
for f in *fastq

> do
> BASE=$( basename $f | sed 's/.fastq//g')
> echo $BASE
>
> /sphinx_local/software/skewer/skewer \
> SRR6922-t 2 -l 95 -Q 30 \
> SRR6922-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \
> SRR6922$f -o $BASE
> done
```

After trimmed, the quality of the files "-trimmed.fastq" were evaluated using fastqc:

For example, for the file SRR6922141:

```
spack load fastqc
fastqc SRR6922141_1-trimmed.fastq
```

The next step is the alignment of the cleaned reads to the Solenopsis invicta reference genome using the software BWA:

For this, was created a new dierctory:
```
mkdir 3_bwa
cd 3_bwa
```

To download the reference genome:
```
/pickett_sphinx/teaching/EPP622_2024/raw_data/genome
```

To index the reference genome:
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .
```

To link this directory to the file with the trimmed sequences:

For example, for the file SRR6922141:
```
cd ../
ln -s ../2_skewer/SRR6922141-trimmed.fastq .
```

To BWA analysis:
```
spack load bwa
bwa index solenopsis_invicta_genome.fa.gz
```
The output of the bwa analysis is a .SAM file, then samtools was used to convert it to a .BAM file

We used this following commands to perform these steps:

YOUR_READ_SET=SRR6922141 SRR6922185 SRR6922187 SRR6922236
```
for file in SRR6922141 SRR6922185 SRR6922187 SRR6922236
do

bwa mem -t 3 \
solenopsis_invicta_genome.fa.gz \
${file}_1-trimmed.fastq \
| samtools sort -@ 3 -m 4G -o ${file}_sorted.bam
done
```

To evaluate the statistical information of the .BAM files, we perform the following codes:
```

samtools flagstat SRR6922441_sorted.bam > SRR6922441_sorted.bam.stats
samtools flagstat SRR6922185_sorted.bam > SRR6922185_sorted.bam.stats
samtools flagstat SRR6922187_sorted.bam > SRR6922187_sorted.bam.stats
samtools flagstat SRR6922236_sorted.bam > SRR6922236_sorted.bam.stats
```

Then, the following command uas used to see the information from these .BAM stats files:
```

cat SRR6922141_sorted.bam.stats
cat SRR6922185_sorted.bam.stats
cat SRR6922187_sorted.bam.stats
cat SRR6922236_sorted.bam.stats
```

The information that was obtained for each sorted.bam.stats file is the following (described also in the question 4 of the Test):

1071469 + 0 in total (QC-passed reads + QC-failed reads)
1068311 + 0 primary
0 + 0 secondary
3158 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
1051908 + 0 mapped (98.17% : N/A)
1048750 + 0 primary mapped (98.17% : N/A)
0 + 0 paired in sequencing
0 + 0 read1
0 + 0 read2
0 + 0 properly paired (N/A : N/A)
0 + 0 with itself and mate mapped
0 + 0 singletons (N/A : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)

The next step was running GATK to analyse the .BAM files:

Create a directory
```
mkdir 4_GATK
cd 4_GATK
```
Then, I copied all the files we need to analyse in GATK:
```

ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/3_bwa/SRR6922141_sorted.RG.bam
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/3_bwa/SRR6922185_sorted.RG.bam
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/3_bwa/SRR6922187_sorted.RG.bam
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/3_bwa/SRR6922236_sorted.RG.bam
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/3_bwa/SRR6922141_sorted.RG.bam.bai
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/3_bwa/SRR6922185_sorted.RG.bam.bai
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/3_bwa/SRR6922187_sorted.RG.bam.bai
ln -s /pickett_sphinx/teaching/EPP622_2024/analysis/test2/smenezes/3_bwa/SRR6922236_sorted.RG.bam.bai
```
and the reference genome:
```

ln -s /pickett_sphinx/teaching/EPP622_2024/raw_data/genome/solenopsis_invicta_genome.fa.gz
```

To prepare the reference for GATK:
```
/pickett_shared/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R solenopsis_invicta_genome.fa.gz
samtools faidx solenopsis_invicta_genome.fa.gz
```

Now that we have all the files required, the following command was used for run GATK:
```

sh <gatk.sh>

YOUR_READ_SET=SRR6922141 SRR6922185 SRR6922187 SRR6922236

for file in SRR6922141 SRR6922185 SRR6922187 SRR6922236
do


	/pickett_shared/software/gatk-4.2.6.1/gatk \
	--java-options "-Xmx4G" \
	HaplotypeCaller \
	-R solenopsis_invicta_genome.fa.gz \
	-I ${file}_sorted.RG.bam \
	-O ${file}.g.vcf \
	-ERC GVCF
done
```
With these .vcf files we can see the # of SNPs and # of indels by using the following command:

In order to see the .vcf files we need to use bcftools, that we load using spack:
```
spack load bcftools
bcftools stats SRR6922141.vcf > SRR6922141.vcf.stats.txt
```

I did this for each file and I used the results in .stats.txt files to find the total number of SNPs and Indels (question 5) using nano:
```

nano SRR6922141.vcf.stats.txt
```

I also create the gvcf file using the following command:
```

/pickett_shared/software/gatk-4.2.6.1/gatk \
	--java-options "-Xmx4G" \
	HaplotypeCaller \
	-R solenopsis_invicta_genome.fa.gz \
	-I SRR6922141_sorted.RG.bam \
	-O SRR6922141.g.vcf \
	-ERC GVCF
```
I used this command for run each sample separately.

To see the results from g.vcf files:

```
bcftools stats SRR6922141.g.vcf > SRR6922141.g.vcf.stats.txt
```

Now I create a new directory to combine and recall SNPs across the whole group of samples:
```
mkdir 5_GATK_combined
cd 5_GATK_combined
```

Then I copied the required files to combine:
```

ln -s $(readlink -e ../4_gatk/solenopsis_invicta_genome.*) .

# create symlinks to the GVCFs
ln -s /pickett_sphinx/teaching/EPP622_2024/test2/analysis/smenezes/5_GATK_combined/*.g.vcf .
```

Now we can combine the files using the following commands:
```

echo '/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs -R solenopsis_invicta_genome.fa.gz \'

for f in *.g.vcf; do
	echo "--variant $f \\"
done

echo "-O solenopsis_combined.g.vcf"
```
Now we can calculate the genotypes from the combined GVCF file using GATK GenotypeGVCFs files
```

/pickett_shared/software/gatk-4.2.6.1/gatk \
	GenotypeGVCFs \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.g.vcf \
	-O solenopsis_combined.vcf
```

Then, we can use bcftools to see how many SNPs we got:
```

spack load bcftools

bcftools stats solenopsis_combined.vcf > solenopsis_combined.vcf.stats.txt

less solenopsis_combined.vcf.stats.txt
```

Now we can use GATK VariantFiltration to filter SNPs.

Create a new directory:
```

mkdir 6_filter
cd 6_filter
```
Copy the files that I need from the 5_GATK_combined:
```
ln -s $(readlink -e ../5_GATK_combined/solenopsis_invicta_genome*) .
ln -s $(readlink -e ../5_GATK_combined/solenopsis_combined.vcf*) .
```
Then, we need to filter with a very basic set of parameters in which the sites are over 20.0 quality, and have more than 5x depth. We'll compare the results to another set of filters later.
```

/pickett_shared/software/gatk-4.2.6.1/gatk \
	VariantFiltration \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.vcf \
	-O solenopsis_combined.Basicfilters.vcf \
	--filter-name "basic_filter" --filter-expression "QUAL > 20.0 && DP > 5"
```

Then, we will filter our data with the recommended SNP parameters:
```

/pickett_shared/software/gatk-4.2.6.1/gatk \
	VariantFiltration \
	-R solenopsis_invicta_genome.fa.gz  \
	-V solenopsis_combined.vcf \
	-O solenopsis_combined.GATKfilters.vcf \
	--filter-name "QD_filter" --filter-expression "QD < 2.0" \
	--filter-name "FS_filter" --filter-expression "FS > 60.0" \
	--filter-name "MQ_filter" --filter-expression "MQ < 40.0" \
	--filter-name "SOR_filter" --filter-expression "SOR > 4.0" \
	--filter-name "MQRankSum" --filter-expression "MQRankSum < -12.5" \
	--filter-name "ReadPosRankSum" --filter-expression "ReadPosRankSum < -8.0"
```

Then, the next step is visualizing Variants using Integrative Genome Viewer (IGV) at https://igv.org/.

We need the following files to run IGV analysis. Example for analysis the SRR6922141:

solenopsis_invicta_genome
solenopsis_invicta_genome.fa.fai
SRR6922141_sorted.RG.bam
SRR6922141_sorted.RG.bam.bai

Then, we need to provide the line and position for the SNPs and for Indels that you want to see in IGV. In this case, I provide the following information to analyse SRR6922141 (as an example):

SNP selected: NC_052664.1; Position: 479546
Indel selected: NW_024105389.1; Position: 1765



 
