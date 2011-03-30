Issue: Besides the main content of a page, you often need other content fragments like elements in a sidebar to show related information to that page or highlight the latest messages. Some of this information is on a per page basis, other elements should be shown on every page of the site or some selection of pages.

Scope of this bundle: Only elements that are supposed to be changed by backend users are handled in the repository. Basic things like the navigation menu that are not supposed to be disabled should be handled with direct subrequests from the template. We do not want to recreate the drupal content/config mixup nightmare.

Use Cases:

 * A sidebar entry specific to a single page
 * A sidebar entry that should be shown on manually selected pages
 * A sidebar entry that should be shown on pages determined by some program logic
 * All pages have the sidebar entry

Sidebar entries can both be totally static HTML and applications that generate some information. (automated "related pages", recent news, ...)

To do this, the PageAssemblyBundle distinguishes "menu items" and "content items". A menu item has its public url and represents an entire web page, as per the [[NavigationBundle]]. Every page has a couple of *sections*. Each section can contain references to content items that should be rendered in that place.
The template of the page type defines where (and if) to render the contents of each section.
The backend knows which sections are available and allows to configure what content is assigned into which section.
In PHPCR terms, we use node references to model the relationship because its potentially many-to-many.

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
Content that is in 1:1 relation with a section could be transparently
handled: Create when menu entry is created, edit inline.

Storage: Each section is a multivalue property with node references named
section:<sectionname>.
The repository could look like the following (but the section module won't
assume anything, it just uses the repository)

    .../navigation/main/<navigation tree>
                  /service/<service navigation tree>
    .../content/sometype/<some distribution>/<contentnode>
               /othertype/<some distribution>/<othercontent>

The nodes in navigation tree are the ones containing references for the sections. All elements are stored somewhere in content.

"Roadmap"

Version 0: Simple

 * Basic services to do the menu
 * Only individual and global section config (you can still have by-template sections if you use different section names)
 * Config of sections is manual

Version +: Improved

 * Editing & creating content directly from the section configuration
 * ESI support
 * Menulinks: Menu entry can be a link to other entry in same or other menu, or other route, or external http url (=> rendered with target url in the template to avoid HTTP redirect)

Version ++: User friendly and flexible

 * Service to decide available sections and allowed content for that section on this page
 * Read config out of templates or some metadata
 * When creating menu items, backend could check if this route is overwritten to some other controller and warn the user in that case. It might be still useful to allow to be allowed to edit sections on that page because then the app at that route can use the sections system too.
 * Nice editor that shows the sections on the template to assign content visually. Frontend edit support?
 * Maybe somebody from apostrophe can help here to get a cool system and also something apostrophe can then use for their symfony2 version?
 * Templates for assemblies to import in the navigation elements, to manage whole parts of the site.
