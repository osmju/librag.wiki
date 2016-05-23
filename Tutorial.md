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
An XML rule bloc must start with the line `<rule type="mean"> ... </rule>` for a mean rule.
The type field must take one of the possible rules listed above.

Once an Aggregator object is created, we need to give it some input lists of values that we want to 
aggregate. An Aggregator takes `rag::Aggregator<T>::RList*` objects as an input. This is basically a
simple vector to which values can be added using the standard `push_back` method.

Once the input ranking are filled with data, one must add them to the aggregator using the method
`rag::Aggregator<T>::add_ranking(RList*)`.

Next, start the aggregation using the `rag::Aggregator<T>::run()` method.

Finally, the final ranking is obtained through the `rag::Aggregator<T>::get_result()` method. That method
return a smart pointer to an RList object. The returned type is `RList_ptr`. You should use it as a 
normal pointer. There is no need to delete it at the end of the program.

Commented examples of C++ code for single and xml aggregations can be found respectively in the paths
`src_mains/example_single.cpp` and `src_mains/example_xml.cpp`.