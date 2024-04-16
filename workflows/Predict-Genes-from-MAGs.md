Once you have an qiime artifact containing you MAGs (e.g. `mags.qza`) you can use the [`predict-genes-prodigal`](https://github.com/bokulich-lab/q2-moshpit/wiki/predict%E2%80%90genes%E2%80%90prodigal) action from `q2-moshpit` to predict genes from your MAGs. 

> You can find out more about how to generate a `mags.qza` artifact in the [Generate MAGs from reads tutorial](https://github.com/bokulich-lab/q2-moshpit/wiki/Generate-MAGs-from-Reads)

> Estimated runtime: less than a minute

```shell
qiime moshpit predict-genes-prodigal \
    --i-mags mags.qza \ 
    --o-loci loci.qza \ 
    --o-proteins proteins.qza \
    --o-genes genes.qza
```