EPP622 SNP Calling - Exam 2

Your Name: Rachel Salani

Server: sphinx

Repository URL: -

## Setup

Create exam directory and copy raw data files:

```
mkdir exam2
cd exam2/
mkdir analyses
mkdir rawdata
cd rawdata

#copy raw data files
cp -r /lustre/isaac24/proj/UTK0505/test2/* .

cd ../

#activate conda
conda activate snps

```

## Step 1: Quality Control (FastQC + MultiQC)

### Commands


```
cd analyses
mkdir fastqc1
cd fastqc1

#symboloically link reads files
ln -s ../../rawdata/reads/

#make bash script
nano forloop.sh
	

**for file in reads/*.fastq.gz**
**do**
    **fastqc -t 2 $file**
**done**

#run the script
Bash forloop.sh

#this runs for a while then outputs a bunch of fastq files!

#run multiqc report
Multiqc .

```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers...

```
#i made a bash script for this 
nano multiqc_analysis.sh

**for f in reads/*.fastq.gz; do**
  **echo -ne "$f\t"**
  **zcat "$f" | awk 'NR%4==2{r++; b+=length()} END{printf "%d\t%d\t%.1f\n",$**
**done | column -t**

bash multiqc_analysis.sh
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/rsalani/exam2/analyses/fastqc1/multiqc_report.html`

One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | \- | \- | \- |
| B | \- | \- | \- |
| C | \- | \- | \- |
| D | \- | \- | \- |

## Step 2: Read Trimming and Filtering (fastp)

WARNING: Because these reads are simulated, fastp fails to identify that they need poly-G tail trimming. Turn that on with a flag.

ADVICE: Its easier to compare the reads pre and post trimming if you run multiqc on the results of fastqc of the trimmed files (and do not use the .json files from fastp).

### Commands

Comments 

```
commands
```

MultiQC gives a rounded number for total reads and does not report total bases per sample. To find out those numbers use this:

```
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `_______`

For each sample, report R1 + R2. Use the reference genome size above to calculate coverage.

| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | \- | \- | \- | \- |
| B | \- | \- | \- | \- |
| C | \- | \- | \- | \- |
| D | \- | \- | \- | \- |

## Step 3: Alignment (bwa-mem2 + samtools)

### Commands
Comments 

```
commands
```


### Results

MultiQC report path and name: `_______`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | \- | \- | \- |
| B | \- | \- | \- |
| C | \- | \- | \- |
| D | \- | \- | \- |

## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Comments 

```
commands
```

### Results

bcftools stats report path and name: `_______`

## Step 5: Filtering (bcftools filter)

### Commands

I am going to try a gentle filtering and more stingent filtering. (WARNING: These are different filters than what we have seen in class.)

Gentle: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

Stringent: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40

```bash
#filtering gentle
#filtering stringent
```

```bash
# bcftools stats on gentle
# bcftools stats on stringent
```

### Results

bcftools stats report path and name for gentle filtering: `_______`

bcftools stats report path and name: for stringent filtering: `_______`

| VCF | number of SNPs |
| --- | --- |
| raw | \- |
| gentle | \- |
| stringent | \- |

## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

Example of how to run evaluate_snps_v4.py:

```bash
python3 evaluate_snps_v4.py \
    --truth truth_snps.vcf --calls <yourvcffile> \
    --all-samples --tag strict --outdir outdir
