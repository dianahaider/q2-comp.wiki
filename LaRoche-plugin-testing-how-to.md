### Hello! 

First of all THANK YOU for trying the plugin it's appreciated and I would love to receive feedback on what you think could be done differently, other results you would like to see from the analyses, etc. :grin:

## Why would I use your plugin?
QIIME2 allows you to analyze your microbiome data using visualizations and statistical tools, and provides you pretty neat analyses. The tiny problem is that because the field of high-throughput data analysis is still young, we don't have state-of-the-art rules yet. Therefore, it can get confusing to interpret results, if we're unsure about how we got them.

Generally speaking, when you analyze a microbiome, you extract DNA from a sample, amplify it and sequence it. The sequencer returns massive arrays of DNA reads with their respective counts in each sample. Common first steps in the analysis is to cluster the sequences into relevant microbial units to 1) reduce the size of the data 2) correct for sequencer errors. Traditionally, DNA reads were clustered into operational taxonomic units (OTUs), which group sequences based on a threshold of shared similarity (usually 97%). More recently, advanced computational algorithms cluster sequences into amplicon sequence variants (ASVs) which are trusted to be more accurate than OTUs because they use quality scores to determine the likelihood that a sequence is an artifact rather than a rare read. Therefore, the mix of method results in confused users and reduced reproducibility between studies due to methodological differences. 

q2-comp allows to compare clusters DNA reads to determine the similarity between methods, and to examine how your specific dataset is sensitive to clustering parameters.

## Getting Started
Here's how you can run the plugin to compare your DADA2/Deblur, normalization and/or classification methods from QIIME2!

I created a new environment on the workstation to make sure I don't break the current QIIME2 environment. In general, you want different environments for different projects. The first step is to activate the environment that has the plugin:

```
conda activate q2-plugin-test
```

This might take more time than activating the regular qiime2, it's normal!

Once the environment is active, you will want to move to your working folder: the folder that contains your QIIME2 files of interest. You can do that by running ```cd PATH```. As an example, if my files are in a folder called Qiime2 embedded in another folder called Diana:

```
cd Diana/Qiime2
```

Once this is done, you're pretty much set to start doing some fun analyses.

Click [here](https://github.com/dianahaider/q2-comp/wiki/How-to-use) for the rest of the tutorial!