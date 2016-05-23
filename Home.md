# Lib Rank AggreGation (RAG) 0.1

LibRAG is a simple C++ library implementing several rank aggregation rules.
It implements the following aggregation rules: 
* mean rule
* Borda rule
* minimum rule
* median rule

In addition, the library implements an optimization step called **local Kemenization**.
After several ordered rankings have been aggregated using one of the aforementioned rules, one can apply an optimization step (local Kemenization) to further improve the the ranking. An aggregated list is said to be _locally Kemeny optimal_ if there are no pairwise swaps of items in the list that will reduce the sum of Kendall Tau distances between each input ranking and the final aggregation.