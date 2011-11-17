first draft is online at https://github.com/symfony-cmf/symfony-cmf/tree/master/src/Symfony/Cmf/Bundle/MultilangContentBundle

 * Interface for content translation service
     * Default impl that looks for namespaced attribute trans:<langcode> with node reference or child with name trans:<langcode>. If found, set model fields to translated strings. If not found, throws a not found exception.
 * Interface for language order to try (could be based on anything), injected
     * Default impl with a langcode array per requested language
     * To have no language fallback, just use always the current language and no others.
 * Navigation: optionally sync the section refs? or main tree with refs and translation trees with refs to main tree?

Can we plug this right into doctrine phpcr-odm? Maybe PostLoad for the lifecycle callbacks would be the place
[[http://www.doctrine-project.org/docs/mongodb_odm/1.0/en/reference/annotations-reference.html?highlight=postload#haslifecyclecallbacks]]
then people would have to annotate all their documents correctly to get multilang, which sounds ok.
Calling it manually after loading the model sounds not user friendly at all. Have a translating repository is less than ideal as you have to make doctrine use that repository and people would have to extend from our repository and could not use their impl...

# 2011-11 refactor

This bundle should be moved to doctrine-phpcr-odm directly, it is useful without the cmf and even without symfony2.

We considered:
1. Adding PHPCR-ODM support for the Gedmo [Translator extension](https://github.com/l3pp4rd/DoctrineExtensions/pull/176)
1. Adding PHPCR-ODM support for the Gedmo [Translatable extension](https://github.com/l3pp4rd/DoctrineExtensions/blob/master/doc/translatable.md)
1. Adding native translation support to [PHPCR-ODM](https://github.com/doctrine/phpcr-odm)

Option 1. was favored by no one.  The Translator extension is very
explicit and does not use annotations.  This probably makes it easier
to trace through at runtime and understand what is happening, but it
also requires a lot of configuration at development time, which seems
not so nice.  We could implement the Gedmo-style translate() method,
but we'd share just about no code with the rest.

Option 2. could be done, but would require a fair amount of work to do
reasonably well.  The existing implementations for ORM and MongoDB
store each translated field in a separate Entity/Document; this would
be inefficient for Jackrabbit.  The implementation might end up being
a bit twisted if it is to be fairly efficient and comply with the
interfaces.

Option 3. is what we are leaning towards.  It seems like it would be
the most straightforward for implementation and usage.  It would
definitely be the most efficient.

## Draft: Interface inside phpcr-odm

### Annotations

* Document level annotation attribute ``translator``: choose strategy child or attribute (or more strategies yet to come). Replaces @cmfTranslate\Multilang(strategy=)
* Field level annotation ``@Locale``: store the locale of this document. Replaces @cmfTranslate\Language
* Field level annotation attribute ``translated``: mark this field as translated. Replaces @cmfTranslate\Translated

Open questions:
* Do we need translated on other annotations like @Child?
** As long as we just use find(), the child will be loaded in the correct language too. But if we did findTranslation, that translation request will be lost if we dont do something extra. If we do something, i think it should be implicit, not even needing the translated annotation.

### API

We will inject a language choose strategy into the odm that will decide on the default language (ie based on a configured order or based on current locale, ...)


### Illustration
    $article = new Article();
    $article->setTitle('New song');
    $odm->persist($article); // persist default (configured) translation

    $article->setTitle('Neues Lied');
    $odm->persistTranslation($article, 'de');
    ...
    $article = $odm->findTranslation('/path/to/article', 'de');
    $article->setTitle('Nouvelle chanson');
    $odm->persistTranslation($article, 'fr');
    ...

The translatable fields could be annotated like this:
    @PHPCRODM\String(translatable=true)


The pros and cons that we thought about for PHPCR-ODM-level translations:
pros:
 * easy to use
 * no additional bundle
 * explicit API (e.g. persistTranslation(), not $article->lang='de';
persist($article))
 * easy to implement
 * efficient
 * nice feature for an ODM
cons:
 * monolithic
 * less compatible with other doctrine doc managers.  would make
migration phpcr-odm => foo-oxm harder.
 * adds yet another way to translate something
 * may complicate implementation of OxM-agnostic Bundles/libs

Most of the cons be could be overcome at some future time by
implementing something that works with the currently-most-accepted way
of doing translations in the Doctrine world.
