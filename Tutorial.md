# Tutorial

LibRAG supports two modes: single aggregation of input rankings and xml aggregation of input rankings. The first mode is manually configured in the C++ code. The XML mode allows you to specify rules in an XML file. That mode supports hierarchical rank aggregation. One include file is mandatory in ordre to use LibRAG: `#include <aggregator.h>`.

In both modes, the main object is an object of type `rag::Aggregator<T>`. An Aggregator object must be instantiated through a static factory method: `rag::Aggregator<T>::create("type", "option")`.

The `"type"` variable is an `std::string` variable and can take only two values: 
* `list`: single aggregation manually configured in the code.
* `xml`: xml aggregation (potentially hierarchical).

Using a "list" aggregator, the option variable must take the name of the aggregation rule as a std::string.
Possible rules are:
* mean
* median
* borda
* min
* kemeny-mean
* kemeny-median
* kemeny-min
* kemeny-borda

Rules starting with the _kemeny_ prefix will first apply a single aggregation using the mean, median, 
min or borda rules (suffix), and will next apply the local-Kemenization step to produce a refined 
aggregation.

Using an "xml" aggregator, the option variable must correspond to the path of the XML rules file.
Examples of XML files performing respectively single and hierarchical aggregations can be found in the
folder _librag/xml_.

For example, to perform a hierarchical aggregation of 3 input ranking, an XML rules file could be the 
following:

`
<?xml version="1.0" encoding="utf-8" ?>

<!-- 
First aggregate lists 0 and 1 (first list starts at index 0) with the single mean aggregation rule.
Then take the resulting aggregation (mean{0,1}) and aggregate it with list 2 using the minimum rule.
Optimize the resulting aggregation using local-Kemenization (kemeny-min rule).
-->
<rule type="kemeny-min">

  <rule type="mean">
    <list>0</list>
    <list>1</list>    
  </rule>

  <list>2</list>   
</rule>
`