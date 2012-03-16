All documentation is managed in the repository https://github.com/symfony-cmf/symfony-cmf-docs

Compiled doc should go into https://github.com/symfony-cmf/symfony-cmf-website TODO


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

## Structure

* Overview
    * Reference presentations (not reST but html for slippy)
        * why_symfony_cmf
        * the_big_picture  
        * routing_and_menu
        * doctrine-phpcr-odm  
        * ...
    * Tutorials
        * Sandbox walk-through (start here!)
        * Installing and configuring Doctrine PHPCR ODM Bundle (link to the phpcr-odm doc  http://www.doctrine-project.org/jira/browse/PHPCR-21)
        * Installing and configuring CMF (Including symfony-cmf and ChainRoutingBundle (excluding TreeBundle and Sonata stuff)) **@krizon**
        * Creating content with CMF (Describing how to save and show content using CoreBundle, ContentBundle, MenuBundle and ChainRoutingBundle) **@krizon**
        * Creating a backend CMS using CMF and SonataAdminBundle (Describing how to set up a simple CMS (like the sandbox) using the Sonata PHPCR AdminBundle and TreeBundle)
        * Using frontend editing with create.js (Describing how to enable frontend editing using create.js)
        * Multilanguage features
        * ...
    * Reference
        * ChainRouter and DoctrineRouter https://github.com/symfony-cmf/ChainRoutingBundle
        * MenuBundle symfony-cmf
        * ContentBundle symfony-cmf
        * MultilangContentBundle symfony-cmf
        * CoreBundle symfony-cmf
        * PHPCR-ODM related
            * External Link to http://www.doctrine-project.org/projects/phpcr_odm (see http://www.doctrine-project.org/jira/browse/PHPCR-21)
            * DoctrinePHPCRBundle https://github.com/doctrine/DoctrinePHPCRBundle
            * PHPCRBrowserBundle
            * Sonata PHPCR AdminBundle https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/ (TODO: doc here or in sonata docs?)