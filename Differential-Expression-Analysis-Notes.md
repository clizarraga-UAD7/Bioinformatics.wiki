## Supplementary Notes


### 1. Introduction to Differential Expression Analysis

#### What is Differential Expression Analysis?

DEA is a method to identify which genes are more or less active under different conditions. Think of genes as tiny instructions in our cells. When we compare situations like healthy vs. sick cells, DEA helps us see which instructions change.

#### Why is it important?

This analysis is crucial because it helps scientists understand how genes function in various situations. For instance, if a gene is very active in cancer cells but not in normal cells, it might be important for cancer. This understanding can lead to new treatments or a better grasp of diseases.

#### Where is it used?

DEA is used in many areas of biology.

- Genomics: This is the study of all the genes in an organism. DEA helps researchers see how genes differ between species or conditions.
- Transcriptomics: This focuses on the RNA produced by genes. By analyzing RNA levels, scientists can see which genes are turned on or off.
- Systems Biology: This broader field looks at how different parts of a biological system interact. DEA helps understand these interactions by showing how gene expression changes.

#### How does it work?

The process involves collecting data on gene expression levels from different samples. Then, statistical tests determine if the differences in expression are significant, meaning they are likely not due to random chance. This is similar to comparing test scores between two classes to see if one class performed better.


### 2. RNA-Seq Applications

RNA-Seq is a powerful technique used to study RNA in organisms. Here are some important applications of RNA-Seq, explained in simple terms:

#### Transcriptome Assembly
This is like putting together a puzzle of all the RNA pieces in an organism. The transcriptome is the complete set of RNA transcripts, which are the messages that tell cells how to make proteins. By assembling these pieces, scientists can understand which genes are active and how they work together.

#### Splice-aware Alignment
Imagine you have a book with chapters that can be rearranged. In RNA, some parts of the gene can be mixed and matched in different ways, which is called alternative splicing. Splice-aware alignment means that when scientists line up RNA sequences (reads) with a reference genome (the complete DNA map), they consider these rearrangements. This helps them see the true structure of the RNA.

#### File Conversion and Formatting
When scientists collect data from RNA-Seq, it comes in specific file types like FASTQ, SAM, and BAM. These files contain important information about the RNA sequences. File conversion and formatting is like changing a recipe into a different style so it can be used in various cooking methods. This step ensures that the data is ready for further analysis.

#### Variant Calling
 This is the process of finding differences in the genetic code. For example, a single nucleotide polymorphism (SNP) is a tiny change in one DNA letter, while an indel is when DNA letters are added or removed. Variant calling helps scientists identify these changes in RNA-Seq data, which can be important for understanding diseases or traits.

#### Scaffolding Assemblies
 Think of scaffolding as a support structure for building a house. In genome assembly, scaffolding uses RNA-Seq data to improve the quality of the assembled genome. It helps fill in gaps and connect pieces of DNA, making the final genome more complete and accurate.


### 3. Understanding RNA-Seq Data Analysis Steps

In this research text, we explore the steps involved in analyzing RNA sequencing (RNA-Seq) data. RNA-Seq helps scientists understand which genes are active in a cell. Here’s a detailed breakdown of each step:

#### 3.1. Quality Control and Preprocessing

* FastQC: This tool checks the quality of RNA-Seq data. It examines the quality of DNA bases and identifies any unwanted pieces, known as adapter contamination. It's like checking a fruit basket for rotten fruits before making a smoothie.

```
# Install FastQC (if not already installed)
install.packages("devtools")
devtools::install_github("r-bioconductor/ShortRead")
```

* trim_galore: After checking quality, this tool removes low-quality sections and unwanted sequences from the data. It's like trimming the bad parts off a vegetable before cooking.

```
# Install trim_galore (if not already installed)
install.packages("devtools")
devtools::install_github("r-bioconductor/ShortRead")
```

#### 3.2. Splice-aware Alignment

* HISAT2: This software aligns RNA-Seq data to a reference genome, which serves as a map of gene locations. It also considers splicing, where parts of RNA are cut out and the remaining pieces are joined together. It's like assembling a puzzle with missing pieces; HISAT2 helps fit the pieces correctly.

```
# Install HISAT2 (if not already installed)
install.packages("rtracklayer")
```

#### 3.3 Processing Alignment Files

* SAMtools: After aligning, the data is in a format called SAM. SAMtools converts this to a more efficient format called BAM, sorts the data, and creates an index. This is like organizing books on a shelf by genre and author, making it easier to find what you need later.

```
# Install SAMtools (if not already installed)
install.packages("Rsamtools")
```

#### 3.4. Counting Reads

HTSeq: This tool counts how many RNA-Seq reads (pieces of data) match each gene or transcript. It's like counting how many apples are in each basket to see which type of fruit is most common.

```
# Install HTSeq (if not already installed)
install.packages("htseq")
```

#### 3.5. Differential Expression Analysis

* DESeq2: This software helps identify which genes are expressed differently under various conditions, such as comparing healthy cells to sick ones. It's like noticing that some plants grow taller in sunlight while others do not.

```
# Install DESeq2 (if not already installed)
install.packages("DESeq2")
```

* Visualization: Finally, tools like pheatmap and EnhancedVolcano create visual representations, such as volcano plots and heatmaps, of the data. These visuals help scientists quickly identify significantly different genes, making it easier to understand the results.

```
# Install pheatmap and EnhancedVolcano (if not already installed)
install.packages("pheatmap")
install.packages("EnhancedVolcano")
```

### 4. Additional Topics

