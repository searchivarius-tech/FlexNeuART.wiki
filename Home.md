# Overview
This repository hosts a learning-to-rank retrieval (and re-ranking) **pipeline**, which is a part of [the project](http://www.lti.cs.cmu.edu/PGraph) where we study applicability of k-nearest neighbor (k-NN) search methods to IR and QA applications. 

![Retrieval pipeline architecture.](https://github.com/oaqa/knn4qa/raw/master/doc/knn4qa%20architecture.png)

Pipeline's architecture is outlined in the above figure. Each pipeline has a single retrieval module and one or two re-ranking modules. Both re-rankers employ [[RankLib models|https://sourceforge.net/p/lemur/wiki/RankLib/]] (BTW, RankLib is cool). The final model can be any RankLib model including a non-linear award-winning LambdaMART. The intermediate model can be only **linear**. 

There may be multiple retrieval modules that generate a list of candidates. Most importantly, we use Apache Lucene and a special branch of the [[Non-Metric Space LIBrary (NMSLIB)|https://github.com/searchivarius/nmslib/tree/nmslib4a_cikm2016]]. The pipeline is reasonably efficient and works in a multi-threaded mode.

Currently, this repository hosts software to reproduce our CIKM'16 paper. Detailed instructions are [[provided on this page|CIKM 2016]]. We do our best to provide you the nearly exact set of scripts and apps for reproduction. However, something might have slipped through cracks. In the case of a problem, feel free to nudge us (e.g., via the GitHub issue tracker for this project).

# License
The code written by us (both this repository and NMSLIB) is distributed under [[Apache 2 license|http://www.apache.org/licenses/LICENSE-2.0]]. We also use Apache Lucene, Apache UIMA, Apache Thrift, DKPRO core, and Clear NLP, which have the same license. The RankLib library uses [a BSD license](http://people.cs.umass.edu/~vdang/ranklib_license.html). Finally, we use Stanford NLP as well as incorporate the original and a modified versions of [Manaal Faruqui's retrofitting script](https://github.com/mfaruqui/retrofitting). These guys ship with [a GNU license](https://github.com/mfaruqui/retrofitting/blob/master/LICENSE).

We may also free software components of unknown license, in particular, [Giza++](https://github.com/moses-smt/giza-pp), [Sparse Hash](https://github.com/sparsehash/sparsehash), [trec_eval](https://github.com/usnistgov/trec_eval). 

Last, but not least, there are a number of employed packages ([see the POM file](https://github.com/oaqa/knn4qa/blob/master/pom.xml)), which may have their own licenses different from Apache 2.