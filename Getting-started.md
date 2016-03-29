## Getting started
This page describes the step-by-step installation guide for the _iq-sirius-integration_ tool (including the installation of the transformation engine, and _IQPL_ interpreter). In addition, the operation of the tool will be explained in short through examples.

### Installation guide
 1. Download the _Eclipse Modeling Tools - Mars_ release from the download site (http://www.eclipse.org/downloads/)
 1. Install _Sirius_ from this update site (http://download.eclipse.org/sirius/updates/releases/3.1.4/mars)
 1. Install _VIATRA Query SDK_ from this update site (VIATRA - http://download.eclipse.org/viatra/updates/integration)
 1.1 WARNING: This is the unstable version of Viatra Query engine and EVM!
 1. Install _EMF-IncQuery_ from this update site (http://download.eclipse.org/incquery/updates/release)
 1. Install _Viatra2_ from this update site (http://download.eclipse.org/viatra2/emf/updates/release)
 1. Clone this repository (_branch v2.0.0_)
 1. Import the following projects from the repository's _host_ folder:
   - _hu.bme.mit.inf.eclipse.logging.utils_
   - _org.eclipse.incquery.sirius.interpreter_
   - _org.eclipse.incquery.viewmodel_
   - _org.eclipse.incquery.viewmodel.sirius_
   - _org.eclipse.sirius.diagram_(this can be found on this repository: https://github.com/lengyela89/sirius-custom; clone iq-sirius-integration_v3.1.4-custom branch, and import the plugin from there!)
 1. Generate model code for _configuration_ and _traceability_ models (_org.eclipse.incquery.viewmodel/models_)
 1. Add an _API baseline_ or ignore it (_Window/Preferences/Plug-in Development/API Baselines_)

### Examples
In the following, the usage of the tool will be explained through some simple example. There are two examples:
 + _Concerto - Telecare (EMF)_ example: this is used to demonstrate the operation of the model transformation part of this tool. In this, we model a telecare system in details (e.g. sensors, measurements, servers, etc.) and also create a simplified view for that using the model transformation tool and Sirius.
 + _Socialnetwork_ example: this is used to demonstrate both: the model transformation and the IQPL interpreter. In this, we model a _social network_: people and relations between them (parent-children relation, friend relation) and create a Sirius based editor using IQPL interpreter. Besides, this contains some basic examples for n-1, 1-n, 1-1 mappings too.

#### Installation
 1. Import the following examples from the repository's _host/examples_ folder:
   + for the _Concerto - Telecare (EMF)_ example:
     - _hu.bme.mit.inf.concerto.telecare.example.tdk.model_: this contains the metamodel of the source model.
     - _hu.bme.mit.inf.concerto.telecare.example.tdk.view.model_: this contains the metamodel of the target (view) model.
   + for the _Socialnetwork_ example (basic examples for 1-1, 1-n, n-1 mapping and for the IQPL interpreter):
     - _org.eclipse.incquery.viewmodel.sirius.example.socialnetwork.models_: this contains the metamodel of the source model (_model/socialnetwork_base_), and the metamodels of the target (view) models (_model/socialnetwork_many_one_1, model/socialnetwork_many_one_2, model/socialnetwork_one_many_1, model/socialnetwork_one_one_)
 1. Create a new _run configuration_
 1. Start the _runtime eclipse_
 1. Import corresponding _.design_ and _.sample_ projects from the repository's _runtime/examples_ folder.
     (it's recommended to clean these projects after the importing)
 1. Open one of the _.sample_ projects, and choose among the given diagrams (you'll find them if you open the _representations.aird_ file)

#### Model transformation tool
The model transformation tool will be demonstrated using the _Concerto - Telecare (EMF)_ example. In this approach we use a rule-based transformation, thus to define the transformation rules, we have to specify the preconditions and the exact actions, that will be executed on the target (view) model. For the preconditions we use graph patterns (to be more exact we define the preconditions using [IQPL](http://wiki.eclipse.org/EMFIncQuery/UserDocumentation/QueryLanguage)), and for the actions the framework offers the following options:
 + manipulate (create or delete) elements on the target (view) model (_Element Rule_),
 + manipulate (set or unset) references on the target (view) model (_Reference Rule_),
 + manipulate (set or unset) attributes on the target (view) model (_Attribute Rule_).

When a graph pattern (which we used as a precondition) has a new match on the source model, the framework executes the corresponding action (create element / set reference / set attribute). If a match disappears, the earlier executed action will be withdrawn (delete element / unset reference / unset attribute).

We can specify the transformation rules with a _configuration model_. This model will store every information which will be needed by the framework to execute the transformation (rules, used graph patterns, source and target models, etc.).

In the _hu.bme.mit.concerto.telecare.example.tdk.view.design_ project, the _model_ folder contains the mentioned _configuration model_ used for the transformation framework. For instance the _Element Rule Descriptor Server(1)_ element describes the transformation rule which is responsible to manage the _Server_ elements (see the metamodels) on the target (view) model. In this case, we can specify
 + the _Element Type_: in this example this is _Server_; this property tells the framework which kind of element will be managed by this rule on the target model.
 + _Pattern FQN_: in this example this is "hu.bme.mit.concerto.telecare.example.tdk.view.design.patterns.element_server"; this is the _Fully Qualified Name_ of the graph pattern used as precondition.

The _Reference Rule Descriptor_ s are used to describe those transformation rules, which are responsible for references on the target model. In this case, we have to specify the _Reference_, which will be managed, the _Pattern FQN_ as a precondition, and the _Element Rule Descriptor_ of the owner and the target of the reference.

Finally, the _Attribute Rule Descriptor_ s are really similar to _Reference Rule Descriptor_ s, but we have to specify the managed attribute and the _Element Rule Descriptor_ of the owner of the attribute.

In this project you will also find some further _.eiq_ files in the _src_ folder, which contain the definition of the graph patterns used during the transformation. This files have to be referred in the _configuration model_ (see _Configuration_ element's _Pattern Resource URIs_ property).

When you define a Sirius editor for a view, you have to do it in a usual manner, except the followings:
 + Set the _Model File Extension_ in the _Viewpoint_ to the source model's extension
 + Set the _Domain Class_ in the _Diagram Description_ to the type of the root element of your target (view) model
 + Set the _Root Expression_ in the _Diagram Description_ to the following: _incquery:initTransformation[configModelURI=URIofTheConfigModel]_

If you open the _representations.aird_ in the _hu.bme.mit.inf.concerto.telecare.example.tdk.sample_ project, you will find a diagram, that will show the simplified view of the source model based on the transformation tool.

#### The IQPL interpreter
The _IQPL interpreter_ will be demonstrated using the _Socialnetwork_ example. If you check the _.odesign_ in the _org.eclipse.incquery.sirius.interpreter.example.socialnetwork.base.design_ project, you will see that we use the _IQPL_ language instead of Acceleo or OCL. For more information on the IQPL language check [this](http://wiki.eclipse.org/EMFIncQuery/UserDocumentation/QueryLanguage) site, for the example check the _org.eclipse.incquery.viewmodel.sirius.example.socialnetwork.sample_ project (open _representations.aird_ and you will find an example diagram for the interpreter).