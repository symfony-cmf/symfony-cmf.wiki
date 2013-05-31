#Roadmap

**[[Content Repository Release 1.0]] is a plan to get PHPCR, Jackalope and PHPCR-ODM stable by end of May, a pre-condition for a stable releases of the CMF bundles.**

## CMF Applications/Bundles

### Applications/Bundles for 1.0

* **FC**: Considered to be **feature complete**
* **BE**: All relevant bugs and enhancements considered to be fixed and done
* **RF**: Refactoring complete
* **UT**: Unit tests considered complete - each class has its own unit test
* **IT**: Integration (functional) test(s) considered complete - the bundle has a web-test-case test application. That does at least simple assertions on all integrations (e.g. test sonata admin, test doctrine event listeners).
* **DC**: Docs considered complete (both introduction and bundle doc).

| Applications    | FC | RF | BE | IT | FT | DC | Owner        | Reviewed by
|-----------------|----|----|----|----|----|----|--------------|-------------
| Sandbox         |    |    |    |    |    |    | *free*       |
| Standard Edition|    |    |    |    |    |    | @lsmith77    |

| Bundle                    | FC | RF | BE | IT | FT | DC | Owner        | Reviewed by
|---------------------------|----|----|----|----|----|----|--------------|-------------
| RoutingBundle             | x  |    |    |    |    |    | @dbu         |
| MenuBundle                |    |    |    |    |    |    | @dantleech   |
| BlockBundle               |    |    |    |    |    |    | @rmsint      |
| MediaBundle               |    |    |    |    |    |    | *free*       |
| ContentBundle             |    |    |    |    |    |    | *free*       |
| CoreBundle                |    |    |    |    |    |    | @lsmith77    |
| SimpleCmsBundle           |    |    |    |    |    |    | @lsmith77    |
| SonataDoctrinePhpcrBundle |    |    |    |    |    |    | @sjopet?     |
| TreeBrowserBundle         |    |    |    |    |    |    | *free*       |
| DoctrinePHPCRBundle       |    |    |    |    |    |    | @dbu?        |

Bundles that do not necessarily have to have a stable release:

| Bundle                    | FC | RF | BE | IT | FT | DC | Owner        | Reviewed by
|---------------------------|----|----|----|----|----|----|--------------|-------------
| CreateBundle              |    |    |    |    |    |    | @dbu?        |
| SearchBundle              |    |    |    |    |    |    | @lsmith77    |
| RoutingAutoBundle         |    |    |    |    |    |    | @dantleech?  |
| BlogBundle                |    |    |    |    |    |    | @dantleech?  |

### Abstract goals

<table>
<tr><th>Prio</th><th>Topic</th><th>Status</th><th>Lead</th><th>Devs</th><th>Notes</th></tr>
<tr><td>MUST</td><td>Frontend Editing</td><td>Ready to use</td><td>dbu, adou600</td><td></td><td>Main issue now us adding "collection" support to enable creating new content. There is a <a href="https://github.com/symfony-cmf/symfony-cmf-website/pull/9">PR open</a> to add this into the CMF website.</td></tr>
<tr><td>MUST</td><td>XML Import/Export</td><td>In progress</td><td>dbu</td><td></td><td>Commands to export/import are in place, but round-trip dump/reimport fails.</td></tr>
<tr><td>MUST</td><td>Menu and routing</td><td>Ready to use</td><td>dbu</td><td>uwej711</td><td>The main issue is that KnpMenu currently reads out the entire menu tree before deciding what actually needs to be rendered. This will hopefully change with the 2.x version.</td></tr>
<tr><td>MUST</td><td>Documentation</td><td>Ready to use</td><td>krizon</td><td>dbu</td><td>Documentation for all pieces is in place, but neither complete nor particularly accessible for beginners.</td></tr>
<tr><td>MUST</td><td>Blocks</td><td>Ready to use</td><td>elhornair</td><td>uwej711, rande</td><td>Should be added to the Symfony2 CMF SE.</td></tr>
<tr><td>MUST</td><td>Administration</td><td>Ready to use</td><td>nacmartin</td><td>jakuza</td><td>Needing references and children and a tree view: <a href="https://github.com/symfony-cmf/symfony-cmf/wiki/Admin-Interface">Admin Interface</a></td></tr>
<tr><td>MUST</td><td><strike>i18n</strike></td><td>DONE</td><td>brki</td><td>dbu</td><td>MultilangContentBundle is refactored into phpcr-odm. Routing is locale aware</td></tr>
<tr><td>SHOULD</td><td>Asset Management</td><td>TODO</td><td>rande(?)</td><td></td><td>WIP: <a href="https://github.com/symfony-cmf/cmf-sandbox/pull/159">CMF Sandbox SonataMediaBundle integration</a>, <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=AssetManagementBundle">Issues</a></td></tr>
<tr><td>COULD</td><td><strike>Blog example (incl. RSS)</strike></td><td>DONE</td><td>lsmith77</td><td></td><td>See <a href="https://github.com/symfony-cmf/symfony-cmf-website">symfony CMF website code</a></td></tr>
<tr><td>COULD</td><td>Security</td><td>TODO</td><td>uwej711</td><td></td><td>Have some sort of authorization system to have content with limited access. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=security">Issues</a>. <strong>For 1.0 we provide minimal role based security</strong></td></tr>
<tr><td>COULD</td><td><strike>Search</strike></td><td>DONE</td><td>lsmith77</td><td></td><td><a href="https://github.com/symfony-cmf/SearchBundle">SearchBundle</a> integrated into the sandbox.</td></tr>
</table>

## Phase 3: Feature freeze and cleanup
Some time before release, we have to do a feature freeze and focus on making the things we have work properly. Make sure everything is tested and documented. Provide some tutorials for new users to grasp how to use the cmf.

## Phase 4: Later (nice to haves)

* Jackalope
  * [indexing into ES/Solr](https://github.com/jackalope/jackalope-doctrine-dbal/issues/14)
  * move Doctrine DBAL metadata/node cache to Jackalope (potentially add a query cache)
* Jackalope-Doctrine-DBAL
  * <strike>basic full text search (just LIKE '%foo%' or custom inverted index)</strike>
  * versioning
* Jackalope-Jackrabbit
    * Complete PHPCR API tests
* Jackalope-CouchDB, [Jackalope-MongoDB](https://github.com/chirimoya/jackalope)
* generic PHPCR UI app
* multi domain: same content in different looks. (the menu and navigation bundles are built with this in mind)
* multi tenant: one instance with multiple separate sites. (phpcr workspaces should make this fairly easy, the menu and navigation bundles are built with this in mind, needs checks on security and acl)
* linear workflow: draft, ready, published, archived... (we have a basic publish workflow solution in CoreBundle)
  * page preview of drafts with access control
* linear versioning control in admin backend (the phpcr level is implemented in jackalope-jackrabbit and phpcr-odm supports it)
* <strike>multiple output filter (PDF, print view, RSS feeds, etc.)</strike> (added support for _format)
* deployment mechanism: for code and content
* <strike>sitemap: widget that may be used by other widgets in order to place nodes into the sitemap at creation (f.e. article widget places the article in the right place in the nav structure at creation), manage sitemap via an overview</strike> (already possible with the MenuBundle or SonataSEOBundle)
* archive (cheap)
* <strike>integrate SonataCacheBundle</strike> (DONE)
* <strike>integrate SonataMediaBundle</strike> (DONE)
* integrate SonataSEOBundle (anything that needs to be done here?)
* integrate SonataPageBundle