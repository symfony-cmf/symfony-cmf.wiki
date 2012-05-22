the default admin interface is based on the sonata suite. there is [SonataDoctrinePhpcrAdminBundle](https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/) and a couple of example Admin classes in the cmf-sandbox.

what is missing:

* **odm tree**: work with the tree bundle to have a tree of odm documents that can be limited to just some subtree.
* **have a widget to select documents**: there is currently a widget to select _phpcr_ nodes. we should provide one for documents: [#35](https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/35)
* **support moving documents by selecting different parent**: [#23](https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/23)
* **handle child documents**: [#17](https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/17)
* **references support**: [detect reference fields, #24](https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/24) [support references inline, #25](https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/25)
* **multilang documents**: [#26](https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/26)

* **clean up sandbox admin**: [Issues symfony-cmf](https://github.com/symfony-cmf/symfony-cmf/issues?labels=Administration)

[Sonata PHPCR Admin issue list](https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues)