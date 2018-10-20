# Overview
This repository hosts a learning-to-rank retrieval (and re-ranking) **pipeline**, which is a part of the PGraph project where we study applicability of k-nearest neighbor (k-NN) search methods to IR and QA applications. This project is supported primarily by the NSF grant **#1618159** : "[Matching and Ranking via Proximity Graphs: Applications to Question Answering and Beyond](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1618159&HistoricalAwards=false)".

Currently, this repository hosts:

1. Software to reproduce our CIKM'16 paper: [L. Boytsov, D. Novak, Y. Malkov, E. Nyberg  (2016). *Off the Beaten Path: Let’s Replace Term-Based Retrieval
with k-NN Search*, CIKM'16](http://boytsov.info/pubs/cikm2016.pdf). Detailed instructions are [[provided on this page|knn4qa @ CIKM 2016]]. We do our best to provide you the nearly exact set of scripts and apps for reproduction. However, something might have slipped through cracks. If you encounter a problem, feel free to nudge us (e.g., via the GitHub issue tracker for this project).

2. [Software used in the dissertation](https://github.com/oaqa/knn4qa/blob/bigger_reruns) of Leonid Boytsov: ["Efficient and Accurate Non-Metric k-NN Search with Applications to Text Matching"](http://boytsov.info/pubs/thesis_boytsov.pdf). A summary of this work is given in the [following blog post.](http://searchivarius.org/blog/efficient-and-accurate-non-metric-k-nn-search-applications-text-matching-we-need-more-k-nn).

# Research objectives
The proposed research aims to improve a retrieval component of an extractive QA system,
which traditionally relies on a filter-and-refine approach. The cheap filtering step uses full-
text retrieval to obtain a list of candidates. The refining step applies a more expensive
re-ranking model. Usually, the full-text index includes only lexical entries, which may lead
to a reduced recall due to the vocabulary mismatch.

The main research hypothesis is that a high-accuracy similarity (k-NN) search powered by a
proximity graph can provide a significant improvement over the classic retrieval approach
based on inverted indices. In addition, the similarity search can efficiently handle more
sophisticated document representations such as vectorial document embeddings, which are
not supported by classic inverted indices.

Existing state-of-the-art k-NN search algorithms based on proximity graphs work well
in relatively simple domains with a metric distance function (e.g. the Euclidean distance),
but they are not sufficiently accurate for complex non-symmetric and non-metric distances.
Our central goal is to improve these search methods and adapt them to the NLP domain.

# License
The code written by us (both this repository and NMSLIB) is distributed under [[Apache 2 license|http://www.apache.org/licenses/LICENSE-2.0]]. We also use Apache Lucene, Apache UIMA, Apache Thrift, DKPRO core, and Clear NLP, which have the same license. The RankLib library uses [a BSD license](http://people.cs.umass.edu/~vdang/ranklib_license.html). Finally, we use Stanford NLP as well as a modified versions of [Manaal Faruqui's retrofitting script](https://github.com/mfaruqui/retrofitting). These modules ship with [a GNU license](https://github.com/mfaruqui/retrofitting/blob/master/LICENSE).

We may also free software components of unknown license, in particular, [GIZA++](https://github.com/moses-smt/giza-pp), [Sparse Hash](https://github.com/sparsehash/sparsehash), [trec_eval](https://github.com/usnistgov/trec_eval). 

Last, but not least, there are a number of less important employed packages ([see the POM file](https://github.com/oaqa/knn4qa/blob/master/pom.xml)), which may have their own licenses different from Apache 2.