*All estimations include tests and documentation.*

Community Leadership/Marketing (30 man days)

UX (30 man days)

Symfony2 core development (30 man days)

Jackalope (20 man days)

Partial JCR Backend implementation in PHP aka this will not yet be a full implementation of the JCR-283 spec and will certainly leave out versioning (app. 100 man days)

Make Doctrine2 EntityManager able to handle JCR via Jackalope (ca. 20 man days)

* CMS content editing bundles
    * add/edit content both inline and admin panel
        * add ability to create a single text node in JCR (simple form, submit, store) (3 man days)
        * add ability to create a page from several nodes in JCR (simple form, select nodes, store) aka model's as properties) (2 man day)
        * add ability to create a page and reference several nodes in JCR (implement a article widget with ability to reference a image assets and static text and position in the nav structure) (3 man days)
    * reuseable widgets (plain old models)
        * blog/article/news (show articles chronologically or as a hierarchy) (10-15 man days)
        * voting (maintain questions/choices in JCR, submissions into an RDBMS) (10 man days)
        * gallery (album view with optional slideshow) (5 man days)
* sitemap (3 man day)
     * widget that may be used by other widgets in order to place nodes into the sitemap at creation (f.e. article widget places the article in the right place in the nav structure at creation)
     * manage sitemap via an overview
* multi domain aka white label support (2 man day)
* multi tenant aka mandaten support (2 man day)
* asset management (10-15 man days)
* i18n, l10n support (check Symfony2)
    * assume phrase aka template labels covered via Symfony2
    * add support for a "parent" node under which the language specific node variations are stored (5 man day)
* linear workflow (draft, ready for review, published etc) (pluggable)
    * evaluate workflow standard/classes (aka check azcWorkflow, no GUI) (1-2 man days)
    * define interface for workflow support in a model (1 man day)
    * each status change can automatically change permissions on a model level (no GUI) (aka hook into the EntityManager via the event hooks) (2 man days)
    * automatically send notifications (1 man day)
    * page preview (1 man day)
        * basically builds on versioning and permissions
        * only for things that are persisted and where element being previewed is already part of the uri
        * for example a blog entry with uri "blog/23" where a version 3 is being previewed "blog/23v3.preview"
* authentication & permissions (check Symfony 2) (ca. 15-25 man days)
    * ability to map users (groups) to a JCR user (does JCR support tokens on login?)
* linear versioning (GUI only) (2 man day)
    * add ability to enable versioning via the model definition (via EntityManager)
* multiple output filters (PDF, print view, feeds, etc.) (5 man day)
* deployment mechanism (packaging, ...) (ca. 20-30 man days)
    * package code (as .deb/RPM?)
    * package content nodes (overwrite existing UUID and/or natural keys)
* search client infrastructure (3-5 man days)
* archive (2 man days)
    * ability to move node(-trees) to an archive workspace
* flexible URL routing (5 man days)