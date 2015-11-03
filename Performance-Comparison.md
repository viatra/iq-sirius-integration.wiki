# Performance Comparison

This page intends to describe the method used to compare the performance of the Acceleo-MTL and IncQuery based diagrams. To compare the two different technologies, a diagram description is provided with two different implementation: one with Acceleo MTL queries (which is available in Sirius by default) and one with EMF-IncQuery queries. Then the same set of operations are executed on an instance model using each implementations, which gives a comparison of performance for these technologies.

As for a simple-structured diagram, where the nodes and connections can be matched to simple elements and references between them, the performance cost of the in-memory model enumeration is negligible compared to the overhead of the diagramming framework itself, it is crucial to compare these technologies using a diagram definition which results in relatively few nodes and connections but requires a large model to be traversed.
   
## Setup

### Requirements

The following list is needed if starting from an Eclipse IDE for Committers (Mars):
* Mars update site (http://download.eclipse.org/releases/mars):
  * Xtext SDK 2.8.x
  * EMF SDK 2.x
  * Sirius 3.0
* Sirius addons (http://download.eclipse.org/sirius/updates/releases/3.0.2/mars):
  * Sirius Support for AQL (Experimental) Developer Resources
  * Sirius Runtime Support for AQL (Experimental) Developer Resources
  * Sirius Specification Editor Support for AQL (Experimental) Developer Resources
* EMF-IncQuery (http://download.eclipse.org/incquery/updates/release):
  * EMF-IncQuery SDK 1.0.1
* VIATRA (http://download.eclipse.org/viatra2/emf/updates/release):
  * VIATRA EMF Runtime 0.7

### Host workspace


1. Clone the https://github.com/balazsgrill/iq-sirius-integration repository and check out the `referenced-queries` branch
1. Clone the https://github.com/IncQueryLabs/incquery-examples-cps and check out the `sirius-integration-test` branch
1. Import the following projects:
  * from `<this repo>/host`
    * org.eclipse.incquery.sirius.interpreter
  * from https://github.com/IncQueryLabs/incquery-examples-cps/tree/sirius-integration-test
    * org.eclipse.incquery.examples.cps.deployment
    * org.eclipse.incquery.examples.cps.model
    * org.eclipse.incquery.examples.cps.traceability
    * org.eclipse.incquery.examples.cps.xform.m2m.util

### Runtime Eclipse

  * Set heap size to at least 4G (8G is better): `-Xmx4G`

### Runtime workspace

Import everything under https://github.com/IncQueryLabs/incquery-examples-cps/tree/sirius-integration-test/sirius

## Diagram definitions

The diagram definitions are contained by the project [org.eclipse.incquery.examples.cps.viewpoint](https://github.com/IncQueryLabs/incquery-examples-cps/tree/sirius-integration-test/sirius/org.eclipse.incquery.examples.cps.viewpoint). The odesign file contains a couple of MTL-AQL-IQ diagram pairs, but this page discusses only one triple: *cps-triggers*.

### Semantics

The diagram is defined according to the following rules:

* A node is created for each ApplicationType elements
* Two nodes are connected, if all of the following statements are true on the pair of source and target ApplicationTypes:
  * There is at least one ApplicationInstance in source and in target which are mapped to HostInstances capable of communicating.
    * Two HostInstances are capable of communicating if
      * They equal
      * Target HostInstance is included by the communicatesWith reference of the source HostInstance
  * There is a Transition in the state machine of source ApplicationType with action "sendSignal"
  * There is a Transition in the state machine of target ApplicationType with action "waitForSignal".

### Implementation in Acceleo MTL

1. Root element is `cyberPhysicalSystem.CyberPhysicalSystem`
2. Nodes are `[self.appTypes/]`
3. Self is connected to target:

```
[self.cps.appTypes->select(a : ApplicationType |
  (not self.instances->select(allocatedTo <> null).allocatedTo.communicateWith->asSet()->intersection(a.instances->select(allocatedTo <> null).allocatedTo->asSet())->isEmpty())
  and
  (self.behavior.states.outgoingTransitions.action->select(v:String|v <> null and v.startsWith('sendSignal'))->size() > 0 )
  and
  (a.behavior.states.outgoingTransitions.action->select(v:String|v <> null and v.startsWith('waitForSignal'))->size() > 0 )
)/]
```

#### Caveats of the MTL language

The [Acceleo MTL](https://eclipse.org/acceleo/) has poor documentation. In theory it is an [OCL](http://www.omg.org/spec/OCL/) implementation, but uses a completely different syntax than specified by the OMG. I've came through some undocumented behavior which I would like to share in the following section:

* A query like `[set.feature1]` is a syntactic sugar for `[set->collect(a|a.feature1)]`, and collect has a slightly unexpected behavior when using with reference features with one multiplicity. When it encounters an unset reference during enumerating the elements if the set, it makes the whole query to fail (additionally, it fails silently, as the query does not raise an error but returns with a single, generic EObject without a trace about what happened). To avoid this problem, the above query can be reprhased to filter the set before trying to collect its elemens: `[set->select(a|a.feature1<>null).feature1]`.

### Implementation in AQL

1. Root element is `cyberPhysicalSystem.CyberPhysicalSystem`
2. Nodes are `aql: self.appTypes`
3. Self is connected to target:

```
aql:self.cps.appTypes->select(a : cps::ApplicationType |
  (self.instances.allocatedTo.communicateWith->intersection(a.instances.allocatedTo)->size() > 0 )
  and
  (self.behavior.states.outgoingTransitions.action->select(ac | ac.startsWith('sendSignal'))->size() > 0 )
  and
  (a.behavior.states.outgoingTransitions.action->select(ac | ac.startsWith('waitForSignal'))->size() > 0 )
)
```

### Implementation in EMF-IncQuery

1. Root element is `cyberPhysicalSystem.CyberPhysicalSystem`
2. Nodes are `iqpl: @Bind(parent="self") @Return(result="child") pattern nodesApps(parent: CyberPhysicalSystem, child: ApplicationType) { CyberPhysicalSystem.appTypes(parent, child); }`
3. Self is connected to target:

<pre>
iqpl: @Bind(parent="self") @Return(result="child") 
pattern connectionCommunicating(parent: ApplicationType, child: ApplicationType) {  
  find org.eclipse.incquery.examples.cps.viewpoint.connectedCommunicatingAppTypes(parent, child);
}
</pre>

The referenced query is defined in `/org.eclipse.incquery.examples.cps.viewpoint/src/org/eclipse/incquery/examples/cps/viewpoint/cpsXformM2M.eiq`

## Selecting an input model

To meet the requirements specified in the introduction (few graphical elements with large traversed model), some properies of the instance model has to be constrained:

* As all ApplicationTypes are represented as nodes, only a few dozen of them is allowed
* The number of nodes already limits the number of possible connections (considering the diagram specification does not crete parallel connections)
* To increase the size of the traversed model, the number of the following elements can be scaled arbitrarily:
  * HostTypes and HostInstances
  * States and Transitions (with valid sendSignal() and waitForSignal() actions)

There is a model generator that creates CPS instances `org.eclipse.incquery.examples.cps.generator.tests`:
  * Execute the SiriusInputGenerationTest after removing the @Ignore from the test cases for a given size
  * The generated models are put in the `output` folder in the same project

## Create representation

1. Open the tree of the model file in the Model Explorer and right-click on the root element (CPS).
1. Select one of MTL, AQL, IQ in `New representation`
1. Initially, only the nodes are created (due to performance issues in Sirius layouting)
1. To add edges, select the `Edges` layer (small stacked boxes)

## Measurement

### Benchmark scenario

1. Create new representation with the selected implementation
1. Once the diagram opened, enable the edges layer
1. Save and close the diagram, and open it again to measure only query evaluation
1. Change the model directly through the resource set that the editor uses to ensure that only change notifications are handled instead of resource reloading

### Time measurement

Since it is hard to measure the runtime of query evaluation in a Sirius editor, we use Yourkit profiling to measure the total runtime of `IInterpreter.evaluateCollection()`.

### Input models

Model name                  | # EObjects | # references | # attributes | # diagram nodes | # diagram edges
--------------------------- | ---------: | -----------: | -----------: | ----------------: | ----------------:
stat-64                     | 3550       | 34222        | 9471         | 12                | 17
stat-128                    | 6994       | 124708       | 22129        | 17                | 13
stat-512                    | 33884      | 1871464      | 140447       | 30                | 148
model_860903650497632_fix   | 63580      | 1233581      | 457230       | 167               | 6154

### Results

Model name | Implementation | Init (ms) | Model update (ms) | Memory after fully loaded (total MB) | Peak memory during evaluation (MB)
--------------------------- | -------------- | --------------: | ----------------: | ------------: | ------------:
stat-64                     | MTL            | 1200            | 468               | 375  | 400
stat-64                     | AQL            | 749             | 187               | 374  | 560
stat-64                     | EIQ            | 546             | 31                | 424  | 1756
stat-128                    | MTL            | 1125            | 1062              | 380  | 727
stat-128                    | AQL            | 812             | 484               | 370  | 683
stat-128                    | EIQ            | 3515            | 31                | 469  | 1958
stat-512                    | MTL            | 10312           | 11062             | 419  | 1056 
stat-512                    | AQL            | 16937           | 16343             | 414  | 1009 
stat-512                    | EIQ            | 14796           | 109               | 1321 | 1959 
model_860903650497632_fix   | MTL            | 31640           | 21000             | 492  | 1860
model_860903650497632_fix   | AQL            | 5500            | 5312              | 538  | 1925
model_860903650497632_fix   | EIQ            | 9977            | 31                | 1207 | 2514

* Initial memory:
  * Without loading any representations: 358 MB
  * After loading a minimal representation (stat-4): 400 MB
* Note that EMF-IncQuery has a one-time `5,5 sec` cost for building query specification from the pattern description. This is once when loading the first representation with EIQ and no more until the next restart.