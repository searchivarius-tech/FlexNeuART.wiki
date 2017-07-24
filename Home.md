# Overview
This repository hosts a learning-to-rank retrieval (and re-ranking) **pipeline**, which is a part of the PGraph project where we study applicability of k-nearest neighbor (k-NN) search methods to IR and QA applications. This project is supported primarily by the NSF grant **#1618159** : "[Matching and Ranking via Proximity Graphs: Applications to Question Answering and Beyond](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1618159&HistoricalAwards=false)".

Currently, this repository hosts software to reproduce our CIKM'16 paper: [L. Boytsov, D. Novak, Y. Malkov, E. Nyberg  (2016). *Off the Beaten Path: Let’s Replace Term-Based Retrieval
with k-NN Search*, to appear in proceedings CIKM'16](http://boytsov.info/pubs/cikm2016.pdf). Detailed instructions are [[provided on this page|knn4qa @ CIKM 2016]]. We do our best to provide you the nearly exact set of scripts and apps for reproduction. However, something might have slipped through cracks. If you encounter a problem, feel free to nudge us (e.g., via the GitHub issue tracker for this project).

# License
The code written by us (both this repository and NMSLIB) is distributed under [[Apache 2 license|http://www.apache.org/licenses/LICENSE-2.0]]. We also use Apache Lucene, Apache UIMA, Apache Thrift, DKPRO core, and Clear NLP, which have the same license. The RankLib library uses [a BSD license](http://people.cs.umass.edu/~vdang/ranklib_license.html). Finally, we use Stanford NLP as well as a modified versions of [Manaal Faruqui's retrofitting script](https://github.com/mfaruqui/retrofitting). These modules ship with [a GNU license](https://github.com/mfaruqui/retrofitting/blob/master/LICENSE).

We may also free software components of unknown license, in particular, [GIZA++](https://github.com/moses-smt/giza-pp), [Sparse Hash](https://github.com/sparsehash/sparsehash), [trec_eval](https://github.com/usnistgov/trec_eval). 

Last, but not least, there are a number of less important employed packages ([see the POM file](https://github.com/oaqa/knn4qa/blob/master/pom.xml)), which may have their own licenses different from Apache 2.