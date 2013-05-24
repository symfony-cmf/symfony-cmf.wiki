IRC transcripts: http://irclog.codelabs.nl/transcript/symfony-cmf/2013-05-24

People:

dbu:
* merged changes to the PHPCR ODM mapping https://github.com/doctrine/phpcr-odm/pull/279 (*BC break*)
* working on mapping compiler pass in RoutingBundle to enable support for the ORM mapping
* merged that the route provider can fetch the document manager dynamically by name
* small updates to SimpleCmsBundle to get it up to date with RoutingBundle change

dantleech:
* started working on making the root menu node a seperate document
* implementing the publish workflow interface for the menu nodes, which will affect CoreBundle by adding an admin extension
* registered some ideas for implementing joins in the phpcr-odm
* found some dependency issue yesterday with the createbundle related to assetic (which also breaks composer install for cmf-sandbox)

rmsint:
* nothing to report, getting back from vacation

sjopet:
* worked on simple pager https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/pull/119
* mainly worked on https://github.com/symfony-cmf/BlockBundle/issues/50 .. making good progress
* looking into the admin bundle extensions a bit more and have some things i need to fix regarding translations

Willem-Jan:
* JOIN PR for Jackalope Doctrine DBAL was merged
* still needs to check if the new join tests pass with Jackrabbit https://github.com/phpcr/phpcr-api-tests/pull/102

General:
* symfony_cmf prefix removal (dantleech)
* composer install issue with cmf-sandbox (sjopet)
* hallo.js vs X and image upload (lsmith)
* ODM QueryBuilder join support (and i18n) (Willem-Jan)
* next round of release tagging (lsmith)
* block settings feature question (rmsint)
* eko/feedbundle zend dependencies (sjopet) -> move the dependency from require to suggest for now (sjopet)