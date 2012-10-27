All documentation is managed in the repository https://github.com/symfony-cmf/symfony-cmf-docs

Compiled doc is online at http://symfony.com/doc/master/cmf/index.html

Build doc: fabpot released the sphinx extension used for symfony itself: https://github.com/fabpot/sphinx-php

## Format and guidelines

* We use restructuredText and follow symfony doc standards: http://symfony.com/doc/2.0/contributing/documentation/format.html
* Always remember users may want to combine the cmf bundles, but not necessarily.
* We already have some fragementary doc in the respective README files. Try to extract the docs from there and improve them - and please send pull requests to remove documentation that was moved here. We do not want too much duplication!
* Keep the targeted audience in mind

## Audience
### Developer with no knowledge of CMF
* Wants to know if the CMF fits his project
* Pros and cons
* Key concepts
* Birds-eye view of the project and components
* Installation guide

### Developer with some knowledge of CMF 
* Birds-eye view of the project and components
* Overview of the different components
* Practical/implementation examples
* Installation guide

### Developer with a lot of knowledge of CMF
* Practical/implementation examples
* References for configuration etc

### Developer who wants to use a specific bundle independently
* Installation guide of a specific bundle
* Practical/implementation examples
* References for configuration etc