# Phase 0: PHPCR API stabilization
**Lead: David**
* Conclusions on Java -> PHP interface cleanup: 2010-10-19
* https://fosswiki.liip.ch/display/jackalope/From+JCR+to+PHPCR

# Phase 1: Preparation

## Basic Architecture
**Lead: ???**
* Plan for how do we bring stuff together? Slots in the templates, some aggregating controller with a generic plugin system, ...? We need a flexible yet simple way to handle building systems from the building blocks cmf will provide.
* Permissions? (Is the PHPCR permission system right or do we better build a permission system into the CMF for maximum flexibility?)
* PHPCR storage patterns, including i18n

## Jackalope-Jackrabbit
**Lead: David Buchmann**, Helpers??
*Implement the missing basic stuff against Java backend. This must be ready when people start coding the components, so they have something to test against. The PHP version will provide the same interfaces, so switching to that is done in Phase 2 once its ready.*
*Ticket numbers refer to https://jira.liip.ch/browse/JACK*
* Adaptions for JACK-32
* JACK-15: Finish basic read including API tests
* JACK-16: Finish basic write including API tests
* JACK-33: Tutorial for how to use PHPCR
* JACK-11: Implement the JCR-SQL2 interfaces for searching
* JACK-13: Implement the Versioning interfaces
* JACK-12: Finish implementing NodeType
* JACK-14: Implement security interfaces

## PHPCR to Symfony CMF Mapper
**Lead: Benjamin??**, Helpers: ??
Note for this section: There is an Apache project for Java already that does Object/Content mapping which could be a reference: http://incubator.apache.org/graffito/jcr-mapping/index.html

Any PHPCR interface implementation only has two (or three) "entities" of that content domain: Node, Property and Node-Types. We have to have a mapper that translates these entities into plain old php objects (POPO) of the users domain. For example translate a node of the
type "Article" to an object "Application\MyBundle\Entities\Article".

This mapper can have a sort of similar interface to the Doctrine persistence solutions but it would act as a translation/mapping layer only and should not
try to hide the PHPCR interfaces behind it. I have hacked up a Gist with input from jwage and kris yesterday that shows example code: http://gist.github.com/618690

This mapper is a standalone project that can be written and tested against the PHPCR interfaces using a very simple dummy implementation that has only a PHP in memory storage (or phpunit mock objects?).

There are only two different types of methods that actually return nodes from the PHPCR interfaces. The find by path or uuid method exactly return one node. The Find by Query (SQL, XPATH, Lucene) return an array of nodes. A simple API for the mapper would look like this:
http://gist.github.com/618690#file_gistfile1.php
And the usage would be something like:
http://gist.github.com/618690#file_gistfile2.txt

# Phase 2: Implementing

*

## Jackalope-PHP
* PDO Storage Layer (table for nodes with workspace, uuid, json dump. second table for tree per workspace)
* Zend_Lucene for search

## Jackalope-Jackrabbit
* Complete PHPCR API tests
* Hunt bugs
* JACK-8: Performance optimizations
* Fix whatever remains in https://jira.liip.ch/browse/JACK and is relevant