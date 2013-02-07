[See repository of the BlockBundle](https://github.com/symfony-cmf/BlockBundle/)

## . block configuration

we have several open PR on how to make the blocks more flexible to not need unnecessary duplication. https://github.com/symfony-cmf/BlockBundle/pull/29, https://github.com/sonata-project/SonataBlockBundle/issues/43, https://github.com/symfony-cmf/BlockBundle/issues/13

in general, configuration can be

* (/) hardcoded in service / block
* (/) injected into service
* (#13) stored as block data
* (#29) inferred by service

soonish sonata block should merge the configuration of a block with the defaults coming from the service, which will make handling this really possible.




-----------------------

TODO: stuff below should be updated and integrated into the relevant symfony-cmf-docs section and removed from here.

Issue: Besides the main content of a page, you often need other content fragments like elements in a sidebar to show related information to that page or highlight the latest messages. Some of this information is on a per page basis, other elements should be shown on every page of the site or some selection of pages. This can be static content (aka a ODM/ORM Document/Entity) or dynamic (aka a controller action that needs to be called).

Scope of this bundle: Only elements that are supposed to be changed by backend users are handled in the repository. Basic things like the navigation menu that are not supposed to be disabled should be handled with direct subrequests from the template. We do not want to recreate the drupal content/config mixup nightmare.

Use Cases:

 * A sidebar entry specific to a single page
 * A sidebar entry that should be shown on manually selected pages
 * A sidebar entry that should be shown on pages determined by some program logic
 * All pages have the sidebar entry

## Draft concept

Every page has a number of *sections*. Each section can contain references to content items that should be rendered in that place.
The template of the page type defines where (and if) to render the contents of each section.
The backend knows which sections are available and allows to configure what content is assigned into which section.

Note: In symonfy2, there is the concept of slots (for php templates), called block in Twig. They are intended to allow extension of templates. The cmf sections are a different concept.

*Elements* that can put into sections might be application generated (like related texts identified based on some logic), others can be content edited by (backend) user. The backend allows to add both into sections, and offers possibilities to edit content elements.


Informations about a sections:

 * Name (for the backend + for the controller to render frontend)
 * Controller responsible to render this section
     * can control Order/Filtering (i.e. limit, random entry out of a set)
 * Repository providing list of content available for this section
     * => Allowed Content (i.e. some types)
 * Number of entries min, max (i.e. 0-1, exactly 1, 0-n)
 * Whether this section is different for each menu entry or global

Frontend:
Sections handler service that calls the right service based on configuration. If subrequest security goes not into symfony2 core, we have to do security checks here. Sounds like the perfect place for ESI support, too.
{% render "@PageAssembly.Sections.indexAction" with {'sectionname'} %}

Backend:
Content that is in 1:1 relation with a section could be transparently handled: Create when page is created, edit inline.

Storage of explicit mappings: Documents with fields section_<sectionname> that contain arrays of references.
In PHPCR-ODM, it would be a multivalue @Reference annotation, in ORM a manyToMany relation. One document for global mapping, others for specific pages.

Question: Where does this fit in? Is this the actual pages, and the main content is just referenced? Or can we have a main content *and* inject the mapping information?

"Roadmap"

Version 0: Simple

 * Only individual and global section config (you can still have by-template sections if you use different section names)
 * Config of sections is manual

Version +: Improved

 * Editing & creating content directly from the section configuration
 * ESI support

Version ++: User friendly and flexible

 * Service to decide available sections and allowed content for that section on this page
 * Read config out of templates or some metadata
 * Nice editor that shows the sections on the template to assign content visually. Frontend edit support?
 * Maybe somebody from apostrophe can help here to get a cool system and also something apostrophe can then use for their symfony2 version?
 * Templates for assemblies to import in the navigation elements, to manage whole parts of the site.
