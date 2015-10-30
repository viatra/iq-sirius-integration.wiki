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

Import the following projects:
* everything except `org.eclipse.incquery.viewmodel.sirius.example.socialnetwork.models` from `<this repo>/host`
* from https://github.com/IncQueryLabs/incquery-examples-cps/tree/sirius-integration-test
  * org.eclipse.incquery.examples.cps.deployment
  * org.eclipse.incquery.examples.cps.model
  * org.eclipse.incquery.examples.cps.traceability
  * org.eclipse.incquery.examples.cps.xform.m2m.util

### Runtime Eclipse

  * Set heap size to at least 4G (8G is better): `-Xmx4G`
  * Uncheck `org.eclipse.incquery.viewers.*` plugins if you get exceptions in the console:

    ```
    org.osgi.framework.BundleException: Could not resolve module: org.eclipse.incquery.viewers.tooling.ui [399]
       Unresolved requirement: Require-Bundle: org.eclipse.incquery.viewers.runtime; bundle-version="0.8.0"
         -> Bundle-SymbolicName: org.eclipse.incquery.viewers.runtime; bundle-version="1.0.1.201508191609"; singleton:="true"
            org.eclipse.incquery.viewers.runtime [398]
              Unresolved requirement: Import-Package: org.eclipse.incquery.viewmodel.traceablilty.generic
    ```



### Runtime workspace

Import everything under https://github.com/IncQueryLabs/incquery-examples-cps/tree/sirius-integration-test/sirius

## Diagram definitions

The diagram definitions are contained by the project [org.eclipse.incquery.examples.cps.viewpoint](https://github.com/IncQueryLabs/incquery-examples-cps/tree/sirius-integration-test/sirius/org.eclipse.incquery.examples.cps.viewpoint). The odesign file contains a couple of MTL-IQ diagram pairs, but this page discusses only one pair: *cps-triggers* and *cps-triggers-iq*.

### Semantics

The diagram is defined according to the following rules:

* A node is created for each ApplicationType elements
* Two nodes are connected, if all of the following statements are true on the pair of source and target ApplicationTypes:
  * There is at least one ApplicationInstance in source and in target which are mapped to HostInstances capable of communicating.
    * Two HostInstances are capable of communicating if
      * They equal
      * Target HostInstance is included by the communicatesWith reference of the source HostInstance
  * There is a Transition in the state machine of source ApplicationType with action "sendSignal(<appId>,<msg>)", where <appId> is the ID of the target ApplicationType
  * There is a Transition in the state machine of target ApplicationType with action "waitForSignal(<msg>)", where <msg> equals to the <msg> section in the appropriate sendSignal transition.

### Implementation in Acceleo MTL

1. Root element is `cyberPhysicalSystem.CyberPhysicalSystem`
2. Nodes are `[self.appTypes/]`
3. Self is connected to target:

<pre>
[self.cps.appTypes->select(a : ApplicationType |
  (not self.instances->select(allocatedTo <> null).allocatedTo.communicateWith->asSet()->intersection(a.instances->select(allocatedTo <> null).allocatedTo->asSet())->isEmpty())
  and (not self.behavior.states.outgoingTransitions.action->select(v:String|v <> null)->isEmpty() )
  and (not a.behavior.states.outgoingTransitions.action->select(v:String|v <> null)->isEmpty() )
)/]
</pre>

> Note: This implementation doesn't meet the upper specification. It's created this way to make the MTL parser to enumerate the same model as the IQ implementation does. The missing part is to extract the textually encoded ApplicationType ID and message fields and compare them.

#### Caveats of the MTL language

The [Acceleo MTL](https://eclipse.org/acceleo/) has poor documentation. In theory it is an [OCL](http://www.omg.org/spec/OCL/) implementation, but uses a completely different syntax than specified by the OMG. I've came through some undocumented behavior which I would like to share in the following section:

* A query like `[set.feature1]` is a syntactic sugar for `[set->collect(a|a.feature1)]`, and collect has a slightly unexpected behavior when using with reference features with one multiplicity. When it encounters an unset reference during enumerating the elements if the set, it makes the whole query to fail (additionally, it fails silently, as the query does not raise an error but returns with a single, generic EObject without a trace about what happened). To avoid this problem, the above query can be reprhased to filter the set before trying to collect its elemens: `[set->select(a|a.feature1<>null).feature1]`.

### Implementation in EMF-IncQuery

1. Root element is `cyberPhysicalSystem.CyberPhysicalSystem`
2. Nodes are `iqpl: @Bind(parent="self") @Return(result="child") pattern nodesApps(parent: CyberPhysicalSystem, child: ApplicationType) { CyberPhysicalSystem.appTypes(parent, child); }`
3. Self is connected to target:

<pre>
iqpl: @Bind(parent="self") @Return(result="child") 
pattern connectionCommunicating(parent: ApplicationType, child: ApplicationType) {  
  ApplicationType.instances(parent, parenti); 
  ApplicationType.instances(child, childi); 
  find org.eclipse.incquery.examples.cps.viewpoint.connectedCommunicatingAppInstances(parenti, childi);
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