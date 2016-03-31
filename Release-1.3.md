Status of release for 1.3 (resp. 1.4 for routing)

# released
* [x] jackalope and doctrine
* [x] https://github.com/symfony-cmf/slugifier-api/releases/tag/1.0.0

# ready
* Testing

# almost there
* [x] slugifier: https://github.com/symfony-cmf/slugifier-api/pull/2
* [ ] CoreBundle: adjust to slugifier stable release 1.0
* [ ] Routing: adjust composer.json to Testing 1.3. do we care about https://github.com/symfony-cmf/Routing/blob/master/composer.json#L25 ?
* [ ] RoutingBundle: adjust composer.json to Routing 1.4 and Testing 1.3 stable
* [ ] content-bundle: adjust to Testing 1.3 stable
* [ ] block-bundle: adjust composer.json to Testing 1.3 stable
* [ ] media-bundle: adjust to Testing 1.3 stable
* [ ] simple-cms-bundle: https://github.com/symfony-cmf/SimpleCmsBundle/pull/156
* [ ] seo-bundle: adjust to Testing 1.3 stable
* [ ] routing-auto: make a decision for https://github.com/symfony-cmf/RoutingAuto/issues/52. It can be fixed now without having to provide a BC layer (as it was not yet included in a stable release). Fixing it after the stable release would make things more difficult.
* [ ] routing-auto-bundle: fix https://github.com/symfony-cmf/RoutingAutoBundle/issues/179

# some work
* [ ] menu-bundle 2.0: adjust to various stable releases. https://github.com/symfony-cmf/MenuBundle/pull/219
* [ ] tree-browser-bundle 2.0: https://github.com/symfony-cmf/TreeBrowserBundle/milestones/2.0%20FancyTree%20&%20Resource
      * do we need this for the release? can we postpone some of the tasks in that milestone? btw, MenuBundle and others have tree-browser-bundle `^1.0.0-RC3` in require-dev. should we bump that to ^1.0.0|^2.0.0 ? will that work? if they conflict with tree browser 2, we have a problem with sonata, right?
* [x] routing-auto 1.1: https://github.com/symfony-cmf/RoutingAuto/milestones/1.1 (can we postpone them to 2.0 ?)
* [x] routing-auto-bundle 1.1: https://github.com/symfony-cmf/RoutingAutoBundle/milestones/1.1 (can we postpone some of them to 2.0 ?)

# sandbox
* [ ] we need to fix up SonataTranslationBundle to work with the current sonata and symfony 2.* versions