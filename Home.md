##### Welcome to the iq-sirius-integration wiki!
## Overview
## Installation guide
 + Download the Eclipse Modeling Tools - Mars release from the download site (http://www.eclipse.org/downloads/)
 + Install Sirius from this update site (http://download.eclipse.org/sirius/updates/releases/3.0.0/mars)
 + Install EMF-IncQUery from this update site (http://download.eclipse.org/incquery/updates/release)
 + Install VIatra2 from this update site (http://download.eclipse.org/viatra2/emf/updates/release)
 + Clone this repository (branch v2.0.0)
   + Import the following projects from the "host" folder:
     - hu.bme.mit.inf.eclipse.logging.utils
     - org.eclipse.incquery.sirius.interpreter
     - org.eclipse.incquery.viewmodel
     - org.eclipse.incquery.viewmodel.sirius
     - org.eclipse.sirius.diagram
   + Generate model code for "configuration" and "traceability" models (org.eclipse.incquery.viewmodel/models)
   + Add an API baseline or Ignore it (Window/Preferences/Plug-in Development/API Baselines)
   + Import the following examples from the repository's host/examples folder:
     + Concerto - Telecare (EMF) example:
       - hu.bme.mit.inf.concerto.telecare.example.tdk.model: this contains the metamodel of the source model.
       - hu.bme.mit.inf.concerto.telecare.example.tdk.view.model: this contains the metamodel of the target (view) model.
     + Socialnetwork example (basic examples for 1-1, 1-n, n-1 mapping):
       - org.eclipse.incquery.viewmodel.sirius.example.socialnetwork.models: this contains the metamodel of the source model (model/socialnetwork_base), and the metamodels of the target (view) models (model/socialnetwork_many_one_1, model/socialnetwork_many_one_2, model/socialnetwork_one_many_1, model/socialnetwork_one_one)
   + Create a new run configuration
   + Start the runtime eclipse
   + Import corresponding .design and .sample projects from the repository's runtime/examples folder.
     (it's recommended to clean these projects after the importing)
   + Open one of the .sample projects, and choose among the given diagrams (you'll find them if you open the representations.aird file)