# Performance Comparison

This page intends to describe the method used to compare the performance of the Acceleo-MTL and IncQuery based diagrams. To compare the two different technologies, a diagram description is provided with two different implementation: one with Acceleo MTL queries (which is available in Sirius by default) and one with EMF-IncQuery queries. Then the same set of operations are executed on an instance model using each implementations, which gives a comparison of performance for these technologies.
   
## Diagram definitions

The diagram definitions are contained by the project [org.eclipse.incquery.examples.cps.viewpoint](https://github.com/IncQueryLabs/incquery-examples-cps/tree/sirius-integration-test/sirius/org.eclipse.incquery.examples.cps.viewpoint). The odesign file contains a couple of MTL-IQ diagram pairs, but this page discusses only one pair: *cps-triggers* and *cps-triggers-iq*.

### Semantics

### Implementation in Acceleo MTL

#### Caveats of the MTL language

The [Acceleo MTL](https://eclipse.org/acceleo/) has poor documentation. In theory it is an [OCL](http://www.omg.org/spec/OCL/) implementation, but uses a completely different syntax than specified by the OMG. I've came through some undocumented behavior which I would like to share in the following section:

* A query like `[set.feature1]` is a syntactic sugar for `[set->collect(a|a.feature1)]`, and collect has a slightly unexpected behavior when using with reference features with one multiplicity. When it encounters an unset reference during enumerating the elements if the set, it makes the whole query to fail (additionally, it fails silently, as the query does not raise an error but returns with a single, generic EObject without a trace about what happened). To avoid this problem, the above query can be reprhased to filter the set before trying to collect its elemens: `[set->select(a|a.feature1<>null).feature1]`.

### Implementation in EMF-IncQuery