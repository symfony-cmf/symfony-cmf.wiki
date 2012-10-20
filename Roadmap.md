#Roadmap

The goal is to have a stable release ready for Symfony2.2, scheduled for February 2013. This would require going to beta before the end of 2012, ideally moving to RC phase in December or January.

## Phase 1: Preparation

<table>
<tr><th>Topic</th><th>Status</th><th>Lead</th><th>Notes</th></tr>
<tr><td><strike>PHPCR API stabilization</strike></td><td>Done</td><td>dbu</td><td><a href="https://github.com/phpcr/phpcr/blob/master/doc/JCR_TO_PHPCR.txt">JCR to PHPCR</a> | <a href="http://java.net/jira/browse/JSR_333-28">Integration into official JCR standard</a></td></tr>
<tr><td>Jackalope-Jackrabbit</td><td>Usable, ongoing improvements</td><td>dbu, Daniel Barsotti</td><td>Implement against Java backend: Liip working on it, help welcome. <a href="https://github.com/jackalope/jackalope">github</a></td></tr>
<tr><td>doctrine-phpcr-odm</td><td>Usable, ongoing improvements</td><td>lsmith77, dbu</td><td><a href="https://github.com/doctrine/phpcr-odm/">github</a> | <a href="http://www.doctrine-project.org/jira/browse/PHPCR">PHPCR ODM Issue Tracker</a></td></tr>
</table>


## Phase 2: Implementing


<table>
<tr><th>Prio</th><th>Topic</th><th>Status</th><th>Lead</th><th>Devs</th><th>Notes</th></tr>
<tr><td>MUST</td><td>Administration</td><td>In progress</td><td>nacmartin</td><td>jakuza</td><td>Needing references and children and a tree view: <a href="https://github.com/symfony-cmf/symfony-cmf/wiki/Admin-Interface">Admin Interface</a></td></tr>
<tr><td>MUST</td><td>Frontend Editing</td><td>Almost there</td><td>?</td><td></td><td>Use create.js. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=frontend-editing">Issues</a>. Most recent POC lives in <a href="https://github.com/liip/cmf-sandbox/tree/LiipCreateBundle">sandbox fork</a> and <a href="https://github.com/liip/LiipVieBundle/tree/iks">LiipVieBundle branch</a></td></tr>
<tr><td>MUST</td><td>Menu and routing</td><td>Ready to use</td><td>dbu</td><td>uwej711</td><td><a href="https://github.com/symfony-cmf/RoutingExtraBundle">RoutingExtraBundle</a>, more info at <a href="https://github.com/symfony-cmf/symfony-cmf/wiki/Routing-and-Menu">Routing and Menu</a>. <a href="https://github.com/KnpLabs/KnpMenu/issues/24">Missing breadcrumb menu</a>, <a href="https://github.com/symfony-cmf/Routing/issues">Issues routing</a></td></tr>
<tr><td>MUST</td><td>Jackalope-doctrine-dbal</td><td>Ready to use</td><td>adou600 (stage at liip)</td><td>lsmith77, dbu, petesiss<td>Works, performance is also acceptable, on going performance optimizations and feature additions</td></tr>
<tr><td>MUST</td><td>Documentation</td><td>In progress</td><td>krizon</td><td>dbu</td><td>Provide a overall tutorial and reference documentation for the cmf components. <a href="https://github.com/symfony-cmf/symfony-cmf/wiki/Documentation-Planning">Planning</a>, current state see http://symfony-cmf.readthedocs.org/en/latest/index.html</td></tr>
<tr><td>MUST</td><td>Blocks</td><td>Ready to use</td><td>elhornair</td><td>uwej711, rande</td><td>Based on SonataBlockBundle. See <a href="https://github.com/symfony-cmf/symfony-cmf/wiki/BlockBundle">BlockBundle</a>, <a href="https://github.com/symfony-cmf/BlockBundle/issues">BlockBundle issues</td></tr>
<tr><td>MUST</td><td><strike>i18n</strike></td><td>DONE</td><td>brki</td><td>dbu</td><td>MultilangContentBundle is refactored into phpcr-odm. Routing is locale aware</td></tr>
<tr><td>SHOULD</td><td>Asset Management</td><td>TODO</td><td>rande(?)</td><td></td><td>Integrate user managed assets into the cmf. We have basic image upload in CreateBundle, look into SonataMediaBundle. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=AssetManagementBundle">Issues</a></td></tr>
<tr><td>COULD</td><td><strike>Blog example (incl. RSS)</strike></td><td>DONE</td><td>lsmith77</td><td></td><td>See <a href="https://github.com/symfony-cmf/symfony-cmf-website">symfony CMF website code</a></td></tr>
<tr><td>COULD</td><td>Security</td><td>TODO</td><td>uwej711</td><td></td><td>Have some sort of authorization system to have content with limited access. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=security">Issues</a>. <strong>For 1.0 we provide minimal role based security</strong></td></tr>
<tr><td>COULD</td><td><strike>Search</strike></td><td>DONE</td><td>lsmith77</td><td></td><td><a href="https://github.com/symfony-cmf/SearchBundle">SearchBundle</a> integrated into the sandbox.</td></tr>
<tr><td>MUST</td><td>XML Import/Export</td><td>In progress</td><td>dbu</td><td></td><td>Commands to export/import are in place, but round-trip dump/reimport fails.</td></tr>
</table>

## Phase 3: Feature freeze and cleanup
Some time before release, we have to do a feature freeze and focus on making the things we have work properly. Make sure everything is tested and documented. Provide some tutorials for new users to grasp how to use the cmf.

## Phase 4: Later (nice to haves)

* Jackalope
  * integrate Jackalope with Solr/ElasticSearch
  * metadata/node cache
* Jackalope-Doctrine-DBAL
  * basic full text search (just LIKE '%foo%' or custom inverted index)
* Jackalope-Jackrabbit
    * Complete PHPCR API tests
    * Hunt bugs
    * Fix whatever remains in the issues
* Jackalope-CouchDB, [Jackalope-MongoDB](https://github.com/chirimoya/jackalope)
* multi domain: same content in different looks. (the menu and navigation bundles are built with this in mind)
* multi tenant: one instance with multiple separate sites. (phpcr workspaces should make this fairly easy, the menu and navigation bundles are built with this in mind, needs checks on security and acl)
* linear workflow: draft, ready, published, archived... (we have a basic publish workflow solution in CoreBundle)
  * page preview of drafts with access control
* linear versioning control in admin backend (the phpcr level is implemented in jackalope-jackrabbit and phpcr-odm supports it)
* <strike>multiple output filter (PDF, print view, RSS feeds, etc.)</strike> (added support for _format)
* deployment mechanism: for code and content
* search client infrastructure
* <strike>sitemap: widget that may be used by other widgets in order to place nodes into the sitemap at creation (f.e. article widget places the article in the right place in the nav structure at creation), manage sitemap via an overview</strike> (already possible with the MenuBundle)
* archive (cheap)
* integrate SonataCacheBundle
* integrate SonataPageBundle