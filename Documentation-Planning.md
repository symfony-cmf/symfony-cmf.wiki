All documentation is managed in the repository https://github.com/symfony-cmf/symfony-cmf-docs

Compiled doc is online at http://symfony-cmf.readthedocs.org

Build doc: fabpot released the sphinx extension used for symfony itself: https://github.com/fabpot/sphinx-php

## Format and guidelines

* We use restructuredText and follow symfony doc standards: http://symfony.com/doc/2.0/contributing/documentation/format.html
* Always remember users may want to combine the cmf bundles, but not necessarily.
* We already have some fragementary doc in the respective README files. Try to extract the docs from there and improve them - and please send pull requests to remove documentation that was moved here. We do not want too much duplication!
* Keep the targeted audience in mind

## Audience
### Developer with no knowledge of CMF
* Wants to know if the CMF fits his project
* Pros and cons
* Key concepts
* Birds-eye view of the project and components
* Installation guide

### Developer with some knowledge of CMF 
* Birds-eye view of the project and components
* Overview of the different components
* Practical/implementation examples
* Installation guide

### Developer with a lot of knowledge of CMF
* Practical/implementation examples
* References for configuration etc

### Developer who wants to use a specific bundle independently
* Installation guide of a specific bundle
* Practical/implementation examples
* References for configuration etc

## Structure

### Book
Theory and practical overview to get things working. Assumes combined use of the bundles. Targets developers with some or no experience with CMF.
<table>
<tr><th>Topic</th><th>Content</th><th>Ticket</th></tr>
<tr><td>Introduction</td><td>Documentation overview, directing user to their information.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/1">Ticket</a></td></tr>
<tr><td>Why does the world need this?</td><td>High level Why? Use information of the “Why Symfony2 CMF?” sheets.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/2">Ticket</a></td></tr>
<tr><td>The big picture</td><td>High level how? Use information of the “The big picture” sheets.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/3">Ticket</a></td></tr>
<tr><td>Installation/Configuration</td><td>Installation and (less as possible) configuration to get a CMF project running. Further configuration should be handled in the book or reference. Installation guide assumes an combined implementation (of the different CMF bundles).</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/4">Ticket</a></td></tr>
<tr><td>Routing</td><td>Describes the use of routing with CMF.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/5">Ticket</a></td></tr>
<tr><td>Menu</td><td>Describes the use of the menu with CMF.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/6">Ticket</a></td></tr>
<tr><td>Content</td><td>Describes the use of content with CMF.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/7">Ticket</a></td></tr>
<tr><td>Blocks</td><td>Describes the use of blocks with CMF.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/8">Ticket</a></td></tr>
<tr><td>Multi language</td><td>Describes the multilingual features of CMF.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/9">Ticket</a></td></tr>
<tr><td>Building a CMS</td><td>Describes the steps necessary to build a CMS with CMF and Sonata.</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/10">Ticket</a></td></tr>
<tr><td>Frontend editing</td><td>Describing front end editing (with create.js).</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/11">Ticket</a></td></tr>
</table>

### Reference
In-depth information about the bundle. Includes (but not limited to) dependencies, independent installation, usage, examples, full configuration options. Targets developers with some or a lot of experience with CMF and developers who want to use the bundle independently. A reference could be split in multiple pages if needed. A reference should also assume standalone use of the bundle (if possible, as described in dependencies).
<table>
<tr><th>Topic</th><th>Content</th><th>Ticket</th></tr>
<tr><td>BlockBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/12">Ticket</a></td></tr>
<tr><td>ContentBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/13">Ticket</a></td></tr>
<tr><td>CoreBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/14">Ticket</a></td></tr>
<tr><td>MenuBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/15">Ticket</a></td></tr>
<tr><td>MultilangContentBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/16">Ticket</a></td></tr>
<tr><td>TreeBrowserBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/17">Ticket</a></td></tr>
<tr><td>TreeBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/18">Ticket</a></td></tr>
<tr><td>RoutingExtraBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/19">Ticket</a></td></tr>
<tr><td>SearchBundle</td><td></td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/29">Ticket</a></td></tr>
<tr><td>DoctrinePHPCRBundle</td><td>Link to https://github.com/doctrine/DoctrinePHPCRBundle/blob/master/README.md</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/20">Ticket</a></td></tr>
<tr><td>SonataAdminBundle</td><td>Link to http://sonata-project.org/bundles/admin/master/doc/index.html</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/21">Ticket</a></td></tr>
<tr><td>Doctrine PHPCR-ODM</td><td>Link to doctrine documentation http://docs.doctrine-project.org/projects/doctrine-phpcr-odm/en/latest/index.html</td><td><a href="https://github.com/symfony-cmf/symfony-cmf-docs/issues/22">Ticket</a></td></tr>
</table>

### Sheets
List of the current available relevant sheets.

### Cookbook/tutorials
In the future we could possible add a cookbook/tutorials section with specific implementation examples if needed.