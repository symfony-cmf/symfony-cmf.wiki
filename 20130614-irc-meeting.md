IRC transcription: http://irclog.codelabs.nl/transcript/symfony-cmf/2013-06-14

# Agenda:

- Updated IRC meeting doc
  - Chair based on rota
  - Send email/invitation day before meeting to ML
  - Template for meeting notes
- PR formats (dtl)
  - Should we adopt the Symfony PR template / checklist?
    - Criteria should include CHANGELOG update
  - Unit / tests to be mandatory?
  - Should a doc PR be required before merging?
- Open issues: did we decrease them compared to last week? (dbu)
- CMF Hackday: Start a topic page what we want/need to discuss? (dbu)

# Notes:

In attendance: dbu, fazy, sjopet

Excused: dantleech, lsmith

## Round up

* dbu
    * Finished PHPCR / Jackalope cleanups
    * Reviewed Menu XML mapping PR
    * Started Routing Bundle refactoring to use Model classes
* lsmith
    * tagged cmf bundles
    * ...
* sjopet
    * Worked on https://github.com/symfony-cmf/MenuBundle/pull/68
    * Worked on https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/80
    * Looked into https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/pull/119
    * Looked into https://github.com/sonata-project/SonataDoctrinePhpcrAdminBundle/issues/142 - needs input, dbu?
* fazy
    * has another internal project kicking off, hopefully with cmf components in it
    * got CMF RoutingBundle integrated into my app with preview/publish workflow
    * created https://github.com/symfony-cmf/RoutingBundle/issues/111 and will look into it again
* rmsint
   * worked on https://github.com/symfony-cmf/MediaBundle/pull/5 - needs more work and input. I noted several questions in the code (mainly the gaufrette adapter) on how to solve things. Will work on moving Image documents and SonataMedia integration this weekend.
   * fixed last week mentioned SonataMedia bug with dantleech: https://github.com/sonata-project/SonataMediaBundle/pull/351.

## Discussion

* Updated IRC meeting doc
  * Chair based on rota => already in place
  * Send email/invitation day before meeting to ML => dbu will do this
  * Template for meeting notes => lets keep each meeting notes in same structure. template is at [[IRC Meeting Template]]
  * btw, no irc meeting next friday as its the RL meeting in zurich


* PR format
    * lets point to the [core symfony format](http://symfony.com/doc/current/contributing/code/patches.html), it has extensive guidelines how to work with git and github. write this in [cmf docs](https://github.com/symfony-cmf/symfony-cmf-docs/tree/master/contributing) => dbu
    * tests must not be broken, please add tests for new features. but for a small tweak/fix of untested component, its too much asking to write the test.
    * cleanup the README of all cmf bundles => fazy proposes standard README

* Open issues: symfony-cmf went from 33 to 30 PR, that is at least the right direction

## Other topics

* CMF Hackday
    * Start a topic page what we want to discuss => fazy
    * Swiss plug adapters? => dbu checks and sends to ML
    * fazy and sjopet will stay in zurich on saturday. probably go to see a bit of the city...
* CMF Logo: dantleech, any updates from fabien? would be awesome to have it for the hackday