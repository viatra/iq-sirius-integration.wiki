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
  + Add an API baseline or Ignore it