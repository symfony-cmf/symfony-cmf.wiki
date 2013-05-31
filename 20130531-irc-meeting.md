IRC transcription: http://irclog.codelabs.nl/transcript/symfony-cmf/2013-05-31

Agenda:
* Feature freeze? (dtl)
* PHPCR, PhpcrOdm, PHPCRODM, or what? - how should we reference PHPCR-ODM in directory names (dtl)
* Testing component - directory structure (dtl)
* Best/common format for CHANGELOG.md files? (lj)
* Best way to structure documents? (lj)

Notes:

dantleech:
* spend of his time this week on the testing component (see also https://github.com/symfony-cmf/RoutingAutoBundle/pull/23)
* submitted a PR to SonataAdminBundle to support setting the translation domain on FieldDescriptions  which should allow us to implemnt Admin extensions in CoreBundle using the translation files in CoreBundle
* handled the symfony_cmf prefix merge

* dbu is in a training and not here

fazy:
* helping new team member at Powwownow get up to speed with the CMF-related project
* integrating the RoutingBundle into my application, which was previously using a bespoke router
* getting close to having a working preview/publish workflow for routes which among other things requires making it possible to dynamically select the document manager (not only in routing but also block etc, see also https://github.com/symfony-cmf/RoutingBundle/pull/99)

lsmith:
* timezone handling in Jackalope Doctrine DBAL PR ready, missing a new test in the phpcr api tests and a migration script (https://github.com/jackalope/jackalope-doctrine-dbal/pull/109)
* splitting hard/weak reference storage in 2 tables PR and migration steps ready, but needs testing (https://github.com/jackalope/jackalope-doctrine-dbal/pull/75). will improve performance, code readability and future performance improvements using deferred FKs
* handled some of the symfony_cmf prefix related merges
* updated some release tags to include fixes that were necessary after recent BC breaks
* worked on the SimplePager (https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/pull/119)

sjopet:
* working on the SonataAdmin group list thing again (https://github.com/symfony-cmf/BlockBundle/issues/50). all the dependency issues are solved i should be making progress.
* read a lot about other components like block bundle and we are investigating if the code we have could be of use
* needs some help on the SimplePager with translation handling (https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/pull/119)

Willem-Jan:
* hoping to look at the JOIN issues (for SearchBundle https://github.com/jackalope/jackalope-doctrine-dbal/issues/119 as well as the failing test for jackrabbit)

Discussions: