#Roadmap

**[[Content Repository Release 1.0]] is a plan to get PHPCR, Jackalope and PHPCR-ODM stable, a pre-condition for a stable releases of the CMF bundles.**

## CMF Applications/Bundles

### Applications/Bundles for 1.0

For outstanding issues, see the 1.0 milestones in the github project, for an overview the [dashboard](http://cmf.davidbu.ch/?q=&facets[Milestones][]=1.0&facets[Milestones][]=1.1).

* **FC**: Considered to be **feature complete**
* **BE**: All relevant bugs and enhancements considered to be fixed and done
* **RF**: Refactoring complete
* **UT**: Unit tests considered complete - each class has its own unit test
* **IT**: Integration (functional) test(s) considered complete - the bundle has a web-test-case test application. That does at least simple assertions on all integrations (e.g. test sonata admin, test doctrine event listeners).
* **DC**: Docs considered complete (both introduction and bundle doc). See also [this github issue](https://github.com/symfony-cmf/symfony-cmf-docs/issues/262) and please update when doc is fine there as well.

| Applications    | FC | RF | BE | IT | FT | DC | Owner        | Reviewed by
|-----------------|----|----|----|----|----|----|--------------|-------------
| Sandbox         | x  |    | x  |    |    |    | *free*       |
| Standard Edition|    |    |    |    |    |    | @lsmith77    |

| Bundle                    | FC | RF | BE | IT | FT | DC | Owner        | Reviewed by
|---------------------------|----|----|----|----|----|----|--------------|-------------
| RoutingBundle             | x  | x  | x  | x  | x  | x  | @dbu         |
| MenuBundle                | x  | x  | x  |    |    |    | @dantleech   |
| CoreBundle                | x  | x  | x  |    |    | x  | @lsmith77    |
| ContentBundle             | x  | x  | x  |    |    | x  | @dantleech   |
| (p) BlockBundle           | x  | x  | x  |    |    | x  | @rmsint      |
| MediaBundle               | x  | x  |    |    |    |    | @rmsint?     |
| (p) SimpleCmsBundle       | x  | x  | x  |    |    | x  | @lsmith77    |
| SonataDoctrinePhpcrBundle |    |    |    |    |    |    | @sjopet      |
| TreeBrowserBundle         | x  | x  | x  |    |    |    | @dantleech?  |
| DoctrinePHPCRBundle       | x  |    | x  |    |    |    | @dbu         |

(p) - Priority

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
<tr><td>MUST</td><td>Frontend Editing</td><td>Ready to use</td><td>dbu</td><td></td><td>Main issue now us adding "collection" support to enable creating new content. There is a <a href="https://github.com/symfony-cmf/symfony-cmf-website/pull/9">PR open</a> to add this into the CMF website.</td></tr>
<tr><td>MUST</td><td><strike>XML Import/Export</strike></td><td>DONE</td><td>dbu</td><td></td><td></td></tr>
<tr><td>MUST</td><td><strike>Menu and routing</strike></td><td>DONE</td><td>dbu</td><td>uwej711</td><td>For CMF 1.1 we will have to look into Knp Menu 2.x as the 1.x version reads out the entire menu tree before deciding what actually needs to be rendered.</td></tr>
<tr><td>MUST</td><td>Documentation</td><td>Ready to use</td><td>WouterJ</td><td>dbu</td><td>Documentation for all pieces is in place, but neither complete nor particularly accessible for beginners.</td></tr>
<tr><td>MUST</td><td><strike>Blocks</strike></td><td>DONE</td><td>elhornair</td><td>uwej711, rande</td><td></td></tr>
<tr><td>MUST</td><td><strike>Administration</strike></td><td>DONE</td><td>nacmartin</td><td>jakuza</td><td></td></tr>
<tr><td>MUST</td><td><strike>i18n</strike></td><td>DONE</td><td>brki</td><td>dbu</td><td>MultilangContentBundle is refactored into phpcr-odm. Routing is locale aware</td></tr>
<tr><td>SHOULD</td><td>Asset Management</td><td>TODO</td><td>rmsint</td><td>dbu</td><td><a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=AssetManagementBundle">Issues</a></td></tr>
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
* deployment mechanism: for code and content
* <strike>sitemap: widget that may be used by other widgets in order to place nodes into the sitemap at creation (f.e. article widget places the article in the right place in the nav structure at creation), manage sitemap via an overview</strike> (already possible with the MenuBundle or SonataSEOBundle)
* archive (cheap)
* integrate SonataSEOBundle (anything that needs to be done here?)
* integrate SonataPageBundle

### Done
* <strike>integrate SonataCacheBundle</strike> (DONE)
* <strike>integrate SonataMediaBundle</strike> (DONE)
* <strike>multiple output filter (PDF, print view, RSS feeds, etc.)</strike> (added support for _format)
