## Getting started
This page describes the step-by-step installation guide for the _iq-sirius-integration_ tool (including the installation of the transformation engine, and _IQPL_ interpreter).

### Installation guide
 1. Download the _Eclipse Modeling Tools - Mars_ release from the download site (http://www.eclipse.org/downloads/)
 1. Install _Sirius_ from this update site (http://download.eclipse.org/sirius/updates/releases/3.0.0/mars)
 1. Install _EMF-IncQuery_ from this update site (http://download.eclipse.org/incquery/updates/release)
 1. Install _Viatra2_ from this update site (http://download.eclipse.org/viatra2/emf/updates/release)
 1. Clone this repository (_branch v2.0.0_)
 1. Import the following projects from the repository's _host_ folder:
   - _hu.bme.mit.inf.eclipse.logging.utils_
   - _org.eclipse.incquery.sirius.interpreter_
   - _org.eclipse.incquery.viewmodel_
   - _org.eclipse.incquery.viewmodel.sirius_
   - _org.eclipse.sirius.diagram_
 1. Generate model code for _configuration_ and _traceability_ models (_org.eclipse.incquery.viewmodel/models_)
 1. Add an _API baseline_ or ignore it (_Window/Preferences/Plug-in Development/API Baselines_)
 1. Import the following examples from the repository's _host/examples_ folder:
   + _Concerto - Telecare (EMF)_ example:
     - _hu.bme.mit.inf.concerto.telecare.example.tdk.model_: this contains the metamodel of the source model.
     - _hu.bme.mit.inf.concerto.telecare.example.tdk.view.model_: this contains the metamodel of the target (view) model.
   + _Socialnetwork_ example (basic examples for 1-1, 1-n, n-1 mapping and for the IQPL interpreter):
     - _org.eclipse.incquery.viewmodel.sirius.example.socialnetwork.models_: this contains the metamodel of the source model (_model/socialnetwork_base_), and the metamodels of the target (view) models (_model/socialnetwork_many_one_1, model/socialnetwork_many_one_2, model/socialnetwork_one_many_1, model/socialnetwork_one_one_)
 1. Create a new _run configuration_
 1. Start the _runtime eclipse_
 1. Import corresponding _.design_ and _.sample_ projects from the repository's _runtime/examples_ folder.
     (it's recommended to clean these projects after the importing)
 1. Open one of the _.sample_ projects, and choose among the given diagrams (you'll find them if you open the _representations.aird_ file)