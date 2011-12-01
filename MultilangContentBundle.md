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
* Field level annotation ``@PHPCRODM\Locale``: store the locale of this document. Replaces @cmfTranslate\Language
* Field level annotation attribute ``translated``: mark this field as translated. Replaces @cmfTranslate\Translated

* Do we need translated on other annotations like @Child?
    * As long as we just use find(), the child will be loaded in the correct language too. But if we did findTranslation, that translation request will be lost if we dont do something extra. If we do something, i think it should be implicit, not even needing the translated annotation. TODO: how to properly handle this?

### API

We will inject a language choose strategy class into the odm that will decide on the default language and provide a language fallback order (ie based on a configured order or based on current locale, ...)

Every translatable document **must** have a field with the @Locale annotation!

**added semantics**<br/>
``DocumentManager::find()`` will use the injected strategy to load the document in the best language it can find along the language fallback order. Set @Locale <strike>if field is present</strike>.<br/>
``DocumentManager::persist()`` has to determine the locale

* if there is a non-empty @Locale annotation that fields value is used
* (if the document was previously loaded from the DocumentManager, it has a non-empty @Locale field)
* otherwise its a new document. the strategy is asked for the default language and that is used to store. <strike>if annotation is present </strike>(the value is empty, otherwise the first rule would have applied) the field is updated with the locale used.

``DocumentManager::flush()`` needs to make sure translated fields are updated as well, same logic as in persist() applies.

**new methods**<br/>
``DocumentManager::findTranslation(..., $locale, $fallback=true)`` loads the specified language. If fallback is not set to false, it will walk the language fallback according to the injected strategy until it finds a content. If there is no language in the fallback queue, a not found exception will be thrown as if the document did not exist at all. Note that this will be the same object as you got with a previous find/findTranslation call - we can't allow copies of objects to exist or it will confuse the hell out of phpcr-odm.<br/>
``DocumentManager::persistTranslation(..., $locale)`` persists the document in the specified locale. It will update the @Locale field <strike>if the annotation is used</strike>.<br/>
<strike>``DocumentManager::translate($document, $locale)`` translates the supplied document into a different language. The @Locale field <strike>if present</strike> is updated with the supplied $locale. No language fallback is attempted.  Throws an exception if no translation exists for the given locale.</strike> (This is just redundant for findTranslation and thus confusing) <br/>
``DocumentManager::getLocalesFor($document)`` accepts either a document instance <strike>or an id (= path) string</strike> and returns a list of all locales that exist for the specified document.

We think a method to get all available locales is not needed. You will configure this for your setup anyways. (We quickly thought about maintaining such a list and refuse persisting translations in locales not in that list. But we don't think this is the document managers responsibility.)

*TODO*: maybe some helper would be nice that can update multiple translations of a document from a string. As in array('de' => 'Neues Lied', 'fr' => 'Nouvelle chanson'). This could help when implementing some admin backend.


### Illustration
    $article = new Article();
    $article->setTitle('New song');
    $odm->persist($article); // persist with default (configured) locale

    $article->setTitle('Neues Lied');
    $odm->persistTranslation($article, 'de');
    ...
    $article = $odm->findTranslation('/path/to/article', 'de');
    $article->setTitle('Nouvelle chanson');
    $odm->persistTranslation($article, 'fr');
    ...

The pros and cons that we thought about for PHPCR-ODM-level translations:
pros:

* easy to use
* no additional bundle
* explicit API (e.g. persistTranslation(), not $article->lang='de'; persist($article))
* easy to implement
* efficient
* nice feature for an ODM

cons:

* monolithic
* less compatible with other doctrine doc managers.  would make migration phpcr-odm => foo-oxm harder.
* adds yet another way to translate something
* may complicate implementation of OxM-agnostic Bundles/libs

Most of the cons be could be overcome at some future time by
implementing something that works with the currently-most-accepted way
of doing translations in the Doctrine world.

### Commits

* 8eb12dcd23d796388d0508769e54b4c3252dd007 - This commit was reverted. It includes code to implement a language sensitive changeset in the Unit of work. It might be a starting point if someone wants later to implement changesets for translatable fields.