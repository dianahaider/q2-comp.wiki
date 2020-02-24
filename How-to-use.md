## For all functions
All plots can optionally be coloured by a categorical metadata column, the [palette of colors](https://seaborn.pydata.org/tutorial/color_palettes.html) :rainbow: can be changed, the [style](https://seaborn.pydata.org/tutorial/aesthetics.html#seaborn-figure-styles) :black_square_button: and [context](https://seaborn.pydata.org/tutorial/aesthetics.html#scaling-plot-elements) :page_with_curl: of the plot can also be specified optionally. Labels can also be provided to identify each input table, if they aren't the tables will simply be numbered.

When providing multiple inputs, they should only be separated with a space ``` ``` , and labels should be provided in the same order. :pushpin:

## Alpha

Frequency feature tables are the qza output from running any kind of clustering, or normalization (qiime format FeatureTable[Frequency]). 

Alpha diversity vectors are the qza output from running qiime diversity alpha (qiime format SampleData[AlphaDiversity])

Feature tables of frequency or alpha diversity indices artifacts can be compared through three visualizations. The pairwise plot shows the correlation between each pair of samples between each method, and the density plot of each method is displayed in the diagonale. The raincloud plot shows both the density plot and a box plot for each method.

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
qiime comp alpha-diversity \
  --i-alpha-diversity-index shannon1.qza shannon2.qza shannon3.qza \
  --m-metadata METADATA.txt \
  --p-metadata-col depth \
  --p-labels DADA2_maxee1 DADA2_maxee2 DADA2_maxee3
  --o-visualization visualization_alphadiversity.qzv
```
<b>Output artifacts:</b>
<ul>
  <li>visualization_index.qzv <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a>
</ul>

## Denoise

Denoising statistics are the qza output from running DADA2 clustering (qiime format SampleData[DADA2Stats]). 

This function allows to visually compare the denoising statistics from DADA2 when different sets of parameters are used to assess which denoising steps are more stringent to your dataset.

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

Classifications are the qza output from running qiime feature-classifier (qiime format FeatureData[Taxonomy]). 

Frequency feature tables are the qza output from running any kind of clustering, or normalization (qiime format FeatureTable[Frequency]). The tables and taxonomy must be input in the same order.

This function allows to visually compare the differential abundance of the most variable taxon between different clustering methods, or different classifiers. 

```
qiime compare taxo-variability \
  --i-taxonomy classification1.qza classification2.qza classification3.qza \
  --i-tables table1.qza table2.qza table3.qza
  --p-labels Method1 Method2 Method3
  --p-quantile 0.75
  --o-visualization visualization.qzv
```
<b>Output artifacts:</b>
<ul>
  <li> <span style="background-color:#00FEFE">visualization.qzv</span> <a href="https://github.com/dianahaider/q2-comp/wiki">view</a> | <a href="https://github.com/dianahaider/q2-comp/wiki">download</a> </li>
</ul>

In this example, the quantile is set to 0.75, meaning only the top 25% of most variable taxa will be plotted.
