#Roadmap

There are several phases. The main implementation work will happen in Phase 2. We have to start Phase 1 ASAP, so the road gets clear for Phase 2.
We hope to have CMF ready when Symfony2 gets published as stable release. The date for Phase 3 is thus spring 2011.

## Phase 1: Preparation

### Basic Architecture
**Lead: ???**

* Plan how we bring stuff together. Slots in the templates, some aggregating controller with a generic plugin system, ...? We need a flexible yet simple way to handle building systems from the building blocks cmf will provide.
* Permissions? (Is the PHPCR permission system right or do we better build a permission system into the CMF for maximum flexibility?)
* PHPCR storage patterns, including i18n

### PHPCR API stabilization
**Lead: David Buchmann**

Planned to work on in May and June 2011 @liip, together with the JCR authors.

* Final decision if anything is missing
* https://github.com/phpcr/phpcr/blob/master/doc/JCR_TO_PHPCR.txt
* http://java.net/jira/browse/JSR_333-28

### Jackalope-Jackrabbit
**Lead: David Buchmann**, Daniel Barsotti

Planned to work on in May 2011 @liip.

*Implement the missing basic stuff against Java backend. This must be ready when people start coding the components, so they have something to test against. The PHP version will provide the same interfaces, so switching to that is done in Phase 2 once its ready.*

*Ticket numbers refer to https://jira.liip.ch/browse/JACK*

* Adaptions for JACK-32
* <strike>JACK-15: Finish basic read including API tests</strike>
* JACK-16: Finish basic write including API tests (lots of progress, but the task is epic)
* <strike>JACK-33: Tutorial for how to use PHPCR</strike>
* <strike>JACK-11: Implement the JCR-SQL2 interfaces for searching</strike>
* <strike>JACK-13: Finish implementing Versioning (get single versions - getting all versions is implemented)</strike>
* JACK-12: Finish implementing NodeType
* JACK-14: Implement security interfaces

### PHPCR to Symfony CMF Mapper: doctrine-phpcr-odm

Provide a glue library that maps cmf objects into the PHPCR. [[https://github.com/doctrine/phpcr-odm/]]

The [PHPCR ODM Roadmap](https://github.com/doctrine/phpcr-odm/wiki/Roadmap) can be found over at the phpcr-odm github project.


## Phase 2: Implementing
**Please somebody update this section :-)** How do we split teams? On the mailing list, only Frontend/Admin generator got mentioned. I feel that the [[Rough Time Estimates]] list could be split onto more than one team, once the foundation architecture has been designed.

Core bundles go into https://github.com/symfony-cmf/symfony-cmf

* <strike>basic ContentBundle</strike> (done, part of symfony-cmf)
* blog, article, news widget
* galleries widget collect resources of a type together (not only images but maybe other stuff too)
* <strike>sitemap (block with pieces of the navigation like menu, breadcrumb, full sitemap)</strike> (done, part of symfony-cmf)
* multidomain (same content in different looks)
* multi tenant (one instance with multiple separate sites)
* content asset management (images, files). ImagineBundle integration, Sonata MediaBundle integration?
* i18n, l10n (support symfony2 core concepts). Some work done in symfony-cmf
* linear workflow (draft, ready, published, archived...)
* authentication & authorization
* linear versioning control in interfaces
* multiple output filter
* deployment mechanism (for code and content)
* search client infrastructure
* archive (cheap)
* routing of user path to backend repository paths (SEO etc)

See also [[Feature Voting]]

### Jackalope-RDBMS

*Implement a pure PHP Jackalope. This must be the RDBMS one, as having a MongoDB/CouchDB one would still mean depending on installing things that are not standard for cheap hosting.*

* RDBMS Storage Layer (table for nodes with workspace, uuid, json dump. second table for tree per workspace)
* Search adapter - Provide default of Zend_Search_Lucene but allow for others such as a Solr.

Work in progress on Jackalope in the DoctrineDBAL branch:
https://github.com/jackalope/jackalope/tree/DoctrineDBAL

### Jackalope-Jackrabbit

* Complete PHPCR API tests
* Hunt bugs
* JACK-8: Performance optimizations
* Fix whatever remains in https://jira.liip.ch/browse/JACK and is relevant

## Phase 3: Feature freeze and cleanup
Sometimes before release, we have to do a feature freeze and focus on making the things we have work properly. Make sure everything is tested and documented. Provide some tutorials for new users to grasp how to use the cmf.

## Phase 4: Nice to haves

* Jackalope-MongoDB, Jackalope-CouchDB