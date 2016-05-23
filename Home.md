# Lib Rank AggreGation (RAG) 0.1

**_Note: This repository is a work in progress. Code and final documentation will be available in the next couple of weeks._**

LibRAG is a simple C++ library implementing several rank aggregation rules. It was designed and used to compute results for the following publication: 

[Julien Osmalskyj, Marc Van Droogenbroeck and Jean-Jacques Embrechts. "Enhancing Cover Song Identification with Hierarchical Rank Aggregation". In _17th International Society for Music Information Retrieval conference_, 2016, New-York, USA (to be published)](http://hdl.handle.net/2268/196764)

The library implements the following aggregation rules: 
* mean rule
* Borda rule
* minimum rule
* median rule

LibRAG can be used to process single aggregations, or hierarchical rank aggregations. One can for example aggregated several lists together, than take the aggregated list as a new input ranking for another aggregation. This basically corresponds to set weights to the input rankings. The hierarchy of aggregation rules must be set up in an XML file, which allows one to easily change the aggregation rules without touching the code.

In addition, the library implements an optimization step called **local Kemenization**.
After several ordered rankings have been aggregated using one of the aforementioned rules, one can apply an optimization step (local Kemenization) to further improve the the ranking. An aggregated list is said to be _locally Kemeny optimal_ if there are no pairwise swaps of items in the list that will reduce the sum of Kendall Tau distances between each input ranking and the final aggregation (aggregated Kendall Tau measure). The [Kendall Tau distance](https://en.wikipedia.org/wiki/Kendall_tau_distance) measures the degree to which one list agrees with another. 

Based on this distance measure between rankings, the local Kemenization procedure considers each pair of adjacent tracks in the aggregated list, and verifies whether a swap will improve the aggregated Kendall Tau measure. Please refer to the linked publication and the references for more details.

### References
* C. Dwork, R. Kumar, M. Naor and D. Sivakumar. "Rank aggregation methods for the Web". In _Proceedings of the 10th international conference on World Wide Web_, pages 613-622, 2001.

* C. Dwork, R. Kumar, M. Naor and D. Sivakumar. "Rank Aggregation Revisited". _Systems Research_, 13(2):86-93, 2001.

* A. Langville and C. Meyer. _The Science of Rating and Ranking - Who's #1 ?_ Princeton University Press, 2012.