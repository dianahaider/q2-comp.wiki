### Hello! 

First of all THANK YOU for trying the plugin it's appreciated and I would love to receive feedback on what you think could be done differently, other results you would like to see from the analyses, etc. :grin:

## Why would I use your plugin?
QIIME2 allows you to analyze your microbiome data using visualizations and statistical tools, and provides you pretty neat analyses. The tiny problem is that because the field of high-throughput data analysis is still young, we don't have state-of-the-art rules yet. Therefore, it can get confusing to interpret results, if we're unsure about how we got them.

Generally speaking, when you analyze a microbiome, 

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

## Alpha

Feature tables of frequency or alpha diversity indices artifacts can be compared through three visualizations and one table. The pairwise plot shows the correlation between each pair of samples between each method, and the density plot of each method is displaned in the diagonale. The raincloud plot shows both the density plot and a box plot for each method.

All plots can be colored by a categorical metadata column, the palette of colors can be changed, the style and context of the plot can also be specified optionally. Labels can also be provided to identify each input table.

Cool trick: it can also produce simpler visualizations such as box plots or violin plots if that's your preference. All plots can be colored by categorical metadata colummns, but this is optional.

```
qiime comp alpha-frequency \
  --i-tables table1.qza table2.qza table3.qza \
  --m-metadata METADATA.txt \
  --p-metadata-col depth \
  --p-labels DADA2_maxee1 DADA2_maxee2 DADA2_maxee3
  --o-visualization visualization_frequency.qzv
```
<b>Output artifacts:</b>
<p>
  <ul>
    <li> visualization_frequency.qzv <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a>
    </li>
  </ul>
</p>





```
qiime comp alpha-index \
  --i-alpha-diversity-index shannon1.qza shannon2.qza shannon3.qza \
  --m-metadata METADATA.txt \
  --p-metadata-col depth \
  --o-visualization visualization_index.qzv
```
<b>Output artifacts:</b>
<ul>
  <li>visualization_index.qzv <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a>
</ul>

And just def

```
qiime comp alpha-core \
  --i-tables table1.qza table2.qza table3.qza \
  --i-alpha-diversity shannon1.qza shannon2.qza shannon3.qza \
  --m-metadata METADATA.txt \
  --p-metadata-col depth \
  --o-visualization visualization_index.qzv
  --o-visualization visualization_frequency.qzv
  --o-visualization visualization_merged.qzv

```

<b>Output artifacts:</b>
<ul>
  <li> <span style="background-color:#00FEFE">visualization_index.qzv</span> <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a> </li>
  <li><span style="background-color:#00FEFE">visualization_frequency.qzv</span> <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a></li>
  <li><span style="background-color:#00FEFE">visualization_merged.qzv</span> <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a></li>
</ul>

## Denoise

This functions xyz Blblalblablalbalblabla

```
qiime comp denoise \
  --i-stats stats1.qza stats.qza stats.qza \
  --p-labels Method1 Method2 Method3
  --o-visualization visualization.qzv
```
<b>Output artifacts:</b>
<ul>
  <li> <span style="background-color:#00FEFE">visualization.qzv</span> <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a> </li>
</ul>

## Taxonomy

This functions xyz Blblalblablalbalblabla

```
qiime compare taxo-variability \
  --i-stats stats1.qza stats.qza stats.qza \
  --p-labels Method1 Method2 Method3
  --o-visualization visualization.qzv
```
<b>Output artifacts:</b>
<ul>
  <li> <span style="background-color:#00FEFE">visualization.qzv</span> <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a> </li>
</ul>