* [Volcano Plots](https://www.htgmolecular.com/blog/2022-08-25/understanding-volcano-plots)
* [fastqc](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) | [2](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/2%20Per%20Base%20Sequence%20Quality.html)
* Normalization methods (e.g., UQ, RPKM, TPM)
* Batch effect correction
* Gene set enrichment analysis
* RNA-Seq data quality control

### 5. Best Practices for RNA-Seq Data Analysis


#### 5.1 Experimental Design:

- **Planning and Execution:**
    - **Library Type:** Choose between poly(A) selection for samples with high mRNA integrity or ribosomal depletion for those with lower mRNA quality or bacterial samples, based on the organism and sample type.
    - **Strand Preservation:** Use strand-specific protocols, like the dUTP method, to retain strand information, crucial for analyzing antisense or overlapping transcripts.
    - **Sequencing Depth and Type:** Select sequencing depth and read type (single-end or paired-end) based on analysis goals. Short single-end reads are sufficient for studying gene expression in well-annotated organisms, while longer paired-end reads are better for poorly annotated transcriptomes.
    - **Replication:** Include sufficient biological replicates to account for variability and enable statistically sound differential expression analysis.
    - **Batch Effects:** Minimize batch effects by randomizing sample processing, including controls, and managing sequencing runs carefully. Consider using exogenous reference transcripts ("spike-ins") for quality control and library-size normalization.
- **Factors Influencing Replicate Number:**
    - **Measurement Variability (Technical and Biological):** Minimize technical noise from RNA extraction and library preparation through robust procedures. Biological variability is inherent to the experimental system and harder to control.
    - **Effect Size:** Larger effect sizes require fewer replicates to achieve statistical significance.
    - **Desired Power:** Higher desired power necessitates more replicates.
    - **Sequencing Depth:** Increasing sequencing depth can improve statistical power for lowly expressed genes, but there's a point where increasing replicates becomes more beneficial.

#### 5.2 Data Analysis Steps:

- **Quality Control:**
    - **Raw Reads:** Analyze sequence quality, GC content, adapter presence, overrepresented k-mers, and duplicated reads using tools like FastQC or NGSQC to identify sequencing errors, PCR artifacts, or contamination.
    - **Read Alignment:** Assess the percentage of mapped reads, uniformity of read coverage, and mapped strand distribution using tools such as Picard, RSeQC, or Qualimap.
    - **Quantification:** Check for GC content and gene length biases in the calculated transcript expression values. Analyze the biotype composition to evaluate the RNA purification step.
    - **Reproducibility:** Evaluate technical and biological replicate reproducibility. Use PCA to ensure biological replicates of the same condition cluster together.
- **Transcript Identification:**
    - **Reference Genome Available:** Map reads to either the genome (allowing novel transcript discovery) or transcriptome (focusing on quantification).
    - **Reference Genome Unavailable:** Assemble reads de novo into contigs, treating these as the transcriptome for subsequent read mapping and quantification.
- **Transcript Quantification:**
    - **Read Counting:** Use tools like HTSeq-count or featureCounts to aggregate raw counts of mapped reads.
    - **Normalization:** Use methods like RPKM, FPKM, TPM, TMM, DESeq, or UpperQuartile to account for sequencing depth, transcript length, and other biases.
    - **Transcript-Level Estimation:** Use algorithms such as Cufflinks, RSEM, eXpress, Sailfish, or kallisto to estimate transcript-level expression, especially with related transcripts sharing reads.
- **Differential Gene Expression Analysis:**
    - **Normalization:** Normalize gene expression values to adjust for sequencing depth and other biases before comparing across samples. This can be done using methods like TMM, DESeq, or UpperQuartile.
    - **Statistical Modeling:** Use statistical models based on discrete probability distributions (like negative binomial used in DESeq2 and edgeR) or data transformation methods to identify differentially expressed genes. Consider factors such as transcript length changes, GC content, and batch effects during analysis.
    - **Software Packages:** Use packages like DESeq2, edgeR, baySeq, EBSeq, or NOISeq to perform differential expression analysis. Choose based on study design, sample size, and data distribution.

#### 5.3 Additional Analyses:

- **Alternative Splicing Analysis:** Use algorithms like CuffDiff2 or rSeqDiff to detect changes in expression of transcript isoforms from the same gene. Consider the limitations of short-read sequencing for accurate isoform-level identification.
- **Visualization:** Visualize RNA-seq data using genome browsers (UCSC browser, IGV, Genome Maps), specialized tools like RNAseqViewer for comparing multiple samples, and software with built-in visualization functions (DESeq2, DEXseq).
- **Functional Profiling:** Characterize functions or pathways enriched in differentially expressed genes using tools like GOseq, GSVA, or SeqGSEA that account for RNA-seq biases. Use resources like Gene Ontology, Bioconductor, DAVID, or Babelomics for functional annotation.
- **Integration with Other Data Types:** Integrate RNA-seq data with other genomic data (DNA sequencing, DNA methylation, chromatin features, miRNA data) to gain deeper insights into gene regulation and molecular mechanisms. Use appropriate tools and databases for each data type and consider the challenges in integrating different datasets.

#### 5.4 Emerging Trends:

- **Single-Cell RNA-Seq:** Analyze gene expression at the single-cell level to identify new cell types, study gene expression variability, and explore cellular heterogeneity. Use protocols, data analysis pipelines, and tools (Smart-seq, Monocle, RSEM) designed for scRNA-seq data.
- **Long-Read Sequencing:** Use long-read sequencing technologies like PacBio SMRT and Oxford Nanopore to overcome limitations of short-read sequencing in accurately reconstructing full-length transcripts, especially in complex transcriptomes. Combine long-read sequencing with short-read RNA-seq data to leverage the advantages of both technologies.

***

Created: 07/18/2024 (C. Lizárraga)

Updated: 09/22/2024 (C. Lizárraga)

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona. 


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)


