# End of February

Have at least BETA versions of the repositories around PHPCR.

## PHPCR
* cleanup PropertyType::convertType https://github.com/phpcr/phpcr/issues/33
* decide on open minor issues: https://github.com/phpcr/phpcr/issues
* Regenerate doc at http://phpcr.github.com/

## PHPCR-Utils

* CND Parser https://github.com/phpcr/phpcr-utils/pull/31
* SQL2 parser cleanups https://github.com/phpcr/phpcr-utils/issues
* Regenerate doc at http://phpcr.github.com/

# Mid of March

Have a release candidate version of phpcr-utils. PHPCR can not be stable until JCR 2.1 is released, which might be a while yet.
Have beta releases of jackalope.

## Jackalope

* CND integration https://github.com/jackalope/jackalope/issues/138
* Cleanup path handling https://github.com/jackalope/jackalope/issues/90
* http://jackalope.github.com/ Explain jackalope-jackrabbit vs jackalope doctrine dbal, fix download link, link https://github.com/jackalope/jackalope/blob/master/doc/architecture.md, link setup instructions (README files of jackalope-jackrabbit/doctrine-dbal)

## Jackalope-Jackrabbit

* Cleanup on query optimizations https://github.com/jackalope/jackalope/issues/114
* Otherwise no critical issues that can be solved before jackrabbit oak is out. If somebody can investigate https://github.com/jackalope/jackalope-jackrabbit/issues/19 and explain/fix/close it would be cool though.

## Jackalope-Doctrine-Dbal

* Query Bugs: https://github.com/jackalope/jackalope-doctrine-dbal/issues/89, https://github.com/jackalope/jackalope-doctrine-dbal/issues/88
* Investigate and if necessary fix https://github.com/jackalope/jackalope-doctrine-dbal/issues/70
* Fetch depth could be nice, but it can be added without any BC break later. https://github.com/jackalope/jackalope-doctrine-dbal/issues/52

# Mid of April

Have a release candidate of phpcr-odm

## PHPCR-ODM

* Locale propagation: https://github.com/doctrine/phpcr-odm/pull/237
* Cascade referrers: https://github.com/doctrine/phpcr-odm/pull/234
* Proxy generation if doctrine 2.4 is published? https://github.com/doctrine/phpcr-odm/pull/214 - would make us incompatible with Doctrine Commons 2.3. is there a solution to merge this and still allow to use this along with doctrine orm 2.3? can orm 2.3 be compatible with commons 2.4?
* Event argument classes http://www.doctrine-project.org/jira/browse/PHPCR-96
* Duplicate original data tracking? https://github.com/doctrine/phpcr-odm/pull/118
* Query builder ambigous exceptions http://www.doctrine-project.org/jira/browse/PHPCR-91
* initialize collections: http://www.doctrine-project.org/jira/browse/PHPCR-61
* document level configuration inherit http://www.doctrine-project.org/jira/browse/PHPCR-77
* locale fallback configuration http://www.doctrine-project.org/jira/browse/PHPCR-88
* version+referrers bug http://www.doctrine-project.org/jira/browse/PHPCR-81
* Improve the documentation at http://docs.doctrine-project.org/projects/doctrine-phpcr-odm/en/latest/index.html

# End of April

Tag stable releases of all CMF bundles that are advanced enough. I guess with whatever feature sets they have at the time. We should focus on making existing things work over adding new things for the month of April.