IRC transcription:

    http://irclog.codelabs.nl/transcript/symfony-cmf/2013-05-17

People
======

Dan 
---

* worked on removing symfony_cmf_ prefix from  bundles
* Refactored PublishWorkFlowChecker to remove request
* Submitted PR to reveal problem in RoutingBundle

Fazy
----

* Preparing presentation for Brighton PHP on Monday
* Has implemented RoutingBundle into his project
* Wants to try and improve the RoutingBundle docs
* Working on Workspace cloning issues, will publish
  docs when issues completed

Lsmith
------

* Worked on cmf_next/prev: https://github.com/symfony-cmf/CoreBundle/pull/32
* Should create a ticket for ensuring order of child nodes in DoctrinePhpcrBundle

nikolaPetkanski
---------------

* Working with ckEditor trying to get place holder support working
  https://groups.google.com/forum/?fromgroups#!topic/symfony-cmf-devs/uqAB50HzJBQ

Sjopet
------

* Opened PR for sonata extensions:
    https://github.com/sonata-project/SonataAdminBundle/pull/1340
  and updated docs for same PR
* Will look at https://github.com/symfony-cmf/BlockBundle/issues/50 (listing
  all block types in one list)

Willem-Jan
----------

 * Working on JOIN support in Jackalope-Doctrine-Dbal

General
=======

* TinyMCE support in createbundle
* Editor/Parser configuration abstraction?
* Lsmith asks Sjopet if he wants to work on a simpler pager:
  https://github.com/sonata-project/SonataAdminBundle/issues/1320
* DBU has added milestone filtering to http://cmf.davidbu.ch
* DBU merged menu voters https://github.com/symfony-cmf/MenuBundle/pull/49

Testing
=======

* Should be more strict about having tests
* To use IcTestBundle or not
* sjopet: Maybe a generic test for all routes in the cmf-sandbox