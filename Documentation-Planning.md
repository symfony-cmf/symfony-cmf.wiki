All documentation is managed in the repository https://github.com/symfony-cmf/symfony-cmf-docs

Compiled doc should go into https://github.com/symfony-cmf/symfony-cmf-website TODO


# Format and guidelines

* We use restructuredText and follow symfony doc standards: http://symfony.com/doc/2.0/contributing/documentation/format.html
* Always remember users may want to combine the cmf bundles, but not necessarily.
* We already have some fragementary doc in the respective README files. Try to extract the docs from there and improve them - and please send pull requests to remove documentation that was moved here. We do not want too much duplication!

# Structure

* Overview
    * Reference presentations (not reST but html for slippy)
        * why_symfony_cmf
        * the_big_picture  
        * routing_and_menu
        * doctrine-phpcr-odm  
        * ...
    * Tutorials
        * Sandbox walk-through (start here!)
        * Setting up the CMF bundles in your own project (@krizon)
        * Multilanguage features
        * ...
    * Reference
        * ChainRouter and DoctrineRouter https://github.com/symfony-cmf/ChainRoutingBundle
        * MenuBundle symfony-cmf
        * ContentBundle symfony-cmf
        * MultilangContentBundle symfony-cmf
        * CoreBundle symfony-cmf
        * PHPCR-ODM related
            * External Link to http://www.doctrine-project.org/projects/phpcr_odm
            * DoctrinePHPCRBundle https://github.com/doctrine/DoctrinePHPCRBundle
            * PHPCRBrowserBundle
            * Sonata PHPCR AdminBundle https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/ (TODO: doc here or in sonata docs?)