```

```
code
```

## Directory structure

From `exam2` that holds all my analysis, here is the directory structure):

```
.
├── analyses
│   ├── bwamem2_3
│   │   ├── did_bwamem_work.sh
│   │   ├── loop_for_bwamems.sh
│   │   ├── multiqc_data
│   │   │   ├── llms-full.txt
│   │   │   ├── multiqc_citations.txt
│   │   │   ├── multiqc_data.json
│   │   │   ├── multiqc_general_stats.txt
│   │   │   ├── multiqc.log
│   │   │   ├── multiqc.parquet
│   │   │   ├── multiqc_samtools_coverage.txt
│   │   │   ├── multiqc_samtools_flagstat.txt
│   │   │   ├── multiqc_samtools_stats.txt
│   │   │   ├── multiqc_software_versions.txt
│   │   │   ├── multiqc_sources.txt
│   │   │   ├── samtools_alignment_plot.txt
│   │   │   ├── samtools-coverage_Bases.txt
│   │   │   ├── samtools-coverage_BQ.txt
│   │   │   ├── samtools-coverage_Coverage.txt
│   │   │   ├── samtools-coverage_Mean_depth.txt
│   │   │   ├── samtools-coverage_MQ.txt
│   │   │   ├── samtools-coverage_Reads.txt
│   │   │   ├── samtools-coverage-table.txt
│   │   │   ├── samtools-flagstat-pct-table.txt
│   │   │   ├── samtools-flagstat-table.txt
│   │   │   ├── samtools_insert_size.txt
│   │   │   └── samtools-stats-dp.txt
│   │   ├── multiqc_report_for_bwamem.html
│   │   ├── sacCer3.fa
│   │   ├── sacCer3.fa.0123
│   │   ├── sacCer3.fa.amb
│   │   ├── sacCer3.fa.ann
│   │   ├── sacCer3.fa.bwt.2bit.64
│   │   ├── sacCer3.fa.fai
│   │   ├── sacCer3.fa.pac
│   │   ├── Sample_A.coverage.txt
│   │   ├── Sample_A.flagstat.txt
│   │   ├── Sample_A_R1.trimmed.fastq.gz -> ../fastp2_withWARNING/Sample_A_R1.trimmed.fastq.gz
│   │   ├── Sample_A_R2.trimmed.fastq.gz -> ../fastp2_withWARNING/Sample_A_R2.trimmed.fastq.gz
│   │   ├── Sample_A.sorted.bam
│   │   ├── Sample_A.sorted.bam.bai
│   │   ├── Sample_A.stats.txt
│   │   ├── Sample_B.coverage.txt
│   │   ├── Sample_B.flagstat.txt
│   │   ├── Sample_B_R1.trimmed.fastq.gz -> ../fastp2_withWARNING/Sample_B_R1.trimmed.fastq.gz
│   │   ├── Sample_B_R2.trimmed.fastq.gz -> ../fastp2_withWARNING/Sample_B_R2.trimmed.fastq.gz
│   │   ├── Sample_B.sorted.bam
│   │   ├── Sample_B.sorted.bam.bai
│   │   ├── Sample_B.stats.txt
│   │   ├── Sample_C.coverage.txt
│   │   ├── Sample_C.flagstat.txt
│   │   ├── Sample_C_R1.trimmed.fastq.gz -> ../fastp2_withWARNING/Sample_C_R1.trimmed.fastq.gz
│   │   ├── Sample_C_R2.trimmed.fastq.gz -> ../fastp2_withWARNING/Sample_C_R2.trimmed.fastq.gz
│   │   ├── Sample_C.sorted.bam
│   │   ├── Sample_C.sorted.bam.bai
│   │   ├── Sample_C.stats.txt
│   │   ├── Sample_D.coverage.txt
│   │   ├── Sample_D.flagstat.txt
│   │   ├── Sample_D_R1.trimmed.fastq.gz -> ../fastp2_withWARNING/Sample_D_R1.trimmed.fastq.gz
│   │   ├── Sample_D_R2.trimmed.fastq.gz -> ../fastp2_withWARNING/Sample_D_R2.trimmed.fastq.gz
│   │   ├── Sample_D.sorted.bam
│   │   ├── Sample_D.sorted.bam.bai
│   │   └── Sample_D.stats.txt
│   ├── evaluating_6
│   │   ├── bam_list.txt -> ../filtering_5/bam_list.txt
│   │   ├── eval_script.sh
│   │   ├── evaluate_snps_v4.py -> ../../rawdata/check/evaluate_snps_v4.py
│   │   ├── evaluation_gentle
│   │   │   ├── Sample_A_gentle_false_negatives.tsv
│   │   │   ├── Sample_A_gentle_false_positives.tsv
│   │   │   ├── Sample_A_gentle_genotype_confusion.tsv
│   │   │   ├── Sample_B_gentle_false_negatives.tsv
│   │   │   ├── Sample_B_gentle_false_positives.tsv
│   │   │   ├── Sample_B_gentle_genotype_confusion.tsv
│   │   │   ├── Sample_C_gentle_false_negatives.tsv
│   │   │   ├── Sample_C_gentle_false_positives.tsv
│   │   │   ├── Sample_C_gentle_genotype_confusion.tsv
│   │   │   ├── Sample_D_gentle_false_negatives.tsv
│   │   │   ├── Sample_D_gentle_false_positives.tsv
│   │   │   ├── Sample_D_gentle_genotype_confusion.tsv
│   │   │   └── summary_all_runs.tsv
│   │   ├── evaluation_stringent
│   │   │   ├── Sample_A_stringent_false_negatives.tsv
│   │   │   ├── Sample_A_stringent_false_positives.tsv
│   │   │   ├── Sample_A_stringent_genotype_confusion.tsv
│   │   │   ├── Sample_B_stringent_false_negatives.tsv
│   │   │   ├── Sample_B_stringent_false_positives.tsv
│   │   │   ├── Sample_B_stringent_genotype_confusion.tsv
│   │   │   ├── Sample_C_stringent_false_negatives.tsv
│   │   │   ├── Sample_C_stringent_false_positives.tsv
│   │   │   ├── Sample_C_stringent_genotype_confusion.tsv
│   │   │   ├── Sample_D_stringent_false_negatives.tsv
│   │   │   ├── Sample_D_stringent_false_positives.tsv
│   │   │   ├── Sample_D_stringent_genotype_confusion.tsv
│   │   │   └── summary_all_runs.tsv
│   │   ├── filtering.sh -> ../filtering_5/filtering.sh
│   │   ├── sacCer3.fa -> ../filtering_5/sacCer3.fa
│   │   ├── sacCer3.fa.0123 -> ../filtering_5/sacCer3.fa.0123
│   │   ├── sacCer3.fa.amb -> ../filtering_5/sacCer3.fa.amb
│   │   ├── sacCer3.fa.ann -> ../filtering_5/sacCer3.fa.ann
│   │   ├── sacCer3.fa.bwt.2bit.64 -> ../filtering_5/sacCer3.fa.bwt.2bit.64
│   │   ├── sacCer3.fa.fai -> ../filtering_5/sacCer3.fa.fai
│   │   ├── sacCer3.fa.pac -> ../filtering_5/sacCer3.fa.pac
│   │   ├── Sample_A.sorted.bam -> ../filtering_5/Sample_A.sorted.bam
│   │   ├── Sample_A.sorted.bam.bai -> ../filtering_5/Sample_A.sorted.bam.bai
│   │   ├── Sample_B.sorted.bam -> ../filtering_5/Sample_B.sorted.bam
│   │   ├── Sample_B.sorted.bam.bai -> ../filtering_5/Sample_B.sorted.bam.bai
│   │   ├── Sample_C.sorted.bam -> ../filtering_5/Sample_C.sorted.bam
│   │   ├── Sample_C.sorted.bam.bai -> ../filtering_5/Sample_C.sorted.bam.bai
│   │   ├── Sample_D.sorted.bam -> ../filtering_5/Sample_D.sorted.bam
│   │   ├── Sample_D.sorted.bam.bai -> ../filtering_5/Sample_D.sorted.bam.bai
│   │   ├── truth_snps.vcf -> ../../rawdata/check/truth_snps.vcf
│   │   ├── variant_calling.sh -> ../filtering_5/variant_calling.sh
│   │   ├── variant_filtered.stats.txt -> ../filtering_5/variant_filtered.stats.txt
│   │   ├── variant_filtered.vcf.gz -> ../filtering_5/variant_filtered.vcf.gz
│   │   ├── variant_gentle.stats.txt -> ../filtering_5/variant_gentle.stats.txt
│   │   ├── variant_gentle.vcf.gz -> ../filtering_5/variant_gentle.vcf.gz
│   │   ├── variant_output.raw.stats.txt -> ../filtering_5/variant_output.raw.stats.txt
│   │   ├── variant_script_output.raw.vcf.gz -> ../filtering_5/variant_script_output.raw.vcf.gz
│   │   ├── variant_stringent.stats.txt -> ../filtering_5/variant_stringent.stats.txt
│   │   └── variant_stringent.vcf.gz -> ../filtering_5/variant_stringent.vcf.gz
│   ├── fastp2
│   │   ├── fastp_bash.sh
│   │   ├── loop_to_get_multiqc_stats.sh
│   │   ├── multiqc_data
│   │   │   ├── fastp_filtered_reads_plot.txt
│   │   │   ├── fastp-insert-size-plot.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_2_Before_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_2_Before_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_2_Before_filtering.txt
│   │   │   ├── llms-full.txt
│   │   │   ├── multiqc_citations.txt
│   │   │   ├── multiqc_data.json
│   │   │   ├── multiqc_fastp.txt
│   │   │   ├── multiqc_general_stats.txt
│   │   │   ├── multiqc.log
│   │   │   ├── multiqc.parquet
│   │   │   ├── multiqc_software_versions.txt
│   │   │   └── multiqc_sources.txt
│   │   ├── multiqc_report_for_fastp2.html
│   │   ├── Sample_A.fastp.html
│   │   ├── Sample_A.fastp.json
│   │   ├── Sample_A_R1.fastq.gz -> ../../rawdata/reads/Sample_A_R1.fastq.gz
│   │   ├── Sample_A_R1.trimmed.fastq.gz
│   │   ├── Sample_A_R2.fastq.gz -> ../../rawdata/reads/Sample_A_R2.fastq.gz
│   │   ├── Sample_A_R2.trimmed.fastq.gz
│   │   ├── Sample_B.fastp.html
│   │   ├── Sample_B.fastp.json
│   │   ├── Sample_B_R1.fastq.gz -> ../../rawdata/reads/Sample_B_R1.fastq.gz
│   │   ├── Sample_B_R1.trimmed.fastq.gz
│   │   ├── Sample_B_R2.fastq.gz -> ../../rawdata/reads/Sample_B_R2.fastq.gz
│   │   ├── Sample_B_R2.trimmed.fastq.gz
│   │   ├── Sample_C.fastp.html
│   │   ├── Sample_C.fastp.json
│   │   ├── Sample_C_R1.fastq.gz -> ../../rawdata/reads/Sample_C_R1.fastq.gz
│   │   ├── Sample_C_R1.trimmed.fastq.gz
│   │   ├── Sample_C_R2.fastq.gz -> ../../rawdata/reads/Sample_C_R2.fastq.gz
│   │   ├── Sample_C_R2.trimmed.fastq.gz
│   │   ├── Sample_D.fastp.html
│   │   ├── Sample_D.fastp.json
│   │   ├── Sample_D_R1.fastq.gz -> ../../rawdata/reads/Sample_D_R1.fastq.gz
│   │   ├── Sample_D_R1.trimmed.fastq.gz
│   │   ├── Sample_D_R2.fastq.gz -> ../../rawdata/reads/Sample_D_R2.fastq.gz
│   │   └── Sample_D_R2.trimmed.fastq.gz
│   ├── fastp2_withWARNING
│   │   ├── fastp_bash.sh
│   │   ├── loop_to_get_multiqc_stats.sh
│   │   ├── multiqc_data
│   │   │   ├── fastp_filtered_reads_plot.txt
│   │   │   ├── fastp-insert-size-plot.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-content-gc-plot_Read_2_Before_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-content-n-plot_Read_2_Before_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_1_After_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_1_Before_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_2_After_filtering.txt
│   │   │   ├── fastp-seq-quality-plot_Read_2_Before_filtering.txt
│   │   │   ├── llms-full.txt
│   │   │   ├── multiqc_citations.txt
│   │   │   ├── multiqc_data.json
│   │   │   ├── multiqc_fastp.txt
│   │   │   ├── multiqc_general_stats.txt
│   │   │   ├── multiqc.log
│   │   │   ├── multiqc.parquet
│   │   │   ├── multiqc_software_versions.txt
│   │   │   └── multiqc_sources.txt
│   │   ├── multiqc_report_for_fastp2.html
│   │   ├── Sample_A.fastp.html
│   │   ├── Sample_A.fastp.json
│   │   ├── Sample_A_R1.fastq.gz -> ../../rawdata/reads/Sample_A_R1.fastq.gz
│   │   ├── Sample_A_R1.trimmed.fastq.gz
│   │   ├── Sample_A_R2.fastq.gz -> ../../rawdata/reads/Sample_A_R2.fastq.gz
│   │   ├── Sample_A_R2.trimmed.fastq.gz
│   │   ├── Sample_B.fastp.html
│   │   ├── Sample_B.fastp.json
│   │   ├── Sample_B_R1.fastq.gz -> ../../rawdata/reads/Sample_B_R1.fastq.gz
│   │   ├── Sample_B_R1.trimmed.fastq.gz
│   │   ├── Sample_B_R2.fastq.gz -> ../../rawdata/reads/Sample_B_R2.fastq.gz
│   │   ├── Sample_B_R2.trimmed.fastq.gz
│   │   ├── Sample_C.fastp.html
│   │   ├── Sample_C.fastp.json
│   │   ├── Sample_C_R1.fastq.gz -> ../../rawdata/reads/Sample_C_R1.fastq.gz
│   │   ├── Sample_C_R1.trimmed.fastq.gz
│   │   ├── Sample_C_R2.fastq.gz -> ../../rawdata/reads/Sample_C_R2.fastq.gz
│   │   ├── Sample_C_R2.trimmed.fastq.gz
│   │   ├── Sample_D.fastp.html
│   │   ├── Sample_D.fastp.json
│   │   ├── Sample_D_R1.fastq.gz -> ../../rawdata/reads/Sample_D_R1.fastq.gz
│   │   ├── Sample_D_R1.trimmed.fastq.gz
│   │   ├── Sample_D_R2.fastq.gz -> ../../rawdata/reads/Sample_D_R2.fastq.gz
│   │   └── Sample_D_R2.trimmed.fastq.gz
│   ├── fastqc1
│   │   ├── forloop.sh
│   │   ├── multiqc_analysis.sh
│   │   ├── multiqc_data
│   │   │   ├── fastqc_adapter_content_plot.txt
│   │   │   ├── fastqc_overrepresented_sequences_plot.txt
│   │   │   ├── fastqc_per_base_n_content_plot.txt
│   │   │   ├── fastqc_per_base_sequence_quality_plot.txt
│   │   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│   │   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│   │   │   ├── fastqc_per_sequence_quality_scores_plot.txt
│   │   │   ├── fastqc_sequence_counts_plot.txt
│   │   │   ├── fastqc_sequence_duplication_levels_plot.txt
│   │   │   ├── fastqc-status-check-heatmap.txt
│   │   │   ├── fastqc_top_overrepresented_sequences_table.txt
│   │   │   ├── llms-full.txt
│   │   │   ├── multiqc_citations.txt
│   │   │   ├── multiqc_data.json
│   │   │   ├── multiqc_fastqc.txt
│   │   │   ├── multiqc_general_stats.txt
│   │   │   ├── multiqc.log
│   │   │   ├── multiqc.parquet
│   │   │   ├── multiqc_software_versions.txt
│   │   │   └── multiqc_sources.txt
│   │   ├── multiqc_report.html
│   │   └── reads -> ../../rawdata/reads/
│   ├── filtering_5
│   │   ├── bam_list.txt -> ../variant_calling_4/bam_list.txt
│   │   ├── filtering.sh
│   │   ├── sacCer3.fa -> ../variant_calling_4/sacCer3.fa
│   │   ├── sacCer3.fa.0123 -> ../variant_calling_4/sacCer3.fa.0123
│   │   ├── sacCer3.fa.amb -> ../variant_calling_4/sacCer3.fa.amb
│   │   ├── sacCer3.fa.ann -> ../variant_calling_4/sacCer3.fa.ann
│   │   ├── sacCer3.fa.bwt.2bit.64 -> ../variant_calling_4/sacCer3.fa.bwt.2bit.64
│   │   ├── sacCer3.fa.fai -> ../variant_calling_4/sacCer3.fa.fai
│   │   ├── sacCer3.fa.pac -> ../variant_calling_4/sacCer3.fa.pac
│   │   ├── Sample_A.sorted.bam -> ../variant_calling_4/Sample_A.sorted.bam
│   │   ├── Sample_A.sorted.bam.bai -> ../variant_calling_4/Sample_A.sorted.bam.bai
│   │   ├── Sample_B.sorted.bam -> ../variant_calling_4/Sample_B.sorted.bam
│   │   ├── Sample_B.sorted.bam.bai -> ../variant_calling_4/Sample_B.sorted.bam.bai
│   │   ├── Sample_C.sorted.bam -> ../variant_calling_4/Sample_C.sorted.bam
│   │   ├── Sample_C.sorted.bam.bai -> ../variant_calling_4/Sample_C.sorted.bam.bai
│   │   ├── Sample_D.sorted.bam -> ../variant_calling_4/Sample_D.sorted.bam
│   │   ├── Sample_D.sorted.bam.bai -> ../variant_calling_4/Sample_D.sorted.bam.bai
│   │   ├── variant_calling.sh -> ../variant_calling_4/variant_calling.sh
│   │   ├── variant_filtered.stats.txt -> ../variant_calling_4/variant_filtered.stats.txt
│   │   ├── variant_filtered.vcf.gz -> ../variant_calling_4/variant_filtered.vcf.gz
│   │   ├── variant_gentle.stats.txt
│   │   ├── variant_gentle.vcf.gz
│   │   ├── variant_output.raw.stats.txt -> ../variant_calling_4/variant_output.raw.stats.txt
│   │   ├── variant_script_output.raw.vcf.gz -> ../variant_calling_4/variant_script_output.raw.vcf.gz
│   │   ├── variant_stringent.stats.txt
│   │   └── variant_stringent.vcf.gz
│   └── variant_calling_4
│       ├── bam_list.txt
│       ├── sacCer3.fa -> ../bwamem2_3/sacCer3.fa
│       ├── sacCer3.fa.0123 -> ../bwamem2_3/sacCer3.fa.0123
│       ├── sacCer3.fa.amb -> ../bwamem2_3/sacCer3.fa.amb
│       ├── sacCer3.fa.ann -> ../bwamem2_3/sacCer3.fa.ann
│       ├── sacCer3.fa.bwt.2bit.64 -> ../bwamem2_3/sacCer3.fa.bwt.2bit.64
│       ├── sacCer3.fa.fai -> ../bwamem2_3/sacCer3.fa.fai
│       ├── sacCer3.fa.pac -> ../bwamem2_3/sacCer3.fa.pac
│       ├── Sample_A.sorted.bam -> ../bwamem2_3/Sample_A.sorted.bam
│       ├── Sample_A.sorted.bam.bai -> ../bwamem2_3/Sample_A.sorted.bam.bai
│       ├── Sample_B.sorted.bam -> ../bwamem2_3/Sample_B.sorted.bam
│       ├── Sample_B.sorted.bam.bai -> ../bwamem2_3/Sample_B.sorted.bam.bai
│       ├── Sample_C.sorted.bam -> ../bwamem2_3/Sample_C.sorted.bam
│       ├── Sample_C.sorted.bam.bai -> ../bwamem2_3/Sample_C.sorted.bam.bai
│       ├── Sample_D.sorted.bam -> ../bwamem2_3/Sample_D.sorted.bam
│       ├── Sample_D.sorted.bam.bai -> ../bwamem2_3/Sample_D.sorted.bam.bai
│       ├── variant_calling.sh
│       ├── variant_filtered.stats.txt
│       ├── variant_filtered.vcf.gz
│       ├── variant_output.raw.stats.txt
│       └── variant_script_output.raw.vcf.gz
└── rawdata
    ├── check
    │   ├── evaluate_snps_v4.py
    │   └── truth_snps.vcf
    ├── reads
    │   ├── Sample_A_R1_fastqc.html
    │   ├── Sample_A_R1_fastqc.zip
    │   ├── Sample_A_R1.fastq.gz
    │   ├── Sample_A_R2_fastqc.html
    │   ├── Sample_A_R2_fastqc.zip
    │   ├── Sample_A_R2.fastq.gz
    │   ├── Sample_B_R1_fastqc.html
    │   ├── Sample_B_R1_fastqc.zip
    │   ├── Sample_B_R1.fastq.gz
    │   ├── Sample_B_R2_fastqc.html
    │   ├── Sample_B_R2_fastqc.zip
    │   ├── Sample_B_R2.fastq.gz
    │   ├── Sample_C_R1_fastqc.html
    │   ├── Sample_C_R1_fastqc.zip
    │   ├── Sample_C_R1.fastq.gz
    │   ├── Sample_C_R2_fastqc.html
    │   ├── Sample_C_R2_fastqc.zip
    │   ├── Sample_C_R2.fastq.gz
    │   ├── Sample_D_R1_fastqc.html
    │   ├── Sample_D_R1_fastqc.zip
    │   ├── Sample_D_R1.fastq.gz
    │   ├── Sample_D_R2_fastqc.html
    │   ├── Sample_D_R2_fastqc.zip
    │   └── Sample_D_R2.fastq.gz
    └── ref
```
<sub> see the empty ref folder... oops... :( </sub>

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | \- | \- | \- | \- | \- | \- |
| A | gentle | \- | \- | \- | \- | \- | \- |
| A | strict | \- | \- | \- | \- | \- | \- |
| B | raw | \- | \- | \- | \- | \- | \- |
| B | gentle | \- | \- | \- | \- | \- | \- |
| B | strict | \- | \- | \- | \- | \- | \- |
| C | raw | \- | \- | \- | \- | \- | \- |
| C | gentle | \- | \- | \- | \- | \- | \- |
| C | strict | \- | \- | \- | \- | \- | \- |
| D | raw | \- | \- | \- | \- | \- | \- |
| D | gentle | \- | \- | \- | \- | \- | \- |
| D | strict | \- | \- | \- | \- | \- | \- |

## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used:

Date generated:

Exact prompt:

Minimum one paragraph each.

> Three things it got right.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.

> How specifically would you assess the results of this pipeline for accuracy?

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

> What is the value of learning about a computational genomics task before using AI for it — or is there none?QC)