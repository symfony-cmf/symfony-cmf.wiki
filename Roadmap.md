#Roadmap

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
<tr><td>MUST</td><td>Administration</td><td>In progress</td><td>nacmartin</td><td>jakuza</td><td>Needing references and children and a tree view. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=Administration">Issues symfony-cmf</a> and at sonata admin bundle: <a href="https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/17">parent/child relation #17</a>,
<a href="https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/23">moving a document #23</a>,
<a href="https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/24">select reference #24</a>,
<a href="https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/25">add/edit referenced document inline #25</a>,
<a href="https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/6">tree view #6</a>,
<a href="https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/26">Multilanguage #26</a> </td></tr>
<tr><td>MUST</td><td>Menu and routing</td><td>Ready to use</td><td>dbu</td><td>uwej711</td><td><a href="https://github.com/symfony-cmf/RoutingExtraBundle">RoutingExtraBundle</a>, more info at <a href="https://github.com/symfony-cmf/symfony-cmf/wiki/Routing-and-Menu">Routing and Menu</a>. <a href="https://github.com/KnpLabs/KnpMenu/issues/24">Missing breadcrumb menu</a>, <a href="https://github.com/symfony-cmf/Routing/issues">Issues routing</a></td></tr>
<tr><td>MUST</td><td>Jackalope-doctrine-dbal</td><td>In progress</td><td>adou600 (stage at liip)</td><td>lsmith77, dbu, damz(?)<td>Finish doctrine-dbal transport for basic operations to remove requirement for Java backend</td></tr>
<tr><td>MUST</td><td>Documentation</td><td>In progress</td><td>krizon</td><td>dbu</td><td>Provide a overall tutorial and reference documentation for the cmf components. <a href="https://github.com/symfony-cmf/symfony-cmf/wiki/Documentation-Planning">Planning</a></td></tr>
<tr><td>MUST</td><td>Blocks</td><td>In progress</td><td>elhornair</td><td>uwej711, rande</td><td>Need a flexible yet simple way to handle building sites from building blocks cmf components provide. See <a href="https://github.com/symfony-cmf/symfony-cmf/wiki/BlockBundle">BlockBundle</a>, <a href="https://github.com/symfony-cmf/BlockBundle/issues">BlockBundle issues</td></tr>
<tr><td>DONE</td><td>i18n</td><td>DONE</td><td>brki</td><td>dbu</td><td>MultilangContentBundle is refactored into phpcr-odm. Routing is locale aware</td></tr>
<tr><td>SHOULD</td><td>Asset Management</td><td>TODO</td><td>rande(?)</td><td></td><td>Integrate user managed assets into the cmf. (For developper managed assets, AsseticBundle is good and we don't need to do anything specific there.) Both backend and frontend. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=AssetManagementBundle">Issues</a></td></tr>
<tr><td>COULD</td><td>Standard Content</td><td>TODO</td><td>?</td><td></td><td>Build a blog bundle or make a good existing one work with the symfony cmf sandbox. Including comments and RSS feeds. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=BlogBundle">Issues</a>.</td></tr>
<tr><td>COULD</td><td>Frontend Editing</td><td>POC exists</td><td>?</td><td></td><td>Use create.js. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=frontend-editing">Issues</a>. Most recent POC lives in <a href="https://github.com/liip/cmf-sandbox/tree/iks">sandbox fork</a> and <a href="https://github.com/liip/LiipVieBundle/tree/iks">LiipVieBundle branch</a></td></tr>
<tr><td>COULD</td><td>Security</td><td>TODO</td><td>uwej711</td><td></td><td>Have some sort of authorization system to have content with limited access. <a href="https://github.com/symfony-cmf/symfony-cmf/issues?labels=security">Issues</a>. <strong>If not in 1.0: users will just need to use normal s2 access control things</strong></td></tr>
</table>

## Phase 3: Feature freeze and cleanup
Some time before release, we have to do a feature freeze and focus on making the things we have work properly. Make sure everything is tested and documented. Provide some tutorials for new users to grasp how to use the cmf.

## Phase 4: Later

* Jackalope-Jackrabbit
    * Complete PHPCR API tests
    * Hunt bugs
    * Fix whatever remains in the issues
* Jackalope-CouchDB, [Jackalope-MongoDB](https://github.com/chirimoya/jackalope)
* multidomain: same content in different looks. (the menu and navigation bundles are built with this in mind)
* multi tenant: one instance with multiple separate sites. (the menu and navigation bundles are built with this in mind, needs checks on security and acl)
* linear workflow: draft, ready, published, archived...
* linear versioning control in admin backend (the phpcr level is implemented in jackalope-jackrabbit and phpcr-odm supports it)
* multiple output filter
* deployment mechanism: for code and content
* search client infrastructure
* archive (cheap)
