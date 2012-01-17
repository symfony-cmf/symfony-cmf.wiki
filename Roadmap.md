#Roadmap

## Phase 1: Preparation

<table>
<tr><th>Topic</th><th>Status</th><th>Lead</th><th>Notes</th><th>
<tr><td><strike>PHPCR API stabilization</strike></td><td>Done</td><td>dbu</td><td><a href="https://github.com/phpcr/phpcr/blob/master/doc/JCR_TO_PHPCR.txt">JCR to PHPCR</a> | <a href="http://java.net/jira/browse/JSR_333-28">Integration into official JCR standard</a></td></tr>
<tr><td>Jackalope-Jackrabbit</td><td>Usable, ongoing improvements</td><td>dbu, Daniel Barsotti</td><td>Implement the missing basic stuff against Java backend: Liip is working on it, but help welcome. [github](https://github.com/jackalope/jackalope)</td></tr>
<tr><td>PHPCR to Symfony CMF Mapper: doctrine-phpcr-odm</td><td>Usable, ongoing improvements</td><td>lsmith77, dbu</td><td><a href="https://github.com/doctrine/phpcr-odm/">github</a> | <a href="http://www.doctrine-project.org/jira/browse/PHPCR">PHPCR ODM Issue Tracker</a></td></tr>
</table>


## Phase 2: Implementing

Core bundles go into the [symfony-cmf repository](https://github.com/symfony-cmf/symfony-cmf)

### Administration ###
**Lead: lsmith77**  
**Status: In progress**

Build an administration interface infrastructure. Core topics are

* Tree view for editing the menu and for accessing content to edit.
* Integration of phpcr-odm with Sonata AdminBundle. #87

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=Administration)

### Frontend Editing ###
**Lead: ?**  
**Status: POC exists**

* Use create.js as frontend editing tool. 
* Note that the most recent things live in [sandbox fork](https://github.com/liip/cmf-sandbox/tree/iks) and [LiipVieBundle branch](https://github.com/liip/LiipVieBundle/tree/iks)

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=frontend-editing)


### Asset Management ###
**Lead: ?**  
**Status: Todo**

Integrate user managed asset management into the cmf. (For developper managed assets, AsseticBundle is good and we don't need to do anything specific there.)
Both backend and frontend.

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=AssetManagementBundle)

### Menu and routing ###
**Lead: dbu**  
**Status: Mostly done** [ChainRoutingBundle](https://github.com/symfony-cmf/ChainRoutingBundle)

More info at [[Routing and Menu]]

[Missing breadcrum menu](https://github.com/KnpLabs/KnpMenu/issues/24), [Issues routing](https://github.com/symfony-cmf/symfony-cmf/issues?labels=routing)

### i18n ###
**Lead: dbu, briki**  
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
**Lead: ?**  
**Status: Todo**

Build a blog bundle or make a good existing one work with the symfony cmf sandbox. Including comments and RSS feeds.

[Issues](https://github.com/symfony-cmf/symfony-cmf/issues?labels=BlogBundle)

### Page Assembly ###
**Lead: Alain Horner**  
**Status: Todo**

[[PageAssemblyBundle]] with the idea of slots in the templates, some aggregating controller with a generic plugin system, ...? We need a flexible yet simple way to handle building systems from the building blocks cmf will provide. Review 
[SonataPageBundle](https://github.com/sonata-project/SonataPageBundle/) and see if we can integrate this or become compatible. (SonataPageBundle is a rudimentary CMS in one bundle)


### CMF topics without issues ###
*Other important things that should be pushed forward*

* Documentation: Provide a tutorial for the cmf. **Topic leaders push for tutorials for their topics. dbu tries to coordinate overall.**

### Jackalope-RDBMS
**Lead: ?**  
**Status:** Experimental, basic read and write works.

*Implement a pure PHP Jackalope. This must be the RDBMS one, as having a MongoDB/CouchDB one would still mean depending on installing things that are not standard for cheap hosting.*

### Jackalope-Jackrabbit
**Lead: David Buchmann**

* Complete PHPCR API tests
* Hunt bugs
* JACK-8: Performance optimizations (some already happened)
* Fix whatever remains in https://jira.liip.ch/browse/JACK and is relevant

## Phase 3: Feature freeze and cleanup
Some time before release, we have to do a feature freeze and focus on making the things we have work properly. Make sure everything is tested and documented. Provide some tutorials for new users to grasp how to use the cmf.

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
