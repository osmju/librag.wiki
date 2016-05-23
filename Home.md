# Lib Rank AggreGation (RAG) 0.1

**_Note: This repository is a work in progress. Code and final documentation will be available in the next couple of weeks._**

LibRAG is a simple C++ library implementing several rank aggregation rules. It was designed and used to compute results for the following publication: 

[_"Enhancing Cover Song Identification with Hierarchical Rank Aggregation", Julien Osmalskyj, Marc Van Droogenbroeck and Jean-Jacques Embrechts, in 17th International Society for Music Information Retrieval conference, 2016, New-York, USA (to be published)_ ](http://hdl.handle.net/2268/196764)

The library implements the following aggregation rules: 
* mean rule
* Borda rule
* minimum rule
* median rule

In addition, the library implements an optimization step called **local Kemenization**.
After several ordered rankings have been aggregated using one of the aforementioned rules, one can apply an optimization step (local Kemenization) to further improve the the ranking. An aggregated list is said to be _locally Kemeny optimal_ if there are no pairwise swaps of items in the list that will reduce the sum of Kendall Tau distances between each input ranking and the final aggregation (aggregated Kendall Tau measure). The [Kendall Tau distance](https://en.wikipedia.org/wiki/Kendall_tau_distance) measures the degree to which one list agrees with another. 

Based on this distance measure between rankings, the local Kemenization procedure considers each pair of adjacent tracks in the aggregated list, and verifies whether a swap will improve the aggregated Kendall Tau measure. Please refer to the linked publication for more details.