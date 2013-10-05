Draft table of contents for the proposed documentation structure by Wouter J:

# Toc Tree

### Quick Tour

**Goal**: Make people enthousiast about the CMF. Less detail, high advertising factor. Max. 300 lines each.

* **Introduction** - including Decoupled CMS https://github.com/symfony-cmf/symfony-cmf-docs/issues/244
* **Routing** - the core of the CMF https://github.com/symfony-cmf/symfony-cmf-docs/issues/245
* **PHPCR** - show the awesome tree structure https://github.com/symfony-cmf/symfony-cmf-docs/issues/246
* **Using Existing Solutions** - CreateBundle, Sonata, BlockBundle & MenuBundle https://github.com/symfony-cmf/symfony-cmf-docs/issues/247
 
### Book

**Goal**: Give people a good knowledge about the CMF to create their own CMSes.<br>
**Currently**: The current "getting started" section is a good start for this section

* **Introduction** - the big idea behind the CMF (including "Mission Statement", "Why another CMS" and "What is our target audience" from the doc index) https://github.com/symfony-cmf/symfony-cmf-docs/issues/243
* **Installation** - one centralized article which all other resources link to (related [symfony-cmf/symfony-cmf-docs#49](https://github.com/symfony-cmf/symfony-cmf-docs/issues/49))
* **SimpleCms** - No details. Just show how everything comes together
* **Routing**
* **Database layer** - Quick intro to PHPCR ODM (for an example, see the propel intro in the core docs) https://github.com/symfony-cmf/symfony-cmf-docs/issues/242
* **Structuring Content** - BlockBundle & MenuBundle https://github.com/symfony-cmf/symfony-cmf-docs/issues/241
* **Static Content** - ContentBundle https://github.com/symfony-cmf/symfony-cmf-docs/issues/240
* **Multilanguage and Translations** - the PHPCR-ODM translation feature and the various helpers https://github.com/symfony-cmf/symfony-cmf-docs/issues/257
* **Editing** - SonataAdminBundle & Create Bundle https://github.com/symfony-cmf/symfony-cmf-docs/issues/239

### Cookbook 

https://github.com/symfony-cmf/symfony-cmf-docs/issues/283

**Goal**: Articles about combining bundles (e.g. multilanguage), common concepts (publish workflow) and tips & tricks. Everything that is usefull, but will make the book articles too long.<br>
**Structure**: Articles organized by topic<br>
**Currently**: "tutorials" and "cookbook", should get some review about what is relevant and what is not.

### Bundles

https://github.com/symfony-cmf/symfony-cmf-docs/issues/262

**Structure**: All bundles<br>
**Goal**: Explain people all features of a bundle and how to use them. Following the sections "Introduction", "Installation" and "Usage" (see component docs in the core bundle) and some high level articles specific for this bundle<br>
**Currently**: Bundles already have docs in the "bundles" section. We must check if these are up to date and follow the previous structure.<br>

### Components

https://github.com/symfony-cmf/symfony-cmf-docs/issues/187

**Goal**: Equal to the Bundles section, but then for the components.

### Reference (/)

**Goal**: Each bundle get its own article in which the full configuration is shown and every option is explained. This will mostly interlink with the bundle docs.<br>
**Structure**: Some options are common, for instance `use_sonata_admin`. These are placed in seperate files in the `reference/options` directory (for instance, `use_sonata_admin.rst.inc`) and included in each bundle article which has this option.

# Planning

Not everything can be done before 1.0. Before 1.0 is released...

 * ...are all book and bundles/components articles written
 * ...are all bundles/components articles re-read by the owner of the bundle, to ensure everything is correct
 * ...has every bundle a reference article, containing all configuration (in 3 formats). The explaination of the options isn't required