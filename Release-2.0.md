2.0 is the chance to clean out legacy code or even do radical BC breaks where we need them. (A comprehensive upgrade guide will be provided, of course)

See also [[Future ideas]] for some older discussion what could be done.

## Symfony 3.x support

Bundles should target Symfony 3 and 2.8. If possible (without BC layers), supporting 2.7 should be included as well.

## Unbundling Sonata Admin + Provide Form Types for CMF Models

Move all sonata admins into one common bundle so that the feature bundles do not contain sonata things.
Each bundle should provide symfony form types instead, useful for general purpose and making the sonata admin things trivial to build.

### REST interfaces - ContentBundle, ResourcesRestBundle

Implement the REST interfaces on both bundles. The ContentBundle will get a Controller that works on the content's routes as endpoint. The ResourcesRestBundle should extend the existing GET support on relevant resources - especially for phpcr-odm docment or nodes (both exist as GET)

## Weed out deprecated stuff

Hunt down everything deprecated and remove it.

## Abandon unused Bundles

We should try to cut down on the number of bundles we support, to allow us to focus better. If new people turn up and volunteer to maintain something we can't maintain anymore, all the better.

See [[CMF-Packages]] for the list of what will become unmaintained.