IRC transcription: http://irclog.codelabs.nl/view/symfony-cmf?from=2013-08-09%2010:00&till=2013-08-09%2011:30

# Agenda:

* Documentation Structure (WouterJ)
  * https://github.com/symfony-cmf/symfony-cmf/wiki/Documentation-TOC-(DRAFT)
* BlockBundle RC1 (dbu): What is missing to go RC1 with the BlockBundle? Can we go RC1 before MediaBundle is ready enough for us to merge https://github.com/symfony-cmf/BlockBundle/pull/72 ?
* SimpleCmsBundle RC1 (lsmith77)
* DoctrinePHPCRBundle status (lsmith77)
* MediaBundle status (lsmith77)
* CreateBundle status (lsmith77)
* TreeBrowserBundle RC1 (lsmith77)
* SonataDoctrinePhpcrAdminBundle status (lsmith77)

* QueryBuilder (dtl)

# Notes:

In attendance: 
* dantleech
* dbu
* lsmith
* sjopet
* wjzijderveld
* wouterj

## Round up
dantleech:
* I have mainly worked on the SimpleCmsBundle
* and helped out with some Testing component pulls from WouterJ

dbu:
* added publish workflow to blockbundle
* tried to validate nullable=false in phpcr-odm saving
* and helped on a looot of pull requests

lsmith:
* did a lot of fixes for the tests
* worked on fixing the cascade for references/referrers removals
* that PR is almost done and fixes the issue in the sonata admin
* need to finish the tests for references
* while working on it i noticed some issues when doing flushes more than once
* also need to add some tests there .. i fixed a few issues there with collections
* otherwise just a lot of small stuff an clean ups

rmsint:
* block - finishend XML mappings
* media:
  - worked on Create PR - needs to be finishend to continue
  - blocking ATM is a design decission now concentrated in the MediaManager - it doesn't feel good enough yet

sjopet:
* Reviewed a bunch of pr's
* started cleaning up the SonataDoctrinePhpcrAdminBundle
* and helped out with some MediaBundle things

wjzijderveld:
* Added the Testing Component to the BlockBundle

wouterj: 
* I've worked like a crazy on the Testing component. Trying to integrate the ORM
* and fixed an important test bug this morning, submitting PRs to all bundles.

## Discussion
### Documentation Structure
* Add a Quik Tour explaining some core features of the CMF including: 
  - Routing
  - Decoupled CMS
  - PHPCR (tree structure)
  - mentions about menu, blocks, Create, sonata integration

## Other topics