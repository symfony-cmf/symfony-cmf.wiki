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

fazy:
* Currently trying to get RoutingBundle to play nicely with multiple workspaces and preview/publish workflow (https://github.com/symfony-cmf/RoutingBundle/pull/97  is merged but there are follow-up comments, and I'm working on a second PR)
* After that I'll revisit the similar changes I've made in BlockBundle, which should result in another PR along the same lines.
* Also as per https://java.net/jira/browse/JSR_333-70?page=com.atlassian.jira.plugin.system.issuetabpanels:comment-tabpanel&focusedCommentId=364378#action_364378 regarding the problem with node->update cascading the update operation to ALL children there is viable fix in the JCR 2.1 draft, although there are still questions about the current Jackrabbit behavior

General:
* symfony_cmf prefix removal (dantleech) -> we will merge ASAP once we have the 2.2.3 tag for BlockBundle
* next round of release tagging (lsmith) -> dbu will do new tags on monday/tuesday
* composer install issue with cmf-sandbox and assetic (sjopet) -> dbu tested it with a fresh install and it seems to be ok
* hallo.js vs X and image upload (lsmith) -> tinymce was noted as another option, requirements are integration with create.js/SonataAdminBundle, simple text editing, image upload, discuss further on the list
* ODM QueryBuilder join support (and i18n) (Willem-Jan) -> some initial ideas https://github.com/doctrine/phpcr-odm/pull/285/files, "->leftJoin($qb->src()->nodeType('foo'), $qb->joinCon()->children());" vs. "->joinChildren($qb->..., 'left')" vs. "->joinChildrenLeft()", no __call() use, try to follow ORM, dantleech and Willem-Jan will continue with the topic and create a WIP 
* block settings feature question (rmsint) -> do nothing for now
* eko/feedbundle zend dependencies (sjopet) -> its already only an optional, ie. suggest, dependency, however drupal guys are looking to reduce the feed dependencies, lsmith noticed that currently it also needs zend-servicemanager https://github.com/eko/FeedBundle/issues/20