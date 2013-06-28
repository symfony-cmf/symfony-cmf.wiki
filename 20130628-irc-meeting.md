# Agenda:

* CMF Bundle Conventions Document (dtl)
  * Standardize XML mappings, model directories, testing component, etc.
  * Proposal Advanced[foo]Document, (basic)[foo]Document
* CMF Website - blog (dtl)
* Interface repository(s) (dtl/lsmith?)

# People:

In attendance: 

* -
* dbu away at a meeting

## Round up

* dbu:
  * CoreBundle request aware + synchronized services https://github.com/symfony-cmf/CoreBundle/pull/56 - **please review**
  * CoreBundle publish workflow - security https://github.com/symfony-cmf/CoreBundle/pull/59 **please review** (tests still failing and some bugs, but check the arch + doc)
  * phpcr-utils cli: https://github.com/phpcr/phpcr-utils/pull/74, https://github.com/phpcr/phpcr-utils/pull/72
  * Routing Model classes https://github.com/symfony-cmf/RoutingBundle/pull/112 **please review**
  * Action block pass information https://github.com/symfony-cmf/BlockBundle/pull/75 **please review**

## Discussion

* how to get to release on time? focus, focus, focus! lets close things. i feel we have too many open PR - we should help each other closing them, rather than starting yet the next thing. (mea culpa, i created too many PR instead of finishing some of them) (dbu)

## Notes

# Agenda:

* CMF Bundle Conventions Document (dtl)
  * Standardize XML mappings, model directories, testing component, etc.
  * Proposal Advanced[foo]Document, (basic)[foo]Document
* CMF Website - blog (dtl)
* Interface repository(s) (dtl/lsmith?)

# People:

In attendance: 

* -
* dbu away at a meeting

## Round up

* dbu:
  * CoreBundle request aware + synchronized services https://github.com/symfony-cmf/CoreBundle/pull/56 - **please review**
  * CoreBundle publish workflow - security https://github.com/symfony-cmf/CoreBundle/pull/59 **please review** (tests still failing and some bugs, but check the arch + doc)
  * phpcr-utils cli: https://github.com/phpcr/phpcr-utils/pull/74, https://github.com/phpcr/phpcr-utils/pull/72
  * Routing Model classes https://github.com/symfony-cmf/RoutingBundle/pull/112 **please review**
  * Action block pass information https://github.com/symfony-cmf/BlockBundle/pull/75 **please review**

## Discussion

* how to get to release on time? focus, focus, focus! lets close things. i feel we have too many open PR - we should help each other closing them, rather than starting yet the next thing. (mea culpa, i created too many PR instead of finishing some of them) (dbu)

## Notes


# Agenda:

* CMF Bundle Conventions Document (dtl)
  * Standardize XML mappings, model directories, testing component, etc.
  * Proposal Advanced[foo]Document, (basic)[foo]Document
* CMF Website - blog (dtl)
* Interface repository(s) (dtl/lsmith?)

# People:

In attendance: 

* -
* dbu away at a meeting

## Round up

* dbu:
  * CoreBundle request aware + synchronized services https://github.com/symfony-cmf/CoreBundle/pull/56 - **please review**
  * CoreBundle publish workflow - security https://github.com/symfony-cmf/CoreBundle/pull/59 **please review** (tests still failing and some bugs, but check the arch + doc)
  * phpcr-utils cli: https://github.com/phpcr/phpcr-utils/pull/74, https://github.com/phpcr/phpcr-utils/pull/72
  * Routing Model classes https://github.com/symfony-cmf/RoutingBundle/pull/112 **please review**
  * Action block pass information https://github.com/symfony-cmf/BlockBundle/pull/75 **please review**

## Discussion

* how to get to release on time? focus, focus, focus! lets close things. i feel we have too many open PR - we should help each other closing them, rather than starting yet the next thing. (mea culpa, i created too many PR instead of finishing some of them) (dbu)

## Notes

**NOTE**: Willem-Jan and Rmsint were busy and @lsmith and @dbu were absent, so we decided to do a mini-meeting. Postpoing above agenda for next week.

Willem-Han
- Jackalope doctrine dbal multi-valued properties
  - Broken tests because of different formats
  - $row->getValue('multi-value') returns space concatenated instead of array

Sjopet

- Really busy week, didn't have chance to do much
- Worked on: https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/pull/119
- Sprouted new interest in CMF with colleagues
- Organized hacknight at work
- Will send an email requesting suitable tickets

Rmsint

- Small PR on block base template
- Receieved PRs from sveriger and WouterJ on BlockBundle

Dantleech

- Worked on MenuBundle closing PRs
- Discussed https://github.com/doctrine/DoctrinePHPCRBundle/pull/76

Discussion

- Form type for activating other fields based on selected thing
  - Would potentially close PR: https://github.com/sonata-project/SonataAdminBundle/pull/1428
  - Sjopet suggested explit linktype for type in MenuBundle
  - dantleech suggested Generic form type
  - dantleech will make a PR on DoctrinePhpcrAdminBundle
    - will /cc rande to see if it belongs in AdminBundle
