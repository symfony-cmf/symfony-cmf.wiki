2.0 is the chance to clean out legacy code or even do radical BC breaks where we need them. (A comprehensive upgrade guide will be provided, of course)

See also [[Future ideas]] for some older discussion what could be done.

## Proposal

### Standards

1. Library file structure: use src/ and test/ directories.
3. Drop PHP 5.4 support
  1. Use of separate libraries for heavy integrations
  2. Use of ::class
  3. New array syntax.
4. Removing the %parameters% from the DI XML files
5. Minimum Symfony version: 2.8/3.0, 2.7 if possible.
6. Use PSR-4
7. Unbundle Sonata admin, provide form types for CMF models.
8. Weed out deprecated things.

### Features / Actions

1. REST interfaces.
2. Abandon unused bundles.

## Notes

### Standards

#### 5. Symfony 3.x support

Bundles should target Symfony 3 and 2.8. If possible (without BC layers), supporting 2.7 should be included as well.

#### 7. Unbundling Sonata Admin + Provide Form Types for CMF Models

Move all sonata admins into one common bundle so that the feature bundles do not contain sonata things.
Each bundle should provide symfony form types instead, useful for general purpose and making the sonata admin things trivial to build.

#### 8. Weed out deprecated stuff

Hunt down everything deprecated and remove it.

### Features / Actions

#### 1. REST interfaces - ContentBundle, ResourcesRestBundle

Implement the REST interfaces on both bundles. The ContentBundle will get a Controller that works on the content's routes as endpoint. The ResourcesRestBundle should extend the existing GET support on relevant resources - especially for phpcr-odm docment or nodes (both exist as GET)

#### 2. Abandon unused Bundles

We should try to cut down on the number of bundles we support, to allow us to focus better. If new people turn up and volunteer to maintain something we can't maintain anymore, all the better.

See [[CMF-Packages]] for the list of what will become unmaintained.
