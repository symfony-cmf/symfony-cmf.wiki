# End of March

Have at least BETA versions of the repositories around PHPCR.

## PHPCR
* cleanup PropertyType::convertType https://github.com/phpcr/phpcr/issues/33
* decide on open minor issues: https://github.com/phpcr/phpcr/issues
* (/) DONE: Regenerate doc at http://phpcr.github.com/

## PHPCR-Utils

[Milestone 1.0](https://github.com/phpcr/phpcr-utils/issues?milestone=1), big tasks are [CND Parser](https://github.com/phpcr/phpcr-utils/pull/31) (/) DONE and [fixing operator precedence in the SQL2 parser](https://github.com/phpcr/phpcr-utils/issues/12) (X) TODO

Plus:
* (/) DONE: Regenerate doc at http://phpcr.github.com/

# Mid of April

Have a release candidate version of phpcr-utils. PHPCR can not be stable until JCR 2.1 is released, which might be a while yet.
Have beta releases of jackalope.

## Jackalope

[Milestone 1.0](https://github.com/jackalope/jackalope/issues?milestone=1)

Plus:
* http://jackalope.github.com/ Explain jackalope-jackrabbit vs jackalope doctrine dbal, fix download link, link https://github.com/jackalope/jackalope/blob/master/doc/architecture.md, link setup instructions (README files of jackalope-jackrabbit/doctrine-dbal)

## Jackalope-Jackrabbit

* Cleanup on query optimizations https://github.com/jackalope/jackalope/issues/114
* Otherwise no critical issues that can be solved before jackrabbit oak is out. If somebody can investigate https://github.com/jackalope/jackalope-jackrabbit/issues/19 and explain/fix/close it would be cool though.

## Jackalope-Doctrine-Dbal

[Milestone 1.0](https://github.com/jackalope/jackalope-doctrine-dbal/issues?milestone=1)

Plus:
* Fetch depth could be nice, but it can be added without any BC break later. https://github.com/jackalope/jackalope-doctrine-dbal/issues/52

# Mid of May

Have a release candidate of phpcr-odm

## PHPCR-ODM

[Open Pull Requests](https://github.com/doctrine/phpcr-odm/pulls) - we should try to merge as much as we can.

Plus:
* Proxy generation if doctrine 2.4 is published? https://github.com/doctrine/phpcr-odm/pull/214 - would make us incompatible with Doctrine Commons 2.3. is there a solution to merge this and still allow to use this along with doctrine orm 2.3? can orm 2.3 be compatible with commons 2.4?
* Event argument classes http://www.doctrine-project.org/jira/browse/PHPCR-96
* Query builder ambigous exceptions http://www.doctrine-project.org/jira/browse/PHPCR-91
* initialize collections: http://www.doctrine-project.org/jira/browse/PHPCR-61
* document level configuration inherit http://www.doctrine-project.org/jira/browse/PHPCR-77
* locale fallback configuration http://www.doctrine-project.org/jira/browse/PHPCR-88
* version+referrers bug http://www.doctrine-project.org/jira/browse/PHPCR-81
* Improve the documentation at http://docs.doctrine-project.org/projects/doctrine-phpcr-odm/en/latest/index.html

# End of May

Tag stable releases of all CMF bundles that are advanced enough. I guess with whatever feature sets they have at the time. We should focus on making existing things work over adding new things for the month of April.