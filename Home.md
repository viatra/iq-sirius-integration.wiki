##### Welcome to the iq-sirius-integration wiki!
## Overview
The aim of this tool is to extend the _Sirius_ editor in such a way, that the user will able to define abstract views using it. The simplified architecture of the tool is depicted below.

![Architecture (simplified)](https://github.com/FTSRG/iq-sirius-integration/blob/v2.0.0/docs/images/architecture_simplified.png)

As can be seen on the picture, the definition of abstract views is based on model transformation. The input of the transformation is the source model and the rules, while the output is the target (view) model. The created _Sirius_ editor will operate on the target model. To create an abstract view, the user has to define the rules for the transformation. In this approach we use the _EMF-IncQuery framework_, thus the transformation rules must be defined by graph patterns. For more information on _EMF-IncQuery_ see the project's [page](https://www.eclipse.org/incquery/). For the _iq-sirius-integration_ tool, the installation guide and examples are available at [getting started](https://github.com/FTSRG/iq-sirius-integration/wiki/Getting-started) page.

---

In addition, we extended the _Sirius_ environment in order to support the _IQPL_ language (_IncQuery Pattern Language_, see [documentation](http://wiki.eclipse.org/EMFIncQuery/UserDocumentation/QueryLanguage)). As a result, beside _Acceleo/MTL, Aql, etc._ the _IQPL_ language can be used during the definition of the editor. Installation guide and examples are available at [getting started](https://github.com/FTSRG/iq-sirius-integration/wiki/Getting-started) page, performance comparison can be found at [this](https://github.com/FTSRG/iq-sirius-integration/wiki/Performance-Comparison) page.