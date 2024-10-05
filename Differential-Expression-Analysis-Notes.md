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

`Code snippet`
```
# Install FastQC (if not already installed)
install.packages("devtools")
devtools::install_github("r-bioconductor/ShortRead")
```
Use code [with caution.](https://github.com/faq#coding)

* trim_galore: After checking quality, this tool removes low-quality sections and unwanted sequences from the data. It's like trimming the bad parts off a vegetable before cooking.

`Code snippet`
```
# Install trim_galore (if not already installed)
install.packages("devtools")
devtools::install_github("r-bioconductor/ShortRead")
```
Use code [with caution.](https://github.com/faq#coding)

#### 3.2. Splice-aware Alignment

* HISAT2: This software aligns RNA-Seq data to a reference genome, which serves as a map of gene locations. It also considers splicing, where parts of RNA are cut out and the remaining pieces are joined together. It's like assembling a puzzle with missing pieces; HISAT2 helps fit the pieces correctly.

`Code snippet`
```
# Install HISAT2 (if not already installed)
install.packages("rtracklayer")
```
Use code [with caution.](https://github.com/faq#coding)

#### 3.3 Processing Alignment Files

* SAMtools: After aligning, the data is in a format called SAM. SAMtools converts this to a more efficient format called BAM, sorts the data, and creates an index. This is like organizing books on a shelf by genre and author, making it easier to find what you need later.

`Code snippet`
```
# Install SAMtools (if not already installed)
install.packages("Rsamtools")
```
Use code [with caution.](https://github.com/faq#coding)

#### 3.4. Counting Reads

HTSeq: This tool counts how many RNA-Seq reads (pieces of data) match each gene or transcript. It's like counting how many apples are in each basket to see which type of fruit is most common.

`Code snippet`
```
# Install HTSeq (if not already installed)
install.packages("htseq")
```
Use code [with caution.](https://github.com/faq#coding)

#### 3.5. Differential Expression Analysis

* DESeq2: This software helps identify which genes are expressed differently under various conditions, such as comparing healthy cells to sick ones. It's like noticing that some plants grow taller in sunlight while others do not.

`Code snippet`
```
# Install DESeq2 (if not already installed)
install.packages("DESeq2")
```
Use code [with caution.](https://github.com/faq#coding)

* Visualization: Finally, tools like pheatmap and EnhancedVolcano create visual representations, such as volcano plots and heatmaps, of the data. These visuals help scientists quickly identify significantly different genes, making it easier to understand the results.

`Code snippet`
```
# Install pheatmap and EnhancedVolcano (if not already installed)
install.packages("pheatmap")
install.packages("EnhancedVolcano")
```
Use code [with caution.](https://github.com/faq#coding)
