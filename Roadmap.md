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

Provide a glue library that maps cmf objects into the PHPCR. See [[PHPCR CMF Mapper]] for details.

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