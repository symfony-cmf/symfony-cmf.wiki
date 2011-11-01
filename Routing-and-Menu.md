There are two main aspects here:

* Building the menues
* Mapping routes to content, in addition to the standard symfony routing system

Inside the PHPCR tree, we have 3 areas:

* **Menu entries** where we have one tree per menu name, with potential multilang labels. Each entry can either be an absolute (external) URL, reference a normal symfony route or reference a content node [#90](https://github.com/symfony-cmf/symfony-cmf/issues/90). We use the KnpMenuBundle to build the menu structure in a standard way.
* The **content** tree is the content in whatever structure the application(s) like to have it
* The routing tree contains entries that map to content nodes. A special repository router [#89](https://github.com/symfony-cmf/symfony-cmf/issues/89) reads entries from that tree, finds the linked content and determines the correct controller for that content. The routing will also be integrated with JMSI18NRoutingBundle [#83](https://github.com/symfony-cmf/symfony-cmf/issues/83). For performance reasons, we are building a ChainRouterBundle [#72](https://github.com/symfony-cmf/symfony-cmf/issues/72) to reduce the amount of listeners needed.


*Note that the sandbox currently uses the proof-of-concept NavigationBundle, but this will get replaced by the MenuBundle plus ChainRouter.*

 * Menulinks: Menu entry can be a link to other entry in same or other menu, or other route, or external http url (=> rendered with target url in the template to avoid HTTP redirect)

 * When creating menu items, backend could check if this route is overwritten to some other controller and warn the user in that case. It might be still useful to allow to be allowed to edit sections on that page because then the app at that route can use the sections system too.
