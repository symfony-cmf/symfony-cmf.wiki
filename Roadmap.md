#Roadmap

## Phase 1: Preparation

### <strike>PHPCR API stabilization</strike>
**Status:** Done

Largely done, minor performance related tweaks might be needed.

* https://github.com/phpcr/phpcr/blob/master/doc/JCR_TO_PHPCR.txt
* http://java.net/jira/browse/JSR_333-28

### Jackalope-Jackrabbit
**Lead: David Buchmann**, Daniel Barsotti  
**Status:** Well usable, ongoing improvements

* Implement the missing basic stuff against Java backend: Liip is working on it. Ready to be developped on.

*Ticket numbers refer to https://jira.liip.ch/browse/JACK*

* <strike>Adaptions for JACK-32</strike>
* <strike>JACK-15: Finish basic read including API tests</strike>
* <strike>JACK-16: Finish basic write including API tests (the important features are working, but the task is epic)</strike>
* <strike>JACK-33: Tutorial for how to use PHPCR</strike>
* <strike>JACK-11: Implement the JCR-SQL2 interfaces for searching</strike>
* <strike>JACK-13: Finish implementing Versioning (get single versions - getting all versions is implemented)</strike>
* JACK-14: Implement access control interfaces

### PHPCR to Symfony CMF Mapper: doctrine-phpcr-odm

**Status:** Usable, ongoing improvements

Provide a glue library that maps cmf objects into the PHPCR. [[https://github.com/doctrine/phpcr-odm/]]

The [PHPCR ODM Issue Tracker](http://www.doctrine-project.org/jira/browse/PHPCR) list things that should be done or are in progress.


## Phase 2: Implementing

Core bundles go into the [symfony-cmf repository](https://github.com/symfony-cmf/symfony-cmf)

### Administration ###
**Lead: lsmith77**
**Status: In progress**

Build an administration interface infrastructure. Core topics are

* Tree view for editing the menu and for accessing content to edit.
* Integration of phpcr-odm with Sonata AdminBundle. #87

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=Administration)

### Asset Management ###
**Lead: lsmith77**
**Status: Todo**

Integrate user managed asset management into the cmf. (For developper managed assets, AsseticBundle is good and we don't need to do anything specific there.)
Both backend and frontend.

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=AssetManagementBundle)

### Menu and routing ###
**Lead: dbu**
**Status: Mostly done**

* Menu is built with the KnpMenuBundle infrastructure
    * Menu entries can be just an URL, a route or a reference to a content
* For content, URL is built as a tree in the repository with references to content (allows for multilang and to have different trees to the same content)

More info at [[Routing and Menu]]

[Issues menu](https://github.com/symfony-cmf/symfony-cmf/issues?labels=menu), [Issues routing](https://github.com/symfony-cmf/symfony-cmf/issues?labels=routing)

### i18n ###
**Lead: p16**
**Status: In progress**

Make sure the translation things work properly. 

* Menu and URL handled in topic Menu and Routing
* <strike>Translation of content: Review the current [[MultilangContentBundle]]</strike> (this was refactored into phpcr-odm itself. the refactoring is done)

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=I18N)


### Security ###
**Lead: uwej711**
**Status: Todo**

Have some sort of authorization system to have content with limited access.

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=security)

### Standard Content ###
**Lead: ???**
**Status: Todo**

Build a blog bundle or make a good existing one work with the symfony cmf sandbox. Including comments and RSS feeds.

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=BlogBundle)

### CMF topics without issues ###
*Other important things that should be pushed forward*

* [[PageAssemblyBundle]] Slots in the templates, some aggregating controller with a generic plugin system, ...? We need a flexible yet simple way to handle building systems from the building blocks cmf will provide. Review 
[SonataPageBundle](https://github.com/sonata-project/SonataPageBundle/) and see if we can integrate this or become compatible. (SonataPageBundle is a rudimentary CMS in one bundle)
* Documentation: Provide a tutorial for the cmf. **Topic leaders push for tutorials for their topics. dbu tries to coordinate overall.**

### Jackalope-RDBMS
**Lead: Benjamin Eberlein**  
**Status:** Experimental, basic read and write works.

*Implement a pure PHP Jackalope. This must be the RDBMS one, as having a MongoDB/CouchDB one would still mean depending on installing things that are not standard for cheap hosting.*
* Search adapter - Provide default of Zend_Search_Lucene but allow for others such as a Solr.

### Jackalope-Jackrabbit
**Lead: David Buchmann**

* Complete PHPCR API tests
* Hunt bugs
* JACK-8: Performance optimizations (some already happened)
* Fix whatever remains in https://jira.liip.ch/browse/JACK and is relevant

## Phase 3: Feature freeze and cleanup
Sometimes before release, we have to do a feature freeze and focus on making the things we have work properly. Make sure everything is tested and documented. Provide some tutorials for new users to grasp how to use the cmf.

## Phase 4: Nice to haves

* Jackalope-MongoDB, [Jackalope-CouchDB](https://github.com/chirimoya/jackalope)
* multidomain: same content in different looks. (the menu and navigation bundles are built with this in mind)
* multi tenant: one instance with multiple separate sites. (the menu and navigation bundles are built with this in mind, needs checks on security and acl)
* linear workflow: draft, ready, published, archived...
* linear versioning control in admin backend (the phpcr level is implemented in jackalope-jackrabbit)
* multiple output filter
* deployment mechanism: for code and content
* search client infrastructure
* archive (cheap)
