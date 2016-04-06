This will not happen very soon! But we start to collect ideas and links to issues that involve radical BC breaks and need to wait for 2.0. (A comprehensive upgrade guide will be provided, of course)

See also [[Future ideas]] for some older discussion what could be done.

## Symfony 3.x support

Bundles should target Symfony 3 and 2.8. If possible (without BC layers), supporting 2.7 should be included as well.

## Unbundling Sonata Admin

Move all sonata admins into one common bundle so that the feature bundles do not contain sonata things.
Each bundle should provide symfony form types instead, useful for general purpose and making the sonata admin things trivial to build.

## Weed out deprecated stuff

Hunt down everything deprecated and remove it.

## Abandon unused Bundles

We should try to cut down on the number of bundles we support, to allow us to focus better. If new people turn up and volunteer to maintain something we can't maintain anymore, all the better.