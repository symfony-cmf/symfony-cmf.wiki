See http://cmf.davidbu.ch/ for an overview of open issues.

Tentative release plan: Feature freeze and alpha end of december, 1.3 release end of january.

An important event will be the CMF hackathon in Würzburg, most likely 12/13 december.

## Jackalope

We hope to wrap up Jackalope 1.2 soon.
* Alpha: 17.11.2014, Beta end of november, then stable in december

There is discussion on [Jackalope 2.0](https://github.com/jackalope/jackalope/wiki/2.0) but this is not going to happen at the same pace as the CMF release.

## KnpMenu 2.0 

Finalize the pull request https://github.com/symfony-cmf/MenuBundle/pull/214

## Referencing content from templates

The integration between code / templates and dynamic content is a difficult problem that is not addressed by the cmf so far. See https://github.com/symfony-cmf/symfony-cmf/issues/212 for the discussion.

dtl: As said I hinted in the meeting I think we can fix this through the introduction of a bigger feature i.e. site "contexts" and "resource location". Which would be a major feature and would kill not a few birds with one stone including Multi-site, centralized base-path management Referencing and resources with static identifiers.

## Admin tools

* Do UX improvements on Sonata Admin to lower the pain
* Do general UX improvements on the CMF
* Explore alternatives to sonata
  * Kunstmaan CMS (sonata clone)
  * marmelab/admin-ng (js frontend that needs REST)

## SeoBundle

(/) Error handling: https://github.com/symfony-cmf/SeoBundle/pull/192

XML Sitemap: https://github.com/symfony-cmf/SeoBundle/pull/196

## FOSHttpCacheBundle 

Integrate into the CMF https://github.com/symfony-cmf/symfony-cmf/issues/211

## REST write support

Unify the ContentBundle / CreateBundle REST support, so that we can read/write/delete any content based on the actual routing structure.

Furthermore look into providing a generic REST API on top of PHPCR (potentially based on Jackrabbit Oak's REST API). Also look into [SyliusResourceBundle](https://github.com/Sylius/Sylius/pull/2066/), Marmelab PHPCR-API and other related projects.

This would open the road for things like marmelab/admin-ng.

