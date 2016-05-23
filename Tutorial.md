# Tutorial

LibRAG supports two modes: single aggregation of input rankings and xml aggregation of input rankings. The first mode is manually configured in the C++ code. The XML mode allows you to specify rules in an XML file. That mode supports hierarchical rank aggregation. One include file is mandatory in ordre to use LibRAG: `#include <aggregator.h>`.

In both modes, the main object is an object of type `rag::Aggregator<T>`. An Aggregator object must be instantiated through a static factory method: `rag::Aggregator<T>::create("type", "option")`.