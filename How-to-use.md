
## Alpha

Feature tables of frequency or alpha diversity indices artifacts can be compared through three visualizations and one table. The pairwise plot shows the correlation between each pair of samples between each method, and the density plot of each method is displayed in the diagonale. The raincloud plot shows both the density plot and a box plot for each method.

Cool trick: All plots can be colored by a categorical metadata column, the [palette of colors](https://seaborn.pydata.org/tutorial/color_palettes.html) can be changed, the [style](https://seaborn.pydata.org/tutorial/aesthetics.html#seaborn-figure-styles) and [context](https://seaborn.pydata.org/tutorial/aesthetics.html#scaling-plot-elements) of the plot can also be specified optionally. Labels can also be provided to identify each input table, if they aren't the tables will simply be numbered.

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
